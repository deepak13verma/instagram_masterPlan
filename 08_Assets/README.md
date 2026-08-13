# Assets

**Prerequisites:** [ProjectOverview.md](../03_Ladakh/ProjectOverview.md), [EditingStyle.md](../05_PostProduction/EditingStyle.md)
**Phase:** Operations — applies to every phase
**Status:** Draft 1

---

# Purpose of this document

Where binary assets live, how they're named, and what "a reel-ready set" actually means.

**This document defines the thing that gets counted.** The definition of done in [ProjectOverview.md](../03_Ladakh/ProjectOverview.md) says *"≥ 30 reel folders, each with at least one usable A-take and one usable B-roll clip"* — and on the evening of D9 that has to be an objective count, not a judgement call. The anatomy below is what makes it objective.

**Nothing in this folder is committed to version control as binary.** This is a filesystem convention plus a small number of text records.

---

# Folder structure

```
08_Assets/
├── README.md                    ← this file
├── LICENCE_LOG.md               ← every music track used, per reel
│
├── 00_Template/                 ← the editing project template
│   ├── project template file
│   ├── presets/                 subtitle, emphasis, big-number, series mark
│   ├── grade/                   house grade + GoPro-match layer
│   └── music/                   the 12–15 shortlisted tracks
│
├── 2026-08_Ladakh/              ← THE SPRINT. One folder per sprint
│   ├── 01_Ingest/               raw, by day. Never edited in place
│   │   ├── 20260821/
│   │   ├── 20260822/
│   │   └── …
│   ├── 02_Reels/                one folder per reel — see anatomy below
│   │   ├── R01_the_way_in/
│   │   ├── R02_medical_advice/
│   │   └── …
│   ├── 03_Stills/
│   │   ├── raw/
│   │   └── keepers/             the 200 that count
│   ├── 04_Audio/                clean VOs, room tone, prayer audio
│   ├── 05_FieldNotes/           one text file per day
│   └── 06_Exports/              finished 1080×1920 files
│
└── 99_Published/                ← the permanent archive
    └── 2026/
        └── R01_the_way_in/      final export + caption + metadata
```

**Two folders matter most.** `01_Ingest` is the untouched original — the thing the two-copy rule protects. `99_Published` is the archive that survives the platform.

---

# File naming

The convention from [ProjectOverview.md](../03_Ladakh/ProjectOverview.md), applied to everything:

```
YYYYMMDD_Location_Rig_Slug_take##
```

| Part | Values |
| --- | --- |
| `YYYYMMDD` | Capture date. Not edit date |
| `Location` | Leh · Sham · Sangam · KhardungLa · Nubra · Hunder · Diskit · Turtuk · Shyok · Pangong · ChangLa · Thiksey · Flight · Transit |
| `Rig` | `P` iPhone · `G` GoPro · `PT` phone on tripod · `D` drone · `VO` clean audio |
| `Slug` | lowercase, underscores, describes the shot not the reel |
| `take##` | Two digits, from 01 |

**Examples:**

```
20260827_Pangong_PT_firstlight_take03.mov
20260827_Pangong_VO_R24_take02.m4a
20260824_KhardungLa_P_breathless_ptc_take01.mov
20260826_Shyok_G_river_crossing_take01.mov
```

**Rules:**

1. **No spaces. No capitals except in Location and Rig.** Spaces break scripts and command lines
2. **Rename at ingest, not later.** "I'll sort the names out at home" means they never get sorted
3. **Location matters more than it looks** — it's how a shot is found two years later for a Sprint 2 reel
4. **The slug describes the shot, not the reel.** Shots get reused across reels; a slug tied to R24 becomes wrong the moment it's used elsewhere

---

# Reel folder anatomy

**This is the definition that gets counted.** A folder counts as a *reel-ready set* when it contains all four of these:

```
R23_first_light/
├── A_take/          ← the piece to camera or sync take that carries it     REQUIRED
├── B_roll/          ← at least one usable supporting clip                  REQUIRED
├── audio/           ← the clean VO, where one exists                       REQUIRED if scripted
└── notes.txt        ← hook pattern, pillar, the ___ figures filled in      REQUIRED
```

| Element | Counts when |
| --- | --- |
| **A-take** | At least one take where the words are complete and usable. A ruined-audio take **still counts** if the clean VO exists |
| **B-roll** | At least one clip that is in focus, correctly exposed, and actually supports this reel |
| **Audio** | The clean VO exists and has been played back on headphones — or the reel is unscripted by design |
| **notes.txt** | Pillar, hook pattern number, and every `___` figure filled with a real number |

