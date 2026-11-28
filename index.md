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

  <p>I'm an undergraduate at <a href="https://www.purdue.edu">Purdue University</a> studying mathematics and statistics, with a minor in computer science. I study how AI systems fail, and how to tell when a result can be trusted.</p>

  <p>I got here through a result I couldn't explain. I was building an AI agent and changed only how retrieved information was presented in the prompt. The model stayed the same, but the agent did much better. I was glad it worked. Not knowing why bothered me more.</p>

  <p>That question shapes my work in Prof. Shu Hu's M2 Lab at Purdue, where I'm first author on two papers under review on imbalanced learning for deepfake detection. Early on, a detector I trained looked excellent on overall accuracy while mostly failing to catch fakes, which taught me to <a href="{{ '/blog/2026/11/check-the-pipeline-before-you-trust-the-result/' | relative_url }}">break every number down by group</a>.</p>

  <p>Now I'm studying reasoning models that reach a correct answer and then talk themselves out of it. I've also built LLM agents and retrieval systems in industry. I plan to apply to PhD programs. See my <a href="{{ '/research/' | relative_url }}">research</a> and <a href="{{ '/projects/' | relative_url }}">projects</a> pages for more.</p>
</div>

<h2>news</h2>
<dl class="news">
  {% for item in site.data.news limit: 10 %}
    <dt>{{ item.date }}</dt>
    <dd>{{ item.text | markdownify | remove: "<p>" | remove: "</p>" }}</dd>
  {% endfor %}
</dl>
