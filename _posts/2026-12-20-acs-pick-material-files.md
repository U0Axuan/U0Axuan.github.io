---
layout: post
title: "安卓怎么访问 NAS 共享文件夹？用 Material Files 连接 SMB"
description: "用开源文件管理器 Material Files 在安卓手机或平板上访问 NAS 和 Windows 的 SMB 共享，附 ACS 下载路径和连接排查。"
date: 2026-12-20 10:00:00 +0800
permalink: /acs-pick-material-files/
excerpt_separator: "<!--more-->"
categories: [ACS 应用推荐]
tags: [Material Files, Android, NAS, SMB]
acs_app: zhanghai/materialfiles
---

想在安卓平板上打开 NAS 里的 PDF，不想先在电脑上下载，再发到平板？可以试试 **Material Files**。它既能整理手机本地文件，也能把 NAS 或 Windows 电脑上的 SMB 共享放进文件管理器，方便下次直接打开。

<!--more-->

## 从 ACS 下载

1. 已安装 Android China Setup（ACS）：搜索 **Material Files**，也可以在「应用与文件」分类里找。
2. 确认原项目是 **`zhanghai/MaterialFiles`**，点「下载」，按 Android 的提示安装。
3. 还没装 ACS：从 [ACS 发布页](https://github.com/U0Axuan/android-china-setup/releases/latest) 下载 `Android-China-Setup.apk`，安装后再搜索。更多用法见 [ACS 应用目录介绍](/android-china-setup/)。

如果 ACS 暂时无法取得版本或下载失败，可以去 [Material Files 上游发布页](https://github.com/zhanghai/MaterialFiles/releases/latest)，其 README 指向的 GitHub 安装包是 `app-release-universal.apk`。若已从其他渠道安装，不要为了覆盖安装直接卸载；先确认签名是否一致，并备份配置。

## 第一次连接：先打开一份小文件

1. 在 NAS 或 Windows 上确认 SMB 共享已开启，记下设备的局域网 IP、共享名称和有权限访问的账号。只想看文件的话，给账号只读权限就够了。
2. 让平板接入同一可信局域网。在 Material Files 的侧栏添加存储，选择 SMB，填入服务器地址和账号，再打开共享目录。
3. 先用一份小 PDF 或图片确认能读，再复制大文件。打开 PDF 时通常由平板上已安装的阅读器接手，Material Files 负责找文件。

如果连不上，先用局域网 IP 代替设备名，再核对账号能不能从另一台电脑打开同一个共享。访客 Wi-Fi 可能隔离设备；提示没有权限时，检查共享目录的授权，不要改用管理员账号碰碰运气。也别为了在外网访问而把 SMB 端口直接暴露到公网。

上期的 [LocalSend](/acs-pick-localsend/) 适合临时把一份文件发给另一台设备；**Material Files 更适合反复访问同一个共享目录**。它不是云盘，也不负责自动同步。

[**打开 ACS 发布页，安装后搜索 Material Files**](https://github.com/U0Axuan/android-china-setup/releases/latest)

参考：[Material Files 中文文档](https://github.com/zhanghai/MaterialFiles/blob/master/README_zh-CN.md) · [上游 APK 与校验值](https://github.com/zhanghai/MaterialFiles/releases/expanded_assets/v1.7.5) · [ACS 应用目录](https://github.com/U0Axuan/android-china-setup/blob/main/catalog/apps.json)。Material Files 项目声明支持 Android 5.0+、采用 GPL-3.0；通过 ACS 安装还需满足 ACS 客户端的系统要求。本文依据项目公开资料整理，未在具体平板或 NAS 上实测。
