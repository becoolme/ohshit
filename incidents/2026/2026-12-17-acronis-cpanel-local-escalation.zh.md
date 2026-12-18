---
title: CISA 确认 Acronis Backup cPanel 插件的两个本地提权漏洞已遭利用
tags: [Acronis, cPanel, 备份, 在野利用]
summary: Acronis Backup 插件的两个漏洞允许在 Linux cPanel & WHM 主机上本地提权。Acronis 列出修复构建 1.9.3.1039。CISA 于 12 月 18 日将两项漏洞列入 KEV。
splash: 安装了受影响 Acronis Backup 插件的 Linux cPanel & WHM 主机。两个漏洞均要求低权限本地访问。
wipe: 核实已安装插件的构建版本，安装 1.9.3.1039 或 Acronis 确认已修复的后续版本，调查异常的特权变更。
inTheWildNote: CISA 将两个漏洞列入 KEV。厂商公告未披露受害者数量。
cves:
  - name: 授权检查不当
    description: 系统日志收集环节的漏洞允许本地提权。
  - name: 操作系统命令注入
    description: 另一个漏洞允许本地用户取得更高权限。
fixed:
  - product: Acronis Backup 的 cPanel & WHM 插件（Linux）
    status: Acronis 列出的两个漏洞的修复构建
timeline:
  - date: 2026年12月17日 12:00 UTC
    title: Acronis 发布两份 cPanel 插件公告
    body: SEC-12765 和 SEC-12778 为不同漏洞列出相同的修复构建。
  - date: 2026年12月18日
    title: CISA 将两项漏洞列入 KEV
    body: 美国联邦文职机构的处置期限为 2027 年 1 月 1 日。两项记录均将勒索活动利用情况标为未知，且均未标记取证分流。
checklist:
  - title: 核实构建版本并应用 Acronis 修复
    hint: 在 WHM 或软件包清单中查看 Acronis Backup 插件的已安装构建。按厂商支持的更新路径安装 1.9.3.1039 或 Acronis 确认已修复两项漏洞的版本。更新后核实软件包版本和备份运行状态。若当前分支与公告中的修复版本不同，请向 Acronis 支持确认应升级还是回退。
  - title: 限制本地访问并调查此前的暴露
    hint: 安排更新期间，限制不可信本地账号和工作负载访问受影响主机。检查归档的主机认证、特权进程、备份任务变更和管理日志，排查异常活动。保存证据并上报疑似入侵。公告未提供公开排查指标。
sources:
  - name: Acronis SEC-12765
    says: 说明授权漏洞及修复构建 1.9.3.1039。
  - name: Acronis SEC-12778
    says: 说明命令注入漏洞及相同的修复构建。
  - name: CISA 已知遭利用漏洞目录
    says: 将两个漏洞列为已遭利用，并将处置期限定为 1 月 1 日。
---

Acronis 披露了其 Linux cPanel & WHM Backup 插件中的两个提权漏洞。厂商均给出 8.8 分的 CVSS 3.0 评分，利用需要低权限本地访问。厂商公告的范围是该插件。CISA 于 12 月 18 日确认两个漏洞均遭利用，未说明攻击者、受害者数量或两个漏洞是否被组合利用。

这是与 [CVE-2026-87887](/zh/incidents/acronis-backup-authorization/) 分开的修复批次。Acronis 曾为早前的 cPanel 漏洞列出 1.9.3.1031，并为 Plesk 提供独立修复。针对本次两个漏洞，应核对 Linux cPanel 插件的新构建。若当前版本属于其他分支，请向 Acronis 确认适用的更新路径。
