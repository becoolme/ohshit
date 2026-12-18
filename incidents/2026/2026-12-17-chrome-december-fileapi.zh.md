---
title: Chrome 159 安全更新修复严重的 FileAPI 漏洞
tags: [Chrome, Chromium, 浏览器]
summary: Google 为桌面稳定版 Chrome 发布 16 项修复，包括严重的 FileAPI 漏洞 CVE-2026-155242。Android 稳定版也有对应更新。桌面扩展稳定版的 17 项修复与桌面稳定版部分重合。Google 未报告漏洞遭在野利用。
splash: 使用旧版 Google Chrome 的用户。受影响的浏览器处理特制网页时可能触发严重的 FileAPI 漏洞。
wipe: 更新并重启 Chrome。稳定版最低为 159.0.8154.112，Windows 和 macOS 扩展稳定版最低为 156.0.8078.159。
inTheWildNote: Google 的 12 月 17 日发布公告未报告漏洞遭在野利用。
cves:
- name: FileAPI 释放后使用
  description: Google 定级为严重。桌面稳定版和扩展稳定版公告均列出。受影响的浏览器处理恶意网页时，可能在沙箱外执行代码。
- name: XML 内存生命周期错误
  description: Google 定级为高危。桌面稳定版公告列出。
- name: 下载功能授权错误
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: 绘制组件内存生命周期错误
  description: Google 定级为高危。桌面稳定版公告列出。
- name: WebUI 缺少授权检查
  description: Google 定级为高危。桌面稳定版公告列出。
- name: 预渲染组件内存生命周期错误
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: FileSystem 内存生命周期错误
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: 媒体组件缓冲区溢出
  description: Google 定级为高危。桌面稳定版公告列出。
- name: 存储组件状态校验错误
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: 插页组件同步错误
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: 滚动组件整数溢出
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: 浏览器组件内存生命周期错误
  description: Google 定级为高危。桌面稳定版公告列出。
- name: 布局组件内存生命周期错误
  description: Google 定级为高危。桌面稳定版公告列出。
- name: TrustedWebActivities 数据转换错误
  description: Google 定级为高危。桌面稳定版和扩展稳定版公告均列出。
- name: 动画组件界面信息误呈现
  description: Google 定级为中危。桌面稳定版和扩展稳定版公告均列出。
- name: 滚动组件授权错误
  description: Google 定级为低危。桌面稳定版和扩展稳定版公告均列出。
- name: 画中画释放后使用
  description: Google 定级为高危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
- name: 地址栏授权错误
  description: Google 定级为高危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
- name: 侧边栏释放后使用
  description: Google 定级为高危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
- name: Tint 缓冲区溢出
  description: Google 定级为高危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
- name: Canvas 释放后使用
  description: Google 定级为高危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
- name: 绘制组件跨源信息泄露
  description: Google 定级为高危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
- name: 浏览器组件释放后使用
  description: Google 定级为低危。此前已在桌面稳定版披露。12 月 17 日扩展稳定版列出此项修复。
fixed:
- product: Windows 和 macOS Chrome 桌面稳定版
  status: Google 推送 .112 和 .113
- product: Linux Chrome 桌面稳定版
  status: 稳定版逐步推送
- product: Android Chrome 稳定版
  status: 通过 Google Play 逐步推送
- product: Windows 和 macOS Chrome 桌面扩展稳定版
  status: 扩展稳定版逐步推送，单独列出 17 项修复
timeline:
- date: 2026年12月17日
  title: Google 发布桌面稳定版及扩展稳定版的安全更新
  body: 两个渠道均列出严重的 FileAPI 漏洞。桌面稳定版列出 16 项修复，扩展稳定版列出 17 项。
- date: 2026年12月17日
  title: Google 公布对应的 Android 版本
  body: Android Chrome 159.0.8154.112 通过 Google Play 逐步推送。Google 表示，Android 更新通常包含对应的桌面安全修复。
checklist:
- title: 更新并重启桌面 Chrome
  hint: 打开 Chrome 的帮助菜单，选择“关于 Google Chrome”。安装更新并重启，然后核对显示的版本。Linux 用户也可通过软件包管理器更新 Chrome。
- title: 核对受管设备的发布渠道
  hint: 检查受管终端的实际渠道及安装版本。Windows 和 macOS 扩展稳定版应使用 156.0.8078.159 或更高版本。其他 Chromium 浏览器或平台应查阅各自的厂商公告。
- title: 通过 Google Play 更新 Android
  hint: 在 Google Play 打开 Chrome 页面，安装更新并重新打开浏览器。核实版本为 159.0.8154.112 或更高。如果分阶段推送尚未覆盖当前设备，请稍后再检查。
sources:
- name: Google 桌面稳定版公告
  says: 列出 16 项修复和 Windows、macOS、Linux 的修复版本。
- name: Google 桌面扩展稳定版公告
  says: 列出 Windows 和 macOS 156 分支的 17 项修复。
- name: Google Android Chrome 公告
  says: 公布对应的 Android 版本及 Google Play 推送安排。
- name: Google 发布的 CVE-2026-155242 CNA 记录
  says: 确认严重的 FileAPI 漏洞及特制网页这一触发前提。
- name: Google 桌面 Chrome 更新指引
  says: 介绍版本检查、更新及重启 Chrome 的步骤。
- name: Google 12 月 15 日桌面稳定版公告
  says: 列出扩展稳定版于 12 月 17 日补入的四个稳定版已披露漏洞。
- name: Google 11 月 3 日桌面稳定版公告
  says: 此前披露画中画和浏览器组件的两项修复。
- name: Google 11 月 17 日桌面稳定版公告
  says: 此前披露地址栏授权修复。
---

Google 于 12 月 17 日发布的桌面稳定版包含 **16 项修复**。Google 将 CVE-2026-155242 定级为严重。其 CVE 记录称，受影响的版本处理特制网页时，可能在浏览器沙箱外执行代码。防护取决于浏览器当前运行的版本，应在重启后核对版本。

Windows 和 macOS 稳定版接收 **159.0.8154.112 或 .113**。Linux 稳定版和 Android 接收 **159.0.8154.112**。Windows 和 macOS 扩展稳定版 **156.0.8078.159** 单独列出 **17 项修复**。两份桌面公告均列出其中 10 个漏洞，包括严重的 FileAPI 漏洞。扩展稳定版另列出的七项修复此前已在桌面稳定版披露，其中四项见 [12 月 15 日更新](/zh/incidents/chrome-159-security/)。请按各自发布渠道核对公告及已安装的版本。Google 的发布公告未报告漏洞遭在野利用。
