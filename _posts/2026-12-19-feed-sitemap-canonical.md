---
layout: post
title: "RSS/Atom、站点地图和 canonical：让读者找到文章，也让网址保持一致"
description: "区分订阅源、sitemap.xml 与 canonical 的用途，附 Jekyll 配置、Python 检查示例和常见误区，不把抓取或收录当作保证。"
date: 2026-12-19 10:00:00 +0800
permalink: /feed-sitemap-canonical/
excerpt_separator: "<!--more-->"
categories: [博客维护]
tags: [Jekyll, Atom, 站点地图, canonical]
---

博客发布新文章后，通常有三个不同的问题：老读者怎样收到更新，搜索引擎怎样发现页面，同一篇文章出现多个网址时应该以哪个为主。

订阅源、站点地图和 canonical 分别参与解决这些问题。它们可以互相配合，却不能互相替代。把三者都加上，也不意味着文章会立即被收录或排名提高。

本文以静态博客为例，说明各自的工作方式，以及如何检查生成结果。

<!--more-->

## 先把用途分清楚

| 机制 | 主要用途 | 不等于什么 |
| --- | --- | --- |
| RSS / Atom 订阅源 | 让阅读器获取文章条目与更新 | 不是给所有访客发送通知 |
| sitemap.xml | 向搜索引擎提供希望发现的网址 | 不是收录或排名保证 |
| canonical | 声明相同或相近内容的首选网址 | 不是跳转，也不是访问权限控制 |

如果只想让读者持续阅读，先给出清晰的订阅入口；如果想帮助搜索引擎发现内容，再检查站点地图和站内链接。存在重复网址时，还需要让 canonical 与这些入口保持一致。

## 订阅源：把更新交给读者的阅读器

支持订阅的阅读器会获取源文件，解析文章标题、链接、时间等信息，再按自身的更新策略展示新条目。用户可以自行选择是否订阅、使用什么软件以及多久刷新一次。

平常说“RSS 订阅”时，经常也包括 Atom。不过它们不是同一种 XML 格式。判断格式要看文档结构，不能只看文件名是否叫 feed.xml。

例如，Atom 的根元素及命名空间类似：

~~~xml
<feed xmlns="http://www.w3.org/2005/Atom">
  <!-- 站点信息与 entry 条目 -->
</feed>
~~~

jekyll-feed 生成的就是 Atom。要让软件在 HTML 中发现这个入口，可以在 head 中放入：

~~~html
<link rel="alternate"
      type="application/atom+xml"
      title="示例博客的更新"
      href="https://example.com/feed.xml">
~~~

这里使用示例域名，不是要把它复制成自己的网站地址。页面上的可见“订阅”链接同样有价值：不是每个读者都知道浏览器源码中有这个声明。

还要注意，订阅源可能只包含最近若干篇文章，而站点地图可以包含更多页面。两个文件中的条目数量不一致，并不一定是故障。

## 站点地图：提供网址，不替搜索引擎作决定

普通 XML 站点地图以 urlset 为根元素，每个 url 中通过 loc 给出一个完整网址：

~~~xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/guides/backups/</loc>
  </url>
</urlset>
~~~

Google 的公开文档明确说明：站点地图帮助发现网址，但不保证其中所有内容都会被抓取和编入索引。页面也可能通过站内链接等其他路径被发现。

因此，需要同时维护以下几件事：

- 列出的地址应该是希望被发现的规范网址，而不是错误路径、临时地址或需要登录的私人页面。
- 内容页应当能从正常导航或相关文章到达，不要只依赖 XML 文件。
- lastmod 应反映有依据的修改时间，不宜为了看起来“常更新”而在每次构建时刷新所有页面的日期。
- 从站点地图中删除一个网址，不等于搜索引擎立即删除对应页面；访问限制与搜索移除有各自的机制。

robots.txt 中的 Sitemap 行可以指向站点地图，但它也不是抓取成功的回执：

~~~text
Sitemap: https://example.com/sitemap.xml
~~~

大型站点还可能使用 sitemapindex，再指向多份站点地图。检查工具应区分它与普通 urlset，不要把没有直接 url 子元素的索引文件误判为“没有任何网页”。

## canonical：为重复内容提供首选网址

假设下面两个地址展示同一篇文章：

~~~text
https://example.com/guides/backups/
https://example.com/guides/backups/?utm_source=reader
~~~

带参数的页面可以在 HTML 的 head 中声明：

~~~html
<link rel="canonical"
      href="https://example.com/guides/backups/">
~~~

这不会让浏览器自动跳转，也不会阻止带参数的网址被访问。它是在说明首选地址。Google 将 rel=canonical 视为规范化的强信号，但仍可能结合其他信号选择不同的规范网址。

有几个容易犯的错误：

**把所有文章都指向首页。** 每篇独立文章通常应指向自己的首选地址，而不是用首页替代所有内容。

**模板、站点地图与内部链接相互矛盾。** 例如模板声明 HTTPS 地址，站点地图却持续给出另一套域名或路径。这会增加理解成本，应该统一来源和生成规则。

**用 canonical 保护私人页面。** 它没有权限控制能力。私人内容需要真正的身份验证与访问控制，不能靠一个 HTML 标签隐藏。

为避免相对路径解析上的歧义，规范网址宜明确写成完整的绝对地址。迁移网站时，还需要结合适当的重定向、站内链接和站点地图更新，不能只改一个标签就认定迁移完成。

