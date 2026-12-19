---
name: video-editing
description: Assemble generated clips, synchronize Urdu voiceovers and SFX, burn readable subtitles when requested, normalize audio, and export vertical 1080x1920 MP4 using installed local tools (FFmpeg/Python). Use at Stage 7.
---

# Video Editing Skill

Turn raw clips and separate audio stems into a cohesive, emotionally tight, broadcast-clean vertical short film using the tools **already installed** on this PC.

## Tool Check Policy

1. Always consult `TOOL_INVENTORY.md` before running commands.
2. **Preferred local engine:** `ffmpeg` (`9.1-full_build` with `libass`, `drawtext`, `loudnorm`, `sidechaincompress`) and `ffprobe`, paired with Python (`opencv-python`, `pillow`, `soundfile`, `librosa`, `ffmpeg-python`) for inspection/automation.
3. Do **not** install `moviepy`, `pydub`, or heavy packages unless genuinely required and approved by the owner.
4. If raw AI clips (`06-generated-clips/`) or VO stems (`04-voiceovers/`) do not yet exist, prepare a complete `editing-plan.md` with exact FFmpeg commands ready to execute, and clearly report which external assets are missing.

## Editing Standards

- **Story order & pacing:** Trim unwanted head/tail dead frames, AI glitches, or frozen starts/ends before stitching `scene-01.mp4` → `scene-05.mp4`.
- **Voice sync:** Align visual reactions (noticing, handing water, smiling, walking away) precisely to VO beats and SFX hits.
- **Subtle transitions:** Prefer clean straight cuts on motion or brief warm cross-dissolves (`0.25s–0.4s`) — avoid flashy spinning/zoom transitions that break reverent Islamic tone.
- **Color & lighting continuity:** Match exposure, contrast, and golden-hour warmth subtly across clips so the 5 scenes feel like one film.
- **Aspect ratio integrity:** **Never** stretch low-resolution footage or distort aspect ratio. Use proper proportional scaling + centered crop (`scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920`) or gentle blurred/pillarbox fallback only if explicitly approved.
- **Subtitles (when requested):** Use high-contrast, clean RTL Urdu/English `.ass` subtitles positioned inside the lower-middle safe zone (above YouTube Shorts title/description overlay, clear of faces). Verify Urdu glyph shaping with `libass` and recommend an Urdu font such as *Noto Nastaliq Urdu* or *Noto Naskh Arabic* if default fallback fonts look boxy.
- **Audio balance:** Mix separate stems with voice ducking (`sidechaincompress` or volume envelopes), trim stray noise/clicks, normalize final stereo master with two-pass `loudnorm` to **−14 LUFS / −1.0 dBTP**.
- **Verify zero black frames** and exact duration (~30s) with `ffprobe` / frame checks.

## Default Export Specification

| Parameter | Target Value |
| :--- | :--- |
| Container | MP4 (`.mp4`, `+faststart`) |
| Video Codec | H.264 (`libx264`, High profile, `yuv420p`) |
| Resolution | `1080 × 1920` (9:16 vertical) |
| Frame Rate | `30` FPS constant (`-r 30`) |
| Bitrate / Quality | CRF `18–20` (clean for Shorts re-compression), preset `medium` |
| Audio Codec | AAC-LC (`aac`), `192 kbps`, `48 kHz`, stereo |
| Loudness | `−14 LUFS` integrated, `−1.0 dBTP` true peak |
| Target Duration | ~30 seconds (28–32 s acceptable) |

## Required Deliverable (`editing-plan.md`)

Save to `07-edited-videos/<slug>/editing-plan.md` including:
- Input asset manifest (clips, VO, ambience, SFX, nasheed, fonts, subtitle file)
- Exact timeline table (scene trims, transitions, visual color-match notes, audio cues)
- Copy-pasteable FFmpeg assembly, audio mix, optional subtitle burn, and loudness-check commands
- Missing external asset list & pre-render readiness status
