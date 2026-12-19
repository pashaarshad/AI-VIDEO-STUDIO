# TOOL INVENTORY — Islamic AI Video Studio

Environment audit performed locally on **2026-12-19** (Windows, workspace `d:\AI_Vedio_for_YT`). No API keys or secrets were read or printed; only environment variable **names** matching API/media patterns were checked (none found).

---

## A. AI Video Generation

| Tool | Purpose | Installed? | Cost / Access | API Key Required? | Integration Status | Next Action Required |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Runway / Kling / Google Veo / Luma / Hailuo / Pika | Stylized 3D anime 9:16 video clips (`scene-01`..`05.mp4`) | No (external cloud services) | Paid / limited free tiers (not configured) | Yes (provider-specific) or web UI | Not connected | Choose preferred generator, generate via web UI using prompts in `03-storyboards-and-prompts/`, or provide approved API key in `.env`. |
| Local `diffusers` (Stable Video / Wan / CogVideo etc.) | Local open-weights video generation | Not installed | Free weights, heavy GPU needed | No | Not viable on current hardware (`torch 2.12.1+cpu`, CUDA `False`) | Do **not** install locally without a dedicated NVIDIA GPU; use cloud video generation. |

## B. Image Generation (Character Reference Sheets & Thumbnails)

| Tool | Purpose | Installed? | Cost / Access | API Key Required? | Integration Status | Next Action Required |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Built-in Antigravity `image-generator` subagent | Character reference sheets, style frames, thumbnails | Available in agent harness | Built-in workspace tool (check quota/policy) | No user key needed | Ready on owner approval | Owner approve whether to generate character refs (`tariq`, `elder`) and thumbnail right here. |
| External Imagen / Midjourney / Flux / Leonardo | High-control character turnaround sheets | No (external) | Paid / free tiers (unverified locally) | Yes or web UI | Not connected | Optional alternative if higher consistency/style control is preferred. |

## C. Urdu Text-to-Speech (TTS)

| Tool | Purpose | Installed? | Cost / Access | API Key Required? | Integration Status | Next Action Required |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `edge-tts` (`7.3.1`, Python) | Free Microsoft Edge neural TTS (typically supports Urdu voices such as `ur-PK-AsadNeural` & `ur-PK-UzmaNeural`) | **INSTALLED** (`C:\Program Files\Python313\python.exe`) | Free unofficial endpoint (requires internet; subject to service changes) | No | Ready to test (not yet run) | Owner approve test synthesis for `001-one-small-act-of-kindness` so we verify Urdu voice list & naturalness. |
| `elevenlabs` (Python SDK / API) | Expressive multilingual/Urdu voiceover & consistent voice cloning | Not installed | Paid (limited free tier) | Yes (`ELEVENLABS_API_KEY`) | Not connected | Recommended upgrade option if `edge-tts` feels less emotional; ask owner before configuring. |
| Azure AI Speech (`azure.cognitiveservices.speech`) | Official Neural Urdu TTS with fine SSML pauses/prosody | Not installed | Paid (free monthly tier on Azure) | Yes (`AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`) | Not connected | Optional production upgrade with SLA and SSML control. |
| `gtts` / `pyttsx3` | Basic fallback TTS | Not installed | Free | No | Not recommended | Skip; `edge-tts` produces far more natural Urdu speech. |
| `piper` / `espeak-ng` | Offline TTS | Not installed | Free | No | Not installed | Skip unless offline-only operation is required. |
| Human Voiceover Recording | Most authentic, emotional Urdu storytelling | User microphone / DAW | Free (own voice) or paid talent | No | Ready anytime | Optional highest-quality path; drop clean `.wav` stems into `04-voiceovers/<slug>/`. |

## D. Audio Generation & Editing

