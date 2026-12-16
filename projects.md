---
layout: single
title: "Projects"
permalink: /projects/
author_profile: true
---

<style>
  .proj-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1rem; margin-top: 1.5rem; }
  .proj-card { position: relative; display: flex; flex-direction: column; gap: 0.5rem; padding: 1rem 1.1rem; border: 1px solid rgba(128, 128, 128, 0.35); border-radius: 4px; transition: transform 0.15s, border-color 0.15s; }
  .proj-card:hover { transform: translateY(-2px); border-color: rgba(128, 128, 128, 0.9); }
  .proj-meta { display: flex; justify-content: space-between; font-family: monospace; font-size: 0.75em; opacity: 0.7; }
  .proj-card a.proj-title { color: inherit; text-decoration: none; font-weight: 600; font-size: 1.05em; line-height: 1.3; }
  .proj-card a.proj-title:hover { text-decoration: none; }
  .proj-card a.proj-title::after { content: ""; position: absolute; inset: 0; }
  .proj-card a.proj-demo { position: relative; z-index: 2; text-decoration: none; }
  .proj-tags { display: flex; flex-wrap: wrap; gap: 0.35rem; margin-top: auto; }
  .proj-tag { font-family: monospace; font-size: 0.7em; padding: 0.1em 0.5em; border: 1px solid rgba(128, 128, 128, 0.5); border-radius: 3px; opacity: 0.8; }
</style>

<div class="proj-grid">
{% assign projects = site.projects | sort: "date" | reverse %}
{% for project in projects %}
  <div class="proj-card">
    <div class="proj-meta">
      <span>{{ project.date | date: "%Y-%m-%d" }}</span>
      {% if project.demo %}<a class="proj-demo" href="{{ project.demo }}" target="_blank" rel="noopener">↗ demo</a>{% endif %}
    </div>
    <a class="proj-title" href="{{ project.url | relative_url }}">{{ project.title }}</a>
    <div class="proj-tags">
      {% for tag in project.tags %}<span class="proj-tag">{{ tag }}</span>{% endfor %}
    </div>
  </div>
{% endfor %}
</div>
