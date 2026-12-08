---
layout: post
title: "把旧 Jekyll 博客升级到 4.4.1：构建通过之后，还要检查什么"
description: "一次实际升级中的依赖锁定、GitHub Actions 与 404 排错，以及如何区分构建成功和站点可用。"
date: 2026-12-08 00:00:00 +0800
excerpt_separator: "<!--more-->"
categories: [博客维护]
tags: [Jekyll, GitHub Pages, GitHub Actions]
---

维护旧博客时，最容易让人误判的信号，是日志里的“构建成功”。

本站这次升级中，Jekyll 4.4.1 已经能生成页面，新增的检查却失败了：错误页出现在 /404/index.html，而 GitHub Pages 需要根目录的 /404.html。这也是为什么升级不能只看依赖版本。

本文基于[本站升级 PR](https://github.com/U0Axuan/U0Axuan.github.io/pull/1)。截至本文写作时，官方最新稳定发布是 [Jekyll 4.4.1](https://github.com/jekyll/jekyll/releases/tag/v4.4.1)。后续阅读时请核对上游发布记录。

<!--more-->

## 模板版本不等于生成器版本

本站配置里的 version: v1.2.0，注释指的是 Jekyll Now 模板。改这个数字不会安装新版 Jekyll。

真正决定构建环境的是 Ruby、Gemfile 和安装过程。这次新增 .ruby-version，指定 Ruby 3.3；Gemfile 内容如下：

~~~ruby
source "https://rubygems.org"

gem "jekyll", "4.4.1"
gem "jekyll-theme-cayman", "~> 0.2"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-sitemap", "~> 1.4"
end
~~~

随后提交 Bundler 生成的 Gemfile.lock，记录实际解析的依赖版本。锁文件不能代替测试，但可以减少同一份源码在不同时间安装出另一组依赖的变化。

## 用项目自己的依赖构建

GitHub Pages 内置的 Jekyll 环境，与自己通过 Bundler 构建，是两条不同的路径。本站需要使用指定的 4.4.1，因此由 Actions 安装项目依赖、构建静态文件，再上传到 Pages。

核心步骤：

~~~yaml
- uses: ruby/setup-ruby@v1
  with:
    bundler-cache: true

- name: Build with Jekyll
  run: bundle exec jekyll build --trace
  env:
    JEKYLL_ENV: production
~~~

bundle exec 让命令使用当前项目解析的依赖，减少意外调用系统中另一份 Jekyll 的可能。

完整发布还需要上传 Pages artifact 和部署步骤。仓库的 Settings → Pages → Source 应选择 GitHub Actions，避免继续触发原有的分支构建。可以参考[本站工作流](https://github.com/U0Axuan/U0Axuan.github.io/blob/master/.github/workflows/jekyll.yml)，但复制到其他项目之前，需要检查默认分支、baseurl 和发布环境。

## 优先保留原有行为

这次没有重写主题，也没有更改原有文章的永久链接。兼容性调整集中在旧配置：

~~~yaml
# 旧配置中的 gems 改为 plugins
plugins:
  - jekyll-sitemap
  - jekyll-feed

sass:
  style: expanded
~~~

旧 Sass 写法中的 :expanded 改成字符串 expanded。插件则通过 Gemfile 安装，由 plugins 配置启用。

构建仍提示 Sass @import 的弃用警告。当前锁定的版本可以编译，不意味着旧语法可以永远保留。后续需要迁移到模块写法，并核对生成样式。隐藏警告不能解决未来兼容性问题。

## 给 404 明确指定输出位置

在本次构建中，原来没有显式永久链接的错误页被输出到 404/index.html。修复是在 404.md 的 front matter 中明确指定路径：

~~~yaml
---
layout: page
title: 404 - Page not found
permalink: /404.html
---
~~~

这里调整的是单个页面，没有顺便改动全站文章 URL。维护旧站时，局部修改更容易验证，也能减少已有外链失效的风险。

## 验证结果，不只验证退出码

本站的构建检查会验证首页、关于页面、两篇原有文章、404、CSS、RSS 和站点地图。最小检查可以这样写：

~~~bash
set -euo pipefail

for file in index.html 404.html style.css feed.xml sitemap.xml; do
  test -s "_site/$file" || {
    echo "Missing output: $file"
    exit 1
  }
done

test ! -e _site/Gemfile
test ! -e _site/vendor
~~~

另外检查了文章标题和样式中的已知内容，避免只有文件名正确，内容却不对。

[最终升级提交的构建与部署记录](https://github.com/U0Axuan/U0Axuan.github.io/actions/runs/48018345735)显示，这些检查和 Pages 部署均成功。但它不覆盖所有使用体验：图片是否失效、手机排版是否合适、评论是否可用，还需要单独核查。本次升级没有进行跨设备视觉验收，也没有测量升级前后的性能差异。

## 维护上的一点思考

静态博客结构简单，依赖却不只在 Gemfile 里。评论脚本、统计服务、图片地址和托管平台都会变化。

“升级到最新”适合当作维护的起点：明确依赖，保住链接，给关键页面增加检查，再逐项清理旧服务。这样下一次维护时，就能区分哪些结论有构建记录，哪些需要重新验证。

如果你也准备升级旧博客，可以先列出不能丢失的页面与链接，再开始改版本。那张清单往往比升级命令更有用。

## 参考与反馈

- [Jekyll 自动部署文档](https://jekyllrb.com/docs/deployment/automated/)
- [GitHub Pages 自定义工作流说明](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [本站升级变更](https://github.com/U0Axuan/U0Axuan.github.io/pull/1)

发现错误可通过[关于页面]({{ '/about/' | relative_url }})反馈。本文由 AI 协助整理，以公开代码和构建记录为依据。
