# SLI, SLO, SLA and Error Budgets — Concepts Explained

*Nov 30, 2026 · @Sivakumar Reddy*

This document explains the ideas behind the SLO module of DevOps 2.0. The lab doc (`slo-sli-sla-error-budget-vm-lab.md`) gives the commands; this one gives the **why**. Every example uses the expense app: React frontend, Node.js backend, MySQL, each on its own VM, monitored by Prometheus, Alertmanager and Grafana.

---

## 1. The big picture: reliability from the user's side

Up to now we have measured machines: CPU, memory, disk, `up`, `mysql_up`. They tell us how the servers feel. They don't tell us how the **user** feels.

- CPU at 95% while every user is happy is **not** a problem.
- CPU at 10% while every "Add expense" click returns an error **is** a problem.

Site Reliability Engineering (SRE) starts from one question: *what does the user experience, and how much bad experience is acceptable?* Answering it takes three words and one number:

| Term | One-line meaning |
|---|---|
| **SLI** (Service Level Indicator) | What we measure: the share of good user events |
| **SLO** (Service Level Objective) | Our internal target for that share, over a time window |
| **SLA** (Service Level Agreement) | The promise to the customer, with a penalty if broken |
| **Error budget** | How much failure the SLO allows: 1 − SLO |

> **Food-delivery analogy.** The SLI is the minutes each order actually took. The SLO is the company's own goal: "99% of orders within 30 minutes this month". The SLA is what the customer is promised: "late order = coupon". The error budget is the 1% of orders that may be late without breaking the goal.