| Tool | Purpose | Installed? | Cost / Access | API Key Required? | Integration Status | Next Action Required |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ffmpeg` (`9.1-full_build` gyan.dev) | Mixing, EQ, ducking (`sidechaincompress`), EBU R128 loudness (`loudnorm`), AAC encoding | **INSTALLED** (`C:\Users\Admin\AppData\Local\Microsoft\WinGet\Links\ffmpeg.exe`) | Free / open source | No | Ready | Ready to mix voice + ambience + SFX + nasheed stems once audio files exist. |
| `librosa` (`1.0.0`), `soundfile` (`0.13.1`), `scipy`, `numpy` | Audio analysis, silence detection, peak/RMS checks, WAV processing | **INSTALLED** | Free / open source | No | Ready | Use for QA checks (clipping, duration, silence trims). |
| `pydub` / `sox` | Convenience audio wrappers | Not installed | Free / open source | No | Not needed | Skip — `ffmpeg` + `soundfile` cover every required audio operation. |
| Royalty-free SFX / Ambience / Vocal Nasheed libraries | Marketplace ambience, footsteps, water pour, soft nasheed bed | External (none local yet) | Free (e.g., Pixabay, Freesound CC0, YouTube Audio Library — verify each license!) or paid | Varies | Not connected | Source properly licensed stems and save license notes into `05-audio-and-sfx/`. |

## E. Video Editing & Assembly

| Tool | Purpose | Installed? | Cost / Access | API Key Required? | Integration Status | Next Action Required |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ffmpeg` & `ffprobe` (`9.1-full_build`) | Full timeline concat, scale/crop 1080×1920, color tweaks, transitions, H.264/AAC export, stream QA | **INSTALLED** | Free / open source | No | Ready | Primary editing & export engine (already has `libass`, `drawtext`, `loudnorm`, `sidechaincompress`). |
| `ffmpeg-python` (`0.2.0`), `imageio-ffmpeg` | Python wrapper for FFmpeg automation | **INSTALLED** | Free / open source | No | Ready | Ready for reusable editing scripts. |
| `opencv-python` (`4.12.0.88`), `pillow` (`12.1.0`) | Frame inspection (black-frame QA, aspect check, thumbnail compositing, contact sheets) | **INSTALLED** | Free / open source | No | Ready | Ready for automated visual QA checks & thumbnail layouts. |
| `moviepy` | Python video editing library | Not installed | Free / open source | No | Not needed | Do **not** install unnecessarily — native `ffmpeg` is faster, cleaner, and has zero dependency bloat. |
| `magick` (ImageMagick) / `blender` | Graphics / 3D | Not installed | Free | No | Not needed | Skip unless custom 3D scenes are required later. |

## F. Subtitle Generation & Urdu Typography

| Tool | Purpose | Installed? | Cost / Access | API Key Required? | Integration Status | Next Action Required |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `openai-whisper` (`20250625`) | Automatic transcription & word/segment timestamps (runs locally on CPU) | **INSTALLED** (CPU-only PyTorch `2.12.1+cpu`) | Free / open source | No | Ready (slower on CPU; `small`/`base` models best) | Can auto-time Urdu captions from VO audio stems; verify Urdu spelling manually afterward. |
| `ffmpeg` `subtitles` / `ass` filter (`libass`) | Hard-burning `.ass` / `.srt` subtitles onto 9:16 video | **INSTALLED** | Free / open source | No | Ready | Test RTL Arabic/Urdu shaping before finalizing burned-in captions. |
| `faster-whisper` / `srt` / `webvtt` / `arabic_reshaper` / `bidi` | Faster Whisper / SRT helpers / Pillow RTL shaping | Not installed | Free / open source | No | Optional | Only install `arabic_reshaper` + `python-bidi` if drawing Urdu text directly via Pillow thumbnails. |
| Dedicated Urdu/Arabic Fonts (e.g., *Noto Nastaliq Urdu*, *Jameel Noori Nastaleeq*, *Amiri*) | Crisp, authentic Nastaliq/Naskh subtitles & thumbnails | To verify (standard `arial`, `segoeui`, `calibri` confirmed; Nastaliq/Noto not matched yet) | Free (Google Fonts OFL for Noto/Amiri) | No | Recommended addition | Download/install **Noto Nastaliq Urdu** or **Noto Naskh Arabic** before burning Urdu subtitles. |

## G. Installed General SDKs & Local Runtimes (No Keys Configured)

- **Python:** `3.13.7` (`C:\Program Files\Python313\python.exe`) — `openai` `2.16.0`, `google-generativeai` `0.8.6`, `boto3`, `requests`, `python-dotenv` are installed, but **no API keys** are present in environment variables.
- **Node.js / npm / npx:** Installed (available if Remotion or web tooling is ever desired later).
- **Ollama:** Installed locally (optional local LLM helper; not required for media pipeline).
- **Git:** Installed (`d:\AI_Vedio_for_YT` is not yet initialized as a Git repo).

> **Note on API Hygiene:** If you later connect any paid API, store keys only in `d:\AI_Vedio_for_YT\.env` (never in Markdown, scripts, or chat logs). Always test free/local tools first before approving paid usage.
