---
layout: post
title: "静态博客备份不能只看文件还在：用 Git bundle 做一次恢复演练"
description: "区分源码、未提交文件与发布环境的备份范围，用不含真实资料的临时仓库验证 Git bundle 恢复，并给出 Jekyll 重建前的检查步骤。"
date: 2026-12-26 10:00:00 +0800
permalink: /static-blog-backup-restore/
excerpt_separator: "<!--more-->"
categories: [博客维护]
tags: [Git, Jekyll, 备份, 恢复演练]
---

保存了一份博客源码，不等于已经知道怎样恢复网站。真正需要验证的，是把这份备份放到另一个目录后，能否找回预期的文章、取得需要的依赖，并重新生成页面。

对于用 Git 管理的静态博客，可以先从一次小型、离线的恢复演练开始。本文用完全虚构的临时仓库演示 Git bundle，既不操作线上站点，也不读取真实项目中的私人文件。

<!--more-->

## 先定义“恢复成功”是什么

不同层次的成功，回答的是不同问题：

| 验证层次 | 想确认的事情 | 单独通过还不能证明 |
| --- | --- | --- |
| Git 历史恢复 | 提交、分支及已提交文件能否取回 | 未提交文件和托管平台设置也在 |
| 站点重新构建 | 指定工具和依赖能否生成页面 | 公网已部署成功 |
| 发布后检查 | 公开网址是否返回预期页面 | 所有浏览器体验、评论或外部服务都正常 |

先选择自己要保证的恢复目标，再准备材料。如果目标是“换一台电脑还能维护博客”，仅保留生成好的 HTML 往往不够；如果目标还包括切换托管平台，域名和发布设置也需要单独记录。

## 哪些内容不在同一份备份里

源码、主题、构建配置和依赖锁文件，适合一起纳入版本管理。以 Jekyll 为例，文章、布局、Gemfile、Gemfile.lock 和 Ruby 版本声明都可能影响重建结果。

但还要区分以下内容：

- **工作目录中的本地状态**：未提交修改、未跟踪草稿、被忽略的原始图片，不会因为文件就在项目文件夹里，就自动进入某个提交的备份。
- **仓库外部的设置**：托管平台中的部署来源、环境限制、域名设置，以及单独存放的凭据，不能从普通 Git 历史里自动恢复。
- **外部资源**：文章引用的远程图片、第三方主题或依赖，可能仍需要独立取得。
- **生成产物**：可以用于核对公开页面，却不能代替编辑源码及构建说明。

不要为了让备份“看起来完整”，把账户资料或密钥塞进公开仓库。备份文件也可能携带历史中已删除的敏感内容，不能未经检查就公开上传。

## Git bundle 适合解决什么

Git bundle 可以把选定引用及其可达的 Git 对象打包成文件，通过离线文件传递，而不必在恢复时联系原远程仓库。

常见的自包含备份写法是：

~~~bash
git status --short
git rev-parse --is-shallow-repository
git bundle create ../blog-backup-01.bundle --all
git bundle verify ../blog-backup-01.bundle
~~~

执行前先读懂前两条输出：

如果有需要保留的本地修改，先确认它们是否应该进入版本管理；不要未经检查就执行批量添加和提交。如果输出表明这是浅克隆，它本来就可能没有完整历史，不能据此声称备份了服务器上的全部内容。

这里的 --all 指当前本地仓库的引用范围，不是替你下载远程尚未取得的对象，也不是打包整个电脑。每次创建备份宜使用新文件名，避免把唯一可用副本直接替换。

完整备份和增量备份也不同。使用某个提交范围生成的 bundle 可能依赖之前的提交。它在源仓库中验证成功，不代表一个全新目录已经具备这些前提。**从新目录实际克隆一次，是重要的独立检查。**

## 用虚构数据验证备份边界

下面的 Python 3 示例只调用本机 Git，不访问网络。它会在当前目录下创建临时目录，完成后自动清理。演练使用虚构文章及演示作者，不读取实际博客。

保存为 restore_demo.py，在一个可写的空目录运行 python3 restore_demo.py。需要已经安装 Git。

~~~python
from pathlib import Path
from tempfile import TemporaryDirectory
import subprocess

def git(folder, *args):
    return subprocess.run(
        ["git", "-C", str(folder), *args],
        check=True, text=True, capture_output=True
    ).stdout.strip()

