# Success Metrics

**Prerequisites:** [Goals.md](Goals.md), [Audience.md](Audience.md)
**Phase:** 1 — Foundation
**Status:** Draft 1

---

# Purpose of this document

Define what gets measured, what gets deliberately ignored, and — most importantly — **which document to open when a number goes the wrong way.**

A dashboard that produces anxiety instead of a decision is worse than no dashboard. Every metric on this page has a threshold and a named next action. If a number can't change what Deepak does next week, it isn't tracked here.

---

# Metric philosophy

Four rules that decide everything below.

1. **Measure inputs weekly, outcomes monthly.** Inputs are controllable and honest week to week. Outcomes are noisy and will lie to you at small scale.
2. **Rates over totals.** Totals reward luck and reach. Rates measure whether the work was good.
3. **A metric needs a threshold and an owner document.** Otherwise it is decoration.
4. **Three data points before any change.** One reel is an anecdote. Three reels in the same direction is a pattern. Changing the system after one bad reel is the most expensive habit available.

---

# The North Star

> **Returning-viewer share** — the percentage of viewers on a new reel who have watched Deepak before.

This is the only number that measures the actual mission. Reach measures the algorithm. Follows measure one good moment. Returning viewers measure whether *people follow Deepak, not destinations* — which is the sentence the whole repository exists to make true.

**Its qualitative twin:** the **brand-signal ratio** — person-directed comments as a share of all comments. "Where is this?" means the place won. "You're so calm about the chaos" means Deepak won.

| Horizon | Returning-viewer share | Brand-signal ratio |
| --- | --- | --- |
| Week 4 | any measurable baseline | ≥ 10% |
| Week 8 | ≥ 20% | ≥ 20% |
| Year 1 | ≥ 30% | ≥ 20% sustained |

---

# Tier 1 — Story metrics (the work itself)

Reviewed weekly. These say whether the content was *good*, independent of how many people saw it.

| Metric | Definition | Target | Owner document |
| --- | --- | --- | --- |
| 3-second hold rate | Viewers still watching at 0:03 | ≥ 70% | [HookFramework.md](../02_Strategy/HookFramework.md) |
| Watch-through rate | Viewers reaching the final frame | ≥ 55% | [StorytellingFramework.md](../02_Strategy/StorytellingFramework.md) |
| Rewatch rate | Plays ÷ unique viewers | ≥ 1.15 | [EditingStyle.md](../05_PostProduction/EditingStyle.md) |
| Saves + shares | As share of reach | ≥ 4% | [ContentStrategy.md](../02_Strategy/ContentStrategy.md) |
| Face-time compliance | Deepak in ≥ 80% of reels; first 3s of ≥ 50% | pass/fail | [BrandIdentity.md](BrandIdentity.md) |

**Read them in this order.** Hold rate before watch-through, always. A weak hook makes every downstream number meaningless, and it is the most trainable skill in the entire system.

---

# Tier 2 — Brand metrics (is it working as a brand)

Reviewed monthly. Slower, harder to fake, and closer to the mission than anything in Tier 1.

| Metric | How it's measured | Target |
| --- | --- | --- |
| Returning-viewer share | Platform insights, new vs returning | ≥ 30% by year end |
| Brand-signal ratio | Manual comment tally, person vs place | ≥ 20% |
| Unprompted name use | Comments/DMs using "Deepak" | rising trend |
| Stranger test | 3 strangers, 5 reels, name hidden, one sentence each | 2 of 3 describe personality |
| Voice-audit pass | Checklist in [BrandVoice.md](BrandVoice.md) | zero banned words |
| Series recall | Story poll: "which series do you remember?" | ≥ 1 named by year end |

---

# Tier 3 — System metrics (is the machine holding)

Reviewed weekly. These predict burnout, which is the project's largest single risk per [Vision.md](Vision.md).

| Metric | Target | Why it matters |
| --- | --- | --- |
| Weeks published without a gap | 8/8 | The consistency promise. Breaking it silently is how brands die |
| Buffer depth | ≥ 7 days of finished content | Zero buffer means the next bad week becomes a missed week |
| Median edit time per reel | ≤ 90 min | Rising edit time is the earliest burnout signal there is |
| Checklist adherence | ≥ 80% of days | [DailyChecklist.md](../03_Ladakh/DailyChecklist.md) |
| Backup discipline | 100% | Non-negotiable. One failure loses the sprint |
| Reels shipped vs planned | ≥ 90% | Measures the plan's realism, not the effort |

**Buffer depth is the leading indicator to watch.** It falls weeks before publishing actually breaks. Treat two consecutive weeks of a shrinking buffer as an amber alert regardless of how good the numbers above it look.

---

# Deliberately ignored

Not tracked, not celebrated, not mourned:

| Ignored | Why |
| --- | --- |
| Follower count (weekly) | An outcome, checked monthly at most. Watching it daily changes behaviour for the worse |
| Likes | Cheapest possible signal. Reveals nothing about whether the story worked |
| Total views | Reach is the algorithm's decision. Rates are Deepak's |
| Best-ever reel | Survivorship bias. Median performance is the honest measure of skill |
| Comparison to other accounts | Different audience, different niche, different starting point |
| Follower-growth-per-day | Noise dressed as feedback |

**The 11 p.m. rule:** insights are opened once a week, on Monday, in the review block. Not at night, not after posting, not "just to check." This is a metric about Deepak, and it is the one most likely to be broken.

---

# The diagnostic ladder

