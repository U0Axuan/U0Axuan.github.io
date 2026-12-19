---
layout: post
title: "GitHub Pages 博客不收录怎么办？用 Search Console 逐步排查"
description: "GitHub Pages 部署成功但 Google 搜不到？从检查文章 URL、sitemap.xml、canonical 到 Search Console 网址检查，按症状逐项排除。"
date: 2026-12-19 16:30:00 +0800
permalink: /github-pages-not-indexed/
excerpt_separator: "<!--more-->"
categories: [博客维护]
tags: [GitHub Pages, Jekyll, Search Console, SEO]
---

GitHub Pages 显示部署成功，Google 却搜不到文章？先用 Search Console 的「网址检查」查**那篇文章的完整网址**。部署成功、Google 收录、获得搜索点击是三件事。先确定卡在哪一步，不用一上来就换主题或改网址。

<!--more-->

## 1. 先确认文章真的能打开

打开 GitHub 仓库的 **Actions**，找到默认分支最近一次 Pages 部署。PR 上的 Jekyll 构建通过，不等于正式站点已经发布。再用无痕窗口打开文章的完整网址；遇到 404，先核对 **Settings → Pages** 的发布来源和文章的 `permalink`，不要先点「请求编入索引」。

也可以在 Windows PowerShell 看实际响应。这条命令会跟随重定向，显示最终状态码和网址：

~~~powershell
curl.exe -sS -L -o NUL -w "HTTP %{http_code} %{url_effective}\n" "https://u0axuan.github.io/feed-sitemap-canonical/"
~~~

把引号中的网址换成自己的文章地址。即使状态码是 200，也要看页面显示的是不是那篇文章，而不是首页、软 404 或登录页。

## 2. 对照站内链接、站点地图和 canonical

以本站的[订阅与站点地图指南](/feed-sitemap-canonical/)为例：

- 在[文章目录](/articles/)能点进文章。新文章如果只靠站点地图被发现，补一个读者真会点击的站内链接。
- 在 [sitemap.xml](/sitemap.xml) 搜索 `https://u0axuan.github.io/feed-sitemap-canonical/`。建议列出想被收录的最终网址，而不是临时预览或跳转前的地址。
- 在文章页面源码里找 `rel="canonical"`，核对它是否指向这篇文章的首选网址。不要把所有文章的 canonical 都写成首页。
- 若怀疑抓取受阻，再检查 `robots.txt`、HTML 的 robots meta 和响应头 `X-Robots-Tag`。抓取限制与 `noindex` 不是同一件事：如果禁止抓取，Google 可能就看不到页面上的 `noindex`。

对自己的站，首次可以在 Search Console「站点地图」提交站点地图。以后更新文章不必每次重复提交；站点地图显示成功也不代表每个网址已收录。

## 3. 用 Search Console 的结果决定下一步

| 看到的状态 | 优先做什么 |
| --- | --- |
| 已发现，尚未编入索引 | 检查页面是否可访问，能否从首页或目录点进去，再查看上次抓取信息。 |
| 已抓取，尚未编入索引 | 看页面是否有独立价值，是否和现有文章近乎重复，或返回了空正文。不用反复提交同一个 URL。 |
| Google 选择了不同的规范网页 | 对比「用户声明的规范网址」和「Google 选择的规范网址」。如果选错，统一站内链接、站点地图和 canonical。 |
| 网址已在 Google 上，但没什么点击 | 去「效果」报告按页面筛选，分别看展示、点击和查询。先看有没有展示，再决定是调整选题还是改标题。 |

「测试实际网址」检查的是**现在**能否访问，不等于已进入索引。把 404、错误 canonical 等明显问题修好后，可以对少量重点网址请求编入索引，但不能保证收录时间或排名。

**最短排查顺序：** 正式部署 → 浏览器打开文章 → 目录、sitemap 和 canonical 地址一致 → 网址检查 → 看展示与点击。没确认问题前，别为了“重新收录”改掉已在用的永久链接。

## 参考

- [GitHub Docs：排查 GitHub Pages 404](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites)
- [Google：网址检查工具](https://support.google.com/webmasters/answer/9012289)
- [Google：请求重新抓取](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
- [本站：用 Jekyll 4 构建和部署 GitHub Pages](/jekyll-4-github-pages-upgrade/)
