---
title: "D-Link DIR-1260 固件 4.5.0 至 4.5.2 被曝存在命令注入漏洞"
level: 3
date: 2026-12-19
tags: [D-Link, router, firmware, command injection]
summary: >-
  VulDB 报告 D-Link DIR-1260 固件 4.5.0、4.5.1 和 4.5.2 存在命令注入漏洞。公开评估显示，利用需要网络访问及低权限。目前所列固件尚无已确认的修复版本。
splash: "D-Link 在地区版 DIR-1260/R1 产品页列出了受影响的固件。请核对硬件版本和已安装的固件。"
wipe: "关闭面向互联网的管理功能，仅允许从可信网络管理路由器。向地区客服确认修复版本或更换方案。"
inTheWild: 'unknown'
inTheWildNote: "VulDB 报告已有公开概念验证。CISA KEV 截至 12 月 21 日未收录该漏洞。"
cves:
  - id: CVE-2026-156215
    name: DIR-1260 命令注入
    description: 具有低权限且可通过网络访问路由器的用户能执行操作系统命令。
    score: 9.4
timeline:
  - date: 2026 年 12 月 19 日
    title: 漏洞披露
    body: CVE 编号分配机构记录的公告披露日期为 12 月 19 日。
  - date: 2026 年 12 月 20 日
    title: CVE 记录发布
    body: 记录列出三个受影响的固件版本，CVSS 4.0 评分为 9.4。
checklist:
  - title: 核对硬件与固件版本
    hint: 从路由器标签读取硬件版本，在管理界面查看当前固件版本，并与设备所在地区的官方支持页面核对。
  - title: 限制路由器管理访问
    hint: 关闭互联网远程管理功能。仅允许从可信本地网络管理设备，并限制访客网络和其他不可信网络的管理访问。
  - title: 确认受支持的修复版本或更换路由器
    hint: 安装固件前，向所在地区的 D-Link 支持团队确认对应硬件版本是否已有修复。若设备没有受支持的修复版本，请安排更换。发现未经授权的管理员账户或 DNS 更改时，先隔离路由器并保留可用日志和配置，再恢复设备。
sources:
  - name: CVE 项目收录的 VulDB CVE-2026-156215 记录
    url: https://cveawg.mitre.org/api/cve/CVE-2026-156215
    primary: true
  - name: D-Link 地区版 DIR-1260/R1 固件列表
    url: https://dlink.ru/mn/products/1637/2494.html
    primary: true
  - name: CISA 已知遭利用漏洞目录
    url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
    primary: true
---

CVE 记录列出固件 4.5.0、4.5.1 和 4.5.2。D-Link 为地区版 DIR-1260/R1 发布了这些版本。CVE 记录未说明其他硬件版本或地区固件分支是否受影响。检查更新时，请使用适用于具体硬件和地区的支持页面。
