# Decisions

**Prerequisites:** [CURRENT_STATUS.md](CURRENT_STATUS.md)

---

# Purpose of this document

A log of choices that future-Deepak (or a future agent) would otherwise re-litigate every few weeks.

Rule: record the **decision, the reasoning, and what was rejected.** The rejected option is the valuable part — without it, a decision reads as arbitrary six months later and gets quietly reversed.

Add a row when: a strategy assumption changes, a metric target moves, a document contradicts an earlier one, or data forces a change. Newest first.

---

# Log

## D-025 — Music from a paid subscription library
**Date:** 2026-08-06
**Decision:** Music comes from a paid subscription library (Epidemic Sound, Artlist or similar), not the platform's in-app audio.
**Reasoning:** [Goals.md](../01_Project/Goals.md) anticipates brand work from week 8. In-app audio terms usually restrict commercial use, which would mean re-cutting published reels at exactly the point things start working. A predictable monthly cost removes the problem entirely. It also becomes necessary rather than merely preferable now that editing may be handed to a freelancer — a shared library with a clear licence can be granted to an editor and audited; in-app trending audio cannot, and it makes the licence log unmaintainable.
**Rejected:** In-app library — free and convenient, with a commercial-use cliff at the worst possible moment. **Rejected:** location sound only — zero risk and genuinely on-brand for half the output, but it strips *The Short Film* pillar of the one thing music does contribute.
**Still open:** which specific service, and confirming the tier covers sponsored content — some price it separately.
**Recorded in:** [MusicGuide.md](../05_PostProduction/MusicGuide.md), [LICENCE_LOG.md](../08_Assets/LICENCE_LOG.md)

## D-024 — InShot now, hired editor later; brand rules move into a standalone brief
**Date:** 2026-08-06
**Decision:** Edit in **InShot** for now, with editing to be handed to a hired editor. Created [EditorBrief.md](../05_PostProduction/EditorBrief.md) — a deliberately self-contained one-page brief requiring no other document.
**Reasoning on InShot:** mobile, fast, native 9:16, near-zero learning curve — which for a solo shooter matters more than feature depth, and it makes the 90-minute target achievable immediately.
**Limits accepted, with workarounds documented:** no saved presets (mitigated by duplicating a template project plus a written settings card); slider-only grading (the corrective grade simplifies to four fixed values applied identically — worse than a real grade, much better than inconsistency); fonts need manual installation and verification in the *exported* file. **The Filter tab is never used** — its stylised looks would produce a different grade on every reel, the exact failure the visual identity exists to prevent.
**The honest limit:** InShot is well suited to Tier C, workable for Tier B, and **marginal for the five Tier A anchors** — R23, R24, R15, R07, R27. Those are the best material of the trip and they publish in weeks 3–7, which is when an editor could be in place.
**Why the brief is standalone:** a freelancer will not read 79,000 words. The brief has to work alone or it doesn't work. This also validates a claim made in Phase 1 — [BrandVoice.md](../01_Project/BrandVoice.md) and [BrandIdentity.md](../01_Project/BrandIdentity.md) were both written so the brand would survive someone else executing it. **If an editor's output misses the brand, the fault is in the brief, not the editor.**
**Rejected:** DaVinci Resolve — free and far better for grading, but the learning curve competes with the pre-departure checklist. **Rejected:** waiting to choose until an editor is hired — the practice reel (Goal 0.5) is needed before 21 August.

## D-023 — Shoot vertical, 4K, HEVC, SDR — and specifically not Dolby Vision HDR
**Date:** 2026-08-06
**Decision:** Vertical capture at 4K, 24/25 fps, HEVC codec, **HDR/Dolby Vision off**, no ProRes, no Cinematic Mode, no in-camera filters. Identical frame rate on the GoPro.
**Reasoning:** HDR is the important one. Dolby Vision looks better on the phone and plays back inconsistently across devices — washed out on some, over-saturated on others — which directly defeats the recognisability test in [VisualIdentity.md](../02_Strategy/VisualIdentity.md). A look nobody sees the same way is not a look. It also makes the corrective grade unpredictable and produces visible shifts when HDR and SDR are mixed in one timeline.
**ProRes rejected on arithmetic:** ~6 GB/min means the 2 TB SSD holds about 5.5 hours total, before a second copy. Not viable for ten days. HEVC at 4K needs roughly 70–120 GB for the whole trip.
**Rejected:** Shooting horizontal "to keep options open" — 9:16 is the only delivery format, and vertical capture uses the full sensor width for the frame that actually ships.

