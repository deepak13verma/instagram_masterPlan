# Subtitle Style

**Prerequisites:** [EditingStyle.md](EditingStyle.md), [VisualIdentity.md](../02_Strategy/VisualIdentity.md)
**Phase:** 4 — Post Production
**Status:** Draft 1

---

# Purpose of this document

The complete burn-in spec, so subtitles are built once as a preset and never designed again.

**Subtitles are the most-seen element of this brand.** A large share of viewers watch on mute, and nearly all of them read before they finish hearing. Combined with the fact that subtitles appear on every single reel, they are — alongside the framing of a person against space — the thing that has to survive the recognisability test in [VisualIdentity.md](../02_Strategy/VisualIdentity.md).

They are also where most accounts give themselves away.

---

# The spec

| Property | Value |
| --- | --- |
| **Typeface** | Inter — **Bold (700)** |
| **Emphasis** | Inter **Black (900)**, same size |
| **Size** | 62–72 px at 1080 × 1920 |
| **Colour** | Bone `#F2EDE4` |
| **Case** | **Sentence case. Never ALL CAPS** |
| **Alignment** | Centred horizontally |
| **Position** | Baseline at **22% from the bottom** |
| **Max width** | 80% of frame width |
| **Lines** | **Maximum 2.** Maximum 4 words per line |
| **Leading** | 1.15–1.25× |
| **Tracking** | 0 (default) |
| **Background** | None by default. Subtle dark scrim only where footage is bright |
| **Shadow / stroke** | **None.** Use the scrim instead |
| **Animation** | Whole phrase in, whole phrase out. **No word-by-word** |
| **Transition** | Hard cut, or a 2–3 frame fade at most |

---

# The four rules that make it recognisable

## 1. Sentence case, never ALL CAPS

**This is the most important line in the document.**

All-caps animated subtitles are the single clearest visual tell of a generic short-form travel account. They also read as shouting — which directly contradicts the 5/10 energy dial and the 1/10 urgency dial in [BrandVoice.md](../01_Project/BrandVoice.md).

They probably do retain slightly better on many accounts. **That reach is being traded away deliberately** — logged as [D-013](../07_Operations/DECISIONS.md). A calm voice that shouts in text isn't a calm voice.

## 2. No word-by-word karaoke animation

Words appearing one at a time is the current default in every auto-captioning tool, and it does two harmful things: it forces the eye to track motion instead of reading, and it imposes a rhythm that competes with the speech.

**Whole phrase in, whole phrase out.** The viewer reads it at their own speed and returns their attention to the picture. This is the calmer choice and it is also the more legible one.

## 3. Four words per line, cut on the breath

Line breaks go where **he would naturally pause** — not where the grammar suggests, and never where the text box happens to run out.

| Wrong | Right |
| --- | --- |
| "Nobody tells you the second day is the worst one." *(one long line)* | "Nobody tells you" / "the second day is the worst one." |
| "It was cold. Properly / cold. The kind of cold that" *(broken mid-thought)* | "It was cold." / "Properly cold." |

**The subtitle should break the way the sentence sounds.** This is the same short-short-long rhythm the voice is built on, made visible.

## 4. Position at 22% from the bottom, and never move it

Low enough to sit under the face, high enough to clear the platform UI — the caption text, the profile row, the action buttons.

**Subtitles that move around the frame make an account feel unsettled.** One position, every reel, every time. If a subject's face conflicts with the subtitle, reframe the shot; don't move the text.

---

# Emphasis

Emphasis is **by weight, not by colour.** Inter Black on the emphasised word within an otherwise Bold line.

**The one Dust exception:** a single word per reel — maximum — may be set in Dust `#C8622A`. Its power is entirely in scarcity, and it should be reserved for the reel's actual pivot: a number, a name, the turn.

| Do | Don't |
| --- | --- |
| One Black word for stress | Colour-coding several words |
| One Dust word per reel, at most | Dust on more than one word |
| Big-number preset for a figure that *is* the point | Rainbow text, gradients, outlined type |

**Never Dust on a full line**, and never Dust and Black on the same word — pick one.

---

# The scrim

Ladakh footage is bright: snow, pale rock, white sky. Bone text on those will disappear.

**Use a scrim, not a stroke or a shadow:**

- A soft dark gradient behind the subtitle area, roughly 25–40% opacity, feathered
- Applied **consistently across the whole reel** — never appearing and disappearing shot by shot
- Never a hard rectangle behind the text

