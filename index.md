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
    <figcaption>
      <img id="email-reveal" class="email-img" src="{{ '/assets/img/email.png' | relative_url }}" alt="Email address (image)" hidden>
      <ul class="icons">
        <li><button type="button" id="email-toggle" class="email-toggle" aria-label="Show email address" title="Email" aria-expanded="false" aria-controls="email-reveal">
          <svg viewBox="0 0 24 24" width="30" height="30" aria-hidden="true"><path fill="currentColor" d="M2 5.5A2.5 2.5 0 0 1 4.5 3h15A2.5 2.5 0 0 1 22 5.5v13a2.5 2.5 0 0 1-2.5 2.5h-15A2.5 2.5 0 0 1 2 18.5zm2.2.2L12 11.6l7.8-5.9a.5.5 0 0 0-.3-.1h-15a.5.5 0 0 0-.3.1zM20 8.1l-7.4 5.6a1 1 0 0 1-1.2 0L4 8.1v10.4c0 .3.2.5.5.5h15c.3 0 .5-.2.5-.5z"/></svg>
        </button></li>
        {% if site.author.scholar %}
        <li><a target="_blank" rel="noopener noreferrer" href="{{ site.author.scholar }}" aria-label="Google Scholar" title="Google Scholar">
          <svg viewBox="0 0 24 24" width="30" height="30" aria-hidden="true"><path fill="currentColor" d="M5 13.18v4L12 21l7-3.82v-4L12 17l-7-3.82zM12 3L1 9l11 6 9-4.91V17h2V9L12 3z"/></svg>
        </a></li>
        {% endif %}
        {% if site.author.github %}
        <li><a target="_blank" rel="noopener noreferrer" href="{{ site.author.github }}" aria-label="GitHub" title="GitHub">
          <svg viewBox="0 0 16 16" width="30" height="30" aria-hidden="true"><path fill="currentColor" d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/></svg>
        </a></li>
        {% endif %}
        {% if site.author.linkedin %}
        <li><a target="_blank" rel="noopener noreferrer" href="{{ site.author.linkedin }}" aria-label="LinkedIn" title="LinkedIn">
          <svg viewBox="0 0 24 24" width="30" height="30" aria-hidden="true"><rect x="1" y="1" width="22" height="22" rx="4" fill="currentColor"/><g fill="var(--bg)"><circle cx="7.2" cy="7.4" r="1.8"/><rect x="5.6" y="10" width="3.2" height="8.4"/><path d="M10.6 10h3v1.2c.5-.9 1.5-1.4 2.7-1.4 2.4 0 3.3 1.5 3.3 3.9v4.7h-3.2v-4.2c0-1.1-.4-1.8-1.4-1.8-1 0-1.5.7-1.5 1.8v4.2h-3z"/></g></svg>
        </a></li>
        {% endif %}
      </ul>
    </figcaption>
  </figure>
  <script>
    (function () {
      var b = document.getElementById('email-toggle'), img = document.getElementById('email-reveal');
      b.addEventListener('click', function () {
        var show = img.hidden;
        img.hidden = !show;
        b.setAttribute('aria-expanded', show);
        b.setAttribute('aria-label', show ? 'Hide email address' : 'Show email address');
      });
    })();
  </script>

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
