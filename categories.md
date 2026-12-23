---
layout: default
title: 文章分类
permalink: /categories/
---

<section class="simple-page">
  <header class="simple-page-header">
    <p class="eyebrow">BROWSE BY TOPIC</p>
    <h1>文章分类</h1>
    <p>从不同主题，重新发现写过的日常。</p>
  </header>

  {% assign categories = site.categories | sort %}
  {% if categories.size > 0 %}
  <nav class="category-index" aria-label="分类目录">
    {% for category in categories %}
    <a class="category-index-link" href="#category-{{ forloop.index }}">{{ category[0] }} <span>{{ category[1].size }}</span></a>
    {% endfor %}
  </nav>

  {% for category in categories %}
  <section class="category-section" id="category-{{ forloop.index }}">
    <div class="category-section-heading">
      <h2>{{ category[0] }}</h2>
      <span>{{ category[1].size }} 篇</span>
    </div>
    <ul class="category-post-list">
      {% assign category_posts = category[1] | sort: "date" | reverse %}
      {% for post in category_posts %}
      <li>
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y.%m.%d" }}</time>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endfor %}
  {% else %}
  <p class="empty-state">文章发布后会自动出现在对应分类中。</p>
  {% endif %}
</section>
