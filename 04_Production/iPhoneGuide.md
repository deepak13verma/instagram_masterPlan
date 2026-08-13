# iPhone Guide — the A-camera

**Prerequisites:** [ProjectOverview.md](../03_Ladakh/ProjectOverview.md), [VisualIdentity.md](../02_Strategy/VisualIdentity.md)
**Phase:** 4 — Production
**Status:** Draft 1

---

# Purpose of this document

The iPhone 17 is the **primary camera for the entire sprint** — not a B-camera. This is the most important guide in `04_Production/`.

Settings get locked once, before departure, and never touched in the field. Every decision made at 4,250 m in the cold is a decision made badly.

> **Verify every setting on the actual device before 21 August.** iPhone feature sets differ between base and Pro models, and between iOS versions. Where a setting below doesn't exist on this device, note it and move on — the *principle* behind each one is what matters.

---

# The locked settings

Set these once. Write them on the nine-shot card. Do not change them mid-trip — consistency across 33 reels beats optimisation on any single one.

| Setting | Value | Why |
| --- | --- | --- |
| **Orientation** | **Vertical** | 9:16 is the delivery format. Shooting vertical means full sensor width for the frame that ships |
| **Resolution** | **4K** | Delivery is 1080×1920. 4K gives reframing and stabilisation headroom |
| **Frame rate** | **24 or 25 fps** | The cinematic default. Pick one and never mix |
| **Codec** | **HEVC / "High Efficiency"** | Storage math below. ProRes is not viable for 10 days |
| **HDR / Dolby Vision** | **OFF** | The single most important setting on this page — see below |
| **Lens** | **Main (1×)** for almost everything | Best sensor, best low light |
| **Stabilisation** | **Standard on.** Action Mode only in bright daylight | Action Mode crops hard and needs light |
| **Cinematic Mode** | **OFF** | Fake bokeh produces visible edge artifacts on hair and hoods |
| **Grid** | **ON** | Horizon level is a locked rule in VisualIdentity |
| **Filters** | **OFF, all of them** | Grading happens once, in post, to one target |
| **Live Photo** | OFF for stills | Halves the storage cost of the 200-keeper target |
| **Lens Correction** | ON | Free ultrawide distortion fix |

## Turn HDR off. This one actually matters.

Dolby Vision HDR looks impressive on the phone and causes three real problems downstream:

1. **Inconsistent playback.** The same reel appears washed out on some devices and over-saturated on others. That directly undermines the recognisability test in [VisualIdentity.md](../02_Strategy/VisualIdentity.md) — a look nobody sees the same way isn't a look.
2. **Grading is unpredictable.** The corrective grade in [VisualIdentity.md](../02_Strategy/VisualIdentity.md) — saturation −5 to −10, protected skin, soft highlight rolloff — assumes a stable starting point.
3. **Mixing HDR and SDR in one timeline** produces visible shifts at every cut.

**SDR, one grade, one look, every reel.** Slightly less impressive footage that is consistent beats spectacular footage that is unpredictable.

---

# Storage math

Approximate, and worth checking on the device — but the shape of the answer is what matters.

| Format | Per minute | 2 TB holds | 10 hrs of footage |
| --- | --- | --- | --- |
| 4K 24 HEVC | ~120 MB | ~275 hrs | ~72 GB |
| 4K 30 HEVC | ~150 MB | ~220 hrs | ~90 GB |
| 4K 60 HEVC | ~300 MB | ~110 hrs | ~180 GB |
| **ProRes 4K** | **~6 GB** | **~5.5 hrs** | **not possible** |

**Realistic shooting volume: 30–60 minutes per day → 5–10 hours across the trip → roughly 70–120 GB in 4K HEVC.**

Two conclusions:

- **The 2 TB SSD is generously sized for HEVC.** Storage is not the constraint; battery is.
- **ProRes is off the table.** 5.5 hours total for the whole trip, before considering a second copy. Even reserving it for the Pangong anchor sequence risks the drive.

**The number that actually needs checking is phone storage**, because under the two-copy rule in [DailyChecklist.md](../03_Ladakh/DailyChecklist.md) the phone *is* copy 1 and nothing gets deleted for ten days. 120 GB free on the phone before departure is the safe threshold. **Check this before 21 August** — it's blocker 2 in [CURRENT_STATUS.md](../07_Operations/CURRENT_STATUS.md).