## Jekyll 中从同一个站点地址生成链接

对于 Jekyll 4.x 的常见配置，站点 origin 和部署子路径应分开表达：

~~~yaml
url: "https://example.com"
baseurl: ""

plugins:
  - jekyll-feed
  - jekyll-sitemap
~~~

如果部署在 example.com/blog 下，通常保持 url 为 origin，再把 baseurl 设为 /blog。插件仍需通过项目依赖安装；上面的 YAML 不是完整安装过程。

使用插件支持的绝对地址生成方式，通常比在多个模板中手工拼接域名更容易维护。拼接时尤其要检查路径中的多余斜杠。协议里的 https:// 是正常语法，不能为了“去重斜杠”把它改成 https:/。

已有订阅者的网站还应尽量保持 feed 地址稳定。如果需要迁移入口，要查阅托管平台和阅读器可用的迁移方式，而不是只在页面上换一个新链接。

## 一个可复用的构建后检查

下面的 Python 3 示例只使用标准库，检查本地 _site 目录中的 **Atom feed 和普通 urlset 站点地图**。先完成自己的 Jekyll 生产构建，再将代码保存为 check_discovery.py，在项目根目录运行 python3 check_discovery.py。

~~~python
from pathlib import Path
from urllib.parse import urlsplit
import xml.etree.ElementTree as ET

site = Path("_site")
atom = "{http://www.w3.org/2005/Atom}"
sm = "{http://www.sitemaps.org/schemas/sitemap/0.9}"

feed = ET.parse(site / "feed.xml").getroot()
sitemap = ET.parse(site / "sitemap.xml").getroot()

assert feed.tag == atom + "feed", "预期是 Atom feed"
assert sitemap.tag == sm + "urlset", "此示例不处理 sitemapindex"

entries = feed.findall(atom + "entry")
locations = sitemap.findall(sm + "url/" + sm + "loc")
assert entries, "订阅源没有文章条目"
assert locations, "站点地图没有网址"

for location in locations:
    value = (location.text or "").strip()
    parsed = urlsplit(value)
    assert parsed.scheme in ("http", "https") and parsed.netloc, value
    assert "//" not in parsed.path, value

print("Atom 条目数：", len(entries))
print("站点地图网址数：", len(locations))
~~~

这个示例偏向小型静态博客。它有意把空源视为异常；刚建站、尚无文章时需要调整预期。路径中确实需要连续斜杠的特殊站点，也不能照搬最后一项断言。

它不是完整协议验证器，也不检查每个目标的 HTTP 状态、重定向、canonical 是否正确、搜索引擎是否能抓取，或阅读器是否已更新。检查通过，只说明这些明确写出的条件成立。

## 再检查真正对外提供的文件

本地构建正确，不代表线上一定已经换成同一份文件。发布后，可以依次核对：

1. 请求线上 feed 和站点地图，查看最终 HTTP 状态、实际正文和 XML 根元素；不要把错误页返回的 200 当成成功。
2. 查看一篇文章的 HTML，确认 head 中只有一个符合预期的 canonical。
3. 对照可见导航、订阅入口和站点地图中的网址，检查协议、域名、子路径与尾斜杠策略。
4. 最后到阅读器或搜索平台观察各自的结果，不把文件可访问当成外部服务已经处理完成。

2026 年 12 月 19 日，为核对本文示例，读取了本站公开的 feed.xml、sitemap.xml 和一篇文章页面：响应均为 200，前两者能解析为 Atom feed 与 urlset；文章的 canonical 指向预期的公开地址。文中的 Python 示例也在这些公开 XML 的本地副本上运行通过。

这些结果只描述本次检查，没有证明搜索收录、排名、阅读量或移动端视觉体验。本文未访问任何私人账户报表。

## 给维护者的一点建议

把“谁来发现内容”“更新通过什么入口传播”“哪一个网址是首选”分别想清楚，再把三处配置统一起来。检查项不必很多，但每个结果都应该能回答一个具体问题。

如果只看见文件存在就结束检查，容易遗漏错误内容和地址；如果把所有成功都解释为“搜索优化见效”，又会超出证据。更稳妥的做法是，先保证发布产物正确，再观察外部服务和读者的真实反馈。

更多实践可参考本站的 [Jekyll 升级笔记]({{ '/jekyll-4-github-pages-upgrade/' | relative_url }})；持续更新可以使用[本站订阅源]({{ '/feed.xml' | relative_url }})，或从[文章目录]({{ '/articles/' | relative_url }})查找主题。

## 参考资料与验证范围

- [jekyll-feed：Atom 生成与配置说明](https://github.com/jekyll/jekyll-feed)
- [jekyll-sitemap：站点地图生成与配置说明](https://github.com/jekyll/jekyll-sitemap)
- [Google：站点地图概述](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview?hl=zh-cn)
- [Google：合并重复网址](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls?hl=zh-cn)

本文面向静态博客维护，示例配置参照本站公开使用的 Jekyll 4.4.1 及相关插件；其他生成器、订阅格式或站点地图索引需要相应调整。文章由 AI 协助整理，依据公开文档与上述明确范围的检查，不包含未公开项目、账户资料或私人对话。

## 继续排查

文章部署后仍搜不到？看 [GitHub Pages 博客不收录：用 Search Console 逐步排查](/github-pages-not-indexed/)，先确认线上页面，再看 Google 的抓取与收录状态。
