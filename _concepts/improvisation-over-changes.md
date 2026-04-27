---
title: "Improvisation Over Changes"
slug: improvisation-over-changes
category: melody
difficulty_range: "intermediate–advanced"
summary: "Navigating chord progressions spontaneously — targeting chord tones, using passing notes."
parent: Concepts
nav_order: 8
---

# Improvisation Over Changes

**Category:** Melody | **Difficulty:** Intermediate–Advanced

> Navigating chord progressions spontaneously — targeting chord tones, using passing notes.

---

## What It Is

Improvising "over changes" means playing melodic lines that respond to the underlying chord progression in real time. The basic skill is landing on *chord tones* (1, 3, 5, 7 of each chord) on strong beats, and treating the notes in between as passing notes or tensions.

It feels hard because it requires thinking, hearing, and playing simultaneously. The good news: even one confident chord tone per bar sounds intentional. Start there.

## Key Ideas

1. **Target the root first** — boring but always sounds right; build from here
2. **Arpeggio each chord** — play the 1, 3, 5 as the chord changes; connect them with scales
3. **Listen to the bass** — they're outlining the harmony; improvise *with* them, not past them
4. **Less is more** — silence and space are part of improvisation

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

- **Autumn Leaves** — Miles Davis / Bill Evans
- **Now's the Time** — Charlie Parker
- **Freddie Freeloader** — Miles Davis (*Kind of Blue*)
