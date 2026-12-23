---
layout: default
title: 首页
---

# 文章

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) <small>{{ post.date | date: "%Y-%m-%d" }}</small>
{% else %}
还没有文章。
{% endfor %}
