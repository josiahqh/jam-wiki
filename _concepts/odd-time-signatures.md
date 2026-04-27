---
title: "Odd Time Signatures"
slug: odd-time-signatures
category: rhythm
difficulty_range: "intermediate–advanced"
summary: "Metres other than 4/4 and 3/4 — 5/4, 7/8, 6/8, and beyond."
parent: Concepts
nav_order: 7
---

# Odd Time Signatures

**Category:** Rhythm | **Difficulty:** Intermediate–Advanced

> Metres other than 4/4 and 3/4 — 5/4, 7/8, 6/8, and beyond.

---

## What It Is

Most popular music sits in 4/4 (four beats per bar) or 3/4 (three beats, waltz feel). Odd time signatures use a different number of beats — 5, 7, 9, or even asymmetric groupings like 3+3+2.

The challenge isn't counting the beats — it's feeling them without counting. You want the 5/4 to feel like *a groove you can nod to*, not *a puzzle you're solving*.

## Subdivisions to Know

| Time sig | Natural grouping | Example |
|----------|-----------------|---------|
| 5/4 | 3+2 or 2+3 | Take Five — Brubeck |
| 7/8 | 3+2+2 or 2+2+3 | Money — Pink Floyd |
| 6/8 | 2 groups of 3 (compound duple) | House of the Rising Sun |
| 9/8 | 3 groups of 3 | Blue Rondo a la Turk — Brubeck |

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

- **Take Five** — Dave Brubeck (5/4)
- **Money** — Pink Floyd (7/8)
- **Schism** — Tool (mixed metres)
