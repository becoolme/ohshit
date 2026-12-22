---
title: "苹果修复 MobileBackup 漏洞，CISA 确认已遭利用"
tags: [苹果, iOS, iPadOS, MobileBackup]
summary: "苹果在 iOS 和 iPadOS 27.3.1 修复 MobileBackup 代码执行漏洞。苹果收到的报告涉及运行早于 iOS 27.3 版本的特定目标。CISA 确认已遭利用，美国联邦整改期限为 12 月 25 日。请在支持的设备安装 27.3.1 或更高版本。"
splash: "运行低于 27.3.1 版本的受支持 iPhone 和 iPad，在 MobileBackup 备份过程中处理特制 SQLite 数据库时受影响。"
wipe: "安装 iOS 或 iPadOS 27.3.1 或更高版本。设备疑似失陷时，协调保全证据并开展响应。"
inTheWildNote: "CISA 已将 CVE-2026-145459 纳入 KEV。苹果收到的报告涉及早于 iOS 27.3 的版本。"
cves:
  - name: MobileBackup SQL 注入与代码执行
    description: 备份时处理特制 SQLite 数据库可能导致任意代码执行。CISA 给出的 CVSS 3.1 评分为 7.0。
  - name: BoringSSL 证书验证
    description: 位于特权网络位置的攻击者可能拦截流量。
  - name: WebKit 专用代理 IP 泄露
    description: 即使启用了 iCloud 专用代理，网站仍可能获知访问者的 IP 地址。
fixed:
  - { product: iOS }
  - { product: iPadOS }
timeline:
  - date: 2026 年 12 月 21 日
    title: 苹果发布 iOS 和 iPadOS 修复，并披露收到定向攻击报告
    body: 苹果的 CNA 记录和安全公告识别 MobileBackup 为受影响组件。该更新还包含两项安全修复。
  - date: 2026 年 12 月 22 日
    title: CISA 将 MobileBackup 漏洞纳入 KEV
    body: 纳入范围的美国联邦文职机构须在 12 月 25 日前处置。CISA 标记需要取证分诊，勒索使用情况未知。
checklist:
  - title: 在支持的设备安装并核实更新
    hint: 设备未处于调查中时，按苹果更新指南操作。打开“设置 → 通用 → 软件更新”，安装 27.3.1 或更高版本，重启后核实版本。集中管理的设备应按机型和已安装系统版本核实部署。
  - title: 按具体机型核实旧设备的修复状态
    hint: 苹果同日发布的 iPadOS 26.7.5、iOS 和 iPadOS 18.7.13 以及 iPadOS 17.7.12 公告列出 BoringSSL 修复，未列出 MobileBackup。向苹果或设备支持确认具体机型和更新分支是否有 MobileBackup 修复。
  - title: 怀疑设备失陷时先报告，再考虑抹除或恢复
    hint: 如收到疑似苹果威胁通知，请在可信设备直接打开 account.apple.com，登录后核实。保留通知、设备最后已知系统版本和事件时间。使用另一台可信设备联系响应团队，协调取证和遏制。纳入范围的美国联邦机构应遵守 CISA 的 12 月 25 日期限及取证分诊指引。
sources:
  - name: 苹果 iOS 和 iPadOS 27.3.1 安全公告
    says: 列出三项漏洞、定向攻击报告、兼容机型和修复。
  - name: 苹果 MobileBackup CNA 记录与 CISA 评估
    says: 记录修复版本、CVSS 3.1 评分、本地攻击向量、需要用户交互及在野利用评估。
  - name: CISA 已知遭利用漏洞公共数据源
    says: 列出 CVE-2026-145459、12 月 25 日联邦期限、取证分诊要求和未知的勒索使用情况。
  - name: 苹果 iPadOS 26.7.5 安全公告
  - name: 苹果 iOS 和 iPadOS 18.7.13 安全公告
  - name: 苹果 iPadOS 17.7.12 安全公告
  - name: 苹果 iPhone 和 iPad 软件更新指南
  - name: 苹果威胁通知核实与响应指南
    says: 说明如何直接核实威胁通知及何时寻求专业协助。
---

苹果在 **iOS 和 iPadOS 27.3.1** 限制了 MobileBackup 可处理 SQLite 数据库的文件夹。漏洞 **CVE-2026-145459** 可能在备份时处理特制数据库的过程中导致代码执行。CISA 将其评为需要用户交互的本地攻击漏洞。苹果未披露报告中的攻击涉及哪种交互、针对哪些人或有多少人受影响。

苹果收到的报告涉及使用**早于 iOS 27.3 的版本**的特定个人，称漏洞可能已遭利用。这是该报告描述的范围。苹果公布的修复版本为 **27.3.1**。CISA 于 12 月 22 日将该漏洞加入 KEV，确认存在在野利用。CISA 标记纳入范围的美国联邦文职机构需要取证分诊，勒索使用情况未知。

此更新适用于 **iPhone 11 及更新机型**、**12.9 英寸 iPad Pro（第 4 代及以后）**、**11 英寸 iPad Pro（第 2 代及以后）**、**iPad Air（第 4 代及以后）**、**iPad（第 9 代及以后）**以及 **iPad mini（第 6 代及以后）**。苹果同日发布的旧设备公告列出了证书验证修复，未说明向旧分支移植 MobileBackup 修复。请从[苹果安全发布索引](https://support.apple.com/en-us/100100)查找适用于自己设备的公告。

同一批 iOS 和 iPadOS 更新还修复上述 BoringSSL 和 WebKit 问题。MobileBackup 的在野利用结论仅适用于 CVE-2026-145459。
