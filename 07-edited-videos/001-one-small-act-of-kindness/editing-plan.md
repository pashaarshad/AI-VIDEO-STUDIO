# Editing Plan — One Small Act of Kindness

- **Project Slug:** `001-one-small-act-of-kindness`
- **Local Editing Engine:** `ffmpeg 9.1-full_build` + `ffprobe` (both **installed**; `libass`, `drawtext`, `loudnorm`, `sidechaincompress` verified). No extra packages required!
- **Status:** **Ready to execute once external clips & audio stems are supplied.**

---

## Input Asset Manifest (Expected Paths)

| Asset | Expected Path | Current Status |
| :--- | :--- | :--- |
| Scene 01 clip (≥5.5s, 9:16) | `06-generated-clips/001-one-small-act-of-kindness/scene-01.mp4` | **Missing (external AI video tool)** |
| Scene 02 clip (≥6.0s, 9:16) | `06-generated-clips/001-one-small-act-of-kindness/scene-02.mp4` | **Missing (external AI video tool)** |
| Scene 03 clip (≥6.0s, 9:16) | `06-generated-clips/001-one-small-act-of-kindness/scene-03.mp4` | **Missing (external AI video tool)** |
| Scene 04 clip (≥5.5s, 9:16) | `06-generated-clips/001-one-small-act-of-kindness/scene-04.mp4` | **Missing (external AI video tool)** |
| Scene 05 clip (≥7.0s, 9:16) | `06-generated-clips/001-one-small-act-of-kindness/scene-05.mp4` | **Missing (external AI video tool)** |
| Narrator VO stem | `04-voiceovers/001-one-small-act-of-kindness/vo-narrator.wav` | **Missing (`edge-tts` test or human VO)** |
| Tariq dialogue stem | `04-voiceovers/001-one-small-act-of-kindness/vo-char-tariq.wav` | **Missing** |
| Elder dialogue stem | `04-voiceovers/001-one-small-act-of-kindness/vo-char-elder.wav` | **Missing** |
| Ambience & SFX stems | `05-audio-and-sfx/001-one-small-act-of-kindness/*.wav` | **Missing (to source)** |
| Optional Urdu font | *Noto Nastaliq Urdu* or *Noto Naskh Arabic* (`.ttf`) | Recommended for crisp subtitles (`tahoma`/`segoeui`/`arial` already installed as fallback) |
| Optional `.ass` subtitle file | `07-edited-videos/001-one-small-act-of-kindness/subtitles-ur.ass` | Create once exact VO timings are recorded |

---

## Timeline Assembly Table (`30.0s` Master)

| Order | Clip | Trim In–Out | Output Window | Transition In | Color / Grading Note |
| :---: | :--- | :---: | :---: | :--- | :--- |
| 1 | `scene-01.mp4` | `0.00 – 5.50s` | `0.00 – 5.50s` | Brief `0.20s` fade from black? **No — start bright frame 1 for Shorts hook!** | Slight warm contrast baseline |
| 2 | `scene-02.mp4` | `0.00 – 6.00s` | `5.50 – 11.50s` | Hard cut (clean motion match) | Cool shadow midpoint slightly (`−3%` warmth) for subtle struggle feel |
| 3 | `scene-03.mp4` | `0.00 – 6.30s` | `11.50 – 17.50s` | Hard cut | Restore golden rim-light warmth (`+3%` warmth) |
| 4 | `scene-04.mp4` | `0.00 – 5.90s` | `17.20 – 22.80s` | `0.30s` warm cross-dissolve (`xfade=fade`) | Soft glowing highlights, gentle contrast |
| 5 | `scene-05.mp4` | `0.00 – 7.40s` | `22.40 – 30.00s` | `0.40s` warm cross-dissolve (`xfade=fade`) | Serene golden haze; subtle soft darkened vignette behind `25.8–29.8s` end card |

*(Note: If clips are exported at exact `5.5 / 6.0 / 6.0 / 5.5 / 7.0` without extra handles, adjust `xfade` offsets or use clean straight cuts to maintain exact 30.0s duration!)*

---

## Default Output Export Specification