## D-022 — Linear + Horizon Lock on the GoPro, matched to the phone
**Date:** 2026-08-06
**Decision:** GoPro shoots Linear FOV with Horizon Lock, at the phone's frame rate, HDR off. The phone is the colour reference and the GoPro gets matched to it in the grade.
**Reasoning:** The default fisheye is the clearest "GoPro footage" tell, it bends horizons (a locked rule), and it doesn't cut cleanly against phone footage. Since the phone carries the overwhelming majority of screen time, it must be the reference rather than the thing being matched.
**Rejected:** Wide/fisheye as default — more field of view and immediately identifiable as action-cam footage.
**Exception retained:** genuinely wide is correct for the low-mounted river crossings and road-surface shots, where distortion reads as speed rather than error.

## D-021 — No CameraGuide.md; the iPhone guide is the camera guide
**Date:** 2026-08-06
**Decision:** `04_Production/CameraGuide.md` is not written and is removed from the README index. Phase 4 is four documents, not five.
**Reasoning:** There is no dedicated camera in the gear list. A guide for a body that isn't being carried is filler, and this repository's own principle is one channel mastered over four maintained. The iPhone guide covers the A-camera in full.
**Rejected:** Writing a generic camera guide "for completeness" — it would be untested advice about unowned equipment, and it would dilute the guide that actually gets used in the field.
**Revisit when:** a dedicated body is bought or rented for a later sprint. Then it gets written against real equipment.

## D-020 — Sprint 1 target revised to 30 committed / 36 stretch, with 33 scheduled
**Date:** 2026-08-06
**Decision:** Goal 1.1 becomes **30 reel-ready sets committed, 36 stretch**. 36 concepts are written; 33 are scheduled to specific days; 3 are spares.
**Reasoning:** The real window is 21–30 August with only **7 genuinely productive shooting days** — D1–D2 are medically constrained acclimatisation and D10 is a half morning. 36 sets across 7 days is 5+ per day while also driving 7–9 hours on two of them. Committing to a number that requires a perfect trip guarantees the sprint reads as a failure.
**Rejected:** Holding 36 as the commitment — motivating, and it would make the honest outcome look like underperformance.
**Note:** The floor that matters is 24 complete sets. Below that, [ROADMAP.md](../ROADMAP.md) Phase 5 shortens from eight weeks to six.
**Recorded in:** [ProjectOverview.md](../03_Ladakh/ProjectOverview.md)

## D-019 — Drone planned at zero; Goal 1.6 effectively void
**Date:** 2026-08-06
**Decision:** Plan for **zero drone footage.** Every reel and every shot is written to work without it. Any aerial is a bonus, never a dependency. Goal 1.6 ("15 usable drone moves") is void as written.
**Reasoning:** Leh sits inside the no-fly radius of an airport that is also an air force base. Nubra, Pangong and Khardung La are militarily sensitive airspace near the LAC. Ladakh has extensive restricted airspace under DGCA rules, and permissions where obtainable are per-location and in advance. Planning content around aerials that are probably illegal would have blocked reels in the field.
**Rejected:** Pursuing permissions and keeping the 15-move target — low probability, high effort, and it would leave the sprint dependent on an outcome outside Deepak's control.
**Upside:** [BrandIdentity.md](../01_Project/BrandIdentity.md) already lists "drone opening every reel" as an anti-pattern. A drone-free sprint enforces the brand. R35 ("the drone stayed in the bag") is better content than any aerial would have been — if it genuinely never flies, promote R35 from spare to scheduled.
**Recorded in:** [ProjectOverview.md](../03_Ladakh/ProjectOverview.md)

