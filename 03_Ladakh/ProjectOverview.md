# Ladakh Expedition 2026 — Project Overview

**Prerequisites:** [InstagramStrategy.md](../02_Strategy/InstagramStrategy.md), [ContentStrategy.md](../02_Strategy/ContentStrategy.md)
**Phase:** 3 — Production Sprint 1
**Status:** Draft 1

---

# Purpose of this document

Define the sprint: dates, scope, gear reality, constraints, and the definition of done. Everything else in `03_Ladakh/` executes against this page.

This is a **production sprint**, not a holiday. The measure of success is what is on the SSD on 30 August, not how the trip felt.

---

# The window

| | |
| --- | --- |
| **Outbound** | Friday 21 August 2026, 06:00 flight → Leh |
| **Return** | Sunday 30 August 2026, 13:00 flight ← Leh |
| **Days on ground** | 10 calendar days |
| **Genuinely productive shooting days** | **7** |
| **Days 1–2** | Acclimatisation. Low-exertion content only |
| **Day 10** | Morning only. Airport by 11:00 |

## Why "7 productive days" and not 10

Days 1 and 2 must be acclimatisation at 3,500 m — this is a medical constraint, not a scheduling preference, and violating it risks the entire sprint. Day 10 is a half morning.

**This is not a loss.** Days 1–2 are where *The Real Cost* and *It Went Wrong* content lives: doing nothing, the altitude arriving, the plan meeting the body. The reel concepts already written in [ContentPillars.md](../02_Strategy/ContentPillars.md) — "day two is the worst one", "four hours on a hotel bed" — are Day 1–2 content. Low-exertion days produce Tier C reels, which are 25% of output by design.

**The scheduling consequence:** front-load talking-head and voice-led material into Days 1–2, when footage is hard but words are free.

---

# Route and altitude

Full day-by-day in [Itinerary.md](Itinerary.md). The altitude profile, because it governs everything:

```
  5400m                      ▲ Khardung La          ▲ Chang La
  5000m                     ╱ (pass only)          ╱ (pass only)
  4500m                    ╱              ▲ Pangong
  4000m                   ╱              ╱ (SLEEP 4250m)
  3500m  ▓▓▓▓▓▓▓ Leh ────╱      ┌───────╯          ╲──── Leh ▓▓▓▓
  3000m         ╲ Sham ─╯       ╰ Nubra 3050m        (D8–10)
         D1 D2   D3     D4      D5     D6      D7    D8 D9 D10
```

| Location | Altitude | Nights |
| --- | --- | --- |
| Leh | 3,500 m | D1, D2, D3, D7, D8, D9 |
| Sham Valley (day trip) | 2,900–3,300 m | — |
| Khardung La (transit) | 5,359 m | — |
| Nubra / Hunder | 3,050 m | D4, D5 |
| Turtuk (day trip) | 2,900 m | — |
| Pangong Tso | 4,250 m | D6 |
| Chang La (transit) | 5,360 m | — |

**The Sham Valley day on D3 is deliberate.** It descends to ~3,000 m, which actively aids acclimatisation, while still being a full shooting day. Sitting in Leh for a third day would waste a day and acclimatise worse.

---

# Gear — what is actually being carried

| Item | Role | Notes |
| --- | --- | --- |
| **iPhone 17** | **A-camera.** Primary for everything | Talking head, B-roll, VO, stills |
| **GoPro** | POV, action, hostile conditions | Wind, dust, car mounts, low angles |
| **Drone** | Bonus only — see airspace warning below | Assume it does not fly |
| **Tripod** | Talking heads, timelapse, low light | The only thing enabling solo pieces-to-camera |
| **SSD 2 TB** | Backup target | Single point of failure — see below |

## This changes the production model

The repository was written assuming a dedicated camera with the iPhone as B-camera. **That is now inverted: the iPhone is the A-camera.** Consequences worth being explicit about:

**Good news, genuinely:**
- Setup time is near zero. For a solo shooter this matters more than sensor size — more attempts per day, more spontaneity, less "getting the camera out" friction.
- One grade target instead of matching two bodies. The colour consistency problem in [VisualIdentity.md](../02_Strategy/VisualIdentity.md) gets easier.
- Nobody performs for a phone the way they perform for a big lens. For the *Curious* pillar — talking to people — this is an advantage.
- It shoots vertical natively, which is the delivery format anyway.

**Real constraints to plan around:**
- **Low light is the hard limit.** Interiors, monasteries, pre-dawn and night are where a phone loses. Plan those as *deliberately* dark, or on the tripod, or not at all.
- **No optical reach.** No compression, no distant-subject-against-mountain shots. Composition must be built by *walking*, not by zooming.
- **Handheld stabilisation is aggressive.** It can read as "phone footage." Use the tripod for anything static.
- **Battery is the constraint on shooting hours**, not storage.

