---
layout: default
title: Home
---
<header class="page-head">
  <h1>{{ site.author.name }}</h1>
  <p class="tagline">{{ site.author.tagline }}</p>
</header>

<div class="prose">
  <figure class="photo">
    <img src="{{ site.author.photo | relative_url }}" alt="Photo of {{ site.author.name }}">
    <figcaption>{{ site.author.email_display }}</figcaption>
  </figure>

  <p>I'm an undergraduate at <a href="https://www.purdue.edu">Purdue University</a> studying mathematics and statistics, with a minor in computer science. I study how AI systems fail, and how to tell when a result can be trusted. It started when changing only how retrieved information was formatted in a prompt made an AI agent work much better. Not knowing why bothered me more than the improvement pleased me.</p>

  <p>In Prof. Shu Hu's M2 Lab at Purdue, I'm first author on two papers under review on imbalanced learning for deepfake detection: training detectors to perform evenly across real images and every generator, not just well on average. I also built a face forgery benchmark of 1.6 million images from 28 datasets.</p>

  <p>Now I'm studying reasoning models that reach a correct answer and then talk themselves out of it. In industry, I've built LLM agents and retrieval systems, including an agent harness that turns each failure into a test case. I plan to apply to PhD programs.</p>
</div>

<h2>news</h2>
<dl class="news">
  {% for item in site.data.news limit: 10 %}
    <dt>{{ item.date }}</dt>
    <dd>{{ item.text | markdownify | remove: "<p>" | remove: "</p>" }}</dd>
  {% endfor %}
</dl>
