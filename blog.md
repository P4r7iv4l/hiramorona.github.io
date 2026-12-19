---
layout: single
title: "Blog"
permalink: /blog/
classes: wide
author_profile: true
---

<style>
  .page__title { font-family: monospace; text-transform: uppercase; font-size: 2.6em; font-weight: 800; }
  .blog-sub { font-family: monospace; opacity: 0.7; margin-top: -0.5rem; }
  .blog-list { margin-top: 2rem; border-top: 1px solid rgba(128, 128, 128, 0.35); }
  .blog-row { display: flex; gap: 2rem; padding: 1.1rem 0; border-bottom: 1px solid rgba(128, 128, 128, 0.35); }
  .blog-date { flex: 0 0 7rem; font-family: monospace; font-size: 0.85em; opacity: 0.7; padding-top: 0.15rem; }
  .blog-main { flex: 1; }
  .blog-row a.blog-title { color: inherit; text-decoration: none; font-weight: 600; }
  .blog-row a.blog-title:hover { text-decoration: underline; }
  .blog-tags { display: flex; flex-wrap: wrap; gap: 0.35rem; margin-top: 0.5rem; }
  .blog-tag { font-family: monospace; font-size: 0.7em; padding: 0.1em 0.5em; border: 1px solid rgba(128, 128, 128, 0.5); border-radius: 3px; opacity: 0.8; }
  @media (max-width: 600px) { .blog-row { flex-direction: column; gap: 0.3rem; } }
</style>

<p class="blog-sub">ls -t ./posts</p>

<div class="blog-list">
{% for post in site.posts %}
  <div class="blog-row">
    <span class="blog-date">{{ post.date | date: "%Y-%m-%d" }}</span>
    <div class="blog-main">
      <a class="blog-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <div class="blog-tags">
        {% for tag in post.tags %}<span class="blog-tag">{{ tag }}</span>{% endfor %}
      </div>
    </div>
  </div>
{% endfor %}
</div>
