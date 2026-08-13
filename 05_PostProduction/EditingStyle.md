# Editing Style

**Prerequisites:** [VisualIdentity.md](../02_Strategy/VisualIdentity.md), [StorytellingFramework.md](../02_Strategy/StorytellingFramework.md)
**Phase:** 4 — Post Production
**Status:** Draft 1

---

# Purpose of this document

The project template and the pacing rules, so that **no per-reel design decisions are ever made again.**

The exit criterion for this phase, from [ROADMAP.md](../ROADMAP.md): *one project template produces a recognisably Deepak edit without per-reel design decisions, and the second reel onward takes under 90 minutes end to end.*

**Median edit time ≤ 90 minutes is a tracked metric**, not an aspiration — it is a Tier 3 system metric in [SuccessMetrics.md](../01_Project/SuccessMetrics.md), and rising edit time is the earliest burnout signal available.

**Platform: InShot for now**, with editing to be handed to a hired editor later — see [D-024](../07_Operations/DECISIONS.md). That two-stage plan changes how this document works:

- The rules below are stated as **requirements**, not menu paths, so they transfer when the platform changes
- InShot specifics are in their own section, including the honest limits
- Anything handed to an editor goes with [EditorBrief.md](EditorBrief.md), which is the one-page version of this document

---

# Delivery spec

| Setting | Value |
| --- | --- |
| Resolution | **1080 × 1920** (9:16) |
| Frame rate | **Match capture — 24 or 25 fps.** Never mixed |
| Colour | SDR, Rec.709 |
| Codec | H.264 or HEVC |
| Bitrate | 10–15 Mbps. Higher is wasted — the platform re-encodes |
| Audio | AAC, 48 kHz, stereo |
| Loudness | Around −14 LUFS integrated, true peak ≤ −1 dBTP |
| Length | 25–35 s default. 12–15 s Tier C. 45–60 s anchors |

**On loudness:** platforms normalise, so mastering louder gains nothing and costs dynamic range. Getting this consistent matters more than getting it perfect — a viewer who adjusts volume between two of your reels notices.

---

# Working in InShot

InShot is a mobile editor. It is fast, it is native to 9:16, and it will get reels out — which for a solo shooter matters more than feature depth. It also has three real limits that need working around rather than ignoring.

## The three limits, and the workarounds

**1. No saved presets or project templates.**

InShot has no preset library, so "build the template once" isn't available. **The workaround is a template project that gets duplicated:**

1. Build one project with the title styles, the adjust values and the export settings correct
2. **Duplicate it for every new reel.** Never start from a blank project
3. Keep the values written on a card as well, because a duplicated project can drift

**Write the exact values down.** This is the settings card:

```
SUBTITLES        Inter Bold (or chosen substitute)
  size           ~62–72px equivalent — set once, never change
  colour         Bone  #F2EDE4
  case           sentence case
  position       22% from bottom
  animation      NONE (no typewriter, no pop, no karaoke)
  background     off, unless footage is bright → 30% black, feathered

ADJUST  (never use the FILTER tab)
  brightness     0
  contrast       +5
  saturation     −8
  temperature    0  (correct casts only)
  sharpen        0     ← InShot sharpening looks bad. Leave at zero
  vignette       0
  grain          light, if available

EXPORT           1080×1920 · same fps as capture · highest bitrate
  watermark      OFF — verify on the exported file, not in the app
```

**2. Grading is sliders, not curves.**

The corrective house grade below assumes per-channel control that InShot doesn't have. **Simplify it to the four values above and apply them identically to every clip.** That is worse than a real grade and it is much better than inconsistency — the goal is that every reel looks like the same account, not that any single reel is perfectly graded.

**Never touch the Filter tab.** InShot's filters are stylised looks that will produce a different grade on every reel, which is the exact failure this document exists to prevent.

**3. Fonts need installing, and may not hold.**

Inter is not built in. Install it on the device, verify it survives an app restart, and **check the exported file** — not the preview. If Inter can't be made reliable, pick one substitute per [SubtitleStyle.md](SubtitleStyle.md), log it, and never mix.

## What InShot is good enough for, and what it isn't

| Reels | Verdict |
| --- | --- |
| **Tier C** (R08, R10, R14, R17, R21, R22, R26) | **Fine.** One take, subtitles, adjust, export. InShot is genuinely well suited |
| **Tier B** (most reels) | **Workable.** The duplicate-project method carries it |
| **Tier A anchors** — R23, R24, R15, R07, R27 | **Marginal.** These are the five reels the sprint is built on |

**The honest recommendation on the anchors:** the Pangong first-light sequence (R23) and the sixty seconds of silence (R24) are the best material of the trip. They want patient grading and careful audio, and they publish in weeks 3 and 5 — which is exactly when a hired editor could be in place.

**Practical plan:** cut Tier B and C yourself in InShot from week 1. Hold the five anchors for the editor, or cut them in InShot and accept they could have been better. Either is defensible; drifting into "I'll do them all myself and they'll be fine" is not.

