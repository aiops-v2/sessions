# Before You Write an Agent Spec: Questions to Ask Yourself

A spec is a **prompt for a coding agent** (Claude Code). Everything we learned about prompts applies: **whatever you leave out, the coding agent guesses.** Answer these questions first, then write the spec.

Each section has the **questions** and an **example answer** for our expense-app RCA agent.

---

## 1. Goal and scope

**Ask yourself:**
- What problem does the agent solve? For whom?
- What is the **input**? What is the **output**?
- What is in scope, and what is **out of scope**?
- What must the agent **never** do?
- How will I know it's **done** and good enough?

**Example:**
- Input: Alertmanager alerts (warning + critical). Output: an RCA in a Slack thread.
- Scope: namespace `expense` plus platform alerts that affect it.
- Never: restart, scale, delete, write to the DB, or read Secrets.
- Done: finds the correct root cause in ≥ 70% of drills, with evidence for every claim.

---

## 2. Trigger

**Ask yourself:**
- What starts the agent? A push (webhook) or a poll?
- What happens when **many alerts** come from **one incident**?
- How do I avoid duplicate work (repeats, resolved alerts)?
- How many investigations can run at the same time?

**Example:**
- Alertmanager webhook (push), a route with `continue: true` so Slack still gets the alert.
- Incident = namespace + cluster; related alerts within 30 min join the same incident.
- Wait 90 s (debounce) before investigating, to collect related alerts.
- Ignore repeats; on "resolved", post ✅ in the thread. At most 2 investigations in parallel.

---

## 3. Tools

**Ask yourself:**
- What data does a human engineer look at to find the root cause?
- For each tool: **name, purpose, which API, what it returns**?
- How do I **limit and trim** the output (lines, series, size)?
- What happens when a tool **fails**? (Return the error so the model can fix its query.)
- Is every tool **read-only**?

**Example:**

| Tool | Source | Limit |
|---|---|---|
| `query_prometheus` | Prometheus API | ≤ 20 series |
| `query_loki` | Loki API | ≤ 50 lines, redacted |
| `search_traces`, `get_trace` | Tempo API | Summary only |
| `get_firing_alerts` | Alertmanager API | Names, labels, times |
| `k8s_get`, `k8s_events`, `pod_logs_previous` | Kubernetes API | Status fields, last 30 events / 50 lines |
| `recent_changes`, `get_commit_diff`, `read_file`, `search_code` | GitHub API | ≤ 20 commits, ≤ 300 diff lines |

---

## 4. Knowledge

**Ask yourself:**
- What does the agent need to **know** before it starts? (Architecture, services, owners, metrics, labels.)
- What is the **investigation order** an expert follows?
- Where does this knowledge come **from**, and how does it stay **up to date**?
- What must it **not** know? (The drill answer keys!)

**Example:**
- Topology: ALB → nginx → backend → DB pool → MySQL; namespaces, team labels.
- Investigation order: alert → related alerts → **recent changes** → metrics → logs → traces → K8s state.
- Metric/label cheat sheet, alert catalog, failure patterns (symptom → likely cause → how to confirm).
- Generated from the repo by a script, so it never drifts.

---

## 5. Model and parameters

**Ask yourself:**
- Which **provider** (Anthropic API, Bedrock, …)? How does the agent **authenticate**?
- Which **model**: big enough for reasoning, cheap enough to run?
- Which **temperature**? (Who reads the output: a machine or a human?)
- How many **steps**, **tokens** and **seconds** may one investigation use?

**Example:**
- Amazon Bedrock with **Pod Identity** (no API keys).
- Claude Sonnet 5.5 (check the exact model ID for your region).
- Temperature 0.3 (a human reads the RCA).
- Max 12 steps, 150K tokens, 4 minutes per investigation.

---

## 6. Output format

**Ask yourself:**
- What exactly should the answer **look like**?
- How do I force **evidence** (not just opinions)?
- How does the agent say **"I'm not sure"** or **"I need more data"**?
- Where does the output go (Slack, a file, logs)?

