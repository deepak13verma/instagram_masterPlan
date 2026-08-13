# Improvement Loop

**Prerequisites:** [Analytics.md](Analytics.md), [SuccessMetrics.md](../01_Project/SuccessMetrics.md)
**Phase:** 5 — Publishing & Growth
**Status:** Draft 1

---

# Purpose of this document

How a number becomes a change to a **document**.

This is the last document in the chain and the one that makes the whole thing compound rather than merely continue. Without it, the repository is a plan that was written once. With it, the repository gets better every sprint.

> **The loop closes when a learning changes a document, not just a habit.**

A lesson that lives only in Deepak's head is lost by the next sprint. That is the single most common way creators fail to improve despite years of effort — they learn constantly and record nothing, so every trip starts from the same place.

---

# The loop

```
   OBSERVE ──▶ CONFIRM ──▶ DIAGNOSE ──▶ CHANGE ONE THING
      ▲                                        │
      │                                        ▼
   MEASURE ◀────────────────────────── UPDATE THE DOCUMENT
```

| Stage | When | Where |
| --- | --- | --- |
| **Observe** | Weekly, Monday | [Analytics.md](Analytics.md) |
| **Confirm** | Same pattern, 3 times | The weekly scorecard's "pattern" line |
| **Diagnose** | Once confirmed | The diagnostic ladder |
| **Change one thing** | One change per cycle | The relevant document |
| **Update the document** | Immediately | The document + [DECISIONS.md](../07_Operations/DECISIONS.md) |
| **Measure** | 3 reels later | Back to Observe |

---

# The three-data-point rule

**One reel is an anecdote. Three reels in the same direction is a pattern.**

Changing the system after one bad reel is the most expensive habit available — it produces constant churn, no learning, and a brand that drifts toward whatever performed last week.

| Situation | Verdict |
| --- | --- |
| One reel underperformed | **Nothing.** Note why in the scorecard, move on |
| Three reels, same weakness | Change one thing. Log it |
| Four weeks flat on every Tier 1 metric | Real problem. Run the full diagnostic ladder |
| 8 weeks published, targets met, followers still low | **System works, reach lags. Keep going.** This is normal |
| 8 weeks published, targets missed | The content is the problem. Rework strategy before Sprint 2 |
| A publishing gap occurred | Fix the buffer, not the content |

**The rule that overrides all of it:** *never change the brand in response to weak numbers in the first eight weeks. Change the craft.* The brand is the asset; the craft is the variable.

---

# Change one thing

**One change per cycle. Never two.**

Two simultaneous changes make the result uninterpretable — a new hook style *and* a new edit pace tells you nothing about either. This is the most commonly broken rule in this document, because when things aren't working the urge is to change everything.

**A valid change is:**

- Specific — "open with the number instead of the question", not "make hooks better"
- Attached to a document — if it doesn't change a document, it isn't a change
- Measurable within three reels
- Reversible

---

# From symptom to document

The routing table. **Every symptom leads to a document, not a feeling** — that is the point of having a system.

| Symptom | Change what | In which document |
| --- | --- | --- |
| Hooks not holding | Pattern selection; move the best line to 0:00 | [HookFramework.md](../02_Strategy/HookFramework.md) |
| Stories not finishing | The Turn — is there actually one? | [StorytellingFramework.md](../02_Strategy/StorytellingFramework.md) |
| Nothing being saved | Pillar mix; what the payoff actually gives | [ContentPillars.md](../02_Strategy/ContentPillars.md) |
| Wrong audience arriving | Persona definition; what to stop making | [Audience.md](../01_Project/Audience.md) |
| Comments about places, not him | Face-time rule enforcement | [BrandIdentity.md](../01_Project/BrandIdentity.md) |
| Voice drifting | Banned words; the dials | [BrandVoice.md](../01_Project/BrandVoice.md) |
| Grid not cohering | Cover selection rules | [ThumbnailGuide.md](../05_PostProduction/ThumbnailGuide.md) |
| Edit time climbing | The template; the tier mix | [EditingStyle.md](../05_PostProduction/EditingStyle.md) |
| Buffer shrinking | Weekly commitments; cadence | [Goals.md](../01_Project/Goals.md) |
| Shot list missing things | Coverage plan for next sprint | ShotList / ContentMap |
| A metric target was wrong | The target itself | [SuccessMetrics.md](../01_Project/SuccessMetrics.md) |

**That last row matters.** Sometimes the number is fine and the target was unrealistic. Revising a target is a legitimate change — as long as it's logged with the reasoning, rather than quietly forgotten.

---

# Updating a document properly

Four steps. The third is the one people skip and the one that has all the value.