---

# The template

Built once, before departure. Everything below is a saved preset where the platform supports presets, and a written value on the settings card where it doesn't.

## What the template must contain

- [ ] 1080 × 1920 sequence at the chosen frame rate
- [ ] **Subtitle preset** — Inter Bold, Bone `#F2EDE4`, 62–72 px, baseline at 22% from bottom. Full spec in [SubtitleStyle.md](SubtitleStyle.md)
- [ ] **Emphasis preset** — same, Inter Black
- [ ] **Big-number preset** — Inter Bold, 90–120 px, for on-screen facts
- [ ] **Series mark** — Inter Black, 40 px, uppercase, tracked +40, Dust `#C8622A`, fixed corner
- [ ] **Lower third** — Inter Medium, 34 px
- [ ] **The house grade** as an adjustment layer (values below)
- [ ] **GoPro-match grade** as a second layer
- [ ] Safe-zone guides — central 80% vertical, 90% horizontal
- [ ] Audio bus with the voice/music balance pre-set
- [ ] Export preset matching the delivery spec

## Track layout

Same every time, so any reel can be opened months later and understood immediately.

```
V4  ─ series mark / big numbers          (rare)
V3  ─ SUBTITLES                          (always)
V2  ─ grade adjustment layer             (always)
V1  ─ picture                            (always)
────────────────────────────────────────────────
A1  ─ voice        (clean VO or sync)    (always)
A2  ─ location sound / texture           (usually)
A3  ─ music                              (often, not always)
A4  ─ room tone                          (fills gaps)
```

**A4 is the track most people don't have and should.** Room tone under every gap is what makes cuts inaudible.

---

# The house grade

From [VisualIdentity.md](../02_Strategy/VisualIdentity.md) — corrective, not stylised.

| Parameter | Direction |
| --- | --- |
| White balance | Neutral. Correct casts, don't create them |
| Skin tones | **Protected. Never shifted** |
| Shadows | Lifted slightly. **Never crushed** |
| Highlights | Soft rolloff. Protect sky and snow |
| Saturation | Global **−5 to −10** |
| Blues | Slightly desaturated, pushed cool |
| Warms | Preserved — dust, skin, prayer flags, interiors |
| Contrast | Mild S-curve |
| Grain | Very light, consistent across all rigs |

**Grade rules:**

1. **One grade for everything.** The GoPro gets matched to the phone, never the reverse — [D-022](../07_Operations/DECISIONS.md)
2. **No teal-and-orange.** It is the visual equivalent of "hidden gem"
3. **Do not brighten dark footage.** Phone shadows are noise, not detail. Lifting them makes mud. The dark monastery interior *is* dark — that's the reel (R09)
4. **Grade the whole reel, not the hook.** Consistency beats a striking first frame
5. **Never grade to fix exposure.** If the shot was wrong, use a different shot

---

# Pacing

The rhythm is the signature. Most accounts accelerate into a CTA; this one slows down at the end.

| Beat | Avg shot length | Feel |
| --- | --- | --- |
| **Hook** (0:00–0:03) | 1–2 s, often a single shot | Immediate. No build |
| **Stakes** (0:03–0:09) | 2–3 s | Settling |
| **Turn** (0:09–0:20) | **1.5–2.5 s** | The fastest section |
| **Payoff** (0:20–0:28) | 3–4 s | Slowing |
| **Landing** (final 2–3 s) | One shot, held | Still |

## Pacing rules

1. **Cut on the beat of speech, not the beat of music.** Speech leads; music serves. This one rule does more for the brand's calm than any other editing choice
2. **Cut on the breath**, not on the grammar. Where he'd naturally pause is where the cut goes
3. **Hold the Landing.** 2–3 seconds, minimal motion, then a **hard cut. No fade, no music tail.** Dead air after the point is where rewatches die
4. **Cut on the last syllable.** Nothing after it
5. **Leave the breathing in.** At altitude it's free credibility. Do not edit out breaths
6. **One passage of genuine silence per week minimum.** At least one reel with no music at all
7. **Never cut to the beat of a trending audio track.** That reverses the model — story leads

**The 1.5-second floor:** no shot under 1.5 seconds unless it's a deliberate rapid sequence (R32's ten faces is the intended example). Sub-second cutting reads as energy substituted for interest.

---

# Audio mix

| Element | Level | Notes |
| --- | --- | --- |
| Voice | The reference. Everything else sits under it | Never fights for space |
| Music | **−18 to −22 dB under voice** | Present, not noticed |
| Location sound | −12 to −15 dB under voice | Texture and honesty |
| Room tone | Just audible | Fills every gap |

**Mix rules:**

- **Duck music under every line**, don't ride a flat bed. Manual ducking is worth the two minutes
- **Cut music before the Landing**, not after. The last line lands in silence or near-silence
- **Never use music to cover bad audio.** It doesn't work — the ear separates them — and it produces the muddy sound that reads as cheap
- **R24 gets no music at all.** The reel *is* sixty seconds of near-silence. Scoring it would destroy the only thing it contains