---

# The three habits that matter most

Everything else on this page is detail. These three are the difference between usable and wasted footage, and all three are muscle memory that has to be built *before* the trip.

## 1. Lock exposure and focus. Every shot.

**Tap and hold on the subject until AE/AF LOCK appears.** Then adjust exposure by sliding.

Without this, the phone re-meters mid-shot — and Ladakh is the worst possible environment for auto-exposure: snow, bare rock, deep shade and a very bright sky, often all in one frame. An unlocked shot will visibly pulse as the camera changes its mind, and that pulse cannot be removed in post.

**Underexpose slightly** — about a third of a stop. Highlights on a phone sensor are unrecoverable; shadows have some latitude. Blown snow and blown sky are gone forever.

## 2. Clean the lens. Every morning, and after every stop.

Ladakh is dust. The dunes at Hunder, the Shyok valley and every unpaved road will put a film on the lens that reads as haze and lifts contrast unpredictably.

**A single smeared lens can cost a day's footage, and it will not be visible on the phone screen in bright sunlight.** Microfibre cloth in a pocket, not in the bag. This is on the morning checklist for a reason.

## 3. Shoot longer than feels necessary.

**Roll 5 seconds before and 5 seconds after** the moment. Editing needs handles for cuts and transitions, and a clip that starts exactly on the action is a clip that can't be trimmed.

For the specific long holds — S140 (4 min continuous), S145 (60 s of silence), S162 — set the tripod, start recording, and **do not touch the phone.** The instinct to check the frame is what ruins these shots.

---

# Talking heads — the solo setup

Roughly a third of the shot list is a piece to camera with nobody there to operate anything. This setup needs to be fast enough to use when tired.

**Framing**, from [VisualIdentity.md](../02_Strategy/VisualIdentity.md):

- **Eye-line in the upper third.** Never centred vertically
- **Subject on a third**, negative space toward the landscape
- **Tight headroom** — crop the top of the head before losing the eyes
- **Deepak fills ≥ 15% of frame.** If he's smaller than that, it's a landscape with a person in it, which is the wrong reel
- **Horizon level. Always**

**The routine:**

1. Tripod down, phone in, framing checked against the grid
2. **Tap and hold to lock AE/AF on the face**
3. Frame with a hand where the head will be, then step back into position
4. Roll, wait 3 seconds, speak
5. **Three takes minimum.** The third is almost always the best; the first is almost always over-performed
6. Roll 5 seconds past the last word before stopping

**Solo tricks worth knowing:** use the volume button as a remote so the phone isn't touched mid-frame, and record a slate out loud ("R23, take one") — it makes 33 reels' worth of clips findable in the edit.

**Sun behind or to the side, never in front of the face.** A phone cannot hold a bright sky and a lit face in one frame, and Ladakh's sky is very bright.

---

# Low light — the hard limit

This is where a phone loses to a real camera, and pretending otherwise wastes shots.

| Situation | Approach |
| --- | --- |
| Monastery interiors (S048, S166) | **Tripod, always.** Handheld is unusable at these levels |
| Butter lamps as the only source (S050) | Expose for the lamp. Let everything else be black |
| Pangong pre-dawn (S139) | Tripod. Accept noise. Grade toward blue, don't try to brighten |
| Night sky (S137, S150) | Tripod, longest available exposure, bonus shot only |
| Hotel room voice-over | Picture irrelevant — audio is the deliverable |

**Two rules for dark footage:**

1. **Do not brighten it in post.** Phone shadows are noise, not detail. Lifting them produces mud. The dark room at Alchi *is dark* — that is the reel (R09), stated in its own hook.
2. **Never use the flash or a phone torch on a subject.** It looks like a crime scene and it is disrespectful in a working monastery.

---

# Lens choice

| Lens | Use for | Avoid |
| --- | --- | --- |
| **Main (1×)** | ~85% of everything. Best sensor, best light-gathering | — |
| **Ultrawide (0.5×)** | Tight interiors, the road cut into the cliff (S092), dune scale | Faces — it distorts them badly |
| **Telephoto (if present)** | Compression on distant ridgelines, the Maitreya (S075) | Anything in low light |
| **Digital zoom** | **Never** | It is a crop. Walk closer instead |

