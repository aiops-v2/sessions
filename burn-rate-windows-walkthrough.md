# Error Budget, Burn Rate and Windows — A Step-by-Step Walkthrough

Let's go step by step with simple numbers.

---

## 1. Error budget: the failures you're allowed

Say the expense app gets **100,000 requests** in a month, and our SLO says **99.5%** must succeed.

- 99.5% of 100,000 = **99,500** must succeed.
- So **500** requests may fail. Those 500 are the **error budget**.

> **Pocket money analogy.** You get ₹3,000 for the month, and spending it is allowed. The only rule is: don't run out before the month ends.

| Failed requests so far this month | Budget left |
|---|---|
| 0 | 500 (100%) |
| 250 | 250 (50%) |
| 500 | 0 (used up, SLO just reached) |
| 600 | −100 (SLO broken) |

---

## 2. Burn rate: how fast you're spending it

The budget tells you **how much** is left. Burn rate tells you **how fast** it's going.

With ₹3,000 for 30 days, the "normal" speed is ₹100 a day:

| You spend per day | Burn rate | Money lasts |
|---|---|---|
| ₹100 | 1 | Exactly 30 days, which is fine |
| ₹600 | 6 | 5 days |
| ₹1,440 | 14.4 | About 2 days |

It's the same with errors. Our allowed error rate is 0.5%, and burn rate compares the actual error rate to that:

```
Burn rate = actual error % ÷ allowed error %
```

**Example:** in the last hour there were 1,000 requests and 72 failed.

- Actual error % = 72 ÷ 1,000 = **7.2%**
- Burn rate = 7.2% ÷ 0.5% = **14.4**, so the whole month's budget would be gone in about 2 days.

---

## 3. Windows: how far back you look

To get "the error % in the last hour" you have to pick how far back to look. That's the **window**.

- **5-minute window:** errors in the last 5 minutes only.
- **1-hour window:** errors in the last 60 minutes.

> **Cricket analogy.** You're the captain and you're deciding whether to take a bowler off.
>
> - **Last over (short window):** was he hit just now?
> - **Last 10 overs (long window):** is he really bad, or was that one unlucky over?
>
> You take him off only if **both** say yes: he's been expensive over the last 10 overs **and** he's still being hit now. One bad over on its own (a blip) isn't enough. And if he was hit badly earlier but just bowled a maiden, the problem has stopped, so there's no need to panic.

---

## 4. Watch it happen: a 20-minute MySQL outage

Steady traffic. MySQL is down from **minute 30 to minute 50**, so every request fails. Here's what both windows show:

```mermaid
---
title: Burn rate during a 20-minute outage (minute 30 to 50)
---
xychart-beta
    x-axis "Minute" [0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 75, 80, 85, 90, 95, 100, 105, 110, 115, 120]
    y-axis "Burn rate (x)" 0 --> 210
    line "Short window (5 min)" [0, 0, 0, 0, 0, 0, 200, 200, 200, 200, 200, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    line "Long window (1 hour)" [0, 0, 0, 0, 0, 0, 0, 16.7, 33.3, 50, 66.7, 66.7, 66.7, 66.7, 66.7, 66.7, 66.7, 66.7, 66.7, 50, 33.3, 16.7, 0, 0, 0]
    line "Alert threshold (14.4)" [14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4, 14.4]
```

*Lines, in order: short window (5 min), long window (1 hour), alert threshold (14.4).*

Read the chart from left to right:

| Time | Short window (5 min) | Long window (1 hour) | Alert |
|---|---|---|---|
| Minute 30: MySQL goes down | Jumps to 200 at once (100% errors ÷ 0.5%) | Climbs slowly: 5 bad minutes out of 60, then 10, then 15… | Both above 14.4 from about minute 33, so **Pending** |
| Minute 35 | 200 | 16.7 | After 2 minutes (`for: 2m`), **Firing**: Slack + email |
| Minute 50: MySQL fixed | Still 200 (the last 5 minutes were bad) | 66.7 | Firing |
| Minute 55 | Drops to 0 (the last 5 minutes were clean) | Still 66.7 (the outage is still inside the last hour) | Short is below 14.4, so **Resolved** |
| Minutes 55–90 | 0 | Stays high | Quiet, which is correct because the problem is gone |
| Minute 110 | 0 | Back to 0 (the outage is now older than 1 hour) | — |

---

## 5. Why we need both windows

| Setup | What goes wrong |
|---|---|
| Only the short window | **Too jumpy.** A 1-minute blip (5 failed requests out of 30) pushes the 5-minute burn to 33, and someone is woken at 3 AM for nothing. |
| Only the long window | **Too late and too sticky.** It takes minutes to cross 14.4, and after the fix it keeps firing for another hour (minutes 50–90 in the chart). People start ignoring it. |
| Both, with AND | The long window proves it's serious. The short window proves it's still happening. The alert fires quickly and resolves within about 5 minutes of the fix. |

> **In one line:** the long window answers *"is it serious?"* and the short window answers *"is it still happening?"* Page only when both say yes.

---

## 6. Where 14.4 and 6 come from

These numbers come from how much budget you're willing to lose before someone acts:

- **Fast burn (14.4, 1-hour window):** 14.4 × 1 hour ÷ 720 hours in the month = **2%** of the month's budget gone in 1 hour. That's an emergency: page someone now.
- **Slow burn (6, 6-hour window):** 6 × 6 hours ÷ 720 = **5%** of the budget gone in 6 hours. That's not an emergency, but someone should fix it today, so it's a Slack-only ticket.

The slow-burn alert exists for problems like the **72-hour flaky dependency** in the preloaded month. Its burn rate is around 7, which is never high enough to page anyone, but over three days it eats more budget than the MySQL outage.
