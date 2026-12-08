# 杨小轩的博客（Hugo 版）

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题的个人博客，免费部署到 GitHub Pages，零服务器成本。

## 本地使用

```bash
# 本地预览（热更新）
hugo server

# 新建文章
hugo new content posts/my-post.md

# 构建（输出到 public/）
hugo --minify
```

> 已安装 Hugo Extended（Windows: `winget install Hugo.Hugo.Extended`）

## 写文章

文章放在 `content/posts/` 下，Front Matter 常用字段：

```yaml
---
title: "文章标题"
date: 2026-12-08T10:00:00+08:00
draft: false          # 改为 true 则不发布
tags: ["标签1", "标签2"]
categories: ["分类"]
summary: "文章摘要，显示在首页卡片中"
---
```

## 部署到 GitHub Pages

1. **创建 GitHub 仓库**（如 `hugo-blog`）并推送：

   ```bash
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/hugo-blog.git
   git push -u origin main
   ```

2. **开启 Pages**：仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。

3. **推送即发布**：每次 push 到 `main`，`.github/workflows/hugo.yml` 会自动构建并部署。

4. **修改站点地址**：部署成功后，把 `hugo.toml` 中的 `baseURL` 改为你的实际地址，如：

   ```toml
   baseURL = 'https://<你的用户名>.github.io/hugo-blog/'
   ```

   同时更新 `hugo.toml` 里的社交链接和 `content/about.md` 中的个人信息。

## 目录结构

```
hugo-blog/
├── content/posts/        # 博客文章（Markdown）
├── themes/PaperMod/      # 主题
├── hugo.toml             # 站点配置（标题、菜单、主题参数）
└── .github/workflows/    # 自动部署到 GitHub Pages
```

## 常用配置（hugo.toml）

| 配置项 | 说明 |
|--------|------|
| `title` | 站点标题 |
| `baseURL` | 站点地址（部署后改为实际 URL） |
| `params.defaultTheme` | 主题外观：auto / light / dark |
| `menu.main` | 顶部导航菜单 |