## D-018 — The iPhone 17 is the A-camera, not the B-camera
**Date:** 2026-08-06
**Decision:** With no dedicated body in the gear list, the iPhone 17 is the primary camera for everything. The GoPro covers POV and hostile conditions; the tripod enables all solo pieces-to-camera.
**Reasoning:** This inverts an assumption running through Phases 1–2, and on balance it favours this specific brand: near-zero setup means more attempts per day for a solo shooter, one grade target instead of matching two bodies, native vertical capture, and — for the *Curious* pillar — people talk to a phone in a way they don't talk to a large lens.
**Real constraints accepted:** low light is a hard limit (interiors, monasteries, pre-dawn); no optical reach, so composition is built by walking rather than zooming; battery, not storage, becomes the binding constraint on shooting hours.
**Rejected:** Renting or buying a body before departure — cost and, more importantly, an unfamiliar camera on a 7-day sprint is a risk, not an upgrade.

## D-017 — Two-track audio: reference take on location, clean take indoors that evening
**Date:** 2026-08-06
**Decision:** Every exterior piece to camera is recorded twice — a reference take on location (performance, breath, honesty) and a clean audio-only take indoors the same evening (the track that gets used).
**Reasoning:** No microphone is in the gear list, and wind at Khardung La, Chang La, Pangong and the Shyok valley will defeat built-in mics. Wind noise destroys the frequency range the voice occupies and cannot be fixed in post. This is standard documentary practice, not a compromise — but it only works if the clean take happens the *same evening*, while the wording and the feeling are fresh.
**Rejected:** Accepting lost audio on wind days — unacceptable for a voice-led brand. **Rejected:** Re-recording everything after the trip — it becomes a performance of a memory and sounds like one.
**Standing recommendation:** buy a windshielded lav or shotgun mic before 21 August. ₹3,000–8,000 protects the primary asset of the brand and removes roughly half the indoor re-recording.
**Recorded in:** [VoiceOvers.md](../03_Ladakh/VoiceOvers.md)

## D-016 — Field priority order: A-take, B-roll, backup, notes, everything else
**Date:** 2026-08-06
**Decision:** When time, light, energy or battery is short, the order is fixed: (1) the A-take, (2) one supporting B-roll clip, (3) the backup, (4) the field note, (5) everything else — stills, extra angles, timelapse, drone.
**Reasoning:** A reel can be built from a strong A-take and mediocre B-roll. It cannot be built from beautiful B-roll and no A-take. Words over pictures is the correct ordering for a storytelling brand, and it is the opposite of most people's instinct in a spectacular landscape.
**Rejected:** Shooting the best available images first and assembling stories later — produces a beautiful library that yields no reels, which is the named failure mode of *The Short Film* pillar.
**Recorded in:** [ProjectOverview.md](../03_Ladakh/ProjectOverview.md)

## D-015 — Three daily threads treated as non-negotiable
**Date:** 2026-08-06
**Decision:** Three shots captured every single day, identically: the morning face (10 s, no preparation), the altitude and how the body feels, and the day's actual spend said out loud. About 40 seconds combined.
**Reasoning:** They generate three complete reels — R32, R05, R31 — that no single day could produce, and **none can be reconstructed after the trip.** They are also the first thing skipped when tired, which is exactly why they need to be a rule rather than an intention.
**Rejected:** Assembling the same reels from memory or receipts afterwards — the arc across ten faces is the content, and it either exists on the drive or it doesn't.
**Recorded in:** [DailyChecklist.md](../03_Ladakh/DailyChecklist.md), [ContentMap.md](../03_Ladakh/ContentMap.md)

## D-014 — Instagram only in Year 1; platform specifics quarantined in one document
**Date:** 2026-08-06
**Decision:** One platform. All platform-dependent choices live solely in [InstagramStrategy.md](../02_Strategy/InstagramStrategy.md).
**Reasoning:** One channel mastered beats four maintained at half quality. Quarantining platform mechanics means that when Instagram changes, exactly one file needs rewriting — nothing in Phases 1–2 is coupled to it.
**Rejected:** Simultaneous YouTube launch — doubles overhead for an audience that doesn't exist yet. YouTube is a Year 2 decision.

