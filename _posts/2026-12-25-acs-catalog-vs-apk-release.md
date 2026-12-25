---
layout: post
title: "Android 应用目录为什么可以不发 APK 就更新？ACS 的两次实际变更"
description: "对比 ACS 同日应用目录更新和关于页修改的交付路径，解释目录缓存、安装包签名与独立验收。"
date: 2026-12-25 23:00:00 +0800
permalink: /acs-catalog-vs-apk-release/
excerpt_separator: "<!--more-->"
categories: [开源项目实践]
tags: [Android, GitHub Actions, 应用目录, 发布流程]
---

一个应用商店新增条目，不一定需要用户升级整个商店。2026 年 12 月 25 日，Android China Setup（ACS）先收录三月七小助手，随后在设置的关于页加入 Keep Android Open 倡议链接。它们看起来都是很小的变化，但前者修改目录数据，后者修改客户端界面代码，交付方式并不相同。

本文对照本站维护的 [ACS 项目](https://github.com/U0Axuan/android-china-setup) 两次具体提交，说明如何划清在线数据与 APK 的边界。依据为公开变更与 Actions 记录，不把构建通过当成手机实测成功。

<!--more-->

## 同一天的两个变更

| 变更 | 涉及内容 | 用户怎样获得变化 | 验证证据 |
| --- | --- | --- | --- |
| 收录三月七小助手 | 在线目录，指定上游发布资源 | 已有 ACS 客户端刷新目录，无须仅为这一条应用重装 ACS | [PR #32](https://github.com/U0Axuan/android-china-setup/pull/32) · [主分支 CI](https://github.com/U0Axuan/android-china-setup/actions/runs/51710533173) · [签名索引流水线](https://github.com/U0Axuan/android-china-setup/actions/runs/51710533094) |
| 增加 Keep Android Open 链接 | 设置页 Kotlin 界面和模拟器检查 | 等包含该修改的签名客户端 APK 发布，再升级 | [PR #33](https://github.com/U0Axuan/android-china-setup/pull/33) · [构建检查](https://github.com/U0Axuan/android-china-setup/actions/runs/51712934342) · [模拟器检查](https://github.com/U0Axuan/android-china-setup/actions/runs/51712934246) |

第二个变更合并时，并没有随即发布客户端 APK。用户如果使用已安装的旧版本，刷新目录也不会让设置界面出现新链接。这与目录更新是否成功无关。

## 为什么把目录与 APK 分开

如果把应用清单写死在界面程序里，每新增一个项目，就可能需要重复构建和签名客户端，用户也要重复安装。ACS 将清单放在 [catalog/apps.json](https://github.com/U0Axuan/android-china-setup/blob/main/catalog/apps.json)，项目简介、仓库地址、可使用的下载模式等是数据，程序解释这些数据。

由此产生三个独立的职责：

1. **目录维护**：确认上游项目和准确的发布资源，再验证目录字段。它不修改 Android 可执行代码。
2. **客户端维护**：界面、权限或下载逻辑改变时，必须重新构建客户端，并遵守 Android 覆盖升级的签名要求。
3. **第三方应用维护**：ACS 不替代原作者发布。下载资源应与对应上游版本关联，实际安装仍由 Android 系统处理。

在线目录也有失效风险。按 [目录维护文档](https://github.com/U0Axuan/android-china-setup/blob/main/docs/CATALOG.md)，目录请求失败或内容无效时，客户端应保留上次有效缓存，首次离线则回退到内置目录。这样避免短暂的网络故障把已经能够浏览的目录变成空白。

## 不要把三个校验混为一谈

| 校验对象 | 它能说明什么 | 它不能说明什么 |
| --- | --- | --- |
| 目录或签名备用清单 | 收到的元数据符合项目所设的结构或签名约束 | 每个第三方安装包都安全 |
| 上游 APK 的 SHA-256 摘要 | 当前取得的文件与预期字节一致 | 发布者身份、应用是否存在恶意行为 |
| Android APK 签名 | 系统检查包的签名关系，包括能否以兼容签名覆盖同包名的旧版本 | 应用功能和隐私行为一定可靠 |

这次新增目录条目时，公开上游资产及摘要有记录；并没有独立完成第三方 APK 的签名核验、恶意软件扫描或手机安装验收。目录构建通过与这些检查是不同结论。关于 ACS 自身升级签名可查阅[升级签名文档](https://github.com/U0Axuan/android-china-setup/blob/main/docs/UPDATE_SIGNING.md)。

## 怎样在自己的项目里验收这条链

不必先做大型商店。维护小型应用目录的开发者可以挑一个测试条目，依次验证：

- 在测试环境记录客户端版本，加入一条无害的目录数据，刷新后确认能看到条目且客户端版本未改变。
- 临时中断测试环境的目录网络请求，确认原来的有效目录仍可读取；恢复网络再确认可以刷新。不在真实用户设备上破坏缓存。
- 修改一个客户端可见标签，检查仅更新目录不会让标签出现，再用兼容签名的测试 APK 升级，确认标签出现且用户数据保持。
- 分别记录目录更新时间、客户端版本、构建或安装结果，不用一个“发布成功”替代全部状态。

以上是推荐的独立验收步骤，而非本次已完成的全部真机测试。测试设备尚未覆盖真实用户网络、Android 16 手机上第三方应用的安装及更新。

对使用者而言，遇到目录里缺少新应用时先检查 **设置 → 应用目录 → 刷新应用目录**；遇到新功能没有出现时，则核对 [ACS 最新公开版本](https://github.com/U0Axuan/android-china-setup/releases/latest)。判断是哪一种更新，比直接卸载重装更有效。

[ACS 使用入门]({{ '/android-china-setup/' | relative_url }}) · [查看项目源码](https://github.com/U0Axuan/android-china-setup)
