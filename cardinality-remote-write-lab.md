# Lab — Cardinality & Remote Write (2 sessions)

**Lab:** Expense app on VMs (ALB → frontend → backend → MySQL), monitoring VM with Prometheus 3.x (`:9090`), Grafana, Alertmanager, blackbox
**Where:** monitoring VM terminal + Prometheus UI
**Duration:** 2 × 90 minutes
- **Session 1 — Cardinality:** what a series is, the multiplication trap, a live cardinality bomb, how to find it, how to stop it
- **Session 2 — Remote write:** ship metrics to a second ("central") Prometheus, watch the queue, break the receiver, protect it from the bomb

**Teach after:** recording rules, alerting, SLO labs
**Leads into:** Mimir / Thanos / Amazon Managed Prometheus, and the parked multi-account long-term storage topic

**What students should be able to do at the end:**
1. Define a time series and calculate the series count of a metric from its labels.
2. Find the metric and label that are blowing up Prometheus, using 3 different tools.
3. Explain why `sample_limit` protects Prometheus but kills the whole target.
4. Explain why `labeldrop` does **not** fix a bad label on a counter.
5. Configure `remote_write` with `external_labels` and `write_relabel_configs`.
6. Read the remote-write queue metrics and explain what happens to data while the receiver is down.

> **Before you start:** run `free -m` on the monitoring VM. A head series costs a few KB of RAM. On a 1 GB VM (t3.micro), stay at **10,000** bomb series or fewer. On 2 GB or more, you can go to 20,000.

---

# SESSION 1 — CARDINALITY

## Step 1 — The idea (whiteboard, 15 minutes)

**A time series = metric name + one unique set of label values.**

```
http_requests_total{method="GET",  route="/api/expenses", status_code="200"}   ← series 1
http_requests_total{method="GET",  route="/api/expenses", status_code="500"}   ← series 2
http_requests_total{method="POST", route="/api/expenses", status_code="201"}   ← series 3
```

Same metric name, 3 series. Prometheus stores, indexes and keeps **every series in memory** (the "head") for about 2 hours.

**Cardinality = how many series exist.** For one metric, the worst case is the **product** of the label value counts:

```
method (4) × route (10) × status_code (5)                  =        200 series   ✅ fine
method (4) × route (10) × status_code (5) × user_id (10k)  =  2,000,000 series   💥
```

Adding **one** label with many values doesn't *add* series, it **multiplies** them.

**Analogy: a school attendance register**
- One row per (class, section, subject). 10 classes × 3 sections × 6 subjects = 180 rows. Fine.
- Now the headmaster says "also one row per student's roll number". 180 × 2,000 students = 360,000 rows. The register no longer fits in the cupboard.
- Prometheus RAM is that cupboard.

**Good labels vs bad labels** (put this on the board and leave it there):

| ✅ Bounded (good) | ❌ Unbounded (bad) |
|---|---|
| `method`, `status_code`, `route` **template** (`/api/expenses/:id`) | raw URL (`/api/expenses/8231`) |
| `tier`, `instance`, `job`, `env` | `user_id`, `email`, `session_id` |
| `le` (histogram buckets, fixed) | `request_id`, `trace_id`, timestamps |
| `mode` (cpu), `device` | error message text, SQL query text |

**Rule:** if you can't list all the possible values on a whiteboard, it's not a label. Put it in **logs** (Loki) or **traces** (Tempo), not in metrics.

**Two kinds of cardinality problems:**
1. **High cardinality**: too many series at the same time (`user_id`).
2. **Churn**: the series count per scrape looks small, but the label values keep **changing** (`request_id`, pod names in Kubernetes, a restart that changes `instance`). Old series stay in memory until head compaction (~2h), so memory still grows.

---

## Step 2 — Measure the healthy baseline (10 minutes)

Run these in the Prometheus UI and **write the numbers on the board**. We will compare them later.

```promql
# Total series in memory right now
prometheus_tsdb_head_series

# Prometheus memory
process_resident_memory_bytes{job="prometheus"} / 1024 / 1024

# Series per job
count by (job) ({__name__=~".+"})

# Top 10 metrics by series count
topk(10, count by (__name__) ({__name__=~".+"}))

# Series scraped from each target
scrape_samples_scraped
```