## D-013 — Visual identity locked to one typeface, sentence-case subtitles, one accent colour
**Date:** 2026-08-06
**Decision:** Inter (Bold/Black only). Sentence-case subtitles in Bone `#F2EDE4` at 22% from the bottom. One accent, Dust `#C8622A`, capped at ~5% of frame.
**Reasoning:** ALL-CAPS animated subtitles are the clearest visual tell of a generic travel reel and they read as shouting, which contradicts the 5/10 energy dial. A scarce warm accent against cold landscape footage is the cheapest recognisable signature available.
**Rejected:** ALL-CAPS karaoke subtitles — higher measured retention on many accounts, and inconsistent with the voice. Accepting a small reach cost is the deliberate trade.
**Rejected:** A multi-colour palette per pillar — would fragment the grid, which is the main follow-conversion surface.
**Recorded in:** [VisualIdentity.md](../02_Strategy/VisualIdentity.md)

## D-012 — Corrective grade, not a stylised one
**Date:** 2026-08-06
**Decision:** Colour is corrected, not stylised. Saturation −5 to −10, protected skin tones, no teal-and-orange.
**Reasoning:** Ladakh's real colour is already extraordinary; pushing it makes footage resemble every other account, because everyone pushes the same LUT. Restraint is the differentiator.
**Rejected:** A signature stylised LUT — more immediately striking, and it would make the footage interchangeable, which is the defined failure state.

## D-011 — Twelve hook patterns, logged by number for every reel
**Date:** 2026-08-06
**Decision:** Twelve named patterns with a 60-hook library. Every published reel records its pattern number in [Analytics.md](../06_Publishing/Analytics.md).
**Reasoning:** Hook-writing is the most trainable skill in the system and the cheapest to practise. Logging the pattern number means that after ~30 reels there is real evidence about which patterns work for *this* audience — likely the most valuable dataset of Year 1.
**Rejected:** Writing hooks freehand per reel — flexible, and it produces no learnable data and no fallback on a low-inspiration day.
**Recorded in:** [HookFramework.md](../02_Strategy/HookFramework.md)

## D-010 — Five fixed beats; a reel with no "turn" is not a reel
**Date:** 2026-08-06
**Decision:** Hook → Stakes → Turn → Payoff → Landing, for every reel regardless of pillar or length. Validity test: the reel's summary sentence must contain a "but" or a "then."
**Reasoning:** A fixed structure moves creative effort from form to content, and lets a tired Deepak still produce a structurally sound reel. The "but/then" test catches the most common failure in travel content — a beautiful montage with no story, which performs on hold rate and dies on watch-through.
**Rejected:** Structure per pillar — more expressive, and it would remove the single question that resolves most editing arguments.
**Note:** Only the Turn scales with length. Hook never exceeds 3s; Landing never exceeds 4s.
**Recorded in:** [StorytellingFramework.md](../02_Strategy/StorytellingFramework.md)

