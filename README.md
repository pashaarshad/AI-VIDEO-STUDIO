# Islamic AI Video Studio

A reusable, organized production workspace for creating **30-second stylized 3D anime Islamic short videos** (YouTube Shorts & Instagram Reels) with verified religious sources, natural spoken Urdu narration, consistent character design, clean audio, and full QA.

## Quick Start

1. **Read the core docs:**
   - [AGENTS.md](AGENTS.md) — Non-negotiable religious, visual, audio, and security rules.
   - [PRODUCTION_WORKFLOW.md](PRODUCTION_WORKFLOW.md) — End-to-end 10-stage pipeline from idea to published Short.
   - [TOOL_INVENTORY.md](TOOL_INVENTORY.md) — Exact tools currently installed on this PC vs. external tools needed.
   - [ASSET_TRACKER.md](ASSET_TRACKER.md) — Status board for every video project and deliverable.
2. **Start with a verified topic:** Use the `islamic-research` skill to verify Quran/hadith references before writing a single line of dialogue.
3. **Follow the pipeline per project:** Create a numbered folder slug (e.g., `001-one-small-act-of-kindness`) inside each stage directory `00-research/` through `08-thumbnails-and-metadata/`.
4. **Move only QA-passed exports** into `09-published/`.

## Folder Structure

| Folder | Purpose |
| :--- | :--- |
| `00-research/` | Verified Quran/hadith research notes, gradings, and source links |
| `01-ideas-and-scripts/` | Story concepts, full Urdu scripts, hooks, timings, and on-screen text |
| `02-character-references/` | Character bible prompts and approved turnaround/reference images |
| `03-storyboards-and-prompts/` | Visual storyboards and self-contained AI video generation prompts |
| `04-voiceovers/` | Urdu voiceover scripts, pronunciation notes, and recorded/TTS audio stems |
| `05-audio-and-sfx/` | Audio design plans, ambience, foley/SFX, and licensed nasheed/background beds |
| `06-generated-clips/` | Raw generated video clips (`scene-01.mp4` ... `scene-05.mp4`) |
| `07-edited-videos/` | Editing plans, subtitle files, QA checklists, work-in-progress & final renders |
| `08-thumbnails-and-metadata/` | Thumbnail concepts, YouTube Shorts titles/descriptions/tags & Reels captions |
| `09-published/` | Final approved, uploaded videos archived for reference |
| `.agents/skills/` | Seven project-specific Agent Skills governing each production discipline |

## Active Project: `001-one-small-act-of-kindness`

All pre-production deliverables (research, Urdu script, character reference prompts, storyboard, video prompts, voiceover script, audio design, editing plan, SEO metadata, and QA checklist) are ready for review and media generation. See [ASSET_TRACKER.md](ASSET_TRACKER.md) for direct links.

## Secrets & API Keys

Copy `.env.example` to `.env` only when you approve an external API. `.env` is excluded from Git in `.gitignore` so keys are never exposed.
