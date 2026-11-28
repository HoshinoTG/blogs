---
title: 用 Hugo + Stack 主题搭建博客并部署到 Cloudflare Pages
slug: hugo-stack-cloudflare
description: 从零记录这个博客的技术栈：Hugo、Stack 主题、git submodule 和 Cloudflare Pages。
date: 2026-11-28T11:00:00+08:00
lastmod: 2026-11-28T11:00:00+08:00
image: cover.jpg
categories:
    - 技术
tags:
    - Hugo
    - Stack
    - Cloudflare
    - 建站
---

这篇文章记录一下整站的搭建过程，方便以后重装或者迁移时直接照抄。

<!--more-->

## 技术栈

| 组件 | 说明 |
| --- | --- |
| 静态站点生成器 | Hugo（extended 版本） |
| 主题 | [Stack](https://github.com/CaiJimmy/hugo-theme-stack) v4 |
| 主题安装方式 | git submodule |
| 托管与 CI | Cloudflare Pages |

## 本地开发

主题是以 git submodule 的形式放在 `themes/hugo-theme-stack` 的，克隆仓库后要先拉取主题：

```bash
git clone git@github.com:HoshinoTG/blogs.git
cd blogs
git submodule update --init --recursive
```

启动本地预览（草稿也一起渲染）：

```bash
hugo server -D
```

默认地址是 `http://localhost:1313/`。

## 新建文章

新建文章时建议用 **page bundle** 的形式，这样封面图、插图可以直接放在文章目录里：

```bash
hugo new content post/my-post/index.md
```

然后把 `draft` 改成 `false`，写好正文即可。

## 站点配置

大部分个性化设置都在 `hugo.toml` 的 `params` 里：

- `params.sidebar`：头像、副标题、emoji
- `params.widgets`：首页和文章页的侧边栏小组件
- `params.article`：目录、阅读时间、版权声明
- `params.comments`：评论系统（默认关闭，可换成 giscus / waline 等）

头像和封面图片放在 `assets/img/` 或文章目录下，Stack 会自动做响应式图片处理。

## 部署到 Cloudflare Pages

在 Cloudflare Pages 里连接 GitHub 仓库后，构建配置填：

- **Framework preset**：Hugo
- **Build command**：`git submodule update --init --recursive && hugo --gc --minify -b $CF_PAGES_URL`
- **Build output directory**：`public`
- **环境变量**：`HUGO_VERSION` 设成本地使用的版本

之后每次 `git push` 到 `main` 分支，Cloudflare 都会自动构建并发布。

## 小结

整套东西维护起来成本很低：文章是纯 Markdown，主题跟着 submodule 走，构建交给 Cloudflare。剩下的事情就只有一件了——多写。