Then open **Status → TSDB Status** (`http://<monitoring-vm>:9090/tsdb-status`). Show students the 4 tables:
- Top metrics by series count
- Top label names by **value count** ← the cardinality bomb always shows up here
- Top label names by memory used
- Top label=value pairs by series count

Same data from the API (good for scripts):
```bash
curl -s localhost:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName[:5]'
curl -s localhost:9090/api/v1/status/tsdb | jq '.data.labelValueCountByLabelName[:5]'
```
(`sudo dnf install -y jq` if jq is missing.)

**Ask the class:** "Which metric has the most series? Why?" Usually a histogram (`*_bucket`): every `le` bucket is a separate series.

---

## Step 3 — Our app is already protected. Prove it (10 minutes)

The backend's prom-client middleware uses **route templates**, not raw URLs. Unknown paths go into `route="unmatched"`. Let's verify it ourselves. *The metric name lies to you unless you verify it yourself.*

Before:
```promql
count(http_requests_total)
count by (route) (http_requests_total)
```

From any VM, hit 500 **different** URLs:
```bash
for i in $(seq 1 500); do curl -s -o /dev/null https://expense.daws90s.shop/api/expenses/$i; done
for i in $(seq 1 200); do curl -s -o /dev/null https://expense.daws90s.shop/random-$RANDOM; done
```

After 30 seconds, run the same queries again.

**Expected:** the count goes up by a few series at most (new `status_code` combinations), **not** by 700. All `/api/expenses/123` requests land on one `route` template series, and junk paths land in `unmatched`.

**Teach:** "This one design decision in the code (route templates) is the difference between 50 series and 50,000 series. Cardinality is fixed in **code** first, in Prometheus config second."

---

## Step 4 — Install the cardinality bomb (15 minutes)

A tiny exporter that pretends to be a badly written app. It exposes a counter with a `user_id` label. **No pip, no app code changes, Python stdlib only.** We control it live through 2 files.

On the **monitoring VM**:

```bash
sudo mkdir -p /opt/cardinality-bomb /etc/cardinality-bomb
echo 10 | sudo tee /etc/cardinality-bomb/users     # how many user_id values
echo 0  | sudo tee /etc/cardinality-bomb/churn     # 1 = user_ids change every 15s

sudo tee /opt/cardinality-bomb/bomb.py > /dev/null <<'PY'
#!/usr/bin/env python3
# Cardinality bomb: a deliberately BAD exporter for the cardinality lab.
import http.server, time

USERS_FILE = "/etc/cardinality-bomb/users"
CHURN_FILE = "/etc/cardinality-bomb/churn"

def read_int(path, default):
    try:
        with open(path) as f:
            return int(f.read().strip())
    except Exception:
        return default

class Handler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/metrics":
            self.send_response(404); self.end_headers(); return
        n = read_int(USERS_FILE, 10)
        churn = read_int(CHURN_FILE, 0)
        offset = int(time.time() // 15) * n if churn else 0
        now = int(time.time())
        out = [
            "# HELP expense_api_requests_by_user_total Requests per user. BAD DESIGN, lab only.",
            "# TYPE expense_api_requests_by_user_total counter",
        ]
        for i in range(n):
            uid = offset + i
            out.append('expense_api_requests_by_user_total{user_id="u%d",route="/api/expenses"} %d' % (uid, now % 100000 + i))
        body = ("\n".join(out) + "\n").encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; version=0.0.4")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass

http.server.ThreadingHTTPServer(("0.0.0.0", 9200), Handler).serve_forever()
PY

sudo tee /etc/systemd/system/cardinality-bomb.service > /dev/null <<'UNIT'
[Unit]
Description=Cardinality bomb (lab only)
After=network.target

[Service]
User=nobody
ExecStart=/usr/bin/python3 /opt/cardinality-bomb/bomb.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now cardinality-bomb
sudo systemctl status cardinality-bomb --no-pager
curl -s localhost:9200/metrics | head
```

Add a scrape job. Edit the **file the service actually uses** (check with `systemctl cat prometheus`, normally `/etc/prometheus/prometheus.yml`):

