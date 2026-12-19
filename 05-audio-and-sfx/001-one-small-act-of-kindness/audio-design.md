# Audio Design Plan — One Small Act of Kindness

- **Project Slug:** `001-one-small-act-of-kindness`
- **Philosophy:** **Voice clarity + real-world warmth + purposeful silence.** Let the marketplace feel alive, let the alcove feel peaceful, and let the final hadith land softly with space around every word.
- **Music Choice (Recommended):** **Vocal-only subtle *a cappella* hum OR pure natural ambience with zero music.** *(No copyrighted tracks, no heavy instruments, and zero music over Quran recitation — this video contains hadith meaning, not Quran recitation, yet keeping a serene vocal hum or clean ambient bed respects the timeless reverent tone best.)*

---

## Separate Audio Stem Manifest

| Stem Filename | Layer | Target Role | Target Mix Level (relative) | License Status |
| :--- | :--- | :--- | :--- | :--- |
| `vo-narrator.wav` | Voiceover | Main Urdu storyteller (dry, centered mono) | Primary anchor (`~−16 to −14 LUFS` active) | To generate / record |
| `vo-char-tariq.wav` | Dialogue | Tariq lines (`T1`, `T2`) + subtle warm outdoor slap EQ | Primary anchor (match narrator loudness) | To generate / record |
| `vo-char-elder.wav` | Dialogue | Elder line (`E1`) + gentle alcove body warmth | Primary anchor (match narrator loudness) | To generate / record |
| `amb-souq-bed.wav` | Ambience | Distant gentle traditional market murmur, soft breeze, subtle distant birds | `−26 to −22 dB` under voice (sweeps slightly higher only during quiet gaps) | **To source** (CC0 / Pixabay / YouTube Audio Library — log license below) |
| `amb-alley-calm.wav` | Ambience | Warm soft afternoon breeze + faint distant courtyard birds (Scenes 4–5) | `−28 to −24 dB` under voice | **To source** |
| `sfx-footsteps.wav` | SFX / Foley | Soft leather-sandal footsteps on cobblestone | `−20 to −16 dB` | **To source** |
| `sfx-burlap-shift.wav` | SFX / Foley | Heavy woven burlap sack rustle & dull grounded thud | `−18 to −14 dB` | **To source** |
| `sfx-water-cup.wav` | SFX / Foley | Light clay/terracotta cup touch + subtle cool water pour hint | `−18 to −15 dB` | **To source** |
| `bed-nasheed-hum.wav` *(optional)* | Optional Bed | Ultra-soft wordless *a cappella* vocal pad (original/licensed only) — **OR omit completely** | `−28 to −24 dB` ducked via sidechain under VO | **Optional — owner choice** |

---

## Timecoded Audio & Silence Cue Sheet (`0.0s – 30.0s`)

| Timecode | Scene | Ambience | SFX Hits | Voice / Dialogue | Optional Bed / Silence Note |
| :---: | :---: | :--- | :--- | :--- | :--- |
| `0.0–0.6s` | 01 | `amb-souq-bed` fades up smoothly (`0.4s` fade-in) | Subtle cobblestone footsteps | *(Visual hook silence — breathes!)* | Clean ambient opening draws viewer in |
| `0.6–4.0s` | 01 | `amb-souq-bed` ducks `-4 dB` softly | Soft footsteps continue under | `N1`: *"ایک مصروف بازار…"* | Warm & natural |
| `4.0–5.9s` | 01→02 | `amb-souq-bed` rises `+2 dB` briefly on cut | Faint brisk cloth swoosh of passing shopper (`5.3s`) | *(1.9s breathing pause)* | Creates crisp contrast entering Scene 2 |
| `5.9–10.3s` | 02 | `amb-souq-bed` softly low-passed (`3.5 kHz`) for subtle emotional isolation | `6.8s`: soft heavy burlap shift · `9.1s`: faint tired sigh hint (subtle!) | `N2`: *"ایک بزرگ بھاری سامان…"* | Keep crowd slightly muffled under voice |
| `10.3–11.8s` | 02→03 | Crowd begins clearing slightly | `11.6s`: leather-sandal footsteps slow to a stop | *(1.5s emotional gap)* | Attention snaps onto Tariq |
| `11.8–15.6s` | 03 | Warm natural `amb-souq-bed` returns low | `14.1s`: firm gentle hemp/burlap lift sound | `N3`: *"ایک نوجوان رکا"* → `T1`: *"بابا، مجھے دیں…"* | Subtle warm *a cappella* hum (if used) gently enters at `13.5s` |
| `15.6–18.8s` | 03→04 | Smooth crossfade into quieter `amb-alley-calm` (`17.2–18.0s`) | `17.9s`: soft terracotta cup placement / faint cool water pour | *(**Intentional 3.2s emotional stillness** before gratitude)* | Heartbeat pause — lets the kindness breathe! |
| `18.8–22.4s` | 04 | `amb-alley-calm` very whisper-quiet (`−28 dB`) | None (pure sincerity!) | `E1`: *"جزاک اللہ، بیٹا…"* → `T2`: *"آمین"* | **Keep vocal bed silent or whisper-soft** during *dua* |
| `22.4–23.4s` | 04→05 | Gentle breeze subtly warms up | Soft leather sandals resuming calm unhurried pace | *(1.0s peaceful silence beat)* | Emotional release before final hadith |
| `23.4–29.1s` | 05 | `amb-alley-calm` very gentle underneath | Faint footsteps fade away by `27.0s` | `N4`: *"کوئی نہ دیکھے…"* | Softest warm vocal hum swells gently `+2 dB` **after** `29.1s` |
| `29.1–30.0s` | 05 | Smooth `0.9s` fade-out to clean quiet tail | None | *(Hold warmth)* | Fade smoothly to `−inf` by `30.0s` (zero abrupt cut/click!) |

---

## Processing & Mastering Targets

- **High-pass filter on voices:** `80 Hz` (removes mic rumble/plosive mud).
- **Gentle voice compression:** Soft `2.5:1` ratio, smooth attack/release for even mobile-speaker intelligibility.
- **Sidechain ducking:** Use `ffmpeg sidechaincompress` (or gentle volume automation) so ambience/optional hum dips smoothly whenever Narrator/Tariq/Elder speak.
- **Final Master Targets (YouTube Shorts & Instagram Reels):**
  - Integrated loudness: **`−14.0 LUFS`** (±0.5 LU)
  - True peak ceiling: **`≤ −1.0 dBTP`**
  - Sample rate: **`48 kHz` stereo AAC `192 kbps`**

## Audio Licensing Log (Fill Before Publishing)

| File | Source / Creator | License Type (CC0 / Pixabay / Original / Paid) | Attribution Required? | Verified? |
| :--- | :--- | :--- | :---: | :---: |
| `amb-souq-bed.wav` | *(pending sourcing)* | — | — | [ ] |
| `amb-alley-calm.wav` | *(pending sourcing)* | — | — | [ ] |
| `sfx-footsteps.wav` | *(pending sourcing)* | — | — | [ ] |
| `sfx-burlap-shift.wav` | *(pending sourcing)* | — | — | [ ] |
| `sfx-water-cup.wav` | *(pending sourcing)* | — | — | [ ] |
| `bed-nasheed-hum.wav` *(optional)* | *(pending owner choice)* | — | — | [ ] |
