# 博客推广素材与执行记录

日期：2026-12-09。范围：搜索优化与推广文案；未在外部平台发帖，未购买流量或广告。

## 定位

Axuan 的技术笔记：面向维护个人网站和小型项目的读者，提供有来源、有步骤、有验证边界的技术知识分享。不使用私人对话、未公开项目、账户资料或任何机密隐私作为推广素材，不夸大访问量或效果。

## 首篇文章推广文案

### 技术社区摘要

标题：旧 Jekyll 博客升级到 4.4.1，为什么构建成功还不够？

正文：本站最近完成一次旧 Jekyll 博客升级。文章记录了依赖锁定、GitHub Actions 构建发布，以及错误页生成到 /404/ 而非 /404.html 的排查与修复，并附公开 PR 和构建记录。适合准备维护旧 GitHub Pages 博客的读者参考；文中也明确了尚未做的跨设备视觉和性能验证。

全文：https://u0axuan.github.io/jekyll-4-github-pages-upgrade/

有相似项目经验或发现错误，欢迎交流。发布到社区前应核对相关板块是否允许个人博客链接，避免重复投递。

### 社交分享短文

维护旧博客时，“构建成功”不等于每个页面都可用。这篇技术笔记用一次公开的 Jekyll 升级记录，说明依赖锁定、Actions 发布和 404 检查，步骤与依据都放在文中：
https://u0axuan.github.io/jekyll-4-github-pages-upgrade/

### 简短简介

Axuan 的技术笔记｜可复现的技术实践、个人网站维护与开源工具经验。阅读：https://u0axuan.github.io/ ｜订阅：https://u0axuan.github.io/feed.xml

## 搜索收录下一步

需要站长登录自己的 Google Search Console，添加 URL 前缀属性 https://u0axuan.github.io/。github.io 子域不宜按可控制父域 DNS 的方式验证；使用 Google 提供的 HTML 元标记或文件等可用验证方式。只提供公开验证标签/文件即可，勿提交密码、验证码或私人报表。

验证后提交：https://u0axuan.github.io/sitemap.xml
在“网址检查”中检查首页、目录与正式文章；只有实际具备权限并完成操作，才记录为已提交。AdSense 站点验证不能当作 Search Console 已验证的证据。

Google Search Console：https://search.google.com/search-console
Google 入门文档：https://developers.google.com/search/docs/fundamentals/seo-starter-guide

## 衡量方法

目前未连接可用流量报表，不能确认新增阅读量。获得站长自愿提供的 Search Console 数据后，记录改动日期，观察连续四周的曝光、点击、查询词、页面收录情况。搜索点击不等于全部阅读量。以后若要区分社交渠道，可采用 UTM 参数，但参数本身不会自动建立访问统计。

不要把链接可打开、CI 成功、结构化数据存在写成收录成功、排名提升或新增读者。未购买流量、不制造广告点击，推广文案不诱导广告点击。

## 后续内容衔接

继续按周六知识分享计划，优先覆盖博客维护、RSS/站点地图、发布排错等紧密相关主题；每篇有实际价值后再推广，站内通过目录与订阅承接读者。不要为了搜索词大量生成薄内容或重复文章。
