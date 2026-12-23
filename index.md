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
    <span class="post-count">共 {{ paginator.total_posts }} 篇 · 第 {{ paginator.page }} / {{ paginator.total_pages }} 页</span>
  </div>

  <div class="post-grid">
    {% for post in paginator.posts %}
    <article class="post-card">
      <div class="post-meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y.%m.%d" }}</time>
        {% for category in post.categories %}
        {% include category-link.html category=category %}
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

  {% if paginator.total_pages > 1 %}
  <nav class="pagination" aria-label="文章分页">
    {% if paginator.previous_page %}
    <a class="pagination-link" href="{{ paginator.previous_page_path | relative_url }}">← 上一页</a>
    {% else %}
    <span class="pagination-link is-disabled">← 上一页</span>
    {% endif %}

    <span class="pagination-status">{{ paginator.page }} / {{ paginator.total_pages }}</span>

    {% if paginator.next_page %}
    <a class="pagination-link" href="{{ paginator.next_page_path | relative_url }}">下一页 →</a>
    {% else %}
    <span class="pagination-link is-disabled">下一页 →</span>
    {% endif %}
  </nav>
  {% endif %}
</section>