Full guidance in [MusicGuide.md](MusicGuide.md) and [AudioGuide.md](../04_Production/AudioGuide.md).

---

# The 90-minute workflow

The Tier B standard path. Timings are targets — if a step consistently overruns, the template needs fixing, not more hours.

| # | Step | Time |
| --- | --- | --- |
| 1 | Open template, import the reel folder | 3 min |
| 2 | **Assign the pillar and write the five beats as markers** | 5 min |
| 3 | Lay the voice track first — VO or sync | 10 min |
| 4 | Cut picture *to the voice* | 25 min |
| 5 | Subtitles — auto-generate, then correct by hand | 15 min |
| 6 | Grade — apply the layer, correct per-shot only where needed | 10 min |
| 7 | Music and mix | 10 min |
| 8 | Watch once, sound off. Then once, phone speaker | 5 min |
| 9 | Export, cover frame, caption already written | 7 min |
| | **Total** | **90 min** |

**Step 3 is the one people get wrong.** Voice first, picture second. A storytelling brand edits to words. Cutting picture first and fitting narration to it produces a montage — the named failure mode of *The Short Film* pillar.

**Step 8 matters more than it looks.** Sound off catches subtitle and pacing problems; phone speaker catches mix problems. Neither is visible on desktop monitors with good speakers.

**Tier A (2–3 hrs)** adds a proper sound design pass, per-shot grading, and a second edit session after a night's gap. **Tier C (20–30 min)** is one take, subtitles, grade layer, export — no music, no B-roll.

---

# Batching

Never edit one reel at a time. Setup cost is paid once, so four reels in a block cost far less than four singles.

| Day | Block |
| --- | --- |
| Mon | Analytics review; pick the week's reels; cull and organise footage |
| Tue | **Edit block 1** — 2 reels |
| Thu | **Edit block 2** — 1–2 reels |

Everything finished goes to the buffer. **Nothing is published the same day it's finished** — the seven-day buffer rule from [ContentStrategy.md](../02_Strategy/ContentStrategy.md).

**Batch by tier, not by topic.** Two Tier C reels in one sitting is 45 minutes; one Tier A alone is three hours. Mixing them in a block makes both worse.

---

# Editing anti-patterns

| Anti-pattern | Why it's banned |
| --- | --- |
| Zoom-punch on every cut | Energy substituted for interest |
| Whip pans, speed ramps, glitch transitions | Not the brand. A ramp is allowed only if the ramp is the joke |
| Cutting to trending audio | Reverses the model |
| Word-by-word karaoke subtitles | Contradicts the calm voice — see [SubtitleStyle.md](SubtitleStyle.md) |
| Drone shot opening | Wallpaper, and it delays the hook |
| Fade to black | Hard cuts only. A fade says "that's over"; a hard cut says "next" |
| Music tail after the last line | Kills rewatch rate |
| Brightening dark footage | Produces mud |
| Sub-second cutting | Reads as panic |
| Text over a face | The face *is* the content |
| Two pillars in one reel | Split it. That's two reels |
| Publishing the day it's finished | Buffer collapse begins here |

---

# The pre-export checklist

Run every time. Six items, two minutes.

- [ ] Five beats present and identifiable?
- [ ] Works with **sound off** for the first 3 seconds?
- [ ] Subtitles inside the safe zone, correctly spelled, four words per line max?
- [ ] Cuts on the last syllable — nothing trailing?
- [ ] One pillar, and is it logged with its hook pattern number?
- [ ] Passes the on-brand checklist in [BrandIdentity.md](../01_Project/BrandIdentity.md)?

Then log the reel in [Analytics.md](../06_Publishing/Analytics.md) with its pillar, hook pattern and edit time. **Edit time gets logged every reel** — it's the burnout signal.

---

# Pre-departure requirement

Goal 0.5 in [Goals.md](../01_Project/Goals.md): **one practice reel cut start to finish in under 90 minutes, before 21 August.**

- [x] Editing platform chosen — **InShot** ([D-024](../07_Operations/DECISIONS.md))
- [ ] **Inter installed and verified** — check it survives an app restart, and check the *exported file*, not the preview. If unreliable, pick one substitute and log it
- [ ] **Template project built and duplicated once** to confirm the values carry over
- [ ] Settings card written out and kept with the phone
- [ ] Adjust values tested on real phone footage — **not the Filter tab**
- [ ] GoPro clip cut against phone footage to check they match
- [ ] Export tested: 1080×1920, correct fps, **watermark confirmed off in the output file**
- [ ] **One practice reel cut end to end, timed**

**Do this before departure, not after.** A template proven on test footage means the first real edit is execution rather than construction — and the first real edit will be happening while tired, jet-lagged and sitting on 120 GB of new material.

---

# Next Document

**Read next:** [SubtitleStyle.md](SubtitleStyle.md)

Purpose: Subtitles are the most-seen element of the brand — most viewers read before they hear. The full burn-in spec.
