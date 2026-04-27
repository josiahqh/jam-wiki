---
title: "Voice Leading"
slug: voice-leading
category: harmony
difficulty_range: "intermediate–advanced"
summary: "Moving each note of a chord to the nearest note of the next chord — smooth harmonic motion."
parent: Concepts
nav_order: 6
---

# Voice Leading

**Category:** Harmony | **Difficulty:** Intermediate–Advanced

> Moving each note of a chord to the nearest note of the next chord — smooth harmonic motion.

---

## What It Is

When a chord changes, each "voice" (individual note) can leap a large interval to reach its destination, or it can move by a small step. Good voice leading means individual notes move as little as possible. The result is that chord changes feel smooth and inevitable rather than lurching.

This is why jazz pianists voice chords so differently from a beginner — they're keeping common tones in place and moving only what needs to move.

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

- **Autumn Leaves** — any jazz recording (textbook ii-V-I voice leading)
- **Something** — The Beatles (descending bass line = voice leading in the bass)
