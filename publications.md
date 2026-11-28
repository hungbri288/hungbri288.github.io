---
layout: page
title: Publications
permalink: /publications/
---
{% capture bold %}<strong>{{ site.author.name }}</strong>{% endcapture %}
{% if site.data.publications %}
{% if site.data.publications.size > 0 %}
{% assign groups = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for g in groups %}
<div class="year">{{ g.name }}</div>
{% for pub in g.items %}
<div class="entry">
  <div class="title">{{ pub.title }}</div>
  <div class="authors">{{ pub.authors | replace: site.author.name, bold }}</div>
  <div class="meta"><em>{{ pub.venue }}</em></div>
  <div class="links">{% for l in pub.links %}<a href="{{ l.url }}">[{{ l.label }}]</a> {% endfor %}</div>
</div>
{% endfor %}
{% endfor %}
{% endif %}
{% endif %}

<p>I am first author on two papers under review on imbalanced learning for deepfake detection. I will list them here once they are public.</p>

<p class="meta">My <a href="{{ site.author.scholar }}">Google Scholar</a> profile has the latest.</p>
