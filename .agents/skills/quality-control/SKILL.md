---
name: quality-control
description: Execute pre-render and post-render quality assurance across Islamic accuracy, Urdu language, visual consistency, AI artifacts, audio quality, and export specs before approving any video for publishing. Use at Stage 9.
---

# Quality Control (QA) Skill

Nothing moves to `09-published/` until every applicable check below passes and a written QA report is saved in `07-edited-videos/<slug>/qa-checklist.md`.

## Gate Rules

- **PASS:** Ready for owner sign-off and publishing.
- **HOLD / FIX REQUIRED:** Minor defect (typo, pacing tweak, slight level mismatch) — fix and re-verify before publish.
- **FAIL / BLOCK:** Any critical failure (inaccurate religious reference, forbidden depiction, distorted face/hands, missing dialogue, clipping, broken aspect ratio, black frames) — do **not** publish until regenerated/resolved.

## Mandatory 12-Point Inspection Checklist

### A. Religious Accuracy & Adab (Critical)
1. **Islamic source accuracy:** Quran/hadith reference, numbering, exact Arabic text, and grading match `research-notes.md`. Translations preserve true meaning. No invented quotes or prophetic dialogue.
2. **Visual & audio adab:** Zero depictions of Prophets, angels, or unseen beings. No sacred text as decorative background. No music over Quran recitation.

### B. Language & Voiceover
3. **Urdu spelling & pronunciation:** Check every subtitle word and on-screen Urdu line for spelling/diacritic accuracy and natural RTL shaping (no disconnected or reversed letters!). Listen to VO for accurate pronunciation, tone, and zero robotic glitches.
4. **No missing or cut-off dialogue:** Every line from `voiceover-script.md` is fully audible with clean start/end breaths and matches the scene action.

### C. Visual Consistency & AI Artifact Check
5. **Character consistency:** Face shape, skin tone, hair, beard, clothing, age, proportions, and accessories stay consistent across all 5 scenes against `02-character-references/`.
6. **Correct scene order & story flow:** Clips follow `storyboard.md` order (`01` → `05`), screen direction makes sense, and no scene repeats accidentally.
7. **No unexpected face changes:** Inspect close-ups and transitions frame-by-frame for identity drift or morphing.
8. **No strange hands or extra limbs:** Pause on key hand/prop shots (carrying bags, passing water, raised hands in *dua*) — verify natural finger count, wrists, arms, and prop stability.
9. **No unnatural lip movement:** Check speaking shots for distracting floating mouths, out-of-sync jaw flapping, or talking while narrator speaks.
10. **No black frames, watermarks, or dead frames:** Verify with `ffprobe` / `ffmpeg` `blackdetect` and visual scrubbing. Confirm no stray AI logos, baked-in gibberish text, or frozen tail frames.

### D. Audio & Technical Export Specs
11. **No audio clipping or harsh noise:** Verify loudness (`ebur128` / `loudnorm` measurement): integrated around **−14 LUFS**, true peak **≤ −1.0 dBTP**, dialogue clearly louder than ambience/SFX/nasheed. Check for pops, hiss, or sudden volume jumps.
12. **Correct vertical aspect ratio & duration:** `ffprobe` confirms `1080×1920` (SAR `1:1`, DAR `9:16`), constant `30 FPS`, H.264 (`yuv420p`), AAC `48 kHz`, zero stretching/distortion, duration ~30 seconds (28–32s).

## Quick Verification Commands (Run When Final MP4 Exists)

```powershell
# 1. Inspect stream specs, resolution, FPS, codec, duration
ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_type,codec_name,width,height,sample_aspect_ratio,display_aspect_ratio,r_frame_rate,pix_fmt,sample_rate,channels -of default=noprint_wrappers=1 "final.mp4"

# 2. Detect black frames
ffmpeg -i "final.mp4" -vf "blackdetect=d=0.05:pix_th=0.05" -an -f null -

# 3. Measure loudness & true peak (EBU R128)
ffmpeg -i "final.mp4" -af "ebur128=peak=true" -f null -
```

## Deliverable Format (`qa-checklist.md`)

Always mark items clearly as `PASS`, `FAIL`, `PENDING (Pre-Render)`, or `N/A`, record exact measurements (duration, resolution, LUFS, peak dBTP), list concrete fix actions for any defect, and end with an explicit overall verdict awaiting owner approval.
