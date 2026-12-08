---
title: "部署教程：Hugo 博客发布到 GitHub Pages"
date: 2026-12-08T11:00:00+08:00
draft: false
tags: ["Hugo", "GitHub Pages", "部署"]
categories: ["建站"]
summary: "零服务器成本的博客上线方案：GitHub Actions 自动构建，推代码即发布。"
---

本文介绍如何把 Hugo 博客免费部署到 GitHub Pages，全程只需一个 GitHub 仓库。

## 原理

1. 把博客源码推送到 GitHub 仓库
2. GitHub Actions 自动运行 `hugo --minify` 构建静态页面
3. 构建产物发布到 GitHub Pages，获得免费公网地址

以后写文章只需要 `git push`，站点会自动更新。

## 操作步骤

### 1. 创建 GitHub 仓库

新建仓库（如 `hugo-blog`），把本地代码推上去：

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/hugo-blog.git
git push -u origin main
```

### 2. 开启 GitHub Pages

进入仓库 **Settings → Pages**，在 **Build and deployment** 中把 Source 设为 **GitHub Actions**。

### 3. 自动部署

仓库里已内置 `.github/workflows/hugo.yml` 工作流，推送代码后自动构建部署。

### 4. 修改站点地址

部署成功后，把 `hugo.toml` 里的 `baseURL` 改为实际地址：

```toml
baseURL = 'https://你的用户名.github.io/hugo-blog/'
```

## 写新文章

```bash
hugo new content posts/my-post.md
```

编辑完把 `draft: false` 改好，提交推送即可。

## 绑定自定义域名（可选）

在仓库 Settings → Pages 的 Custom domain 填入域名，并在 DNS 处添加 CNAME 记录指向 `你的用户名.github.io`。
