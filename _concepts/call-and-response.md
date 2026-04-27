---
title: "Call and Response"
slug: call-and-response
category: form
difficulty_range: "beginner"
summary: "A musical conversation: one phrase asks, another answers."
parent: Concepts
nav_order: 3
---

# Call and Response

**Category:** Form | **Difficulty:** Beginner

> A musical conversation: one phrase *asks*, another *answers*.

---

## What It Is

Call and response is one of the most fundamental structures in music — older than notation, present in gospel, blues, African music, funk, and jazz. One voice (or instrument) plays a phrase that feels incomplete or questioning; another voice completes or "answers" it.

It creates dialogue. It means nobody has to play all the time. It creates space.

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

- **Mannish Boy** — Muddy Waters (guitar calls, harp answers)
- **Think** — Aretha Franklin (vocal + horn section)
- **Hit the Road Jack** — Ray Charles
