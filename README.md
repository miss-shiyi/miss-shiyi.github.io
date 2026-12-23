# 时宜

这是使用 Jekyll 和 GitHub Pages 自动部署的博客。GitHub Pages 已从 `main` 分支自动构建和发布，不需要额外添加 Actions workflow。首页每页显示 6 篇文章，文章分类和 RSS/Atom 订阅均可从导航栏访问。

## 发布文章

在仓库的 `_posts/` 目录中新增 Markdown 文件，文件名格式：

```text
YYYY-MM-DD-文章标题.md
```

例如：`_posts/2026-12-23-我的第一篇文章.md`

每篇文章开头需要包含以下 front matter：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-23 10:00:00 +0800
---
```

提交并推送到 `main` 分支后，GitHub Pages 会自动构建并部署。

RSS/Atom 阅读器订阅地址：`https://miss-shiyi.github.io/feed.xml`。

