---
layout: page
permalink: /repositories/
title: repositories
description: Tools I have built and the code behind my papers.
nav: true
nav_order: 6
---

{% assign repos = site.data.repositories %}
{% assign icons = repos.icons %}
{% assign featured = repos.tools | where: "featured", true | first %}
{% assign other_tools = repos.tools | where_exp: "tool", "tool.featured != true" %}

{% if featured %}

<section class="repo-featured">
  <div class="repo-featured-text">
    <p class="repo-eyebrow">{% if featured.badge %}<span class="repo-badge">{{ featured.badge }}</span> {% endif %}{{ featured.kind }}</p>
    <h2>{{ featured.name }}</h2>
    <p class="repo-featured-desc">{{ featured.description }}</p>
    {% if featured.highlights %}
    <ul class="repo-highlights">
      {% for highlight in featured.highlights %}<li>{{ highlight }}</li>{% endfor %}
    </ul>
    {% endif %}
    <p class="repo-actions">
      {% for link in featured.links %}
      {% if link.url contains '://' %}{% assign href = link.url %}{% assign external = true %}{% else %}{% assign href = link.url | relative_url %}{% assign external = false %}{% endif %}
      <a class="repo-button{% if forloop.first %} repo-button-primary{% endif %}" href="{{ href }}"{% if external %} target="_blank" rel="noopener"{% endif %}><i class="{{ icons[link.label] }}" aria-hidden="true"></i> {{ link.label }}</a>
      {% endfor %}
    </p>
  </div>
  {% if featured.visual.type == 'image' %}
  <a class="repo-frame repo-featured-shot" href="{{ featured.links[0].url }}" target="_blank" rel="noopener" aria-label="Open {{ featured.name }}">
    <span class="repo-frame-bar"><span class="repo-frame-dots"></span>{{ featured.visual.frame_url }}</span>
    <img src="{{ featured.visual.src | relative_url }}" alt="{{ featured.visual.alt }}" loading="eager">
  </a>
  {% else %}
  <div class="repo-frame repo-frame-dark repo-featured-shot">
    <span class="repo-frame-bar"><span class="repo-frame-dots"></span>{{ featured.visual.file }}</span>
    <pre><code>{{ featured.visual.code | xml_escape }}</code></pre>
  </div>
  {% endif %}
</section>
{% endif %}

<section class="repo-section">
  <h2>{% if featured %}More tools{% else %}Tools{% endif %}</h2>
  <div class="repo-tools">
    {% for tool in other_tools %}
    <article class="repo-tool">
      {% if tool.visual.type == 'image' %}
      <div class="repo-frame repo-tool-visual">
        <span class="repo-frame-bar"><span class="repo-frame-dots"></span>{{ tool.visual.frame_url }}</span>
        <img src="{{ tool.visual.src | relative_url }}" alt="{{ tool.visual.alt }}" loading="lazy">
      </div>
      {% else %}
      <div class="repo-frame repo-frame-dark repo-tool-visual">
        <span class="repo-frame-bar"><span class="repo-frame-dots"></span>{{ tool.visual.file }}</span>
        <pre><code>{{ tool.visual.code | xml_escape }}</code></pre>
      </div>
      {% endif %}
      <div class="repo-tool-body">
        <p class="repo-eyebrow">{% if tool.badge %}<span class="repo-badge">{{ tool.badge }}</span> {% endif %}{{ tool.kind }}</p>
        <h3>{{ tool.name }}</h3>
        <p class="repo-desc">{{ tool.description }}</p>
        <p class="repo-links">
          {% for link in tool.links %}
          {% if link.url contains '://' %}
          <a href="{{ link.url }}" target="_blank" rel="noopener"><i class="{{ icons[link.label] }}" aria-hidden="true"></i> {{ link.label }}</a>
          {% else %}
          <a href="{{ link.url | relative_url }}"><i class="{{ icons[link.label] }}" aria-hidden="true"></i> {{ link.label }}</a>
          {% endif %}
          {% endfor %}
        </p>
      </div>
    </article>
    {% endfor %}
  </div>
</section>

<section class="repo-section">
  <h2>Research code</h2>
  <p class="repo-section-intro">Code and data released with my papers, from interpretable process prediction to adversarial attacks on tabular data.</p>
  <ol class="repo-timeline">
    {% for item in repos.research %}
    <li class="repo-entry">
      <span class="repo-year">{% if forloop.first or item.year != prev_year %}{{ item.year }}{% endif %}</span>
      <span class="repo-rail" aria-hidden="true"></span>
      <div class="repo-entry-body">
        <p class="repo-thread"><i class="{{ icons[item.thread] }}" aria-hidden="true"></i> {{ item.thread }}</p>
        <h3>{{ item.name }}</h3>
        <p class="repo-venue">{{ item.venue }}</p>
        <p class="repo-desc">{{ item.description }}</p>
        <p class="repo-links">
          {% for link in item.links %}
          {% if link.url contains '://' %}
          <a href="{{ link.url }}" target="_blank" rel="noopener"><i class="{{ icons[link.label] }}" aria-hidden="true"></i> {{ link.label }}</a>
          {% else %}
          <a href="{{ link.url | relative_url }}"><i class="{{ icons[link.label] }}" aria-hidden="true"></i> {{ link.label }}</a>
          {% endif %}
          {% endfor %}
        </p>
      </div>
    </li>
    {% assign prev_year = item.year %}
    {% endfor %}
  </ol>
</section>

<p class="repo-more"><i class="fa-brands fa-github" aria-hidden="true"></i> More projects on <a href="{{ repos.github_profile }}" target="_blank" rel="noopener">GitHub</a>.</p>
