# ASSET TRACKER — Islamic AI Video Studio

Master status board for all productions, scripts, voiceovers, generated clips, and completed videos.

**Status Legend:** `NOT STARTED` · `DRAFTED` · `READY FOR GENERATION` · `AWAITING APPROVAL` · `IN PROGRESS` · `BLOCKED (EXTERNAL TOOL)` · `QA PASSED` · `PUBLISHED`

---

## Project Summary

| ID | Slug | Title | Source | Format | Overall Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `001` | `001-one-small-act-of-kindness` | One Small Act of Kindness (*Ek Chhoti Si Neki*) | Sahih Muslim 2699a (*Sahih*) | 9:16 · 1080×1920 · 30s | `READY FOR GENERATION` |

---

## Project `001-one-small-act-of-kindness` — Deliverable Tracker

| # | Stage | Deliverable | Path | Status | Owner / External Tool Needed |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | Research | Research Notes | [research-notes.md](00-research/001-one-small-act-of-kindness/research-notes.md) | `DRAFTED` (verified) | Owner spot-check |
| 2 | Script | Story Script (Urdu) | [story-script.md](01-ideas-and-scripts/001-one-small-act-of-kindness/story-script.md) | `DRAFTED` | Owner review / tone check |
| 3 | Character Refs | Reference Prompts | [character-reference-prompts.md](02-character-references/001-one-small-act-of-kindness/character-reference-prompts.md) | `READY FOR GENERATION` | Image gen tool approval |
| 3b | Character Refs | Reference Images (`tariq`, `elder`) | `02-character-references/001-one-small-act-of-kindness/` | `NOT STARTED` | Needs owner approval (built-in `image-generator` or external) |
| 4 | Storyboard | Visual Storyboard | [storyboard.md](03-storyboards-and-prompts/001-one-small-act-of-kindness/storyboard.md) | `DRAFTED` | Owner visual approval |
| 5 | Video Prompts | 5× Scene Video Prompts | [video-generation-prompts.md](03-storyboards-and-prompts/001-one-small-act-of-kindness/video-generation-prompts.md) | `READY FOR GENERATION` | External AI video generator |
| 6 | Voiceover | Urdu VO Script | [voiceover-script.md](04-voiceovers/001-one-small-act-of-kindness/voiceover-script.md) | `DRAFTED` | Owner approval + TTS or human VO |
| 6b | Voiceover | VO Audio Stems (`.wav`) | `04-voiceovers/001-one-small-act-of-kindness/` | `NOT STARTED` | `edge-tts` (free, ready after approval) / ElevenLabs / human |
| 7 | Audio & SFX | Audio Design Plan | [audio-design.md](05-audio-and-sfx/001-one-small-act-of-kindness/audio-design.md) | `DRAFTED` | Sourcing licensed ambience/SFX |
| 7b | Audio & SFX | Ambience / SFX / Nasheed Stems | `05-audio-and-sfx/001-one-small-act-of-kindness/` | `NOT STARTED` | Royalty-free SFX library / original |
| 8 | Clips | Raw Clips (`scene-01`..`05.mp4`) | `06-generated-clips/001-one-small-act-of-kindness/` | `BLOCKED (EXTERNAL TOOL)` | Runway / Kling / Veo / Hailuo / etc. |
| 9 | Editing | Editing Plan | [editing-plan.md](07-edited-videos/001-one-small-act-of-kindness/editing-plan.md) | `DRAFTED` | Local `ffmpeg` (installed) |
| 9b | Editing | Final Render (`1080×1920`, 30 FPS) | `07-edited-videos/001-one-small-act-of-kindness/` | `NOT STARTED` | Awaits clips + audio stems |
| 10 | SEO | Metadata & Thumbnail Copy | [youtube-metadata.md](08-thumbnails-and-metadata/001-one-small-act-of-kindness/youtube-metadata.md) | `DRAFTED` | Thumbnail image generation |
| 11 | QA | QA Checklist | [qa-checklist.md](07-edited-videos/001-one-small-act-of-kindness/qa-checklist.md) | `DRAFTED` (pre-render items ticked) | Post-render inspection |
| 12 | Publish | Final Archived Package | `09-published/` | `NOT STARTED` | Awaits QA pass + owner upload |
