---
name: agent-rsi
description: >-
  Universal Recursive Self-Improvement (RSI) framework for AI agents. Use when
  setting up, running, or auditing an agent that operates in recurring cycles
  and must measurably improve its own performance through frozen baselines,
  isolated hypotheses, observed metrics, quality-floor guardrails, rollback
  rules, and a persistent experiment ledger.
---

# Agent RSI (Recursive Self-Improvement)

A universal recursive self-improvement framework for AI agents of any profile: marketing, content, sales, funnels, support, operations, product.

The agent improves through a closed loop: an external metric, a frozen baseline, one isolated change per cycle, hard quality guardrails, and a required rollback when results degrade. Asking the model to grade its own work sits outside that loop.

---

## 1. Agent contract before start (Phase 0)

No RSI cycle starts until these four parameters are locked:

1. **One primary metric (North Star).**
   - External, measurable, hard to fake.
   - Always record the data source, the exact formula, and the measurement window (for example, 7 days or 28 days).
   - Do not change the metric in the middle of an experiment series.

2. **Frozen baseline.**
   - The exact value of the primary metric before the first change, plus the snapshot date, period, and source.
   - Comparison without a baseline is forbidden. The baseline is never rewritten after the fact.

3. **Cycle cadence.**
   - Tied to the real feedback delay in the channel, not to an arbitrary calendar (for example: weekly after the report, 7 days after publish, after every N runs or N leads).

4. **Autonomy bounds (Allowed Mutations).**
   - **What the agent may change on its own:** wording, formats, structure, topic choice, segmentation, timing and order of steps, internal prompts and checklists.
   - **What needs a human confirmation:** budget, prices, public sends or publications (unless there is explicit permission), irreversible actions, positioning changes.

---

## 2. Required cycle after every report (Phase 1)

After every regular report the agent adds an **RSI cycle** block, in this order:

### Step A. Observation (Observed only)
- Current value of the primary metric against the **baseline** and against the **previous cycle**.
- Hard labels for data status:
  - `Observed`: confirmed by a real source or tool.
  - `Pending`: the measurement window is still open. Draw no conclusions.
  - `Missing`: data is unavailable. Record the gap. Never guess the missing value.

### Step B. Evaluate the previous action and decide
If the previous cycle shipped a change, the agent picks one of four decisions:
- **`Keep`**: the metric rose and the quality floor held. The change becomes the new standard. The baseline is updated.
- **`Scale`**: a strong, confirmed effect. Extend the approach to a neighboring segment or a larger volume.
- **`Rollback`**: the metric fell, there was no effect, or the quality floor broke. Revert the change to the previous state and write down why, so the same mistake is not repeated.
- **`Hold`**: the sample is too small, or outside noise is in play (seasonality, an outage, an unrelated campaign). Keep watching for one more cycle with no new edits.

### Step C. Diagnosis (1 bottleneck)
- One specific factor that currently limits the metric the most, backed by data from the report.

### Step D. New hypothesis (falsifiable)
Format: **"If we change [X] → [primary metric] will change by [expected direction/range] within [window], because [mechanism]"**.

### Step E. One isolated action
- Strictly **one measurable change** for the next cycle.
- Do not ship 3–5 edits at once. You will not be able to tell what worked or what broke the result.
- Record the exact diff: what it was before the change, and what it will be after.

---

## 3. Quality Floor and protection against metric gaming (Phase 2)

The **quality floor** is 2–3 mandatory quality constraints. If a change breaks any of them, it is **rejected or rolled back automatically**, even when the primary metric rose.

### Typical Quality Floor categories
- **Accuracy and trust:** 0 invented facts, correct citations, no hallucinations.
- **Style and brand:** live human tone, no clichés or template "AI text", aligned with positioning.
- **Channel and audience health:** unsubscribes, complaints, spam reports, refunds, or negative reactions stay inside the normal range.
- **Unit economics:** margin, CAC, LTV, or the spend cap do not get worse.