```yaml
  - job_name: cardinality-bomb
    static_configs:
      - targets: ['localhost:9200']
```

```bash
sudo /opt/prometheus/promtool check config /etc/prometheus/prometheus.yml
curl -X POST localhost:9090/-/reload
```

Check: Targets page shows `cardinality-bomb` UP, and:
```promql
count(expense_api_requests_by_user_total)        # 10
```

---

## Step 5 — Break drill 1: the explosion (15 minutes)

Keep one Graph tab on the projector with these 3 queries (range 15m):
```promql
prometheus_tsdb_head_series
process_resident_memory_bytes{job="prometheus"} / 1024 / 1024
scrape_duration_seconds{job="cardinality-bomb"}
```

Increase users step by step. Wait ~1 minute between steps and write down head series and RSS each time:

```bash
echo 1000  | sudo tee /etc/cardinality-bomb/users
echo 5000  | sudo tee /etc/cardinality-bomb/users
echo 10000 | sudo tee /etc/cardinality-bomb/users
```

| users | head_series | RSS (MB) |
|---|---|---|
| 10 (baseline) | | |
| 1,000 | | |
| 5,000 | | |
| 10,000 | | |

**Calculate the cost per series together:**
```
(RSS at 10000 − RSS at baseline) / (series at 10000 − series at baseline)  ≈  KB per series
```
It will be a few KB. RSS is noisy (Go garbage collection), so treat it as a rough number. Now scale up on the board: "A real app with 2M series × a few KB = how many GB?" → the VM gets OOM-killed, and **all** monitoring is gone, not just this metric.

**Find the culprit, as if you didn't know (3 tools):**
1. `topk(10, count by (__name__) ({__name__=~".+"}))` → `expense_api_requests_by_user_total` is #1
2. **TSDB Status** page → `user_id` at the top of "label names by value count"
3. `count by (job) ({__name__=~".+"})` → which job (= which team) to talk to

Then the label:
```promql
count(count by (user_id) (expense_api_requests_by_user_total))   # number of distinct user_id values
```

---

## Step 6 — Break drill 2: churn (10 minutes)

Reset to a small count, then turn on churn:
```bash
echo 500 | sudo tee /etc/cardinality-bomb/users
echo 1   | sudo tee /etc/cardinality-bomb/churn
```

```promql
scrape_samples_scraped{job="cardinality-bomb"}           # flat at 500 → "looks fine!"
prometheus_tsdb_head_series                              # keeps climbing
rate(prometheus_tsdb_head_series_created_total[5m])      # new series created per second
scrape_series_added{job="cardinality-bomb"}              # ~500 new series EVERY scrape
```

**Teach:** "Each scrape is only 500 series, but they're **new** series every 15 seconds. That's what `request_id` labels and Kubernetes pod restarts do. Prometheus keeps the old ones in memory until head compaction." Just looking at `scrape_samples_scraped` would miss it.

Turn churn off:
```bash
echo 0 | sudo tee /etc/cardinality-bomb/churn
```

**Notice:** `prometheus_tsdb_head_series` does **not** drop right away. Series stay in the head until the next head compaction/GC (up to ~2–3 hours). **Damage lingers after the fix.** That's why we prevent instead of cleaning up.

---

## Step 7 — Guardrail: `sample_limit` (10 minutes)

Set users back to 10,000 (churn off). Add limits to the job:

```yaml
  - job_name: cardinality-bomb
    sample_limit: 5000
    label_limit: 30
    label_value_length_limit: 200
    static_configs:
      - targets: ['localhost:9200']
```

```bash
sudo /opt/prometheus/promtool check config /etc/prometheus/prometheus.yml && curl -X POST localhost:9090/-/reload
```

```promql
up{job="cardinality-bomb"}                                        # 0
prometheus_target_scrapes_exceeded_sample_limit_total             # increasing
```
Targets page error: **sample limit exceeded**.

**Ask the class:** "Prometheus is safe now. What did we lose?" → **Everything** from that target, including the good metrics. `sample_limit` is all-or-nothing. It's a circuit breaker, not a fix.

**Teach:** in real companies, every scrape job gets a `sample_limit` set to ~2× its normal size. A bad deploy then breaks one target instead of the whole Prometheus. `up == 0` plus the scrape error is the signal that tells the app team.

