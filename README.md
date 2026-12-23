# 时宜

这是使用 Jekyll 和 GitHub Pages 自动部署的博客。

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

提交并推送到 `main` 分支后，GitHub Actions 会自动构建并部署；也可以在仓库的 Actions 页面手动运行 **Deploy Jekyll site to Pages**。