**No optical reach is the real constraint of a phone A-camera.** Composition is built by *walking*, not zooming. Plan an extra ten minutes at every location for the walking that a longer lens would have saved.

---

# Cold, dust and altitude

| Problem | What happens | What to do |
| --- | --- | --- |
| **Cold** | Battery capacity collapses. Shutdowns well above 0% | Phone in an inside pocket between shots, never the bag. At Pangong: **into the sleeping bag overnight** |
| **Condensation** | Moving from cold to a warm room fogs the lens internally | Let it warm up in the bag before shooting indoors. Do not wipe it |
| **Dust** | Lens haze, and it works into ports | Clean daily. Charge port checked before every charge cycle |
| **UV and glare** | Screen unreadable in daylight — framing errors go unnoticed | Brightness to maximum, shade the screen with a hand, trust the grid |
| **Gloves** | Touchscreen fails | Thin liner gloves, or accept cold hands for the take. **S062 — the fumbling hands — is a shot, not a problem** |
| **Altitude** | Phones handle it fine. Deepak doesn't | Frame the shot before you're out of breath, not after |

---

# Battery — the binding constraint

Storage is generous. Battery is not. This decides how many hours a day can be shot.

- **Airplane mode by default.** There is no signal in half these places, and searching for it is the single largest drain
- **Power bank in an inside pocket**, warm, not in the bag
- **Charge on every single drive.** Every drive, no exceptions
- **Never below 20%** — cold shutdowns happen well above zero
- **Screen brightness down between shots**
- **4K60 costs roughly double 4K24** in both battery and storage. Use 60 only where slow motion is genuinely planned

**The two critical days:**

**D6** — nine hours on rough road with no power, then the coldest night of the trip. **Arrive at Pangong above 80%.**
**D7** — 05:20 start at 4,250 m. Batteries and power bank in the sleeping bag overnight, or S140 and S145 — the anchor of the entire sprint — do not exist.

---

# Stills

Target: **200 culled keepers** (Goal 1.7 in [Goals.md](../01_Project/Goals.md)) — culled, not raw count.

- Shoot stills as **stills**, not frame grabs. Different framing instinct, and 4K grabs are soft at print size
- **HEIF, Live Photo off.** Halves the storage
- Around **20 keepers a day** hits the target with margin
- Cull daily, in the evening block. A 2,000-photo backlog on D9 will not get culled
- Carousels are a real format per [InstagramStrategy.md](../02_Strategy/InstagramStrategy.md) — a set of three to five that only works together beats five unrelated good frames

---

# What not to do

| Don't | Why |
| --- | --- |
| Cinematic Mode | Fake bokeh, visible artifacts on hair and edges |
| Digital zoom | It's a crop. Walk |
| In-camera filters | Grading happens once, in post, to one target |
| Portrait mode for video | Same artifact problem |
| Switch resolution mid-trip | Mixed frame rates in one timeline is a permanent problem |
| Shoot horizontal "to have options" | 9:16 is the only delivery format. Vertical uses the full frame |
| Delete anything in the field | The phone is backup copy 1 for the whole trip |
| Trust the screen in sunlight | Trust the grid and the locked exposure |
| Review footage at length in the field | It burns the battery that the next shot needs |

---

# Pre-departure checklist

- [ ] All locked settings applied and photographed for reference
- [ ] **HDR / Dolby Vision confirmed OFF**
- [ ] ≥ 120 GB free on the phone (blocker 2)
- [ ] Tripod mount tested with the phone in its actual case
- [ ] Volume-button shutter tested
- [ ] AE/AF lock practised until it's automatic
- [ ] Talking-head framing rehearsed — part of the 20 on-camera reps in Goal 0.7
- [ ] Microfibre cloth in a pocket, spare in the bag
- [ ] Power bank and car charger bought and tested (blocker 3)
- [ ] One test day shot and **reviewed on a big screen**, not on the phone (Goal 0.4)

**That last item is the one that catches real problems** — soft focus, a smeared lens, drifting horizons and pulsing exposure are all invisible on a phone screen and obvious on a monitor.

---

# Next Document

**Read next:** [AudioGuide.md](AudioGuide.md)

Purpose: Audio is the highest-risk element of this sprint. Wind, altitude, no microphone, and a brand that lives entirely on voice.
