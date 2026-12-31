---
layout: post
title: "排版测试：文字、图片与公式"
date: 2026-12-30 12:00:00 +0800
categories: [排版]
tags: [Jekyll, KaTeX]
---

这是博客的第一篇文章，用来验证三类内容能否正常显示。

## 1. 文字

支持 **加粗**、*斜体*、行内代码 `E = mc^2`、列表与引用：

- 标题与段落
- 有序 / 无序列表
- 表格与代码块

> 先给答案，再给背景。

| 内容 | 支持方式                                          |
| ---- | ------------------------------------------------- |
| 文字 | Markdown 原生                                     |
| 图片 | 放到 `assets/images/`，用绝对路径引用             |
| 公式 | MathJax 3，通过 `_includes/custom-head.html` 注入 |

```python
def square_sum(n):
    return n * (n + 1) * (2 * n + 1) // 6
```

## 2. 图片

![自然数平方和几何示意](/assets/images/demo-formula.svg)

图片放在仓库的 `assets/images/` 目录下，文中用 `/assets/images/文件名` 引用。HEIC 格式浏览器不支持，发布前需要转成 JPG、PNG 或 WebP。

## 3. 公式

行内公式：$a^2 + b^2 = c^2$。

含下标的行内公式需要包一层 `raw`，避免 kramdown 把 `_` 当作斜体语法：{% raw %}$x_1 + x_2 + \cdots + x_n${% endraw %}。

块级公式（自然数平方和）：

$$
\sum_{i=1}^{n} i^2 = \frac{n(n+1)(2n+1)}{6}
$$

以及二元柯西不等式：

$$
(a_1 b_1 + a_2 b_2)^2 \le (a_1^2 + a_2^2)(b_1^2 + b_2^2)
$$

---

如果以上文字、图片、公式都显示正常，这套排版骨架就可以开始写正式文章了。
