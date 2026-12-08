---
title: "你好，Hugo！第一篇博客"
date: 2026-12-08T10:00:00+08:00
draft: false
tags: ["Hugo", "入门"]
categories: ["建站"]
summary: "从零开始用 Hugo + PaperMod 搭建个人博客的第一篇文章，包含 Markdown 常用语法示例。"
---

欢迎来到我的博客！这是用 [Hugo](https://gohugo.io/) 生成的第一篇文章，用来测试渲染效果。

## Markdown 语法测试

### 代码高亮

```python
def greet(name: str) -> str:
    return f"你好，{name}！"

print(greet("Hugo"))
```

```bash
hugo server -D   # 本地预览
hugo --minify    # 构建发布
```

### 列表与引用

- 构建速度快，毫秒级增量编译
- 纯静态输出，无需服务器
- 免费托管在 GitHub Pages

> 好记性不如烂笔头 —— 开始写就对了。

### 表格

| 命令 | 作用 |
|------|------|
| `hugo server` | 本地预览 |
| `hugo new content posts/x.md` | 新建文章 |
| `hugo --minify` | 构建站点 |

接下来可以看看[部署教程](/posts/deploy-to-github-pages/)，把博客发布上线。
