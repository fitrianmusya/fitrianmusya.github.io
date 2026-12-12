---
layout: page
title: Projects
permalink: /projects/
---

<ul>
{% for p in site.data.projects.projects %}
  <li>
    <strong>{{ p.name }}</strong> — {{ p.description }}
    <br><small>{{ p.tags | join: ", " }}</small>
    <br>
    {% if p.github %}<a href="{{ p.github }}">GitHub</a>{% endif %}
    {% if p.demo %}<a href="{{ p.demo }}">Demo</a>{% endif %}
    {% if p.telegram %}<a href="{{ p.telegram }}">Telegram</a>{% endif %}
  </li>
{% endfor %}
</ul>