---

## Step 8 — Fixing it: drop vs labeldrop (10 minutes)

**Option A — drop the bad metric at scrape time** (works):
```yaml
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: expense_api_requests_by_user_total
        action: drop
```
Reload. `up` goes back to 1, because `sample_limit` is checked **after** metric relabeling.

**Option B — `labeldrop` the `user_id` label** (try it, watch it fail):
```yaml
    metric_relabel_configs:
      - regex: user_id
        action: labeldrop
```
Now 10,000 series all have the **same** labels `{route="/api/expenses"}` with different values. Prometheus can't add them up at scrape time, so it keeps one and rejects the rest:
```promql
rate(prometheus_target_scrapes_sample_duplicate_timestamp_total[5m])   # > 0
```
The stored value is now **wrong**, not just less detailed.

**Teach:** relabeling can **remove** data. It can't **aggregate** it. The real fix is in the code: no `user_id` label (or a recording rule if you need a sum). Option A is the emergency brake while the app team fixes the code.

Switch back to Option A for Session 2.

---

## Step 9 — Alert on cardinality (5 minutes)

Add to your rules file (thresholds sized for this lab, so adjust to your baseline):

```yaml
groups:
  - name: cardinality_rules
    rules:
      - alert: PrometheusHeadSeriesHigh
        expr: prometheus_tsdb_head_series > 20000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Prometheus has {{ $value }} series in memory"
          description: "Check Status → TSDB Status for the top metric and label."

      - alert: PrometheusSeriesChurnHigh
        expr: rate(prometheus_tsdb_head_series_created_total[10m]) > 50
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Creating {{ $value | humanize }} new series/sec. Possible churn (request_id, pod names)."

      - alert: ScrapeSampleLimitHit
        expr: increase(prometheus_target_scrapes_exceeded_sample_limit_total[5m]) > 0
        labels:
          severity: warning
        annotations:
          summary: "A target exceeded sample_limit and is being dropped"
```

Re-run the Step 5 drill (with the limit and drop removed) and watch `PrometheusHeadSeriesHigh` go Inactive → Pending → Firing.

---

# SESSION 2 — REMOTE WRITE

## Step 10 — The idea (whiteboard, 15 minutes)

Our Prometheus has 3 limits:
1. **Retention:** 15 days. The SLO module needs 30 days, and the business wants a year.
2. **One VM:** if the monitoring VM dies, all history dies with it.
3. **One view:** with 10 accounts × 5 clusters, you'd have 50 Prometheus UIs to check.

**Remote write = Prometheus scrapes locally, then streams a copy of every sample to a central store over HTTP.**

```
 ┌──── monitoring VM (edge) ─────────────┐          ┌──── central store ────────────┐
 │ scrape → WAL → TSDB (15d, local)      │          │ Prometheus receiver (lab)     │
 │           │                           │  HTTP    │ Mimir / Thanos / VictoriaM.   │
 │           └─► remote_write queue ─────┼────────► │ Amazon Managed Prometheus     │
 │               (shards, retries)       │  POST    │ Grafana Cloud                 │
 └───────────────────────────────────────┘          └───────────────────────────────┘
```

**Analogy: a branch office and head office**
- Each branch (Prometheus) keeps its own day book (local TSDB, short-term).
- Every evening a courier carries a copy to head office (remote write).
- Head office keeps the records for years and can compare all branches.
- If the courier can't reach head office, the branch keeps the papers in a tray (the **WAL**) and sends them later. But the tray is small (~2 hours). If head office is closed for a week, papers are lost.

**3 things to remember:**
- Remote write reads from the **WAL**, the same file Prometheus uses for crash recovery. That's why it can catch up after a short outage.
- `external_labels` stamp **who sent this** (`cluster`, `env`, `region`). Without them, two clusters' `up{job="node"}` become the same series in the central store and overwrite each other.
- Everything you send costs money (SaaS bills per sample or series). Cardinality problems become **billing** problems. `write_relabel_configs` is the filter.

**Remote write vs federation** (students will ask):

