---
layout: page
permalink: /repositories/
title: repositories
description: Open-source code and project pages for the papers above.
nav: true
nav_order: 4
---

{% assign hero = site.data.repositories.featured[0] %}
{% assign rest = site.data.repositories.featured | slice: 1, 100 %}

<div class="repo-hero-wrap" markdown="0">
<a class="repo-hero" href="{{ hero.url }}">
<div class="repo-hero-body">
<div class="repo-hero-kicker">{{ hero.tag }}{% if hero.role %} · {{ hero.role }}{% endif %}</div>
<div class="repo-hero-name">{{ hero.repo }}</div>
<p class="repo-hero-desc">{{ hero.description }}</p>
<div class="repo-hero-foot">
<span class="repo-stars"><i class="fa-solid fa-star"></i> {{ hero.stars }}</span>
<span class="repo-hero-cta">View on GitHub <i class="fa-solid fa-arrow-right-long"></i></span>
</div>
</div>
{% if hero.banner %}
<div class="repo-hero-media">
<img src="{{ hero.banner | relative_url }}" alt="{{ hero.repo }}">
</div>
{% endif %}
</a>

<div class="repo-grid">
{% for r in rest %}
<a class="repo-card" href="{{ r.url }}">
<div class="repo-head">
<span class="repo-name">{{ r.repo }}</span>
<span class="repo-stars"><i class="fa-solid fa-star"></i> {{ r.stars }}</span>
</div>
<p class="repo-desc">{{ r.description }}</p>
<div class="repo-meta">
<span class="repo-tag">{{ r.tag }}</span>
<span class="repo-role">{{ r.role }}</span>
</div>
</a>
{% endfor %}
</div>

<h2>Project pages</h2>

<div class="repo-chips">
{% for r in site.data.repositories.others %}
<a class="repo-chip" href="{{ r.url }}"><i class="fa-solid fa-arrow-up-right-from-square"></i> {{ r.repo | split: "/" | last }}</a>
{% endfor %}
<a class="repo-chip" href="https://github.com/{{ site.data.repositories.github_users[0] }}"><i class="fa-brands fa-github"></i> All repositories</a>
</div>

<p class="repo-note">Star counts are a snapshot from December 2026.</p>