The most useful table in this repository. A number went the wrong way — this says what it actually means and what to open.

| Symptom | Most likely cause | Open this | Not this |
| --- | --- | --- | --- |
| Hold rate < 60% | Hook is weak or slow | [HookFramework.md](../02_Strategy/HookFramework.md) | Don't blame reach |
| Hold rate fine, watch-through < 45% | Story has no escalation or no payoff | [StorytellingFramework.md](../02_Strategy/StorytellingFramework.md) | Don't cut it shorter and hope |
| Good watch-through, few saves/shares | Nothing worth passing on — no insight, no feeling | [ContentPillars.md](../02_Strategy/ContentPillars.md) | Don't add a CTA |
| Reach up, all rates down | A viral reel brought the "not for" crowd | [Audience.md](Audience.md) | Don't chase them |
| Comments all ask "where is this?" | Location is leading, personality is decoration | [BrandIdentity.md](BrandIdentity.md) face-time rule | Don't reply with the location and move on |
| Returning-viewer share flat | Inconsistent posting or drifting voice | [PostingCalendar.md](../06_Publishing/PostingCalendar.md), [BrandVoice.md](BrandVoice.md) | Don't post more often |
| Everything flat for 3 weeks | Repetition without escalation | [ContentStrategy.md](../02_Strategy/ContentStrategy.md) | Don't rebrand |
| Edit time climbing | Template isn't doing its job | [EditingStyle.md](../05_PostProduction/EditingStyle.md) | Don't work later |
| Buffer shrinking | Over-committed the calendar | [Goals.md](Goals.md) weekly commitments | Don't skip the Sunday off |
| Dreading the edit block | Early burnout, not laziness | [ImprovementLoop.md](../06_Publishing/ImprovementLoop.md) | Don't push through in silence |

Every route in the "open this" column is a document, not a feeling. That is the point of having a system.

---

# Weekly scorecard

Filled in every Monday. Copy this block into [Analytics.md](../06_Publishing/Analytics.md).

```
Week of: ____________          Reels published: ___ / ___

TIER 1 — story              this wk   last wk   target
  3s hold rate               ____%     ____%     70%
  watch-through              ____%     ____%     55%
  rewatch rate               ____x     ____x     1.15x
  saves + shares             ____%     ____%     4%
  face-time compliance       pass/fail

TIER 3 — system
  published without gap      yes / no
  buffer depth               ___ days            ≥ 7
  median edit time           ___ min             ≤ 90

COMMENTS
  person-directed  ___   place-directed  ___   ratio ___%

BEST reel: ____________  why (one line): ____________
WORST reel: ___________  why (one line): ____________

Pattern seen 3x in a row?  ______________________
  → if yes: action + document → DECISIONS.md
```

The two "why" lines matter more than the numbers. Numbers say what happened; those lines are the only place the skill actually accumulates.

---

# Reading small numbers honestly

Early data is mostly noise, and misreading it is how good systems get abandoned in month two.

- **Under 1,000 views, rates are unstable.** Directional only. Don't act.
- **Compare medians, not maxima.** One reel at 40k and nine at 900 is a lucky week, not progress.
- **A reel needs 72 hours** before its numbers mean anything.
- **Never A/B two variables at once.** New hook style *and* new edit pace tells you nothing.
- **Expect months 1–3 to look bad.** They look bad for everyone. This is written down here specifically so that future-Deepak, staring at a bad month, has evidence that it was expected rather than a verdict.

---

# When to change strategy, and when not to

| Situation | Verdict |
| --- | --- |
| One reel underperformed | Nothing. Note why, move on |
| Three reels, same weakness | Change one thing. Log it in [DECISIONS.md](../07_Operations/DECISIONS.md) |
| Four weeks flat on every Tier 1 metric | Real problem. Run the full diagnostic ladder |
| Eight weeks published, Tier 1 targets met, followers still low | System works, reach is lagging. Keep going — this is normal and it is not a failure |
| Eight weeks published, Tier 1 targets missed | The content is the problem. Rework strategy before shooting a second sprint |
| Publishing gap occurred | Fix the buffer, not the content |

**The one rule that overrides the table:** never change the brand in response to weak numbers in the first eight weeks. Change the craft. The brand is the asset; the craft is the variable.

---

# What failure would actually look like

Named honestly, so it's recognisable early rather than rationalised for a year:

- Eight weeks published and viewers still can't describe Deepak → positioning failed, not reach.
- Comments are all about places → the face-time rule was followed in letter, not spirit.
- Edit time never came down → the system was never built, only documented.
- The buffer never existed → publishing was luck, and luck ends.
- He stopped opening this document → the loop is dead, which is the only failure that can't be diagnosed from the inside.

---

# Where numbers live

| What | Where | Cadence |
| --- | --- | --- |
| Weekly scorecard | [Analytics.md](../06_Publishing/Analytics.md) | Monday |
| Monthly brand review + voice audit | [CURRENT_STATUS.md](../07_Operations/CURRENT_STATUS.md) | First Monday |
| Changes made because of data | [DECISIONS.md](../07_Operations/DECISIONS.md) | As they happen |
| Phase exit evidence | [ROADMAP.md](../ROADMAP.md) + CURRENT_STATUS | End of phase |

---

# Next Document

**Read next:** [02_Strategy/ContentStrategy.md](../02_Strategy/ContentStrategy.md)

Purpose: With Phase 1 defined — who Deepak is, who he's talking to, and what winning means — Phase 2 builds the engine that turns that into content on a repeatable schedule.
