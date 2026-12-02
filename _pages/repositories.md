---
layout: page
permalink: /repositories/
title: repositories
description: Open-source code and project pages for the papers above.
nav: true
nav_order: 4
---

<div class="repo-grid">
{% for r in site.data.repositories.featured %}
  <a class="repo-card" href="{{ r.url }}">
    <div class="repo-head">
      <span class="repo-name"><i class="fa-brands fa-github"></i> {{ r.repo }}</span>
      <span class="repo-stars"><i class="fa-solid fa-star"></i> {{ r.stars }}</span>
    </div>
    <div class="repo-desc">{{ r.description }}</div>
    <div class="repo-meta">
      <span class="repo-tag">{{ r.tag }}</span>
      <span class="repo-role">{{ r.role }}</span>
    </div>
  </a>
{% endfor %}
</div>

<h2>More</h2>

<ul class="repo-list">
{% for r in site.data.repositories.others %}
  <li><a href="{{ r.url }}">{{ r.repo }}</a> — {{ r.description }}</li>
{% endfor %}
  <li><a href="https://github.com/{{ site.data.repositories.github_users[0] }}">github.com/{{ site.data.repositories.github_users[0] }}</a> — everything else on GitHub, including the WeGen2 project page.</li>
</ul>

<p class="repo-note">Star counts are a snapshot from December 2026.</p>
