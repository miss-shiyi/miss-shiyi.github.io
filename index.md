---
layout: default
title: 首页
---

<section class="hero">
  <p class="eyebrow">NOTES &amp; MOMENTS</p>
  <h1>把日子，写成<br>喜欢的样子。</h1>
  <p class="hero-copy">关于生活、阅读、技术，以及那些值得记下来的小事。</p>
</section>

<section class="posts-section" aria-labelledby="latest-posts">
  <div class="section-heading">
    <div>
      <p class="eyebrow">THE JOURNAL</p>
      <h2 id="latest-posts">最近写下</h2>
    </div>
    <span class="post-count">{{ site.posts | size }} 篇记录</span>
  </div>

  <div class="post-grid">
    {% for post in site.posts %}
    <article class="post-card">
      <div class="post-meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y.%m.%d" }}</time>
        {% for category in post.categories %}
        <span class="category-tag">{{ category }}</span>
        {% endfor %}
      </div>
      <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
      <p class="post-excerpt">{{ post.excerpt | strip_html | strip | truncate: 100 }}</p>
      <a class="read-more" href="{{ post.url | relative_url }}" aria-label="阅读：{{ post.title }}">继续阅读 <span aria-hidden="true">↗</span></a>
    </article>
    {% else %}
    <p class="empty-state">第一篇文章正在路上。</p>
    {% endfor %}
  </div>
</section>
