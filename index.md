---
layout: default
title: AI Retrospective Blog
---

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})
_{{ post.date | date: "%Y-%m-%d" }}_

{{ post.excerpt }}
{% endfor %}
