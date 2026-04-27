---
title: "Modal Harmony"
slug: modal-harmony
category: harmony
difficulty_range: "intermediate"
summary: "Scales built on degrees of the major scale, each with a distinct emotional colour."
parent: Concepts
nav_order: 2
---

# Modal Harmony

**Category:** Harmony | **Difficulty:** Intermediate

> Scales built on different degrees of the major scale — each with a distinct emotional colour.

---

## What It Is

Western music has seven modes. Each is simply the major scale started from a different note. The most commonly encountered in popular music are:

| Mode | Formula (vs major) | Character | Famous example |
|------|--------------------|-----------|----------------|
| **Ionian** | 1 2 3 4 5 6 7 | Bright, resolved — this *is* the major scale | Happy Birthday |
| **Dorian** | 1 2 ♭3 4 5 6 ♭7 | Minor but with a raised 6 — bittersweet, soulful | Scarborough Fair, So What |
| **Phrygian** | 1 ♭2 ♭3 4 5 ♭6 ♭7 | Dark, Spanish, tense | Flamenco, metal |
| **Lydian** | 1 2 3 ♯4 5 6 7 | Dreamy, floating | John Williams scores |
| **Mixolydian** | 1 2 3 4 5 6 ♭7 | Major but unresolved — the rock mode | Norwegian Wood, Sweet Home Chicago |
| **Aeolian** | 1 2 ♭3 4 5 ♭6 ♭7 | Dark, serious — this is the natural minor scale | Stairway to Heaven |
| **Locrian** | 1 ♭2 ♭3 4 ♭5 ♭6 ♭7 | Dissonant, unstable | Rarely used in full |

## Dorian in Focus

The Dorian mode is probably the most useful to know after the major and natural minor. Its raised 6th gives it warmth without brightness. It's the mode of a huge amount of folk, jazz, and soul music.

To hear Dorian: play a D minor scale on guitar (D E F G A B♭ C D). Now play it again but make that B natural instead of B♭. That's D Dorian. The difference is subtle, but the feeling is distinct.

## Why It Matters to Us

Once you can identify modal colour, you can make deliberate choices about the feel of a song. "This section should feel unresolved and dreamy" → Lydian. "This should feel soulful but not heavy" → Dorian. It also opens up improvisation: when you know the mode, you know exactly which notes to emphasise and avoid.

## In Our Repertoire

{% assign songs = site.repertoire | where_exp: "s", "s.index != true" | where: "musical_focus", page.slug %}
{% if songs.size > 0 %}
| Song | Artist | Status |
|------|--------|--------|{% for s in songs %}
| [{{ s.title }}]({{ s.url | relative_url }}) | {{ s.artist }} | {{ s.status }} |{% endfor %}
{% else %}
*No songs currently linked to this concept.*
{% endif %}

## Listening

- **Scarborough Fair** — Simon & Garfunkel (D Dorian)
- **So What** — Miles Davis (D Dorian then E♭ Dorian)
- **Oye Como Va** — Santana (A Dorian)
- **Norwegian Wood** — The Beatles (E Mixolydian)
