---
title: Gear
permalink: /gear/
nav_order: 5
has_children: true
index: true
---

# Gear

Everything we use to make sound. For setup instructions and signal flow, see [Reference](/jam-wiki/reference/).

---

{% assign gear = site.gear | where_exp: "g", "g.index != true" | sort: "title" %}

{% if gear.size > 0 %}
| Device | Type | Owner | Notes |
|--------|------|-------|-------|{% for g in gear %}
| [{{ g.title }}]({{ g.url | relative_url }}) | {{ g.device_type }} | {{ g.owner }} | {{ g.summary }} |{% endfor %}
{% else %}
*No gear pages yet.*
{% endif %}