**Settings, mounts and discipline:** [iPhoneGuide.md](../04_Production/iPhoneGuide.md).

---

# Three gear gaps that need decisions before departure

Stated plainly, because each is cheap to fix now and expensive to discover at 4,250 m.

## 1. No microphone — the highest-priority gap

This is a **voice-led brand**. [BrandVoice.md](../01_Project/BrandVoice.md) and [VoiceOvers.md](VoiceOvers.md) assume clean audio; [HookFramework.md](../02_Strategy/HookFramework.md) assumes a spoken hook works. The iPhone's built-in mics in Ladakh wind will produce unusable audio on a meaningful share of exterior takes — and the wind at Khardung La and Pangong is not optional weather, it is the normal condition.

> **Recommendation: buy a small wireless lav or a phone-mount shotgun with a foam/fur windshield.** This is the single highest-return purchase available before this trip. A ₹3,000–8,000 mic protects the primary asset of the entire brand.

**If no mic is bought,** the mitigation is real but costly: record voice-over indoors in Leh and Nubra each evening for anything shot in wind, and treat exterior sync audio as texture rather than as the voice track. That is workable — it is just worse, and it moves work from the field to the edit.

## 2. One SSD is a single point of failure

[Goals.md](../01_Project/Goals.md) Goal 1.5 requires **two copies of every day's material before sleeping, 100% of days, zero exceptions.** One SSD cannot satisfy that.

Options, best first:

| Option | Cost | Verdict |
| --- | --- | --- |
| Second SSD (even 1 TB) | Low | **Best.** Two physical copies, kept in separate bags |
| Keep everything on the phone until the flight home | Free | Viable if 2 TB phone storage suffices — needs checking |
| Cloud backup from Leh | Free-ish | Unreliable. Bandwidth in Nubra/Pangong is effectively zero |

**Decision needed before 21 August.** The realistic minimum is: *nothing is deleted from the phone until it exists on the SSD AND the trip is over.* Log the choice in [DECISIONS.md](../07_Operations/DECISIONS.md).

## 3. Power

Not on the list, and cold flattens batteries. **A power bank (20,000 mAh+) and a car charger are effectively mandatory.** Days 6 and 7 are 7–9 hour drives with no reliable power, at the two coldest points of the trip. A dead phone on D6 is a lost day.

---

# Drone: assume it does not fly

**This needs to be said clearly, because the existing Goal 1.6 of "15 usable drone moves" is almost certainly not achievable legally on this route.**

- **Leh** is inside the no-fly radius of an active airport that is also an air force base.
- **Nubra, Pangong and Khardung La** sit in militarily sensitive airspace near the Line of Actual Control.
- Ladakh has extensive restricted airspace under DGCA rules, and permissions where obtainable come from local administration and/or the army, in advance, per location.

**Planning position: zero drone footage. Any drone shot is a bonus, not a dependency.**

Every reel concept in [ReelIdeas.md](ReelIdeas.md) and every shot in [ShotList.md](ShotList.md) is written to work **without** the drone. Nothing in the sprint is blocked by it.

This is convenient rather than tragic: [BrandIdentity.md](../01_Project/BrandIdentity.md) already lists "drone opening every reel" as an anti-pattern, and [VisualIdentity.md](../02_Strategy/VisualIdentity.md) caps drone use at one move per reel and never first. A drone-free sprint enforces the brand.

**Actions before departure:** check DGCA Digital Sky for the specific route, carry registration paperwork, and — the important one — **never fly near military installations, convoys, checkpoints or the LAC, permission or not.** Full protocol in [DroneGuide.md](../04_Production/DroneGuide.md). Goal 1.6 should be formally revised; see open items in [CURRENT_STATUS.md](../07_Operations/CURRENT_STATUS.md).

---

# Scope: what this sprint must produce

Targets from [Goals.md](../01_Project/Goals.md), reconciled against the real 7-day window.

| # | Deliverable | Original target | Revised | Note |
| --- | --- | --- | --- | --- |
| 1.1 | Reel-ready sets | 36 | **30 committed / 36 stretch** | 36 concepts written; 30 is the honest floor for 7 days |
| 1.2 | Shot list coverage | ≥ 80% of 180 | ≥ 80% of 180 (144) | Unchanged. Achievable — iPhone setup is fast |
| 1.3 | Voice-over recordings | 20 | 20 | Unchanged, and now more important |
| 1.4 | Checklist adherence | ≥ 80% of days | ≥ 80% (8 of 10) | Unchanged |
| 1.5 | Backup discipline | 100% | 100% | **Blocked until the second-copy decision is made** |
| 1.6 | Drone moves | 15 | **0 committed / any = bonus** | Airspace. See above |
| 1.7 | Stills keepers | 200 | 200 | Unchanged. Culled, not raw |

