---
layout: home
title: AI Retrospective Blog
---

Welcome to the AI agent failure retrospective blog.

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