**A folder missing any required element does not count.** This is deliberately strict: three folders that are genuinely complete are worth more than eight that each need one more thing, because the incomplete ones can't be edited and can't be fixed after the trip.

**Count them on D9, on the drive.** Not from memory, not on the flight home.

## notes.txt template

```
REEL:     R23 · First light
PILLAR:   The Short Film
HOOK:     pattern 6 (Mid-Action Open)
TIER:     A
DAY:      D7 · 27 Aug · Pangong

FIGURES FILLED:
  temperature at 05:20:  ______
  room cost:             ______

A-TAKE:   20260827_Pangong_PT_firstlight_take03
BEST B:   20260827_Pangong_P_water_texture_take01
VO:       20260827_Leh_VO_R23_take02

WHAT HAPPENED:
  ______________________________________________

WHAT SURPRISED ME:
  ______________________________________________

PROBLEMS / RESHOOT:
  ______________________________________________
```

---

# Ingest workflow

Part of the 20:00 evening block in [DailyChecklist.md](../03_Ladakh/DailyChecklist.md).

1. **Copy** the day's material to `01_Ingest/YYYYMMDD/`. **Copy, never move**
2. **Rename** to convention, now
3. **Verify** — open an actual file from the SSD and play it. A folder that exists and a file that plays are different facts
4. **Sort** into reel folders under `02_Reels/`. A clip serving two reels gets copied, not moved
5. **Cull stills** into `03_Stills/keepers/`
6. **Write** `notes.txt` for every reel touched today
7. **Nothing gets deleted from the phone.** Not one file, not for the whole trip

**Step 4 is the one that makes the D9 count fast.** Sorting nightly takes eight minutes; sorting 120 GB on D9 takes four hours that don't exist.

---

# The published archive

`99_Published/` exists because of the platform risk named in [InstagramStrategy.md](../02_Strategy/InstagramStrategy.md):

> **The account could be lost. The audience is not owned; the library is.**

Every published reel gets archived with:

- The final exported file
- The caption, as published, in full
- The hashtag set used
- The cover frame
- Publish date, pillar, hook pattern number
- The music licence reference

**This takes about a minute per reel and it is the only thing that makes the work durable.** An account can be suspended, a platform can change its terms, an API can break. A folder of finished films and their captions can be republished anywhere.

---

# Licence log

`LICENCE_LOG.md` — one line per published reel. Required by [MusicGuide.md](../05_PostProduction/MusicGuide.md).

```markdown
| Reel | Published | Track | Artist | Source | Licence ref |
| --- | --- | --- | --- | --- | --- |
| R01 | 2026-09-09 | | | | |
| R02 | 2026-09-11 | | | | |
```

**Ten seconds per reel, and it is the only defence if a copyright claim arrives.** Reels with no music get a line saying so — an explicit "none" is a record; a blank row is an unanswered question.

---

# What never lives here

| Never | Why |
| --- | --- |
| The only copy of anything | This folder is not a backup. It's a working structure |
| Unculled raw stills, permanently | Cull within the sprint or they never get culled |
| Duplicate exports (`final_v2_FINAL_real`) | One export per reel. Version in the project file, not the filename |
| Edited files inside `01_Ingest/` | Ingest is untouched original. Always |
| Music files outside `00_Template/music/` | One source of truth, or licence tracking breaks |
| Anything with a space in the filename | Breaks tooling |

---

# Retention

| Asset | Keep for |
| --- | --- |
| `99_Published/` | **Forever.** This is the body of work |
| Clean voice-overs | Forever. Small, and irreplaceable |
| Field notes | Forever. Text, tiny, and the source of every caption |
| Reel folders (A-take + best B-roll) | Until the next sprint's retro, minimum |
| Full ingest | Through the publishing cycle, then cull to keepers |
| Unused B-roll | Cull at the sprint retro — but keep anything that could serve a future reel |

**The sprint retrospective in [ImprovementLoop.md](../06_Publishing/ImprovementLoop.md) is the moment to cull.** Question 4 — *what was captured and never used* — is answered by looking at exactly what's still sitting in these folders.

---

# Next Document

**Read next:** [03_Ladakh/FieldPack.md](../03_Ladakh/FieldPack.md)

Purpose: The single page that actually goes in the bag — nine shots, three threads, and the rules that matter when there's no signal and no energy.
