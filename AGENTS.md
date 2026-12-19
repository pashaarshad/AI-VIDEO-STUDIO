# AGENTS.md — Islamic AI Video Studio Permanent Rules

These rules apply to every agent, skill, script, and production in this workspace (`d:\AI_Vedio_for_YT`).

## 1. Highest Priority: Islamic Accuracy & Adab
- **Religious accuracy overrides aesthetics, virality, and speed.**
- Verify every Quran ayah (Surah:Ayah, exact Arabic, faithful translation) and every hadith (collection, book, number, grading) before drafting a script.
- Clearly distinguish **Sahih**, **Hasan**, **Da'if**, and disputed narrations. Prefer the Quran and authentic (*Sahih*) hadith collections (e.g., Sahih al-Bukhari, Sahih Muslim).
- **Never** invent a hadith, dua, Arabic quotation, prophetic dialogue, or religious ruling.
- **Never** present unverified inspirational stories as confirmed historical events. Fictional contemporary parables are permitted only when clearly treated as illustrative stories and never attributed to the Prophet ﷺ, Companions, or history.
- Keep Arabic quotations exact (with accurate diacritics where used) and preserve intended meaning in Urdu and English translations.
- Save source citations in a dedicated `research-notes.md` per project. Flag any uncertainty to the project owner **before** using the material.
- **Strict Visual Prohibition:** Never depict Prophets, angels, Allah, or any unseen (*ghayb*) beings.
- **Sacred Text Rule:** Never use Quran verses, hadith text, or the names of Allah as decorative background textures, floor patterns, or casual overlays.

## 2. Story, Language & Format Defaults
- **Target format:** Vertical 9:16, `1080 × 1920`, 30 FPS, MP4 (H.264 video + AAC audio).
- **Default duration:** ~30 seconds (~5 scenes × 6 seconds, adjusted naturally to fit dialogue and pacing).
- **Default narration language:** Natural, warm, conversational **Urdu** using simple vocabulary understood by a broad global Muslim audience. Avoid unnecessarily dense Arabic, Persian, or literary Urdu terms.
- **Metadata language:** English YouTube description and global SEO discoverability alongside clear Urdu storytelling.
- Every video must deliver: (1) powerful opening hook, (2) relatable situation, (3) emotional development, (4) clear Islamic lesson, (5) memorable closing line.
- Never force a Quran/hadith quote where it does not fit naturally.

## 3. Visual & Character Consistency Rules
- Default style: **Premium stylized 3D anime animation** with cinematic lighting, detailed environments, natural expressions, realistic motion, and smooth camera work.
- Always create a character reference sheet **before** generating scene prompts or clips.
- Repeat explicit appearance descriptors (face shape, skin tone, hair, beard, clothing, age, proportions, accessories) and environment details inside **every** scene prompt. Never assume a model remembers prior generations.
- Pass reference images whenever the target generator supports image/character conditioning.
- Do **not** bake subtitles, logos, or watermarks inside generated video frames unless explicitly requested.

## 4. Audio & Music Etiquette
- Separate voice tracks: Narrator, Character Dialogue, Ambience, SFX, and optional Music/Vocal Nasheed.
- Speech intelligibility always wins: duck background beds well below dialogue, prevent clipping (true peak ≤ −1 dBTP), and use silence purposefully for emotional weight.
- **Never** place background music over Quran recitation.
- Only use original, royalty-free/properly licensed, or user-provided audio. Never use copyrighted music without permission.

## 5. Production Integrity, Security & Approval Gates
- Never fabricate API keys, endpoints, test results, tool availability, or successful generations.
- Keep secrets strictly in a local `.env` file (excluded from Git via `.gitignore`). Never print or write secret values into project files or logs.
- **Ask the project owner before:**
  - Installing paid packages or configuring paid APIs / subscriptions.
  - Spending credits on external image, video, or TTS generators.
  - Uploading personal assets to third-party services.
  - Running destructive commands or overwriting finalized renders.
- Do not silently skip unavailable steps: clearly report what is done, what is ready to run, what requires an external tool, and what awaits owner approval.
- Keep all deliverables tracked in `ASSET_TRACKER.md` and tool status updated in `TOOL_INVENTORY.md`.
- Every video must pass the `quality-control` skill checklist (`qa-checklist.md`) before moving to `09-published/`.

## 6. Project Skills Registry
Load the relevant skill under `.agents/skills/` before working on a stage:
- `islamic-research` — Source verification, authenticity grading, adab rules.
- `story-writing` — 30-second Urdu script architecture & scene breakdown.
- `character-and-visual-design` — 3D anime character sheets, storyboards & prompts.
- `voiceover-and-audio` — Urdu TTS direction, audio stems, SFX & mixing rules.
- `video-editing` — Local FFmpeg/Python assembly, subtitles, loudness & export.
- `youtube-seo` — Titles, English descriptions, tags, Reels captions & thumbnails.
- `quality-control` — Pre-publish accuracy, visual, audio & technical QA.