## D-009 — Five content pillars, one per reel, mix protected from short-term performance
**Date:** 2026-08-06
**Decision:** Five pillars (The Real Cost, The Short Film, What I'd Do Differently, It Went Wrong, The Noticing). Exactly one per reel. Mix targets are a brand decision, deliberately insulated from weekly performance data.
**Reasoning:** Three pillars produce visible repetition within a month; eight can't recur often enough to become recognisable. Capping *What I'd Do Differently* at 20% is the specific guard against drifting into a tips account — the drift that feels like success because it performs.
**Rejected:** Letting the mix follow performance — the best-performing pillar in month one is usually the most conventional one, because it resembles content the algorithm already knows how to distribute. Chasing it converts this into an ordinary account.
**Note:** The Noticing stays at 10% permanently despite expected weak retention. It is judged on comments, not watch-through.
**Recorded in:** [ContentPillars.md](../02_Strategy/ContentPillars.md)

## D-008 — Capture and publishing are deliberately decoupled; the buffer is the strategy
**Date:** 2026-08-06
**Decision:** Capture in bursts, publish on a fixed schedule from a buffer of at least 7 days of finished content. Nothing is finished and published the same day. Effort mix roughly 25% Tier A / 50% Tier B / 25% Tier C.
**Reasoning:** Coupling output to shooting days couples it to mood, weather, access and energy — all unreliable. The buffer is what makes a bad week invisible to the audience, and buffer depth is the earliest available burnout signal.
**Rejected:** Posting from the field — immediate and authentic-feeling, but it burns the library in real time and makes the schedule hostage to conditions.
**Rejected:** An all-anchor output mix — publishing stops by week three. Tier C reels are not filler; they are often the most relatable pieces on the account.
**Recorded in:** [ContentStrategy.md](../02_Strategy/ContentStrategy.md)

## D-007 — Phase 1 exit stays gated on the stranger test, not on document completion
**Date:** 2026-08-06
**Decision:** Phase 1 remains open even though all six documents are written.
**Reasoning:** The exit criterion is "a stranger can describe who Deepak is in one sentence." Documents are the input; the test is the evidence. Closing phases on paperwork is how systems become fiction.
**Rejected:** Marking Phase 1 complete and moving on — faster, but it would mean the brand was never actually validated by anyone outside the project.

## D-006 — Returning-viewer share is the North Star, not followers
**Date:** 2026-08-06
**Decision:** One primary metric: returning-viewer share, with brand-signal ratio (person- vs place-directed comments) as its qualitative twin.
**Reasoning:** Follows measure one good moment and are largely outside Deepak's control. Returns measure whether people came back *for him*, which is the entire mission.
**Rejected:** Follower growth as the headline metric — legible and motivating, but it rewards viral reels that bring the wrong audience and depress every rate that matters.
**Recorded in:** [SuccessMetrics.md](../01_Project/SuccessMetrics.md)

## D-005 — Audience defined as three named personas, with an explicit "not for" list
**Date:** 2026-08-06
**Decision:** Primary persona (Aditi, 28) is the single person every piece is written to; Rohit and Sana are secondary and tertiary. An explicit exclusion list is part of the definition.
**Reasoning:** A one-person target makes voice decisions fast and consistent. The exclusion list is what makes it possible to reject content that would perform.
**Rejected:** A broad demographic definition ("Indian travellers 22–35") — inclusive, and useless for deciding anything.
**Status:** Hypothesis. Test via comment mining before treating as settled.
**Recorded in:** [Audience.md](../01_Project/Audience.md)

## D-004 — Year 1 is a capability year; follower count is explicitly secondary
**Date:** 2026-08-06
**Decision:** Year 1 goals measure whether the system runs, not whether the audience grew.
**Reasoning:** A proven system compounds. Early growth without a system produces a backlog and a burnout.
**Rejected:** A follower target for Year 1 — motivating, but it would justify exactly the content this brand is defined against.
**Recorded in:** [Goals.md](../01_Project/Goals.md)

## D-003 — Face-time rule set at 80% / 50%
**Date:** 2026-08-06
**Decision:** Deepak appears (face or voice) in ≥ 80% of published reels, and in the first 3 seconds of ≥ 50%.
**Reasoning:** "Personality over destination" needs mechanical enforcement or it decays into a slogan. A number can be audited; an intention cannot.
**Rejected:** 100% face time — would block genuinely good pure-cinematic pieces. 50% — too low to establish recognition in the first eight weeks.
**Recorded in:** [BrandIdentity.md](../01_Project/BrandIdentity.md)

## D-002 — Banned-vocabulary list is part of the voice, not a style preference
**Date:** 2026-08-06
**Decision:** Maintain a hard banned-words list ("hidden gem", "breathtaking", "bucket list", etc.) audited monthly.
**Reasoning:** Those words appear in millions of travel captions, carry zero information, and make the account interchangeable. Interchangeability is the failure state.
**Rejected:** Treating vocabulary as taste — it drifts, and drift is invisible until the voice is gone.
**Recorded in:** [BrandVoice.md](../01_Project/BrandVoice.md)

## D-001 — Every document declares prerequisites and names the next document
**Date:** 2026-08-06
**Decision:** Fixed structure: each file opens with `Prerequisites` and closes with `Next Document`.
**Reasoning:** The repository has to be resumable by a stranger or an agent with no session history. The chain turns a folder of files into a single readable path.
**Rejected:** Free-form documents with a central index only — an index tells you what exists, not what to read next or what you needed to have read first.
**Recorded in:** [README.md](../README.md), [ROADMAP.md](../ROADMAP.md)

---

# Reversal log

When a decision above is overturned, add it here rather than deleting the original. A reversed decision is more informative than one that never happened.

| Date | Reverses | New position | What changed the mind |
| --- | --- | --- | --- |
| — | — | — | — |