- **File:** `07-edited-videos/001-one-small-act-of-kindness/final-001-one-small-act-of-kindness.mp4`
- **Container:** MP4 (`-movflags +faststart`)
- **Video:** H.264 (`libx264`, `-profile:v high`, `-pix_fmt yuv420p`, `-crf 19`, `-preset medium`)
- **Resolution:** `1080 × 1920` (SAR `1:1`, DAR `9:16` — zero stretching!)
- **Frame Rate:** Constant `30` FPS (`-r 30`)
- **Audio:** AAC-LC `192 kbps`, `48 kHz`, stereo
- **Loudness:** **`−14 LUFS`** integrated, **`−1.0 dBTP`** true peak

---

## Ready-to-Run FFmpeg Reference Commands (Template)

*(Run only AFTER raw clips and audio stems are placed in their folders. Adjust `offset=` values if your clip durations differ from `5.5/6.0/6.3/5.9/7.4`.)*

### Step 1 — Normalize Each Raw Clip to Exact `1080×1920`, `30 FPS`, Zero Stretch
```powershell
$inDir = "06-generated-clips/001-one-small-act-of-kindness"
$tmpDir = "07-edited-videos/001-one-small-act-of-kindness/tmp"
New-Item -ItemType Directory -Force -Path $tmpDir | Out-Null

1..5 | ForEach-Object {
  $n = "{0:D2}" -f $_
  ffmpeg -y -i "$inDir/scene-$n.mp4" -an `
    -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1,fps=30,format=yuv420p" `
    -c:v libx264 -crf 17 -preset medium "$tmpDir/norm-$n.mp4"
}
```

### Step 2 — Assemble Video Timeline with Subtle Transitions (`30.0s` target)
```powershell
# Example using clean 0.30s / 0.40s xfade dissolves (verify clip lengths with ffprobe first!)
ffmpeg -y `
  -i "$tmpDir/norm-01.mp4" `
  -i "$tmpDir/norm-02.mp4" `
  -i "$tmpDir/norm-03.mp4" `
  -i "$tmpDir/norm-04.mp4" `
  -i "$tmpDir/norm-05.mp4" `
  -filter_complex "
    [0:v]trim=0:5.5,setpts=PTS-STARTPTS[v0];
    [1:v]trim=0:6.0,setpts=PTS-STARTPTS[v1];
    [2:v]trim=0:6.3,setpts=PTS-STARTPTS[v2];
    [3:v]trim=0:5.9,setpts=PTS-STARTPTS[v3];
    [4:v]trim=0:7.4,setpts=PTS-STARTPTS[v4];
    [v0][v1]concat=n=2:v=1:a=0[v01];
    [v01][v2]concat=n=2:v=1:a=0[v012];
    [v012][v3]xfade=transition=fade:duration=0.3:offset=17.5[v0123];
    [v0123][v4]xfade=transition=fade:duration=0.4:offset=22.7[vout]
  " `
  -map "[vout]" -r 30 -c:v libx264 -crf 18 -preset medium "$tmpDir/video-assembled.mp4"
```

### Step 3 — Loudness-Normalize Final Audio Mix & Mux Final Short
```powershell
# Once final mixed stereo WAV (mix-master.wav) is balanced per audio-design.md:
ffmpeg -y -i "$tmpDir/video-assembled.mp4" -i "05-audio-and-sfx/001-one-small-act-of-kindness/mix-master.wav" `
  -af "loudnorm=I=-14:TP=-1.0:LRA=11" `
  -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 19 -preset medium -r 30 `
  -c:a aac -b:a 192k -ar 48000 -ac 2 -movflags +faststart -shortest `
  "07-edited-videos/001-one-small-act-of-kindness/final-001-one-small-act-of-kindness.mp4"
```
*(Optional Step 3b: Add `-vf "ass=07-edited-videos/001-one-small-act-of-kindness/subtitles-ur.ass"` when owner approves burned-in Urdu/English subtitles — verify Urdu glyph shaping visually first!)*

### Step 4 — Mandatory Post-Render Checks
Run the `ffprobe`, `blackdetect`, and `ebur128` commands from `.agents/skills/quality-control/SKILL.md` and log exact numbers inside `qa-checklist.md`.
