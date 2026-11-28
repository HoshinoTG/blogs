---
title: 你好，世界
slug: hello-world
description: 博客的第一篇文章，顺便介绍一下这里会写些什么。
date: 2026-11-28T10:00:00+08:00
lastmod: 2026-11-28T10:00:00+08:00
image: cover.jpg
categories:
    - 随笔
tags:
    - Hugo
    - Stack
    - 建站
---

折腾了很久，终于把博客重新搭起来了。

这次用的是 **Hugo + Stack 主题**，构建速度飞快，部署在 Cloudflare Pages 上，推送到 GitHub 之后就会自动发布。

<!--more-->

## 为什么会重新建站

之前用过几个博客系统，最后都不了了之。问题倒不是出在工具上，而是写作的流程太重了：

- 打开网页后台
- 等编辑器加载
- 写完还要点名主题的毛病

现在这套流程简单了很多，写文章就是新建一个 Markdown 文件：

```bash
hugo new content post/my-new-post/index.md
hugo server -D
```

预览没问题，`git push` 一下，Cloudflare 就会自动构建并部署。

## 这里会写什么

大概会是一些不太成体系的东西：

1. **技术笔记**：踩过的坑、读过的源码、验证过的方案
2. **折腾记录**：自建服务、软路由、各种配置
3. **生活碎片**：偶尔也写点和技术无关的

> 写下来，是为了以后能少踩一次同样的坑。

如果某篇文章刚好帮到了你，那就再好不过了。
