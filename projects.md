---
layout: page
title: Projects
subtitle: Methods, benchmarks, and tools
permalink: /projects/
---
{% for p in site.data.projects %}
<div class="entry">
  <div class="title">{{ p.name }}</div>
  <div>{{ p.description }}</div>
  {% if p.tags %}<div class="tags">{{ p.tags | join: ", " }}</div>{% endif %}
  {% if p.links %}<div class="links">{% for l in p.links %}<a href="{{ l.url }}">[{{ l.label }}]</a> {% endfor %}</div>{% endif %}
</div>
{% endfor %}