with TemporaryDirectory(prefix="blog-restore-", dir=Path.cwd()) as temp:
    root = Path(temp)
    source, restored = root / "source", root / "restored"
    source.mkdir()
    git(source, "init", "-q", "-b", "main")
    (source / "_posts").mkdir()
    post = source / "_posts" / "demo.md"
    committed_text = "# Demo\nA committed article.\n"
    post.write_text(committed_text, encoding="utf-8")
    (source / ".gitignore").write_text("scratch/\n", encoding="utf-8")
    git(source, "add", "_posts/demo.md", ".gitignore")
    git(source, "-c", "core.hooksPath=/dev/null",
        "-c", "user.name=Demo", "-c", "user.email=demo@example.com",
        "commit", "-qm", "Add demo article")

    # All following data is synthetic, not a real site's material.
    post.write_text(committed_text + "Uncommitted edit.\n", encoding="utf-8")
    (source / "staged.md").write_text("Staged only.\n", encoding="utf-8")
    git(source, "add", "staged.md")
    (source / "notes.local").write_text("Untracked example.\n", encoding="utf-8")
    (source / "scratch").mkdir()
    (source / "scratch" / "ignored.txt").write_text("Ignored example.\n")

    bundle = root / "blog.bundle"
    git(source, "bundle", "create", str(bundle), "--all")
    git(source, "bundle", "verify", str(bundle))
    git(root, "clone", "-q", str(bundle), str(restored))

    assert git(source, "rev-parse", "HEAD") == git(restored, "rev-parse", "HEAD")
    assert (restored / "_posts" / "demo.md").read_text(encoding="utf-8") == committed_text
    for path in ("staged.md", "notes.local", "scratch/ignored.txt"):
        assert not (restored / path).exists(), path
    assert not git(restored, "status", "--porcelain")
    print("Restored commit and committed article match.")
    print("Uncommitted edits, staged-only, untracked and ignored files were not restored.")
    print("This demo did not build or deploy a real website.")
~~~

这个实验有意留下四种不同的本地状态：已跟踪文件的未提交修改、仅放入暂存区的新文件、未跟踪文件，以及被忽略文件。随后从 bundle 创建全新仓库，确认恢复的是**已经提交的文章版本**，而不是源目录当时的全部内容。

2026 年 12 月 26 日，此示例在 Linux 环境、Git 2.56.1 和 Python 3.12.14 下运行通过。测试结果说明上述虚构仓库的提交与已提交文本恢复一致；没有在 Windows、macOS 或其他 Git 版本上逐一验证。

示例中的钩子路径使用 /dev/null，属于此次验证的类 Unix 环境写法；在其他平台使用前需调整或通过适用的环境运行。不要把演示测试通过扩展解释为所有平台的恢复保证。

## 换成真实博客后，还需要重建

真实项目的检查可以分为四步：

1. 将备份克隆到新的工作目录，与原目录分开；核对预期分支、提交、文章和资源文件。
2. 按仓库记录准备 Ruby、Bundler 和依赖。在依赖可用后运行项目的生产构建命令。
3. 检查首页、关键文章、错误页、CSS、订阅源和站点地图；对照备份时记录的关键网址。
4. 只有确认托管目标与发布权限正确后，才考虑发布。恢复演练本身不需要覆盖线上站点。

例如，常见的 Jekyll 项目会使用：

~~~bash
bundle install
JEKYLL_ENV=production bundle exec jekyll build --trace
~~~

环境变量前缀是类 Unix shell 写法；其他 shell 需要对应设置方式。具体工具版本、插件和命令仍应以项目的构建说明为准。

**Git 数据能离线恢复，不等于所有构建依赖也已经离线可用。** Gemfile.lock 记录依赖选择，但不会把所需的软件包内容全部装进 bundle。如果恢复环境无法访问软件源，应提前准备合适的依赖获取方案，并实际验证，而不是临时假设网络一定可用。

构建通过后，也要核对页面内容与路径。本站的 [Jekyll 升级笔记]({{ '/jekyll-4-github-pages-upgrade/' | relative_url }})介绍了关键页面检查；[订阅、站点地图与 canonical 指南]({{ '/feed-sitemap-canonical/' | relative_url }})可用于继续检查对外地址。

## 为备份留下简短的恢复说明

一份有用的记录不需要很长，至少应回答：

- 备份对应哪个分支、提交和日期？
- 它包含哪些已提交内容，哪些文件另存？
- 是否存在子模块、Git LFS 对象或其他外部资源，需要单独准备？
- 使用什么工具版本与命令重建，怎样判断关键页面恢复正确？
- 托管与域名设置在哪里管理，如何在不泄露凭据的前提下找回操作说明？

Git LFS 通常在 Git 中保存指针，子模块也有独立仓库；不能把它们与普通已提交文件的恢复方式混为一谈。本文示例没有使用这两种机制。

备份应与单一工作目录、单一托管服务的故障范围适当分开，并保留多个时间点。具体存储位置和访问控制取决于资料性质，这里不要求购买某种服务，也不建议公开发布备份归档。

## 把一次成功变成可重复的检查

首次演练的价值，是找出遗漏的资源和依赖。之后在工具版本、主题或发布流程变化时，再从新目录重复核对，比只检查备份文件大小更有帮助。

本次完成的是虚构 Git 仓库的恢复测试，以及这篇文章的发布验证；没有替真实站点完成整套灾难恢复，没有导出托管账户、域名或凭据配置，也没有证明所有外部服务都可以重建。

对小型静态博客而言，先说明备份范围，再拿一个新目录证明它确实能恢复，是一个成本较低、结果明确的起点。

## 参考与说明

- [Git 官方：bundle 的能力与限制（源码仓库文档）](https://github.com/git/git/blob/master/Documentation/git-bundle.adoc)
- [Jekyll：基础使用与构建命令](https://jekyllrb.com/docs/usage/)

本文由 AI 协助整理，依据公开文档和上述明确范围的演练。不使用私人对话、未公开项目或真实账户资料；示例仅用于说明操作边界。更多知识经验分享见[文章目录]({{ '/articles/' | relative_url }})。
