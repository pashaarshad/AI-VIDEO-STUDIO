---
name: voiceover-and-audio
description: Direct natural Urdu voiceovers, separate audio stems, plan ambience/SFX/nasheed sound design, and recommend free or paid TTS options safely. Use at Stages 4 and 5.
---

# Voiceover and Audio Skill

Sound creates half the emotion of an Islamic short film. Every word must be effortless to understand, warmly delivered, and free from technical defects.

## Urdu Voiceover Direction Rules

- **Natural spoken tone:** Warm, sincere, reflective — never theatrical shouting, news-anchor stiffness, or robotic flat monotone.
- **Clear pronunciation:** Preserve crisp Urdu consonants (ق، خ، غ، ز، ض، ط) and natural vowel flow. Spell tricky words clearly with diacritics/hints in the VO script if using TTS.
- **Consistent identity:** Use **one locked narrator voice** across the full video (and ideally across the channel series). Keep distinct voice profiles for any character dialogue.
- **Pacing & pauses:** Insert deliberate micro-pauses (`0.3s–0.8s`) around emotional turns and before the closing Islamic reminder. Every line must comfortably finish inside its assigned scene window without speed-up distortion.
- **Emotion mapping:** Specify tone cue per line (e.g., `[gentle, reflective]`, `[empathetic, softer]`, `[warm gratitude]`, `[peaceful, resolute]`).

## Mandatory Stem Separation

Always keep these five layers on **separate files/tracks** until final mixdown:

1. **Narrator (`vo-narrator.wav`)** — Dry, centered mono (48 kHz, 24-bit preferred).
2. **Character Dialogue (`vo-char-<name>.wav`)** — Separate per speaker for clean EQ/reverb matching the space.
3. **Background Ambience (`amb-*.wav`)** — Subtle environmental bed (marketplace murmur, breeze, birds) at low level.
4. **Sound Effects / Foley (`sfx-*.wav`)** — Synced physical details (footsteps, shifting cloth sacks, water pouring, cup placed).
5. **Optional Music / Vocal Nasheed (`bed-*.wav`)** — **Only** gentle, licensed, original, or vocal-only *a cappella* nasheed — or complete silence when silence hits harder emotionally.

## Mixing & Religious Audio Etiquette

- **Dialogue intelligibility first:** Keep ambience around **−24 to −30 LUFS** relative to mix (or ~18–22 dB under voice peaks), subtle SFX ~−18 to −12 dB beneath speech transients, optional nasheed bed ~−22 to −26 dB under narration using gentle sidechain ducking (`ffmpeg sidechaincompress`).
- **Final target loudness:** **−14 LUFS integrated** (YouTube Shorts / Reels sweet spot), **True Peak ≤ −1.0 dBTP**. Zero clipping or distortion.
- **Purposeful silence:** Let a soft pause breathe before the final lesson or after a heartfelt *dua*.
- **Quran recitation rule:** **NEVER** place background music or melodic beds underneath Quran recitation.
- **Licensing rule:** Only use original, CC0/royalty-free (verified license saved in `05-audio-and-sfx/`), or owner-provided audio. Never use copyrighted music without explicit permission.

## TTS & Audio Tool Policy (Check `TOOL_INVENTORY.md`)

- **Free / installed first:** `edge-tts` (`7.3.1`, Python) is already installed locally and typically offers free Urdu neural voices (e.g., `ur-PK-AsadNeural`, `ur-PK-UzmaNeural`). Always verify voices and get owner go-ahead before synthesizing batches.
- **Paid upgrade recommendations (ask owner BEFORE configuring or subscribing):**
  - *ElevenLabs* — strongest emotional Urdu/multilingual inflection and voice cloning (API key required).
  - *Azure AI Speech* — official SSML prosody/pause control with SLA (key + region required).
  - *Human Urdu voiceover* — highest authenticity and trust for flagship series.
- Never purchase subscriptions, install paid SDKs, or configure API keys without explicit owner permission.

## Required Deliverables

- `04-voiceovers/<slug>/voiceover-script.md` (locked timing table, Urdu script, pronunciation tips, TTS/human recording settings, exact pause cues)
- `05-audio-and-sfx/<slug>/audio-design.md` (stem list, timecoded ambience/SFX cue sheet, target dB/LUFS levels, silence windows, license tracking table)
