---
title: "Groove & Pocket"
slug: groove-pocket
category: rhythm
difficulty_range: "intermediate"
summary: "The collective sense of rhythmic lock between players — when the band breathes as one."
parent: Concepts
nav_order: 4
---

# Groove & Pocket

**Category:** Rhythm | **Difficulty:** Intermediate

> The collective sense of rhythmic lock between players — when the band breathes as one.

---

## What It Is

"Pocket" refers to the sweet spot of timing where a rhythm section sits together — not mechanically on the grid, but with a shared *feel*. A band in the pocket sounds inevitable. When you're out of the pocket, something feels uneasy even if you can't name it.

Groove is related but slightly different: it's the forward momentum created by the interaction of rhythmic parts. A groove is something you *feel* — it makes you want to move.

## Key Elements

- **Bass and kick drum alignment** — are they landing together, or fighting?
- **Consistent subdivision** — everyone is feeling the same internal pulse
- **Space** — playing in the pocket means knowing when *not* to play
- **Velocity control** — notes at the same pitch can feel completely different depending on how hard they're hit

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

- **I Got You (I Feel Good)** — James Brown (listen to the bass/kick relationship)
- **What's Going On** — Marvin Gaye (textbook pocket)
- **Ain't Nobody** — Chaka Khan
