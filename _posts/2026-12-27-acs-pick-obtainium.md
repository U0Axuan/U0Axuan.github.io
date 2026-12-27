---
layout: post
title: "GitHub 下载的 APK 怎么更新？用 Obtainium 跟踪开源应用"
description: "以 Material Files 的真实 GitHub 发布文件为例，用 Obtainium 管理 APK 更新，区分发布标签、安装包和签名，避免选错发行渠道。"
date: 2026-12-27 10:55:00 +0800
permalink: /acs-pick-obtainium/
excerpt_separator: "<!--more-->"
categories: [ACS 应用推荐]
tags: [Obtainium, Android, APK, GitHub]
acs_app: imranr98/obtainium
---

从 GitHub 装了几个实用的 Android 应用，过一段时间却不知道哪些出了新版。每个仓库都打开一次很麻烦，订阅 Release 又不等于能直接安装升级。**Obtainium** 适合把这些原作者的发布地址集中到一个更新清单里。

<!--more-->

## 先从 ACS 安装 Obtainium

打开 Android China Setup（ACS），在「应用与文件」中搜索 **Obtainium**，确认项目为 [ImranR98/Obtainium](https://github.com/ImranR98/Obtainium)，下载并按 Android 的安装提示确认。没装 ACS 的读者可以先从 [ACS 正式发布页](https://github.com/U0Axuan/android-china-setup/releases/latest) 下载 Android-China-Setup.apk，更多说明见 [ACS 应用目录介绍](/android-china-setup/)。

截至 2026 年 12 月 27 日，[ACS 在线目录](https://github.com/U0Axuan/android-china-setup/blob/main/catalog/apps.json) 中 Obtainium 的记录版本为 v1.7.5，而 [原项目最新正式发布](https://github.com/ImranR98/Obtainium/releases/tag/v1.7.6) 已是 v1.7.6。目录记录不是实时安装结果：先刷新目录和检查发布版本，若仍无法辨认最新版本，可打开原项目发布页核对，不要把目录里的数字当成下载包的证据。

Obtainium 使用 GPL-3.0，v1.7.6 的[构建配置](https://github.com/ImranR98/Obtainium/blob/v1.7.6/android/app/build.gradle.kts) 声明最低 Android 8.0；ACS 客户端本身需要 Android 11 或更新版本。

## 实例：只跟踪 Material Files 的 GitHub 安装包

假设已经通过 GitHub 官方通用 APK 安装了上期介绍的 [Material Files](/acs-pick-material-files/)，想在以后收到新版提示，而不改变安装渠道。

1. 在 Obtainium 的应用列表中点击添加按钮，输入 https://github.com/zhanghai/MaterialFiles 。
2. 确认来源类型为 GitHub、项目归属正确，保持跟踪正式版，不把预发布版混入更新清单。
3. 查看候选 APK。Material Files [v1.7.5 发布页](https://github.com/zhanghai/MaterialFiles/releases/tag/v1.7.5) 现在提供两个 APK，名字很接近。如果原来使用的是 GitHub 官方通用包，可以在 APK 文件名正则筛选项目中填写下面这条规则，再保存该应用。

~~~regex
^app-release-universal\.apk$
~~~

用发布页实际列出的文件名验证这条规则，结果如下：

| 候选 APK | 是否匹配 | 为什么 |
| --- | --- | --- |
| app-release-universal.apk | 是 | 与项目 README 指向的 GitHub 通用包对应 |
| app-release-fdroid.apk | 否 | 另一发行构建，不能仅因版本相同就视为相同安装渠道 |

这是针对 Material Files 当前文件命名的**可复核示例**，不是适用于所有项目的通用表达式；开发者改名后也需重新验证。若应用原来来自 F-Droid 或 Google Play，不要直接套用此配置覆盖安装。先核对包名、签名及来源，保持原有发行渠道通常更省心。

4. 保存后查看项目详情中的版本、发布日期和更新日志。先手动检查一次，真的需要升级时再下载，阅读系统安装提示。初次使用不必开启后台静默安装，也不需要为此授予 Root。

## 有更新却装不上，先判断是哪一步出了问题

| 现象 | 先检查什么 | 建议 |
| --- | --- | --- |
| 发布页已有新版本，列表仍显示旧版本 | 是否检查成功、正式版筛选是否正确 | 手动检查；如果是 GitHub 限流或网络错误，稍后再试，不能据此判断项目没更新 |
| 发现多个 APK 或筛选无结果 | 文件名、架构、发行渠道，是否与原安装一致 | 打开发布页核对，更新筛选规则；不确定时停止安装 |
| 新标签已出现，但系统提示不能覆盖安装 | 包名、Android 版本号及签名是否一致 | 查阅上游升级说明，不要为了装上新版直接卸载旧版，先备份重要数据 |

发布标签、APK 内部版本和签名是不同的东西。Obtainium v1.7.6 的[更新记录](https://github.com/ImranR98/Obtainium/releases/tag/v1.7.6) 就包含读取实际 APK 版本、修正架构筛选等改进。它们能改善版本识别，但不能替代应用来源和安装兼容性的核查。若还在用旧版，某些界面选项可能不同。

## ACS 和 Obtainium 怎么搭配？

- **ACS**：适合发现、筛选和下载目录已收录的应用，并查看原项目资料。
- **Obtainium**：适合主动维护自己选定的发布源，尤其是目录之外、需要单独跟踪或筛选 APK 的项目。
- **系统应用商店**：对已经由商店稳定管理升级的软件，继续使用原商店一般最简单。

没有必要让多个工具同时自动安装同一应用的更新。Obtainium 的设置中还提供导入、导出功能，换机前可保存自己的跟踪清单；导出时不要包含不必要的访问令牌等秘密信息。这只能备份跟踪配置，不等于备份各应用的数据。

[**打开 ACS 发布页，安装后搜索 Obtainium**](https://github.com/U0Axuan/android-china-setup/releases/latest)

参考：[Obtainium 原项目与验证信息](https://github.com/ImranR98/Obtainium) · [GPL-3.0 许可证](https://github.com/ImranR98/Obtainium/blob/v1.7.6/LICENSE.txt) · [添加应用和配置导出](https://wiki.obtainium.imranr.dev/ui_overview/) · [APK 筛选及来源设置](https://wiki.obtainium.imranr.dev/sources/) · [Material Files 原项目 README](https://github.com/zhanghai/MaterialFiles/blob/v1.7.5/README.md)。

本文核对了上游标签、APK 文件名、构建配置和相关说明，并使用实际发布文件名验证了正则选择；没有进行手机实装、覆盖升级或中国大陆网络测速，也没有对 APK 本身作独立恶意软件检测。
