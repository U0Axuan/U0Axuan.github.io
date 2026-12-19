---
layout: post
title: "LocalSend 推荐：安卓手机和 Windows 电脑怎么无线互传文件"
description: "ACS 开源应用推荐首篇。用 LocalSend 在安卓和 Windows 之间传照片、文档和视频，无需登录。附 ACS 下载步骤和搜不到设备的排查方法。"
date: 2026-12-19 16:50:00 +0800
permalink: /acs-pick-localsend/
excerpt_separator: "<!--more-->"
categories: [ACS 应用推荐]
tags: [LocalSend, Android, Windows, 局域网传输]
acs_app: localsend/localsend
---

手机刚拍完一段视频，想传到 Windows 剪辑，又不想登微信、传网盘或找数据线？我会推荐 **LocalSend**。手机和电脑在同一个能互通的局域网时，文件可以直接在两台设备之间传，不必注册账号，也不需要先上传到云端。

<!--more-->

## 为什么推荐它

LocalSend 最实用的地方是**同一套操作能跨品牌使用**：手机选文件、点电脑的设备名，电脑确认接收就行。反过来，从电脑往手机发 PDF 或照片，也是同样的流程。它还支持 macOS、Linux 和 iOS，换设备不用重新学一套操作。

它不是小米互传或 Quick Share 的兼容客户端，也不是远程网盘。**两边都要装 LocalSend**；如果电脑在办公室、手机在家，它不是这个场景的首选。传输不需要互联网，但两台设备之间必须有可用的局域网连接。

## 安卓端从 ACS 下载

1. **已经装了 ACS**：打开 Android China Setup，搜索 **LocalSend**，或到「网络与连接」分类找它。
2. 点开条目，确认原项目是 **`localsend/localsend`**。点「下载」，完成后按 Android 系统提示安装。如果找不到条目，到 **设置 → 应用目录 → 刷新应用目录** 再搜一次。
3. **还没装 ACS**：先到 [ACS 官方发布页](https://github.com/U0Axuan/android-china-setup/releases/latest) 下载 `Android-China-Setup.apk`，装好后回到第 1 步。ACS 客户端需要 Android 11 或更新版本；更多用法见 [ACS 应用目录介绍](/android-china-setup/)。

电脑端请到 [LocalSend 官网下载页](https://localsend.org/download) 安装对应的系统版本。ACS 是安卓下载入口，不提供 Windows 安装。若 ACS 暂时无法取得版本或显示下载不可用，先刷新目录并查看条目中的原项目说明，不要安装名称相似的来源不明 APK。

## 第一次传文件：先发一张照片

让手机和电脑接入同一个家庭网络，打开两端的 LocalSend。手机进入「发送」，选一张照片，再点电脑的设备名；在电脑上确认接收。先用一张小图跑通，比拿几 GB 的视频猜哪里出了问题省时间。多人共用网络时，先核对设备名再接受，不建议开启自动接收。

**搜不到电脑时，我会按这个顺序排查：**

- 先确认两边都打开了 LocalSend。电脑插网线也可以，关键是它和手机所在的 Wi-Fi 能互通。
- 如果手机连的是访客 Wi-Fi，切到可信的普通网络。不少访客网络会隔离设备，即使看起来连着同一台路由器也互相找不到。
- Windows 端再检查防火墙是否允许 LocalSend 在可信的专用网络通信；不要为了找设备关掉整个防火墙。

如果你经常要在安卓手机和 Windows 之间发图、视频和文档，LocalSend 值得放在手机里。只想传一次，而且两台设备不在同一个局域网，就选网盘或其他远程传输方式。

[**打开 ACS 发布页，安装后搜索 LocalSend**](https://github.com/U0Axuan/android-china-setup/releases/latest)

资料：[LocalSend 官方文档](https://github.com/localsend/localsend#readme) · [上游发布记录](https://github.com/localsend/localsend/releases/latest) · [ACS 应用目录](https://github.com/U0Axuan/android-china-setup/blob/main/catalog/apps.json)。本文依据公开资料整理，未测实际传输速度。