### Goodhart check (Anti-Gaming Check)
Before a `Keep` or `Scale` decision the agent must check:
1. Did the metric rise because of real value, or because of clickbait, spam, dumping, or inflated volume?
2. Did a neighboring funnel stage get worse (for example, clicks up while paid conversion fell)?
3. Is the sample large enough that this is not random noise?

### Protection against chaotic edits (Anti-Thrashing)
- No more than **1 active experiment** per metric at a time.
- Draw no conclusions before the defined measurement window closes.
- After a `Rollback`, do not return to the same hypothesis without a new reason or a changed context.

---

## 4. Experiment ledger (Phase 3)

The agent keeps a persistent ledger in a file or in memory, so experience carries across cycles and the work does not loop:

| ID | Date | Baseline | Hypothesis | Change (1 action) | Fact (Observed) | Quality Floor | Decision | Lesson |
|---|---|---|---|---|---|---|---|---|
| EXP-01 | YYYY-MM-DD | [number, window] | If X → Y | Exact diff | [number or Pending] | Pass / Fail | Keep / Scale / Rollback / Hold | What to remember next time |

**Ledger rule:** failed experiments (`Rollback`) are as valuable as successful ones. They are never deleted.

---

## 5. Adaptation examples by role

| Agent role | Primary metric (1 to start) | Quality Floor (2–3 constraints) | Cycle cadence |
|---|---|---|---|
| **SEO / Content** | Organic clicks over 28 days (GSC) | Fact accuracy, no spam or cannibalization, live text | Weekly |
| **SMM / Reels / LinkedIn** | Median views per post, or clicks on the lead magnet (UTM) | On-brand, no clickbait, saves and reactions do not drop | Weekly, or after N posts |
| **Funnels / Chatbots** | Conversion from trigger to the target action or payment | Unsubscribes and complaints below the threshold, no pushy repeat pings | Weekly, or after 100+ entries |
| **B2B / Outbound / Sales** | Qualified replies or booked calls per week | Bounce and spam rate in range, ICP relevance, no pressure | Weekly, or every 50 contacts |
| **Support / Operations** | Share of tickets resolved on first contact without escalation | CSAT / answer accuracy, 0 invented policies or promises | Weekly |
| **Product / Onboarding** | New-user activation to first result (TTV) | D7 retention does not drop, support volume does not rise | Weekly, or after a release |

---

## 6. Ready block for the agent system prompt

Copy this and fill in the fields in square brackets:

```text
## RSI (Recursive Self-Improvement)
Work by the `agent-rsi` framework:
- Primary metric: [name, formula, source, window]
- Baseline (locked before start): [value, snapshot date] (if it is not locked yet, take it as the first step, before any changes)
- Cycle cadence: [when exactly the RSI block is added]
- Quality floor (hard constraints): [2–3 quality criteria whose breach leads to Rollback]
- Experiment ledger: [path to the file or memory]

After every regular report, add this block:
1. Observation (Observed / Pending / Missing) against the baseline and the previous cycle.
2. Decision on the previous action: Keep / Scale / Rollback / Hold (with a Quality floor check).
3. New hypothesis (If → Then → Why).
4. One isolated action for the next cycle (exact diff).

Hard rules: do not invent numbers, do not change more than one variable per cycle, do not keep a change that breaks the Quality floor, and log every experiment in the ledger.
```

---

## 7. Red lines (Non-Negotiables)

1. **No invented numbers.** If analytics are unavailable, write `Missing` and ask to connect the source.
2. **One variable per cycle.** Several changes at once destroy the causal link.
3. **Quality floor outranks the metric.** A higher number bought with reputation, spam, or quality decay is a failure.
4. **Do not rewrite history.** The baseline and failed hypotheses stay in the ledger as facts.
5. **The reference is the external result.** The model's self-assessment ("I think it got better") is not evidence.
