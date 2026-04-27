---
title: Sessions
permalink: /sessions/
nav_order: 3
has_children: true
index: true
---

# Session Log

A record of every session — what we played, what clicked, what to revisit.

Sessions are logged as [GitHub Issues](https://github.com/josiahqh/jam-wiki/issues) using the session-log template, then automatically promoted here when closed.

---

{% assign sessions = site.sessions | where_exp: "s", "s.index != true" | sort: "date" | reverse %}

{% if sessions.size > 0 %}
| Date | Attendees | Songs Practiced | Highlights |
|------|-----------|----------------|------------|{% for s in sessions %}
| [{{ s.date }}]({{ s.url | relative_url }}) | {{ s.attendees | join: ", " }} | {{ s.songs | join: ", " }} | {{ s.highlights }} |{% endfor %}
{% else %}
*No sessions logged yet. [Open a session issue](https://github.com/josiahqh/jam-wiki/issues/new?template=session-log.md) to get started.*
{% endif %}