**Why not a stroke or drop shadow:** both are explicitly banned in [VisualIdentity.md](../02_Strategy/VisualIdentity.md). A stroke thickens letterforms and destroys the clean look; a drop shadow reads as amateur software defaults. A gradient scrim is invisible as a technique and solves the problem completely.

---

# Timing and readability

| Rule | Value |
| --- | --- |
| Minimum on screen | **1 second**, even for two words |
| Comfortable reading rate | ~15 characters per second |
| Gap between subtitles | 2–4 frames minimum. Never butt-joined |
| Sync | Appear **on** the word, not before it |
| At the Landing | Subtitle clears **before** the final held shot, where possible |

**That last rule is worth the effort.** The Landing is 2–3 seconds of held image and a quiet line. Letting the subtitle clear a beat early leaves the last image clean, and it is the closest this brand gets to a signature move.

---

# The workflow

Auto-generate, then correct. Never publish a raw auto-transcript.

1. **Auto-generate** from the voice track
2. **Fix every error** — Ladakhi and Balti place names will all be wrong. Leh, Nubra, Hunder, Turtuk, Diskit, Pangong, Khardung La, Chang La, Shyok, Alchi, Likir, Thiksey, Shey, Hemis, Sangam. **Keep a spelling list in the template**
3. **Re-break every line** on the breath, four words maximum
4. **Apply the preset**, so styling is never hand-set
5. **Check the safe zone** — nothing outside the central 80% vertically, 90% horizontally
6. **Watch it once with sound off.** Does the reel still work? The first three seconds must

**Budget 15 minutes** in the 90-minute workflow. It's the second-largest block after cutting, and rushing it is visible.

## Transcribe what was said

- **Do not clean up the grammar.** "Turns out you can get used to anything" stays as spoken
- **Keep the fragments.** They're the voice
- **Keep Hindi phrases in Hindi**, transliterated — do not translate them into stiff English. Authenticity over reach, per the language decisions in [Audience.md](../01_Project/Audience.md)
- **Do not subtitle every "um".** Transcribe the sentence, not the noise
- **Do not subtitle silence.** R24's sixty seconds of quiet gets no text at all

---

# What never appears in a subtitle

| Never | Why |
| --- | --- |
| ALL CAPS | The generic-travel tell |
| Emoji | Captions are a different surface with different rules |
| Word-by-word animation | Competes with reading |
| Bouncing, scaling, rotating text | Not the brand |
| Text over a face | The face is the content |
| More than 2 lines | Unreadable at scroll speed |
| A stroke or drop shadow | Use the scrim |
| More than one Dust word | Scarcity is the whole mechanism |
| A different font "just for this one" | One family. Already decided |
| Auto-generated place names, uncorrected | Reads as carelessness, and it's the detail locals notice |

---

# Accessibility

Worth doing properly, and it costs nothing extra:

- Burned-in subtitles already make every reel watchable without audio
- **Bone on a scrim clears normal contrast requirements** — the reason a scrim is mandatory on bright footage rather than optional
- 62 px minimum is legible on a small phone at arm's length
- Also add the platform's own caption track where available, so screen readers and search can use it
- **Never rely on colour alone** to carry meaning — the reason emphasis is by weight

---

# Pre-departure requirement

The subtitle preset is one half of Goal 0.5.

- [ ] **Inter available in the chosen editing platform** — confirm this specifically. If not, choose one substitute, log it in [DECISIONS.md](../07_Operations/DECISIONS.md), and never mix
- [ ] Bold and Black presets built at 62–72 px, Bone, sentence case
- [ ] Position locked at 22% from bottom
- [ ] Scrim preset built and tested **on bright snow footage** — the hardest case
- [ ] Big-number preset built
- [ ] Dust emphasis preset built
- [ ] Ladakh place-name spelling list saved in the template
- [ ] **Tested on a real phone screen in daylight.** Desktop legibility proves nothing

**A good substitute if Inter is unavailable:** any neutral geometric grotesque with real Bold and Black weights — the important properties are the weight range, sentence-case legibility at small sizes, and availability on every device the edit might happen on.

---

# Next Document

**Read next:** [MusicGuide.md](MusicGuide.md)

Purpose: Track selection, licensing that won't cause takedowns, and the rule that music never leads the cut.
