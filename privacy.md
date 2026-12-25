---
layout: page
title: 隐私说明
permalink: /privacy/
---

更新日期：2026 年 12 月 25 日。

本说明描述当前博客配置；接入统计或广告服务时，会随实际使用情况更新。

## 网站托管

本站由 GitHub Pages 托管。浏览器访问时会向托管方发送正常的网络请求，托管方可能按照其政策处理 IP 地址、请求日志等信息。详见 [GitHub 隐私声明](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)。

## 第三方资源与评论

页面可能从第三方服务器加载头像或文章图片。文章不会自动加载 Disqus；只有点击「加载评论（Disqus）」后，浏览器才会向 Disqus 发送请求。评论能否显示取决于服务配置和可用性。第三方服务可能按其政策使用 Cookie 或其他标识，详见 [Disqus 隐私政策](https://disqus.com/privacy-policy/)。

## 鼠标控制工具

本站独立的 FB35CS 与 WM70II 控制页没有接入第三方广告或统计脚本，也没有配置上传接口。FB35CS 将动作设置保存在当前浏览器本地，生成的书签脚本包含当时的配置；WM70II 通过 WebHID 在用户授权后访问匹配设备，并在本地保存自动应用选项。相关授权和数据与网站来源、浏览器有关，清理站点数据可能将其移除。不要在反馈中提交设备序列号或私人网页内容。

## 统计与广告

{% assign web_analytics_token = site.cloudflare_web_analytics_token | default: '' | strip %}
{% if web_analytics_token != '' %}
本站使用 [Cloudflare Web Analytics](https://developers.cloudflare.com/web-analytics/data-metrics/) 统计页面浏览量、访问来源和加载性能，用于了解哪些页面有人阅读并改进网站。启用统计的页面会向 Cloudflare 发送统计请求。Web Analytics 不以 Cookie 或浏览器指纹识别访客；浏览器拦截等原因可能使统计少于实际访问。详见 [Cloudflare 隐私政策](https://www.cloudflare.com/privacypolicy/)。
{% else %}
目前未启用网站访问统计服务。
{% endif %}

本站首页使用 AdSense 账号验证元标签；正式文章可加载 AdSense 代码。历史归档、目录、关于、隐私、错误页和独立工具、游戏运行页不接入广告代码。正式文章加载时浏览器可能向 Google 广告服务发送请求，是否展示广告取决于平台审核和账号设置。

Google 及其合作伙伴可能使用 Cookie 或其他标识来投放广告、衡量效果及防范滥用。详见 [Google 如何使用来自使用其服务的网站或应用的信息](https://policies.google.com/technologies/partner-sites)和 [Google 广告技术说明](https://policies.google.com/technologies/ads)。你可以通过 [Google 我的广告中心](https://myadcenter.google.com/)管理 Google 广告个性化偏好，也可以在浏览器中管理 Cookie；这些设置的作用范围由相应服务决定。

## 联系

隐私相关问题请联系 [u0axuan@gmail.com](mailto:u0axuan@gmail.com)，并附上相关页面地址。

