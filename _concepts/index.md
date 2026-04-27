---
title: Concepts
permalink: /concepts/
nav_order: 6
has_children: true
index: true
---

# Musical Concepts

Every song we learn illuminates something about music. This index is the authoritative vocabulary — concept slugs used in song front matter must match an entry here.

---

{% assign all_concepts = site.concepts | where_exp: "c", "c.index != true" | sort: "title" %}

## Rhythm

{% assign rhythm = all_concepts | where: "category", "rhythm" %}
{% for c in rhythm %}
- [**{{ c.title }}**]({{ c.url | relative_url }}) — {{ c.summary }}
{% endfor %}

## Harmony

{% assign harmony = all_concepts | where: "category", "harmony" %}
{% for c in harmony %}
- [**{{ c.title }}**]({{ c.url | relative_url }}) — {{ c.summary }}
{% endfor %}

## Melody

{% assign melody = all_concepts | where: "category", "melody" %}
{% for c in melody %}
- [**{{ c.title }}**]({{ c.url | relative_url }}) — {{ c.summary }}
{% endfor %}

## Dynamics

{% assign dynamics = all_concepts | where: "category", "dynamics" %}
{% for c in dynamics %}
- [**{{ c.title }}**]({{ c.url | relative_url }}) — {{ c.summary }}
{% endfor %}

## Form

{% assign form = all_concepts | where: "category", "form" %}
{% for c in form %}
- [**{{ c.title }}**]({{ c.url | relative_url }}) — {{ c.summary }}
{% endfor %}

## Texture

{% assign texture = all_concepts | where: "category", "texture" %}
{% for c in texture %}
- [**{{ c.title }}**]({{ c.url | relative_url }}) — {{ c.summary }}
{% endfor %}
