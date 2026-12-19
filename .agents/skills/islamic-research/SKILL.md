---
name: islamic-research
description: Verify Quran verses, hadith authenticity, Arabic quotations, Urdu/English translations, and Islamic visual adab rules before scripting any video. Use at Stage 0 of every production or whenever a religious claim, quote, dua, or ruling is referenced.
---

# Islamic Research Skill

Religious accuracy is the **highest priority** of the Islamic AI Video Studio. Speed, aesthetics, and storytelling convenience never override verified sources.

## Core Principles

1. **Primary sources first:** Prioritize the Noble Quran and authentic (*Sahih*) hadith collections — especially Sahih al-Bukhari and Sahih Muslim — plus established scholarly gradings for the Sunan collections (Abu Dawud, Tirmidhi, Nasa'i, Ibn Majah) and Riyadh as-Salihin / Nawawi's Forty Hadith.
2. **Explicit authenticity grading:** Always label every hadith as one of:
   - **Sahih** (authentic)
   - **Hasan** (good / reliable)
   - **Da'if** (weak — do not use as primary proof; notify owner first)
   - **Disputed / Unverified** (do **not** use until clarified and approved by the project owner)
3. **Zero fabrication:** Never invent a hadith, dua, ayah, Arabic quote, chain, prophetic dialogue, or fiqh ruling. Never guess a Surah:Ayah number or hadith number from memory — verify via trusted reference sources (e.g., `sunnah.com`, `quran.com`).
4. **Separate fiction from history:** Never present popular inspirational stories as verified historical incidents without reliable documentation. Original fictional parables set in everyday life are allowed **only** when clearly framed as illustrative stories and never attributed to the Prophet ﷺ, the Companions (*Sahabah*), or sacred history.
5. **Meaning fidelity:** When translating Arabic into Urdu or English, preserve the exact intended meaning without exaggeration, distortion, or misleading poetic liberties. Distinguish clearly between a **literal/faithful translation** and a **simple paraphrase**.
6. **Accurate Arabic:** Preserve exact Arabic wording (and verify diacritics/*tashkeel* carefully). Never alter sacred text to fit rhythm or caption length.
7. **Visual and adab guardrails:**
   - **Never** depict Allah, Prophets, angels, or any unseen (*ghayb*) beings.
   - **Never** use Quranic verses, hadith text, or the Names of Allah as decorative background patterns, floor tiles, or casual graphic clutter.
   - Respect sacred text placement: clean, legible, calm backdrop, never overlapping chaotic action or feet/low ground planes.

## Step-by-Step Procedure

1. **Identify the religious claim or lesson** behind the video idea.
2. **Search and verify** the exact Quran verse (`Surah Name, Surah#:Ayah#`) or hadith (`Collection, Book name & #, Hadith #`, narrator, and exact grading). Cross-check at least one authoritative source when possible.
3. **Record the exact Arabic text** (verbatim from the verified source, noting the specific clause excerpted if the narration is long).
4. **Draft two translations:**
   - Faithful English meaning.
   - Simple, natural spoken Urdu translation (plus an optional shorter spoken paraphrase labeled clearly as a paraphrase).
5. **Check scholarly context / pitfalls:** Note whether any phrase is commonly misquoted, taken out of context, or carries a nuance viewers should understand.
6. **Assess uncertainty:** If authenticity, numbering, or wording is uncertain, **STOP and ask the project owner** before advancing to scriptwriting.
7. **Write `00-research/<slug>/research-notes.md`** using the template below.

## Required Deliverable Template (`research-notes.md`)

```markdown
# Research Notes — <Project Title>

- **Project Slug:** `<NNN-slug>`
- **Primary Topic / Lesson:** ...
- **Status:** Verified / Needs Owner Approval

## Primary Source(s)
- **Type:** Quran / Hadith
- **Reference:** Collection, Book, Number, Companion/Narrator
- **Authenticity Grade:** Sahih / Hasan / Da'if / Disputed (state grading source)
- **Verified URL / Source Checked:** ...

## Exact Arabic Text
> (Full or clearly excerpted exact Arabic clause)

## Faithful English Meaning
> ...

## Faithful Urdu Translation (Simple Spoken Register)
> ...

## Optional Short Spoken Paraphrase (Clearly Labeled)
> ...

## Context & Accuracy Notes
- Avoided pitfalls, misattributions, or fabricated elements.
- Confirm whether the story itself is fictional/illustrative.

## Adab & Visual Compliance Check
- [ ] No Prophets, angels, or unseen beings depicted.
- [ ] No sacred text used as decorative background texture.
- [ ] No invented dialogue attributed to the Prophet ﷺ.
```