**Why 30 and not 36:** 36 sets across 7 productive days is 5+ per day while also driving 7–9 hours on two of them. Committing to a number that requires a perfect trip guarantees the sprint "fails." 30 across 10 days is demanding but real; the 36 concepts exist so there is always a next idea, not so all 36 get shot.

**The floor that actually matters:** 24 complete sets. Below that, [ROADMAP.md](../ROADMAP.md) Phase 5 shortens from eight weeks to six.

---

# Definition of done

The sprint is complete when, on the evening of 29 August:

- [ ] ≥ 30 reel folders exist on the SSD, each with at least one usable A-take and one usable B-roll clip
- [ ] ≥ 144 of 180 shots ticked in [ShotList.md](ShotList.md)
- [ ] ≥ 20 clean-audio voice-overs banked
- [ ] ≥ 200 culled keeper stills
- [ ] Every day's material exists in two places
- [ ] Every folder follows `YYYYMMDD_Location_Rig_Slug_take##`
- [ ] [DailyChecklist.md](DailyChecklist.md) logged for ≥ 8 of 10 days
- [ ] A written field-notes file per day — the raw material for captions

**The counting is done on the drive, not from memory.** Do it on D9, not on the flight home.

---

# Constraints

| Constraint | Implication |
| --- | --- |
| Solo shooter | No one to hold the camera. Tripod is critical. No shots requiring two people |
| Altitude 3,050–5,360 m | Slower everything. Breathlessness on camera is honest and stays in |
| Late-August weather | Warm days (20–25 °C in Leh), cold nights, high UV, afternoon wind. Not the sub-zero winter Ladakh — see the accuracy note below |
| Drive days D6, D7 | 7–9 hours each. Plan car-based content, not location content |
| Connectivity | Effectively none in Nubra and Pangong. Assume fully offline |
| Permits | Inner Line Permit required for Nubra, Pangong, Turtuk. Arrange online before arrival |
| Phone as A-camera | Battery is the binding constraint on shooting hours |
| One SSD | Backup discipline unsatisfiable until resolved |

## Accuracy note — temperatures in the existing documents

Several written examples in [BrandVoice.md](../01_Project/BrandVoice.md) and [HookFramework.md](../02_Strategy/HookFramework.md) use winter figures — "minus nine, and the water in my bottle had frozen", "minus twenty outside". **Late August will not deliver those numbers.** Realistic: Leh days 20–25 °C, Leh nights 8–12 °C, Pangong nights 3–7 °C, the passes near 0–5 °C with hard wind.

Since specificity is the brand's credibility mechanism, using a winter number in August would be exactly the kind of small lie [Vision.md](../01_Project/Vision.md) says destroys the moat. **Those examples are calibration samples for tone, not scripts.** Use the real number on the day, whatever it is. Hooks in [ReelIdeas.md](ReelIdeas.md) leave temperature figures as blanks to be filled in the field.

---

# Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Altitude sickness costing 2+ days | Medium | High | D1–D2 rest is non-negotiable. D3 descends. D8 is a buffer day |
| Wind ruining audio | **High** | **High** | Buy a mic. Otherwise indoor VO every evening |
| Shyok route (D6) closed or impassable | Medium | Medium | Fallback: Nubra → Leh → Pangong, sacrificing the Pangong night |
| Data loss | Low | **Total** | Two copies. Resolve the second-copy gap before departure |
| Phone battery dies mid-day | Medium | High | Power bank + car charger. Airplane mode by default |
| Under-shooting from fatigue | **High** | Medium | 30 not 36. Tier C reels are legitimate output |
| Freezing on camera | Medium | High | 20 on-camera reps at home first — Goal 0.7, still outstanding |
| Rain/cloud on the one good light window | Medium | Low | D8 buffer day exists precisely for reshoots |
| Permit problems at a checkpoint | Low | Medium | Arrange ILP online in advance; carry printed copies |

**The two highest-priority pre-departure actions**, from this table: buy a microphone, and solve the second backup copy.

---

# Field priorities, in order

When time, light, energy or battery is short — this is the order. Memorise it.

1. **The A-take.** The piece to camera or the voice-over that carries the reel. Words over pictures, always.
2. **One clean B-roll clip** that supports the A-take.
3. **The backup.** Before sleep. Non-negotiable.
4. **The field note.** Two lines. What happened, what surprised you.
5. Everything else — stills, extra angles, timelapse, drone.

**Rationale:** a reel can be built from a strong A-take and mediocre B-roll. It cannot be built from beautiful B-roll and no A-take. This ordering is the sprint's most important operational decision.

---

# Next Document

**Read next:** [Itinerary.md](Itinerary.md)

Purpose: The day-by-day plan — altitude, drive times, light windows, and what is realistically shootable on each of the ten days.