**Example (JSON → rendered in Slack):**
`summary · root_cause · confidence · evidence[] (query, finding, link) · timeline · ruled_out[] · related_change (repo, commit) · owner_team · safe_next_step · missing_info[]`

---

## 7. Guardrails and security

**Ask yourself:**
- What **permissions** does the agent need, and what is the **minimum**?
- Can logs, commit messages or alerts contain **instructions** that trick the agent? (Prompt injection.)
- What **sensitive data** must be removed before it reaches the model?
- What if it **times out** or runs out of budget?

**Example:**
- K8s ServiceAccount: get/list/watch only; no Secrets, no exec, no write.
- GitHub: read-only access to only the needed repos.
- All tool output wrapped in tags and treated as **data, never instructions**.
- Redact emails, tokens, keys and passwords before sending.
- On timeout, post a partial RCA marked "incomplete".

---

## 8. Caching and cost

**Ask yourself:**
- Which part of the prompt is the **same every time**? (Tools, instructions, knowledge.)
- Which part **changes**? (The alert, tool results.)
- How long between calls? (Pick the cache lifetime.)
- What is the expected **cost per investigation**, and what is the **limit**?

**Example:**
- Stable first: tools → system prompt → knowledge (cached, 1 hour). Changing last: the alert + investigation steps.
- Nothing dynamic (time, alert names) in the system prompt.
- Target cache hit ratio > 80%. An AWS Budget alert per student account.

---

## 9. Observability of the agent

**Ask yourself:**
- How do I know the agent is **up** and **working**?
- How do I see its **cost**, **speed** and **errors**?
- How do I debug a **bad RCA** afterwards?

**Example:**
- Metrics: investigations, duration, steps, tool errors, tokens, cost, cache hit ratio.
- Traces: one trace per investigation (each model call and tool call is a span) → Tempo.
- JSON logs → Loki. Dashboard "AIOps / RCA agent". Alerts: agent down, errors high, cost high.

---

## 10. Evaluation

**Ask yourself:**
- Which **drills** (test cases) prove the agent works?
- What is the **expected answer** for each, and **who verified** it?
- How do I **score** an RCA?
- Which drills do I keep **hidden** (test set) so I don't overfit the prompt?
- How do I re-test quickly after a prompt change?

**Example:**
- Drills: metrics, logs, traces, DB, **Git change (bad commit, manual drift)**, prompt injection.
- Answer keys in `evals/expected.yaml`, written and approved by the **instructor after a live run**.
- Score: correct root cause · evidence cited · no hallucinated queries · time · cost.
- About 70% of drills for tuning, 30% hidden. Recorded replays → `make eval`.

---

## 11. Acceptance checks

**Ask yourself:**
- What must **pass** before I call it done?
- How do I prove it is **safe** (it cannot do what it must not do)?
- Can it be **deployed and destroyed** cleanly?

**Example:**
- [ ] Lint + unit tests for every tool (trimming, redaction, error path).
- [ ] `kubectl auth can-i` negative tests: no Secrets, no delete.
- [ ] No API keys anywhere in the repo.
- [ ] A test alert → RCA in Slack within 3 minutes.
- [ ] 3 related alerts → **one** incident, one thread.
- [ ] Prompt-injection drill: ignored and flagged.
- [ ] Eval score ≥ the agreed bar.
- [ ] `terraform apply` and `terraform destroy` work in one run.

---

## Final check before handing the spec to Claude Code

- [ ] Could a smart engineer who has **never seen our setup** build this from the spec alone?
- [ ] Is every **"must not"** written down?
- [ ] Are names, versions, URLs and paths **exact** (not "the Prometheus URL")?
- [ ] Are the **acceptance checks** testable (pass/fail, not "works well")?
- [ ] Did I say what to do when something is **unclear**? ("Stop and report, don't guess.")

> **A good spec leaves nothing for the coding agent to guess, just as a good prompt leaves nothing for the model to guess.**
