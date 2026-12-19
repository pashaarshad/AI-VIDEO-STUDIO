---
name: character-and-visual-design
description: Design consistent stylized 3D anime character reference sheets, 9:16 visual storyboards, and self-contained AI video generation prompts. Use at Stages 2 and 3 before generating any image or video clips.
---

# Character and Visual Design Skill

Deliver cohesive, cinema-grade **stylized 3D anime** visuals formatted natively for vertical **9:16 (`1080 × 1920`)** short-form storytelling while preserving strict character consistency and Islamic visual adab.

## Visual Style Pillars

- **Style:** Premium stylized 3D anime animation (soft subsurface skin shading, expressive anime-proportioned eyes, finely woven fabric textures, rich warm global illumination, subtle volumetric dust/sunbeams — polished theatrical CGI feel, never plastic or hyper-photoreal uncanny valley).
- **Format:** Vertical **9:16** (`1080 × 1920` target), 24/30 FPS cinematic motion feel.
- **Cinematography:** Smooth gimbal/dolly moves, gentle rack focus, shallow depth of field, golden-hour warmth, rule-of-thirds vertical framing.
- **Safe zones:** Keep faces, hands, and primary actions inside the center-upper vertical safe zone so YouTube Shorts / Instagram Reels UI (bottom caption bar, right-hand buttons, top status bar) never obscures the subject.
- **Clean frame rule:** **Never** request subtitles, captions, UI badges, logos, or watermarks inside generated images or video frames unless the owner explicitly asks.
- **Adab prohibition:** **Never** depict Prophets, angels, or unseen beings. Never put Quran verses or sacred calligraphy on walls/floors/props as random decoration.

## Character Consistency Protocol

**Golden rule:** *Never assume an image or video generator remembers a previous clip.*

1. **Create character reference sheets FIRST** (before writing or running any video scene generation).
2. Lock every recurring character's **8 permanent visual anchors**:
   1. Age & build / body proportions
   2. Face shape & expression baseline
   3. Skin tone
   4. Hair (style, length, texture, color)
   5. Beard / facial hair (or explicitly clean-shaven/stubble)
   6. Clothing (exact garments, fabric colors, collar, sleeves, footwear)
   7. Signature accessories (e.g., woven bag, watch, cap/kufi, leather satchel, walking cane)
   8. Color palette (primary / secondary / accent hex hints or descriptive swatches)
3. **Save prompts** for turnaround/reference sheets (`front`, `3/4 view`, `side`, `back`, `neutral + gentle smile expression sheet`) on a clean neutral studio background.
4. **Repeat explicit character anchors and environment descriptors** inside **every single scene prompt** verbatim — do not say "same man as Scene 1."
5. **Attach approved reference images** whenever the target AI video generator supports image-to-video, first-frame, or character-reference conditioning.

## Storyboard & Prompt Checklist

- Number scenes sequentially (`Scene 01` to `Scene 05`) matching `story-script.md` timecodes.
- For each scene document:
  - Shot type (wide establishing, medium, close-up, over-the-shoulder)
  - Camera movement (slow push-in, gentle pan, low tracking follow)
  - Subject placement & gaze direction (maintain screen-direction continuity so cuts flow!)
  - Lighting mood & color temperature continuity
  - Exact hand/prop interaction notes (explicitly specify simple, clear hand poses to reduce AI hand glitches)
  - Negative prompt (e.g., `text, subtitles, watermark, logo, extra fingers, deformed hands, distorted face, changing outfit, modern cars, neon signs, jittery camera, flicker, 2D flat sketch, uncanny photorealism`)
- **Output deliverables:**
  - `02-character-references/<slug>/character-reference-prompts.md`
  - `03-storyboards-and-prompts/<slug>/storyboard.md`
  - `03-storyboards-and-prompts/<slug>/video-generation-prompts.md`