1. **Edit the document.** Change the actual rule, not just the intention
2. **Add a line to [CHANGELOG.md](../07_Operations/CHANGELOG.md)** — what changed, when
3. **Add an entry to [DECISIONS.md](../07_Operations/DECISIONS.md)** — including **what the old position was and what got rejected**
4. **Note it in the weekly scorecard**, so the next measurement knows what it's testing

**Why step 3's rejected-alternative is the valuable part:** without it, a decision reads as arbitrary six months later and gets quietly reversed by a future self who doesn't remember the reasoning. The reversal log at the bottom of DECISIONS.md exists for the same reason — **a reversed decision is more informative than one that never happened.**

---

# Review cadence

| When | What | Recorded in |
| --- | --- | --- |
| **Weekly** (Mon, ≤ 1 hr) | Tier 1 + Tier 3 metrics, comment tally, patterns | [Analytics.md](Analytics.md) |
| **Monthly** (1st Mon) | Tier 2 brand metrics, four audits, burnout watch | [CURRENT_STATUS.md](../07_Operations/CURRENT_STATUS.md) |
| **End of sprint** | Did the exit criterion pass? Full retro | [ROADMAP.md](../ROADMAP.md) + DECISIONS |
| **Annually** (Jan) | Rewrite [Goals.md](../01_Project/Goals.md) and revisit [Vision.md](../01_Project/Vision.md) | CHANGELOG |

---

# The sprint retrospective

After week 8, once. The most valuable hour of the whole cycle, because it is the only point where the *capture* plan can be corrected — and the next sprint's shot list depends on it.

**Six questions:**

1. **Which reels performed, and what did they have in common?** Pillar, hook pattern, tier, location, whether he was on camera in the first 3 seconds
2. **Which planned reels never got shot, and why?** Time, weather, access, energy, or the idea not surviving contact
3. **Which of the best reels were unplanned?** If most were, the plan is over-specified and next time should leave more room
4. **What was captured and never used?** That's wasted field time. Cut it from the next shot list
5. **What was needed and missing?** That's the most important answer in the retro — it goes straight into the next ContentMap
6. **What did the system get wrong, not what did Deepak get wrong?** Discipline failures under a bad system are system failures

**Then update, before the next sprint is planned:** the shot list template, the pillar mix, the daily checklist, the reel-count target, and the effort-tier ratio.

**Rule 4 in [ROADMAP.md](../ROADMAP.md) is "every trip improves the system."** This retrospective is the only place that actually happens.

---

# Burnout is a system signal, not a character flaw

Burnout is the primary risk named in [Vision.md](../01_Project/Vision.md). It needs to be treated as a **measurable system condition**, because by the time it feels like a motivation problem it is already a structural one.

**Leading indicators, in the order they appear:**

| Order | Signal | Meaning |
| --- | --- | --- |
| 1 | **Buffer shrinking** two weeks running | Earliest warning. Weeks before anything visible breaks |
| 2 | **Median edit time climbing** | The template isn't doing its job, or the tier mix is too heavy |
| 3 | Field notes stop getting written | The five-minute tasks are being dropped |
| 4 | Dreading the edit block | Not laziness. A system problem |
| 5 | A week gets missed | The system already failed. Two steps too late |

**The responses, in order — and note that none is "try harder":**

1. **Shift the mix toward Tier C.** Cheap reels are legitimate output and often the most relatable
2. **Drop to 2 reels a week, deliberately and announced to nobody.** A reduced cadence is recoverable; a missed week is not
3. **Refill the buffer before the next anchor**
4. **Take the Sunday off. Genuinely off.** It is in the weekly commitments for this reason
5. **Audit the template.** Rising edit time is nearly always a template problem, not an effort problem

**Never:** work later, skip the rest day, or push through in silence. **Every one of those trades a recoverable problem for an unrecoverable one.**

---

# The failure mode of this document

Stated plainly, because it's the likeliest one:

> **The loop quietly stops. Reviews get skipped, learnings stay in his head, and the repository becomes a plan that was written once in 2026.**

**How to notice:** if [CHANGELOG.md](../07_Operations/CHANGELOG.md) has no entries for a month while reels are being published, the loop is dead. That's the tell, and it's checkable in ten seconds.

**Why it matters more than any single metric:** it is the only failure that cannot be diagnosed from the inside. Every other problem in this repository has a symptom in the diagnostic ladder. A dead loop has no symptom — things just stop getting better, slowly, and it looks like a plateau rather than a cause.

**The minimum viable loop**, if everything else is falling apart: **one Monday hour, one number written down, one sentence about why.** That's enough to keep it alive.

---

# Next Document

**Read next:** [07_Operations/CURRENT_STATUS.md](../07_Operations/CURRENT_STATUS.md)

Purpose: The chain is complete — every document in the repository now has prerequisites and a next document. Current status is where the loop starts again.
