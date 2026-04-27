---
title: Repertoire
permalink: /repertoire/
nav_order: 2
has_children: true
index: true
---

# Repertoire

All songs the group has considered, is learning, or has ready to play.

---

{% assign songs = site.repertoire | where_exp: "s", "s.index != true" | sort: "title" %}

## 🟢 Performance Ready

{% assign ready = songs | where: "status", "performance-ready" %}
{% if ready.size > 0 %}
| Song | Artist | Key | Tempo | Focus |
|------|--------|-----|-------|-------|{% for s in ready %}
| [{{ s.title }}]({{ s.url | relative_url }}) | {{ s.artist }} | {{ s.key }} | {{ s.tempo }} | {{ s.musical_focus }} |{% endfor %}
{% else %}
*No songs at this stage yet.*
{% endif %}

---

## 🎵 Actively Learning

{% assign learning = songs | where: "status", "actively-learning" %}
{% if learning.size > 0 %}
| Song | Artist | Key | Tempo | Focus |
|------|--------|-----|-------|-------|{% for s in learning %}
| [{{ s.title }}]({{ s.url | relative_url }}) | {{ s.artist }} | {{ s.key }} | {{ s.tempo }} | {{ s.musical_focus }} |{% endfor %}
{% else %}
*No songs at this stage yet.*
{% endif %}

---

## 📋 Backlog

{% assign backlog = songs | where: "status", "backlog" %}
{% if backlog.size > 0 %}
| Song | Artist | Proposed By | Focus |
|------|--------|-------------|-------|{% for s in backlog %}
| [{{ s.title }}]({{ s.url | relative_url }}) | {{ s.artist }} | {{ s.proposed_by }} | {{ s.musical_focus }} |{% endfor %}
{% else %}
*No songs in the backlog.*
{% endif %}

---

## 🗂️ Shelved

{% assign shelved = songs | where: "status", "shelved" %}
{% if shelved.size > 0 %}
| Song | Artist | Notes |
|------|--------|-------|{% for s in shelved %}
| [{{ s.title }}]({{ s.url | relative_url }}) | {{ s.artist }} | — |{% endfor %}
{% else %}
*Nothing shelved.*
{% endif %}
