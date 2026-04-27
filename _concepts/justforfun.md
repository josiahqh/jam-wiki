---
title: "justforfun"
slug: justforfun
category: dynamics
difficulty_range: ""
summary: "justforfun"
parent: Concepts
nav_order: 50
---

# justforfun

**Category:** dynamics | **Difficulty:** 

> justforfun

---

## What It Is

_Explain the concept in plain language. What is it? When does it happen? Why does it matter?_

## Why It Matters to Us

_How does this concept connect to what we play or want to play?_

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

_Add recommended recordings that illuminate this concept._
