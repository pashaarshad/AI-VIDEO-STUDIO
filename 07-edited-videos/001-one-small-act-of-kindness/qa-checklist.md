# Quality Control (QA) Checklist — One Small Act of Kindness

- **Project Slug:** `001-one-small-act-of-kindness`
- **QA Stage:** **Pre-Render / Pre-Generation Audit** (media clips, VO audio, and final MP4 do not exist yet — post-render items marked `PENDING`).
- **Reviewer:** Islamic AI Video Studio QA Agent + Project Owner sign-off required before publishing.

---

## 12-Point Quality Inspection

### A. Religious Accuracy & Adab (Critical)

| # | Check | Status | Notes / Verification |
| :---: | :--- | :---: | :--- |
| 1 | **Islamic source accuracy** | `PASS` (Pre-Render) | Verified *Sahih Muslim 2699a*, Book 48 (*Sahih*), exact Arabic clause `وَاللَّهُ فِي عَوْنِ الْعَبْدِ مَا كَانَ الْعَبْدُ فِي عَوْنِ أَخِيهِ`, faithful Urdu/English translations, fictional parable clearly labeled, zero invented prophetic dialogue. Re-check on-screen end-card Arabic/Urdu lettering after rendering! |
| 2 | **Visual & audio adab** | `PASS` (Pre-Render) | Scripts, character sheets, and scene prompts depict zero Prophets, angels, or unseen beings; zero sacred text as background decoration; no music over Quran recitation. **Re-verify** generated clips for accidental pseudo-Arabic wall text. |

### B. Language & Voiceover

| # | Check | Status | Notes / Verification |
| :---: | :--- | :---: | :--- |
| 3 | **Urdu spelling & pronunciation** | `PENDING (Audio/Render)` | Written Urdu script checked in `story-script.md` & `voiceover-script.md`. Verify spoken pronunciation (`قیمتی`, `جزاک اللہ`, `بزرگ`) and RTL letter shaping on burned-in subtitles once created. |
| 4 | **No missing or cut-off dialogue** | `PENDING (Audio/Render)` | Confirm all 7 cues (`N1`, `N2`, `N3`, `T1`, `E1`, `T2`, `N4`) are completely audible with natural start/end breaths. |

### C. Visual Consistency & AI Artifact Inspection

| # | Check | Status | Notes / Verification |
| :---: | :--- | :---: | :--- |
| 5 | **Character consistency across 5 scenes** | `PENDING (Clips)` | Prompts lock all 8 anchors verbatim for Tariq and the Elderly Traveler. Once generated, compare every clip side-by-side against `char-tariq-sheet.png` and `char-elder-sheet.png`. |
| 6 | **Correct scene order (`01` → `05`)** | `PENDING (Render)` | Verify marketplace hook → struggle → help → water/dua → walk away peaceful ending, plus consistent screen direction. |
| 7 | **No unexpected face changes / drift** | `PENDING (Clips)` | Scrub close-ups in Scenes 02, 03, and 04 frame-by-frame. |
| 8 | **No strange hands, cups, or extra limbs** | `PENDING (Clips)` | Pause carefully on: (a) Elder gripping burlap handles (Scene 02), (b) Tariq lifting bag rope (Scene 03), (c) passing terracotta cup & hand near heart (Scene 04). |
| 9 | **No unnatural lip movement** | `PENDING (Clips)` | Check Tariq (`T1`, `T2`) and Elder (`E1`) lip motion matches dialogue calmly without wide cartoon flapping during narrator lines. |
| 10 | **No black frames, watermarks, or dead frames** | `PENDING (Render)` | Run `ffmpeg blackdetect` and visually scrub first/last frames + corners for AI model logos or gibberish wall text. |

### D. Audio & Technical Export Specs

| # | Check | Status | Measurements / Target |
| :---: | :--- | :---: | :--- |
| 11 | **No audio clipping, clear mix balance** | `PENDING (Render)` | Target: **`−14.0 LUFS` integrated**, **`≤ −1.0 dBTP` true peak**. Verify dialogue sits cleanly above ambience/SFX/nasheed. Logged: *I = TBD, TP = TBD*. |
| 12 | **Vertical aspect ratio, FPS, codec & duration** | `PENDING (Render)` | Target: **`1080×1920` (SAR `1:1`, DAR `9:16`)**, **`30 FPS`**, H.264 `yuv420p`, AAC `48 kHz`, **~30.0s (28–32s)**. Logged: *TBD*. |

---

## Overall Verdict

- **Pre-Production Documentation:** **`PASS` (10/10 files ready)**
- **Final Video Publish Gate:** **`HOLD — AWAITING GENERATED MEDIA & POST-RENDER QA`**
- **Next Actions Before Final Publish:**
  1. Owner approves generating character reference images + optional `edge-tts` test voiceover.
  2. Generate raw 9:16 clips (`scene-01`..`05.mp4`) in chosen external AI video tool using approved reference images.
  3. Source licensed ambience/SFX stems (record licenses in `audio-design.md`).
  4. Assemble & normalize locally via `ffmpeg`, optionally install *Noto Nastaliq Urdu* for crisp subtitles.
  5. Complete checks #3–#12 above with exact `ffprobe` & `ebur128` measurements, then copy master MP4 to `09-published/`.
