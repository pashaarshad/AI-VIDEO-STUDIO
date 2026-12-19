# Voiceover Script — One Small Act of Kindness

- **Project Slug:** `001-one-small-act-of-kindness`
- **Language:** Natural spoken Urdu (simple, warm, universally understandable)
- **Target Duration:** `30.0s` (leaves generous breathing pauses & zero rushed speech)
- **Voice Status:** Ready for synthesis or human recording — **no audio generated yet** (awaiting owner approval of tool/voice choice).

---

## Voice Casting & Separate Stem Plan

| Stem File | Role | Target Voice Profile | Recommended Tool |
| :--- | :--- | :--- | :--- |
| `vo-narrator.wav` | **Narrator** | Warm, calm, reflective adult male Urdu voice (soft chest warmth, gentle smile, unhurried cadence) | `edge-tts` `ur-PK-AsadNeural` (free, installed) — *rate `-6%`, pitch `-2Hz`* — or human VO / ElevenLabs upgrade |
| `vo-char-tariq.wav` | **Tariq** (young man, 24) | Friendly, polite, sincere younger male voice — slightly lighter/brighter than narrator | Distinct ElevenLabs/human voice or `edge-tts` `ur-PK-AsadNeural` *rate `+0%`, pitch `+6Hz`* (subtle separation) |
| `vo-char-elder.wav` | **Elderly Traveler** (68) | Soft, gentle, slightly raspy warm grandfatherly voice full of gratitude | Human VO (best!) or ElevenLabs elder male voice; if using `edge-tts`, test slower rate `-15%`, pitch `-10Hz` and listen critically before approving |

> **Important Note on `edge-tts`:** Microsoft Edge neural Urdu voices (`ur-PK-AsadNeural` / `ur-PK-UzmaNeural`) are free and already installed via Python `edge-tts 7.3.1`, **but** having 3 distinct natural male ages (narrator, 24yo, 68yo) sounds **much** richer with a human voiceover or ElevenLabs/Azure SSML. Always audition a quick 1-line test first before rendering the full episode!

---

## Timecoded Recording / TTS Script

| Cue | Start – End | Max Dur | Speaker | Urdu Line | Pause After | Emotion / Delivery Direction |
| :---: | :---: | :---: | :--- | :--- | :---: | :--- |
| `N1` | `0.6s – 4.0s` | 3.4s | Narrator | ایک مصروف بازار… سب اپنی جلدی میں تھے۔ | `1.9s` | `[warm, observant, gentle hook]` Soft breath on "بازار…" |
| `N2` | `5.9s – 10.3s` | 4.4s | Narrator | ایک بزرگ بھاری سامان لیے پریشان تھے… مگر سب گزر گئے۔ | `1.5s` | `[empathetic, slightly slower]` Let "پریشان تھے…" pause ~0.4s before "مگر سب گزر گئے" |
| `N3` | `11.8s – 13.0s` | 1.2s | Narrator | ایک نوجوان رکا۔ | `0.2s` | `[soft shift, hopeful]` Crisp quiet anticipation |
| `T1` | `13.2s – 15.6s` | 2.4s | Tariq | بابا، مجھے دیں… میں اٹھا لیتا ہوں۔ | `3.2s` | `[respectful, warm, natural]` Polite slight warmth — never loud |
| `E1` | `18.8s – 20.9s` | 2.1s | Elder | جزاک اللہ، بیٹا… اللہ خوش رکھے۔ | `0.3s` | `[tender gratitude, soft smile in voice]` Gentle tremor of relief |
| `T2` | `21.2s – 22.4s` | 1.2s | Tariq | آمین۔ | `1.0s` | `[humble, peaceful, quiet nod]` Single heartfelt word, calm exhale |
| `N4` | `23.4s – 29.1s` | 5.7s | Narrator | کوئی نہ دیکھے، تب بھی نیکی قیمتی ہے۔ اللہ بندے کی مدد میں رہتا ہے، جب تک وہ اپنے بھائی کی مدد کرے۔ | `0.9s` | `[deeply calm, lingering, sincere]` Clear gentle break (`0.5s`) after "قیمتی ہے۔" before delivering the hadith meaning |

---

## Pronunciation & Reading Guide (Tricky Words Check)

| Urdu Word | Roman Guide | Careful Pronunciation Note |
| :--- | :--- | :--- |
| بازار | *baa-zaar* | Crisp **ز** (`z`), slightly elongated first *aa* |
| بزرگ | *bu-zurg* | Soft rounded *u*, clear **ز** (`z`), crisp *rg* |
| پریشان | *pa-re-shaan* | Light *a* on first syllable, clean *sh* |
| نوجوان | *nau-ja-waan* | Natural *au* diphthong, never rushed |
| جزاک اللہ | *ja-zaa-kal-laah* | Clear Arabic **ز** and respectful heavy **ل** in *Allah* |
| آمین | *aa-meen* | Elongated calm *aa* and gentle *meen* |
| قیمتی | *qeem-tee* | Authentic soft uvular **ق** (`q`), not harsh `k` |
| مدد | *ma-dad* | Short crisp syllables; repeat naturally with warmth |

---

## Recording & Export Specifications

- Export each stem clean & **dry** (no baked-in reverb or music!) as **48 kHz / 24-bit mono WAV**.
- Leave **0.5s** of room silence before/after each line for clean crossfades.
- Target peak while recording: **−12 dBFS to −6 dBFS** (plenty of headroom, zero clipping).
- Save stems in: `04-voiceovers/001-one-small-act-of-kindness/`:
  - `vo-narrator.wav`
  - `vo-char-tariq.wav`
  - `vo-char-elder.wav`
- *(Tip: If testing free `edge-tts` after owner approval, run a short verification command to list exact Urdu voices first — never guess flags.)*

## Reference Verification Note

- Cue `N4` faithfully conveys **Sahih Muslim 2699a** (*"وَاللَّهُ فِي عَوْنِ الْعَبْدِ مَا كَانَ الْعَبْدُ فِي عَوْنِ أَخِيهِ"*). See [research-notes.md](../../00-research/001-one-small-act-of-kindness/research-notes.md).
