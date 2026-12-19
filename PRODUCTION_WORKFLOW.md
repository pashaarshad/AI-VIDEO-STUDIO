# Production Workflow — Islamic AI Video Studio

Follow this 10-stage pipeline for every short video. Give each project a consistent slug: `<NNN>-<short-slug>` (example: `001-one-small-act-of-kindness`).

```text
[Stage 0] Topic & Source Verification  →  00-research/<slug>/research-notes.md
[Stage 1] Urdu Script & Hook           →  01-ideas-and-scripts/<slug>/story-script.md
[Stage 2] Character Design & Refs      →  02-character-references/<slug>/
[Stage 3] Storyboard & Video Prompts   →  03-storyboards-and-prompts/<slug>/
[Stage 4] Urdu Voiceover Production    →  04-voiceovers/<slug>/
[Stage 5] Audio, Ambience & SFX        →  05-audio-and-sfx/<slug>/
[Stage 6] AI Video Clip Generation     →  06-generated-clips/<slug>/
[Stage 7] Assembly, Grading & Export   →  07-edited-videos/<slug>/
[Stage 8] SEO, Thumbnail & Metadata    →  08-thumbnails-and-metadata/<slug>/
[Stage 9] Final QA & Publish Archive   →  07-edited-videos/<slug>/qa-checklist.md → 09-published/<slug>/
```

---

## Stage-by-Stage Gates

### Stage 0 — Islamic Research (`islamic-research` skill)
- **Deliverable:** `00-research/<slug>/research-notes.md`
- **Checklist:** Verify Quran/hadith source, book & number, exact Arabic, grading (Sahih / Hasan / Da'if / disputed), Urdu/English meaning fidelity, and visual-adab constraints.
- **Gate:** Owner approves if any source has uncertainty or nuance.

### Stage 1 — Story Writing (`story-writing` skill)
- **Deliverable:** `01-ideas-and-scripts/<slug>/story-script.md`
- **Checklist:** 30s target duration, ~5 scenes × 6s, strong hook, relatable moment, emotional turn, clear lesson, memorable ending, simple natural spoken Urdu, on-screen text plan.
- **Gate:** Read aloud with a stopwatch; trim any line that feels rushed.

### Stage 2 — Character References (`character-and-visual-design` skill)
- **Deliverables:** `02-character-references/<slug>/character-reference-prompts.md` + approved reference images (`char-<name>-front.png`, `char-<name>-sheet.png`).
- **Checklist:** Locked face shape, skin tone, hair, beard, age, proportions, clothing, accessories, color palette. Confirm zero forbidden depictions.
- **Gate:** Approve reference sheets **before** generating any video clip.

### Stage 3 — Storyboard & Video Prompts (`character-and-visual-design` skill)
- **Deliverables:** `03-storyboards-and-prompts/<slug>/storyboard.md` & `video-generation-prompts.md`.
- **Checklist:** 9:16 framing, safe zones for Shorts/Reels UI & subtitles, camera movement, lighting continuity, explicit character descriptors repeated in **every** scene prompt, no embedded text/watermarks.

### Stage 4 — Voiceover (`voiceover-and-audio` skill)
- **Deliverables:** `04-voiceovers/<slug>/voiceover-script.md` + stems (`vo-narrator.wav`, `vo-char-<name>.wav`).
- **Checklist:** Natural Urdu pronunciation, consistent voice identity, emotional pacing, clean pauses matching scene cuts.

### Stage 5 — Audio & SFX (`voiceover-and-audio` skill)
- **Deliverables:** `05-audio-and-sfx/<slug>/audio-design.md` + stems (`amb-scene*.wav`, `sfx-*.wav`, optional licensed `bed-*.wav`).
- **Checklist:** Licensed/original audio only, no music over Quran recitation, quiet beds ducked beneath speech, intentional silence preserved.

### Stage 6 — Video Clip Generation (External or Authorized Tool)
- **Deliverables:** `06-generated-clips/<slug>/scene-01.mp4` ... `scene-05.mp4`.
- **Checklist:** Attach approved character reference images in the chosen video model, generate 9:16 high-res clips, regenerate any clip with warped hands, face drift, or awkward lip movement.

### Stage 7 — Video Editing & Export (`video-editing` skill)
- **Deliverables:** `07-edited-videos/<slug>/editing-plan.md`, subtitle `.ass`/`.srt` (if requested), final `final-<slug>.mp4`.
- **Checklist:** FFmpeg/Python assembly, sync VO to actions, SFX hits, subtle transitions, color consistency, loudness normalization (~−14 LUFS integrated, ≤ −1.0 dBTP), trim black/dead frames, export `1080×1920`, 30 FPS, H.264/AAC.

### Stage 8 — Thumbnails & SEO (`youtube-seo` skill)
- **Deliverables:** `08-thumbnails-and-metadata/<slug>/youtube-metadata.md` + thumbnail image (`thumbnail.png` / `.jpg`).
- **Checklist:** 3 title options + 1 recommended, English YouTube description, hashtags, Studio tags, Reels caption, thumbnail text, pinned comment. No clickbait or fake view promises.

### Stage 9 — Quality Control & Publish (`quality-control` skill)
- **Deliverable:** Completed `07-edited-videos/<slug>/qa-checklist.md`.
- **Gate:** Zero critical failures (religious accuracy, aspect ratio, face/hand integrity, audio clipping, missing dialogue). Only after owner sign-off copy the master MP4 + metadata into `09-published/<slug>/`.