**Why this matters beyond dashboards:** SLOs turn the old fight between developers (ship faster) and operations (don't break things) into one number both sides agree on. While budget is left, ship. When it is gone, fix reliability first.

---

## 2. SLI: what we measure

An SLI is always a ratio of events:

```
SLI = good events ÷ valid events
```

It is a number between 0 and 1 (or 0% and 100%). 99.6% means "99.6 out of every 100 valid requests were good".

### How to choose an SLI

Start from a **user journey**, not from a metric. For the expense app: *"I open the app and add an expense."* Then ask what the user would notice:

| The user notices | SLI | Good event | Source in our lab |
|---|---|---|---|
| It failed | Availability | Request did not return 5xx | `http_requests_total` on the backend |
| It was slow | Latency | Request finished in ≤ 500 ms | `http_request_duration_seconds_bucket{le="0.5"}` |
| The site didn't open at all | Outside-in availability | Blackbox probe succeeded | `probe_success` |

Two kinds of SLI:

- **Request-based:** counts requests (the first two). Accurate, but it sees nothing when there is no traffic.
- **Time-based:** counts time slices or probes (the third). Works at 3 AM with zero users, but a probe is not a real user.

A good SLO setup uses both: request-based for the SLO math, probes as a safety net.

### Deciding what is "valid" and what is "good"

This is the part people get wrong. In our lab:

| Traffic | Counted? | Why |
|---|---|---|
| 2xx | Valid, good | The user got what they wanted |
| 5xx | Valid, **bad** | The server failed: our fault |
| 4xx (e.g. 400 invalid expense) | Valid, good | The client sent bad data; the server did its job. The load test sends these on purpose |
| `route="unmatched"` 404s | Not valid | Internet scanners hitting random URLs, not our users |
| Health checks (`/api/health*`) | Not valid | ALB, blackbox and (later) kubelet call them constantly. They are cheap and nearly always succeed, so they dilute the SLI: users can be failing while the ratio still looks green |

So in PromQL: **valid** = `job="backend", route!~"unmatched|/api/health.*"`, **bad** = the same plus `status_code=~"5.."`.

**Why not nginx metrics?** On the VMs, nginx exposes `stub_status`: connection counts only, no status codes. You can't tell good from bad, so it can't be an SLI source.

> **Rule to remember:** the metric name lies to you unless you verify it yourself. Before writing any SLI, check the real `route` and `status_code` labels in Prometheus.

---

## 3. SLO: the target

An SLO = an SLI + a target + a time window.

> "99.5% of valid API requests return a non-5xx response, measured over a rolling 30 days."

The expense app has two SLOs:

| SLO | SLI | Target | Window |
|---|---|---|---|
| Availability | Non-5xx share | 99.5% | Rolling 30 days |
| Latency | Share answered in ≤ 500 ms | 99% | Rolling 30 days |

### Why not 100%?

- **Users can't tell.** Their own Wi-Fi, phone and browser fail more often than 0.01% of the time. Above a point, more nines cost a lot and nobody notices.
- **Every change is a risk.** 100% means never deploying, never patching, never experimenting.
- **Each extra nine is about 10x harder.** Going from 99.9% to 99.99% often means redundancy across zones, automated failover and an on-call rota. It is a business decision, not a default.

### Why a window?

"99.5%" alone means nothing: 99.5% of the last minute? Of the year? The window says how long a bad moment is remembered. 30 days is common because it is long enough to smooth out single incidents and short enough to react within a month.

**Rolling vs calendar window:**

- **Rolling 30 days** (what Prometheus computes): at any moment, look back exactly 30 days. Old incidents slowly "age out". Good for engineering decisions.
- **Calendar month** (what contracts use): 1st to last day of the month. It resets on the 1st. Good for reports and billing.

### The SLO is internal

The SLO belongs to the engineering and product team. It is stricter than anything promised to customers, so the team is warned early. Breaking the SLO is not a disaster; it means "stop and fix reliability" (section 5).

---

## 4. SLA: the promise to the customer

An SLA is a **contract**. It says what the customer gets and what happens if it isn't delivered: usually service credits (a discount on the bill), sometimes the right to cancel.

Example contract for the expense app (illustrative):

| Monthly availability (calendar month) | Credit |
|---|---|
| ≥ 99.0% | None: SLA met |
| 95.0% to 99.0% | 10% of the monthly fee |
| < 95.0% | 25% of the monthly fee |

### The golden rule: SLA ≤ SLO ≤ reality

| Level | Expense app | Who owns it |
|---|---|---|
| Reality (what actually happens) | Hopefully 99.7%+ | Everyone |
| SLO (internal target) | 99.5% | Engineering + product |
| SLA (contract) | 99.0% | Business + legal |

The gap between SLO and SLA is a **safety margin**. When the SLO breaks, the team acts while the customer contract is still safe. The preloaded month in v1.4 is built to show exactly this: availability ends at **99.40%**, so the SLO is broken but the SLA is met.

### What SLAs are not

- **Not an alert.** Nobody is paged for the SLA; it is a monthly report. Paging is done on the SLO (burn-rate alerts), which reacts much earlier.
- **Not a Prometheus object.** Prometheus only knows SLIs and SLO math. The SLA is a business document; our dashboard simply checks the same SLI against 99.0%.
- **Not always present.** Internal services often have SLOs but no SLA, since nobody pays for them.

---

## 5. Error budget: the failure you are allowed

```
Error budget = 1 − SLO
```

For 99.5% availability, the budget is 0.5% of valid requests. For 99% latency, 1% of requests may be slower than 500 ms.

### The budget in "nines"

If it were time (30 days = 43,200 minutes):

| SLO | Budget | Allowed "downtime" in 30 days |
|---|---|---|
| 99% | 1% | 432 min (7 h 12 min) |
| 99.5% | 0.5% | 216 min (3 h 36 min) |
| 99.9% | 0.1% | 43 min |
| 99.95% | 0.05% | 22 min |
| 99.99% | 0.01% | 4 min |

### Requests, not minutes

Our SLI is request-based, so the real budget is a **count of bad requests**. With 3,000,000 valid requests in 30 days, 99.5% allows 15,000 bad ones.

The minutes column only holds if traffic is flat. It isn't: 10 minutes of outage at 3 AM (few users) costs far less budget than 10 minutes at lunchtime (many users). That's why the dashboard shows "bad requests: allowed vs spent", not minutes.

**Budget remaining** = 1 − (bad share ÷ allowed share). 100% = untouched, 0% = used up, negative = SLO broken. Availability at 99.40% means a bad share of 0.6% against 0.5% allowed: remaining = 1 − 1.2 = **−20%**.

> **Mobile data pack analogy.** A 30 GB monthly pack is 1 GB a day on average. You may spend it however you like: watch a movie today, use less tomorrow. The error budget works the same way. You can spend it on:
>
> - risky releases and experiments,
> - planned maintenance,
> - incidents you didn't plan.
>
> When it's gone, you stop streaming: risky work stops until the budget recovers.

### Error budget policy

The budget only matters if the team agreed **in advance** what happens at each level:

| Budget remaining | What the team does |
|---|---|
| > 50% | Ship freely; experiments allowed |
| 25–50% | Ship, but review risky changes |
| 0–25% | Only low-risk changes; reliability work first |
| < 0 (exhausted) | Feature freeze until the budget recovers; postmortem |

Two sides of the same coin: budget never spent means you are moving too slowly; budget exhausted means you are moving too fast.

---

## 6. Burn rate and multi-window alerting

### Burn rate

```
Burn rate = observed error ratio ÷ allowed error ratio
```

| Burn rate | Meaning | Data pack (30 GB a month) |
|---|---|---|
| 0 | No errors | Phone switched off |
| 1 | Budget lasts exactly 30 days | 1 GB a day |
| 6 | Budget gone in 5 days | 6 GB a day |
| 14.4 | Budget gone in about 2 days | 14.4 GB a day |
| 200 | Total outage (100% errors at 0.5% allowed) | Downloading a game on mobile data |

**Budget spent in a window** = burn rate × window length ÷ 30 days. Example: 14.4 × 1 hour ÷ 720 hours = **2%** of the month's budget in one hour.

### Why not alert on "error ratio > 0.5%"?

- A 2-minute blip at 1% errors would wake someone up for almost nothing.
- A steady 0.6% for a week never looks dramatic, but it breaks the SLO.

Burn rate asks the real question: *at this speed, when does the budget run out?* A fast burn needs a human now; a slow burn needs a ticket today.

### Two windows per alert

Each alert checks a long window **and** a short window, and both must be above the threshold:

| Alert | Long window | Short window | Burn > | Budget spent when it fires | Severity |
|---|---|---|---|---|---|
| Fast burn | 1 h | 5 min | 14.4 | 2% in 1 hour | critical: Slack + email (page) |
| Slow burn | 6 h | 30 min | 6 | 5% in 6 hours | warning: Slack (ticket) |

- **Long window = "is it serious?"** One bad minute barely moves a 1-hour average, so blips don't page.
- **Short window = "is it still happening?"** After the fix, the 5-minute burn drops within minutes, so the alert resolves quickly, even though the 1-hour average stays high for another hour. Without the short window, the alert would keep firing long after the problem is gone.

This is why `for:` can be short (2 minutes): the windows already prevent flapping.

### What students see in the drills

1. **MySQL stopped:** the 5-minute burn jumps to about 200 at once; the 1-hour burn climbs. When both pass 14.4, the alert goes Pending, then Firing after 2 minutes.
2. **MySQL started again:** the 5-minute burn falls below 14.4 within about 5 minutes, and the alert resolves. The 1-hour line is still far above 14.4. That gap is the lesson.
3. **The 72-hour flaky dependency** in the preloaded month burns at about 7x: the slow-burn alert would fire, the fast one never. It never paged anyone, yet it cost more budget than the loud MySQL outage. Slow leaks are dangerous because they are quiet.

---

## 7. Building it in Prometheus

### Recording rules: compute once, use everywhere

The SLO math runs as **recording rules**: Prometheus evaluates a query on a schedule and saves the result as a new metric. Dashboards and alerts then read the saved metric instead of repeating heavy queries.

Naming follows `level:metric:operation`:

| Recorded metric | Meaning |
|---|---|
| `slo:availability:objective` | The target, 0.995, stored once |
| `sli:availability:ratio_rate5m` (also 30m, 1h, 6h) | Availability SLI over that window |
| `slo:availability:burn_rate1h` | (1 − SLI) ÷ (1 − objective) |
| `sli:availability:ratio_rate30d` | The SLI over 30 days: the SLO number itself |
| `slo:availability:error_budget_remaining:ratio30d` | Budget left: 1 = untouched, below 0 = broken |

The same set exists for latency. Keeping the target in one rule means changing 99.5% to 99.9% is a one-line edit; burn rates, budget and dashboards all follow.

### The availability SLI in PromQL

```promql
1 - (
  (sum(rate(http_requests_total{job="backend", route!~"unmatched|/api/health.*", status_code=~"5.."}[5m])) or vector(0))
  /
  sum(rate(http_requests_total{job="backend", route!~"unmatched|/api/health.*"}[5m]))
)
```

Three details worth teaching:

- **`rate()` before `sum()`, always:** `rate()` handles counter resets per series (for example a backend restart); summing first would break that.
- **`or vector(0)` on the numerator only.** If no 5xx has happened since the backend started, the 5xx series doesn't exist and the division would return nothing. `or vector(0)` turns "no series" into 0 errors.
- **No traffic = NaN, and that's correct.** If nobody uses the app, the denominator is 0 and 0 ÷ 0 is NaN ("not a number"). NaN is never greater than 14.4, so burn-rate alerts stay silent. The SLO is blind at night, and probes (`SiteDown`, `TargetDown`) cover that gap.

### Latency SLI from a histogram

`http_request_duration_seconds_bucket{le="0.5"}` counts requests that took ≤ 0.5 s. Divided by `_count`, it gives the share of fast requests. This only works if there is a bucket boundary at exactly 0.5; without it you can't say "under 500 ms".

**p99 vs SLO:** p99 latency above 500 ms does **not** automatically break the latency SLO. The SLO counts requests (99% must be fast); p99 is just one point on the distribution. Show both and let students compare.

### Evaluation order and intervals

- Rules in one group run top to bottom, so burn-rate rules can use SLI rules defined above them.
- The 5m–6h rules run every 30 s. The 30-day rules run every 1 minute: `increase(...[30d])` reads a month of samples, and evaluating it more often buys nothing.

### Alert expressions

```yaml
expr: slo:availability:burn_rate1h > 14.4 and slo:availability:burn_rate5m > 14.4
```

In `A and B`, `{{ $value }}` is the value of A, so put the long window first.

### Unit tests for alerts

`promtool test rules` feeds made-up series into the rules and checks which alerts fire at which time. Our test: 10 req/s of good traffic; at minute 90, 2.5 req/s of 5xx start; health checks fail at 100 req/s but must be ignored. At minute 100 the alert must **not** fire (1-hour burn only 8x); at minute 120 it must fire (22x).

This proves the alert logic without breaking anything, and it is the only practical way to show the 6-hour slow-burn alert inside a 90-minute class.

---

## 8. Alert routing: symptoms, causes and who gets told

### Prometheus decides, Alertmanager delivers

Prometheus evaluates the rules and decides **whether** something is wrong. Alertmanager decides **who** hears about it, how often and in what shape. Prometheus never sends a Slack message or an email itself.

An alert's life: **Inactive** (condition false) → **Pending** (true, waiting for `for:`) → **Firing** (sent to Alertmanager) → **Resolved** (condition false again; a RESOLVED message goes out if `send_resolved: true`).

### Symptom alerts vs cause alerts

| Kind | Example | Answers |
|---|---|---|
| Symptom (user impact) | `AvailabilitySLOFastBurn` | "Users are hurting right now" |
| Cause (component health) | `MySQLDown`, `TargetDown`, `HostHighCPU` | "This is probably why" |
| Old threshold alert | `BackendHighErrorRate` (5% for 5 min) | Replaced by the SLO alert |

During a MySQL outage you get two pages **on purpose**: the SLO alert says users are affected, `MySQLDown` says why. Don't mute the SLO alert because of the cause alert; the cause may not be the only problem.

> **Analogy:** don't complain "no water in the tap" when you already know the main tank is empty. That is inhibition.

### The routing settings

| Setting | What it does | Lab value |
|---|---|---|
| Severity routing | critical → Slack + email; warning → Slack | Fast burn = critical, slow burn = warning |
| `group_by` | Similar alerts go in one message | `alertname`, `job` |
| `group_wait` | Wait before the first message so related alerts arrive together | 30 s |
| `group_interval` | Wait before telling you the group changed | 5 min |
| `repeat_interval` | Re-send a group that is still firing and unchanged | 4 h |
| Inhibition | A firing alert mutes another one | `MySQLDown` and `AvailabilitySLOFastBurn` both mute `BackendHighErrorRate` |
| Silence | A person mutes matching alerts for a time | `amtool silence add … --duration=30m` |

**Firing is a state, not an event.** An alert that stays firing does not send a new message every evaluation; only `repeat_interval` repeats it. That's why `AvailabilityErrorBudgetExhausted` (from the preloaded month) shows up in `#aiops-alerts` every 4 hours until someone silences it, which is itself a lesson: a silence is a decision ("we know, the freeze is on"), recorded with a comment and an expiry.

---

## 9. A 30-day SLO with 15 days of data: retention and the preloaded month

### The problem

By default our Prometheus keeps 15 days of data (`--storage.tsdb.retention.time=15d`). A query like `increase(...[30d])` doesn't fail when data is missing; it quietly uses whatever exists. So a panel titled "30 days" really showed **at most 15 days**, and on a lab rebuilt with `terraform destroy` / `apply`, only the hours since the last apply.

Recording rules don't get around this: the series they save are deleted after 15 days too.

### Fix 1: retention longer than the window

v1.4 sets `--storage.tsdb.retention.time=35d` (30-day window + margin) and `--storage.tsdb.retention.size=8GB` (a cap so the disk can't fill). At lab scale (about 10–12k series, 15 s scrape) 35 days is about 3–4 GB.

This is enough only if the monitoring VM lives for 30 days. In real companies, long history lives outside Prometheus (long-term storage on S3: Thanos, Mimir and similar), the topic parked for the end of the course.

### Fix 2: a preloaded month (backfill)

Our lab is destroyed after every class, so v1.4 generates and loads a realistic month before class:

1. A Python script generates 30 days of backend traffic (daily peaks around 15:00 IST, quiet nights) and blackbox probes, ending at the moment Prometheus first started.
2. `promtool tsdb create-blocks-from openmetrics` turns that file into Prometheus storage blocks (**backfilling**: writing data into the past).
3. `promtool tsdb create-blocks-from rules` computes the SLO recording rules over that month too, so burn-rate history and the budget burn-down exist from day 1. Rules that read other rules are done in passes (SLIs first, then burn rates, then budget), because a rule can't read a result that hasn't been computed yet.

It is labelled honestly: every synthetic series carries `history="synthetic"`, and live alerts ignore it. Live traffic simply continues on top of it.

### The story inside the month

| Day | Incident | What it teaches |
|---|---|---|
| 6 | Bad deploy: 30% of requests 5xx for 40 min | A release can spend budget fast; roll back |
| 13 | MySQL down: 100% 5xx for 25 min, probe fails | Fast burn, a page, symptom + cause alerts |
| 21 | Slow database for 4 h | Hurts the latency SLO, not availability |
| 24–26 | Flaky dependency: about 3–4% 5xx for 72 h | Slow burn: never pages, but costs the most |

The month ends at **99.40%** availability: SLO (99.5%) broken, budget at **−20%**, SLA (99.0%) met. Students start the module by reading last month's dashboards like an SRE team at a monthly review: find the incidents, rank them by budget cost, decide what the error budget policy says to do now.

---

## 10. Reading the dashboards

Every panel answers one question. Teach the question, not the chart type.

### "Expense SLOs (VM)" dashboard

| Panel | The question it answers | How to read it |
|---|---|---|
| Availability SLI (30d) | Are we meeting 99.5%? | Green ≥ 99.5%, orange 99–99.5%, red < 99% |
| SLO target | What did we promise ourselves? | A constant; it comes from `slo:*:objective` |
| Error budget remaining (gauge) | How much failure can we still afford? | 100% = untouched; below 0 = SLO broken |
| Bad requests: allowed vs spent | The budget as a count | Spent > allowed = broken |
| Burn rate now (1h) | How fast is it going? | 1 = on pace; 6 = ticket; 14.4 = page |
| Burn rate by window | Is it serious, and is it still happening? | Dashed lines at 6 and 14.4; watch the 5m line drop first after a fix |
| Error budget burn-down | How did we get here? | Each incident is a step down; a long slope = a slow leak |
| Share under 500 ms vs p99 | Is latency an SLO problem or just a tail? | p99 can cross 500 ms while the SLO is fine |
| Blackbox probes | Is the site reachable from outside? | Still works with zero traffic |
| SLA 99.0% | Are we inside the contract? | MET / BREACHED |
| Active SLO alerts | What is pending or firing now? | Empty most of the time |

Red regions on the graphs are the incident annotations from the preloaded month.

### "SLA report" dashboard

| Panel | Question |
|---|---|
| Rolling 30-day availability | Are we inside the contract right now? |
| Calendar month to date | What will this month's report say so far? |
| Last 7 days | Getting better or worse? |
| Daily availability bars | Which days broke the promise? |
| Daily p99 latency bars | Which days were slow? |
| Error budget left | How much room is left? |
| SLA credits | What would it cost? |

### Panel window vs alert window

A common confusion: budget panels use 30 days, alerts use 5 minutes to 6 hours. Both are right. The budget says **where we stand this month**; the alerts say **what is going wrong right now**. A healthy budget doesn't mean "no alerts", and a firing alert doesn't mean the month is lost.

---

## 11. From VMs to Kubernetes

The SLO logic doesn't change at all when we move to EKS; only where the files live and some labels change. That is the reason to learn it on VMs first.

| Piece | VMs (v1.4) | EKS (kube-prometheus-stack) |
|---|---|---|
| Rules | Files in `/etc/prometheus/rules/`, checked with `promtool`, reloaded | The same groups: inside a `PrometheusRule` resource; the operator reloads Prometheus |
| Unit tests | `promtool test rules` on the VM | The same test, run in CI |
| `job` label | From the scrape job name (`backend`) | From the ServiceMonitor's Service name: check it in Targets |
| Health-check filter | Excludes ALB and blackbox checks | Matters more: kubelet liveness/readiness probes call health routes every few seconds |
| Aggregation | `sum()` over all series | Same; never `by (instance)`, because pod IPs change on every restart |
| Outside-in | Blackbox on the monitoring VM | Blackbox in the cluster, probing the public ALB URL |
| Dashboards | Files provisioned on the VM | ConfigMaps with the label `grafana_dashboard: "1"` |
| Routing | `alertmanager.yml` on the VM | `alertmanager.config` in the Helm values |
| Retention | Disk on the VM | A PersistentVolume; the same "shorter than 30 days" trap if not set |

New things only Kubernetes adds: a bad rollout or a crash-looping pod becomes a budget event you can watch, and a PodDisruptionBudget is a reliability decision you can measure against the SLO.

Later, tools such as **Sloth** or **Pyrra** generate all of these rules from a ten-line SLO definition. Use them only after students have written the rules by hand once, so they know what the tool hides.

---

## 12. Quick revision

### Glossary

| Term | Meaning |
|---|---|
| SLI | Good events ÷ valid events |
| SLO | SLI target over a window (99.5% over 30 days) |
| SLA | Contract with the customer, with a penalty |
| Error budget | 1 − SLO: the failure you may spend |
| Burn rate | How fast the budget is spent; 1 = lasts exactly 30 days |
| Fast burn | > 14.4x on 1 h and 5 min: page |
| Slow burn | > 6x on 6 h and 30 min: ticket |
| Error budget policy | What the team does at each budget level, agreed in advance |
| Recording rule | A query Prometheus saves as a new metric on a schedule |
| Retention | How long Prometheus keeps data (ours: 35 days in v1.4) |
| Backfill | Writing data into the past (the preloaded month) |
| Inhibition | One firing alert mutes another |
| Silence | A person mutes alerts for a time, with a comment |

### Check your understanding

1. **The backend's CPU is at 92% but every request succeeds quickly. Is the SLO affected?**
   No. SLIs measure user events, not machines.
2. **Why don't 400 responses count as bad?**
   The client sent invalid data; the server did its job.
3. **Why exclude health-check routes?**
   They aren't user traffic: they dilute the SLI when things are fine and inflate errors when the DB is down.
4. **Availability is 99.7% over 30 days with an SLO of 99.5%. How much budget is left?**
   Bad share 0.3% of 0.5% allowed = 60% used, 40% left.
5. **1 million valid requests in 30 days at 99.5%. How many may fail?**
   5,000.
6. **Why is the SLO stricter than the SLA?**
   So the team is warned and fixes things before the customer contract is at risk.
7. **Why does a burn-rate alert need two windows?**
   The long window proves it is serious; the short window lets it resolve quickly after the fix.
8. **Burn rate 14.4 for one hour. How much budget is gone?**
   14.4 × 1 ÷ 720 = 2%.
9. **At 3 AM nobody uses the app and the backend crashes. Will the SLO alerts fire?**
   No: no traffic means NaN. `TargetDown` and the blackbox `SiteDown` catch it.
10. **Prometheus keeps 15 days. What does a `[30d]` panel show?**
    At most 15 days, silently. Retention must be longer than the SLO window.
11. **p99 latency is 650 ms. Is the latency SLO broken?**
    Not necessarily: the SLO needs 99% of requests under 500 ms over 30 days. Check the SLI, not the percentile.
12. **In the preloaded month, which incident cost the most budget, and why is that surprising?**
    The 72-hour flaky dependency: it never paged, but it ran for days.
13. **The budget is at −20%. What does the policy say?**
    Feature freeze, reliability work only, a postmortem.
14. **During the MySQL drill, why do you get both `MySQLDown` and `AvailabilitySLOFastBurn`?**
    One says users are hurting (symptom), the other says why (cause).
