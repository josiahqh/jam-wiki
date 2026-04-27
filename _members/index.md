---
title: Members
permalink: /members/
nav_order: 4
has_children: true
index: true
---

# Members

The Jam group has five members. Each person brings different instruments, strengths, and musical background.

---

{% assign members = site.members | where_exp: "m", "m.index != true" | sort: "title" %}

{% if members.size > 0 %}
| Name | Instruments | Role |
|------|-------------|------|{% for m in members %}
| [{{ m.title }}]({{ m.url | relative_url }}) | {{ m.instruments | join: ", " }} | {{ m.role }} |{% endfor %}
{% else %}
*No member pages yet. Create one at `_members/yourname.md`.*
{% endif %}
