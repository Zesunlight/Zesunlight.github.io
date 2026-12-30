# Zesunlight.github.io

个人博客，基于 GitHub Pages + Jekyll 远程主题 `jekyll/minima`，支持 Markdown 文字、图片与 MathJax 公式。云端自动构建，本地无需安装 Ruby。

## 目录结构

```
_config.yml                  站点配置（标题、主题、kramdown/MathJax）
_includes/custom-head.html   MathJax 3 注入点
index.md                     首页
_posts/                      文章（YYYY-MM-DD-英文名.md）
assets/images/               图片资源
```

## 写新文章

1. 在 `_posts/` 新建 `YYYY-MM-DD-英文短名.md`
2. 文件头示例（日期务必带 `+0800`）：

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-30 12:00:00 +0800
categories: [分类]
tags: [标签]
---
```

3. 图片放到 `assets/images/`，文中写 `![说明](/assets/images/文件名)`；HEIC 需先转 JPG / PNG / WebP。
4. 公式：行内 `$...$`，块级 `$$...$$`；行内含 `_` 时用 `{% raw %}...{% endraw %}` 包住。

## 发布

```bash
git add . && git commit -m "post: 标题" && git push
```

推送后由 GitHub Pages 自动构建，地址：<https://zesunlight.github.io>

发布设置入口：仓库 → **Settings → Pages → Build and deployment → Source: Deploy from a branch → master / (root)**。