| | Federation | Remote write |
|---|---|---|
| Direction | Central **pulls** `/federate` | Edge **pushes** |
| Typical use | A few aggregated series | All (or most) raw data |
| Outage behaviour | Missed scrapes = gaps | WAL buffers, catches up |
| Used today for | Small, simple setups | Long-term storage (Mimir, Thanos, AMP) |

---

## Step 11 — Start a "central" Prometheus as the receiver (15 minutes)

In real life this is a separate system (Mimir, AMP…). In the lab we run a **second Prometheus on the same VM, port 9095**, with the receiver turned on. (We avoid 9091 because Pushgateway uses it later.)

```bash
sudo mkdir -p /etc/prometheus-central /var/lib/prometheus-central
sudo chown prometheus:prometheus /var/lib/prometheus-central    # same user as the main service; confirm with: systemctl cat prometheus

sudo tee /etc/prometheus-central/prometheus.yml > /dev/null <<'YAML'
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: prometheus-central
    static_configs:
      - targets: ['localhost:9095']
YAML

sudo tee /etc/systemd/system/prometheus-central.service > /dev/null <<'UNIT'
[Unit]
Description=Prometheus central (remote write receiver, lab)
After=network-online.target

[Service]
User=prometheus
ExecStart=/opt/prometheus/prometheus \
  --config.file=/etc/prometheus-central/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus-central \
  --storage.tsdb.retention.time=90d \
  --web.listen-address=:9095 \
  --web.enable-remote-write-receiver \
  --web.enable-lifecycle
Restart=on-failure

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now prometheus-central
sudo systemctl status prometheus-central --no-pager
curl -s localhost:9095/-/ready
```

To open the UI, either allow 9095 from your IP in the monitoring VM security group, or tunnel:
```bash
ssh -L 9095:localhost:9095 ec2-user@<monitoring-vm>
```

Query `up` on central → only its own target. It has **no** expense app data yet.

---

## Step 12 — Configure remote write on the main Prometheus (15 minutes)

Edit `/etc/prometheus/prometheus.yml`. Merge into your existing `global:` block, and add `remote_write:` at the top level:

```yaml
global:
  scrape_interval: 15s
  external_labels:
    cluster: expense-vm
    env: lab

remote_write:
  - name: central
    url: http://localhost:9095/api/v1/write
    queue_config:
      capacity: 10000
      max_shards: 10
      max_samples_per_send: 2000
      batch_send_deadline: 5s
    write_relabel_configs:
      - source_labels: [__name__]
        regex: 'go_.*|expense_api_requests_by_user_total'
        action: drop
```

```bash
sudo /opt/prometheus/promtool check config /etc/prometheus/prometheus.yml
curl -X POST localhost:9090/-/reload
```

**Verify on central (`:9095`):**
```promql
up                                              # now shows node, nginx, backend, mysql … with cluster="expense-vm", env="lab"
count by (job) ({__name__=~".+"})
count({__name__=~"go_.*"})                      # empty → write_relabel_configs worked
sli:availability:ratio_rate30d                  # recording rule results are sent too
ALERTS                                          # so are alert states
```

**Teach:**
- `external_labels` are added on the way **out**. On the main Prometheus (`:9090`), `up` has no `cluster` label. On central it does.
- **`write_relabel_configs` vs `metric_relabel_configs`:** metric_relabel decides what we **store locally**. write_relabel decides what we **send**. Common pattern: keep everything locally for 15 days, send only what matters to the expensive long-term store.

---

## Step 13 — Read the queue: remote-write health metrics (10 minutes)

First, *verify the names yourself*:
```bash
curl -s localhost:9090/metrics | grep '^prometheus_remote_storage' | cut -d'{' -f1 | sort -u
```

The key ones (on the **main** Prometheus, `:9090`):

```promql
# Samples/sec successfully sent
rate(prometheus_remote_storage_samples_total{remote_name="central"}[1m])

# Problems
rate(prometheus_remote_storage_samples_failed_total[1m])
rate(prometheus_remote_storage_samples_retried_total[1m])
rate(prometheus_remote_storage_samples_dropped_total[1m])      # dropped by write_relabel (expected)

# Backlog and parallelism
prometheus_remote_storage_samples_pending
prometheus_remote_storage_shards

# LAG in seconds: newest sample in the WAL vs newest sample actually sent  ← the #1 health signal
prometheus_remote_storage_highest_timestamp_in_seconds
  - ignoring(remote_name, url) group_right
prometheus_remote_storage_queue_highest_sent_timestamp_seconds
```

Healthy: lag of a few seconds, failed = 0, shards = 1–2.

---

## Step 14 — Break drill 3: central goes down (20 minutes)

Graph the **lag**, **pending**, **failed** and **retried** queries (range 30m). Then:

```bash
sudo systemctl stop prometheus-central
```

Watch for 5–10 minutes:
- **Lag** climbs in a straight line (1 second per second)
- **retried** / **failed** go above 0
- The main Prometheus works normally. Local queries, alerts and Grafana are unaffected. **Remote write never blocks scraping.**
- `journalctl -u prometheus -f`: read the error first ("connection refused" → receiver down, not a config problem)

Restart:
```bash
sudo systemctl start prometheus-central
```

Watch:
- **Shards** go up (Prometheus adds parallel senders to catch up), then back down
- **Lag** drops back to seconds

Now on **central**, graph `up{job="node"}` over the last 30 minutes. **There's no gap.** The outage period was backfilled from the WAL.

**Ask the class:** "What if central was down for a full day?" → The WAL is truncated about every 2 hours. Data older than what's still in the WAL is **lost from central** (it's still in local Prometheus for 15 days, though). That's why you alert on lag.

**Alert to add:**
```yaml
  - name: remote_write_rules
    rules:
      - alert: RemoteWriteBehind
        expr: |
          (prometheus_remote_storage_highest_timestamp_in_seconds
            - ignoring(remote_name, url) group_right
           prometheus_remote_storage_queue_highest_sent_timestamp_seconds) > 120
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Remote write to {{ $labels.remote_name }} is {{ $value | humanizeDuration }} behind"
      - alert: RemoteWriteFailing
        expr: rate(prometheus_remote_storage_samples_failed_total[5m]) > 0
        for: 5m
        labels:
          severity: warning
```

---

## Step 15 — Break drill 4: cardinality meets remote write (10 minutes)

This ties both sessions together.

1. In `prometheus.yml`, **remove** the bomb from `write_relabel_configs` (keep only `go_.*`). Also make sure the bomb's `drop`/`sample_limit` from Step 7–8 are removed so it's being scraped. Reload.
2. `echo 10000 | sudo tee /etc/cardinality-bomb/users`
3. Watch on main: `rate(prometheus_remote_storage_samples_total[1m])` jumps, and `prometheus_remote_storage_shards` may increase.
4. Watch on central: `prometheus_tsdb_head_series` jumps too. **The bomb exploded in two places.**
5. Put the bomb back into `write_relabel_configs`, reload. Central's series rate drops. Local still has it.

**Teach:** "With Grafana Cloud or AMP, step 4 shows up on the **invoice**. Write relabeling at the edge is cost control." (AMP bills per sample ingested.)

Clean up the bomb:
```bash
echo 10 | sudo tee /etc/cardinality-bomb/users
# or remove completely:
# sudo systemctl disable --now cardinality-bomb && remove the scrape job && reload
```

---

## Step 16 — Where this goes in real life (5 minutes, slide)

| Option | What it is | When |
|---|---|---|
| Prometheus receiver (this lab) | `--web.enable-remote-write-receiver` | Learning only. Single node, no HA |
| **Prometheus Agent mode** (`--agent`) | Scrape + remote write only, no local querying, small footprint | The edge in each cluster/account |
| Grafana Mimir / Thanos / VictoriaMetrics | Horizontally scalable, long-term on **S3** | Self-hosted central store |
| Amazon Managed Prometheus (AMP) | AWS-managed, Mimir-compatible | AWS shops. Needs a `sigv4:` block in `remote_write` |

Preview for the EKS module (don't run it today):
```yaml
remote_write:
  - url: https://aps-workspaces.<region>.amazonaws.com/workspaces/<ws-id>/api/v1/remote_write
    sigv4:
      region: <region>
```

Also mention: Prometheus 3.x supports **Remote Write 2.0** (`protobuf_message: io.prometheus.write.v2.Request`), which is more efficient and carries metadata. Only use it when the receiver supports it.

This connects to the parked topic: **many accounts × many clusters → Prometheus agent in each → one long-term store on S3.**

---

## Summary table (slide)

| Concept | One line |
|---|---|
| Series | metric name + one unique label set |
| Cardinality | number of series. Labels **multiply** |
| Churn | label values keep changing → old series pile up in memory |
| Find it | `topk(count by (__name__))`, TSDB Status page, `count by (job)` |
| Circuit breaker | `sample_limit` (all-or-nothing per target) |
| Emergency fix | `metric_relabel_configs` → `drop` (never `labeldrop` on a counter) |
| Real fix | Change the code: route templates, no IDs in labels |
| Remote write | Push a copy of samples from the WAL to a central store |
| external_labels | Who sent it. Mandatory with more than one Prometheus |
| write_relabel_configs | What to send (cost and cardinality control) |
| Health signal | **Lag** = highest WAL timestamp − highest sent timestamp |
| Outage | WAL buffers ~2h, then data is lost from central (not local) |

---

## Student exercises

1. A metric has labels `method` (4), `route` (25), `status_code` (6), `instance` (3). How many series at most? Someone adds `customer_tier` (3 values). Now? Someone else adds `customer_id` (50,000). Now?
2. `scrape_samples_scraped` for a job is flat at 800, but `prometheus_tsdb_head_series` grows all day. What's happening, and which query proves it?
3. Write the PromQL to find the 5 jobs with the most series.
4. A target fails with "sample limit exceeded". List 2 short-term options and 1 long-term fix.
5. Why does `labeldrop` on `user_id` produce wrong numbers for a counter?
6. Two Prometheus servers (`cluster=a`, `cluster=b`) remote-write to Mimir **without** `external_labels`. What goes wrong?
7. Central was down for 40 minutes. Is data lost from central? And if it was down for 6 hours?
8. Write a `write_relabel_configs` rule that sends **only** recording-rule results (names containing `:`) and `up`.

### Answers (teacher only)

1. 4 × 25 × 6 × 3 = **1,800**. × 3 = **5,400**. × 50,000 = **270,000,000** (in practice fewer, since not every combination happens, but still a disaster).
2. Churn: label values change between scrapes (request_id, pod name, restart). `rate(prometheus_tsdb_head_series_created_total[5m])` is high and `scrape_series_added{job="..."}` stays high every scrape.
3. `topk(5, count by (job) ({__name__=~".+"}))`
4. Short term: raise `sample_limit` temporarily (if the VM has the memory), or `metric_relabel_configs` `drop` for the offending metric. Long term: fix the instrumentation (remove the unbounded label, use route templates).
5. After dropping the label, many series get identical labels and the same timestamp. Prometheus keeps one sample and rejects the others as duplicates (`prometheus_target_scrapes_sample_duplicate_timestamp_total`). The stored value is one user's count, not the total. Relabeling can't sum.
6. Series from both clusters have identical label sets and collide: out-of-order/duplicate sample errors, and data that mixes or overwrites. You can't tell clusters apart.
7. 40 min: no loss. It's still in the WAL, so it's backfilled (watch shards rise and lag fall). 6 h: the WAL has been truncated past the oldest unsent data, so the earliest part of the outage is lost from central. Local Prometheus still has it for 15 days.
8. ```yaml
   write_relabel_configs:
     - source_labels: [__name__]
       regex: '.*:.*|up'
       action: keep
   ```

---

## Teaching tips

- Keep `prometheus_tsdb_head_series` on the projector for **all** of Session 1. Watching the line jump is the lesson.
- Do Step 3 (our app is protected) **before** the bomb. Students see the good design first, then the bad one.
- In Step 8, let students propose `labeldrop` themselves. Most will, and the duplicate-sample error teaches more than a slide does.
- Session 2: stop central for real and wait the full 5 minutes. The straight-line lag graph and the "no gap" moment after restart are the payoff.
- Telugu analogy hooks: attendance register (cardinality), branch office → head office courier + tray (remote write + WAL).

**Next lesson:** service discovery (EC2 SD deep dive) and Pushgateway, then the EKS port with Prometheus Agent → central store.
