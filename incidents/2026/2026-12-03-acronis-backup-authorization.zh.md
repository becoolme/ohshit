---
title: "Acronis Backup 授权漏洞已被用于攻击 cPanel，1.9.4 需要回退"
tags: [Acronis, cPanel, Plesk, 在野利用, 备份]
summary: "Acronis 确认，攻击者在有限的定向攻击中利用 CVE-2026-87887 攻击 cPanel 与 WHM 备份插件。1.9.3 须更新到 1.9.3.1031；1.9.4 尚无修复构建，须回退到该已热修复的 1.9.3 构建。Plesk 同样受影响，须安装 1.8.12.659。CISA 已将该信息泄露漏洞加入 KEV。"
splash: "网络可达、版本受影响的 Linux 版 Acronis Backup cPanel 与 WHM 或 Plesk 集成；CVSS 向量不要求预先取得权限。"
wipe: "cPanel 1.9.3 安装 1.9.3.1031，1.9.4 回退至该热修复构建；Plesk 安装 1.8.12.659，并检查备份计划和命令。"
inTheWildNote: "Acronis 确认针对 cPanel 的定向攻击；CISA 于 12 月 3 日将其加入 KEV。"
oneLiner: "托管控制面板的备份集成存在授权错误，使远程攻击者能够获取敏感信息。"
cves:
- name: Acronis Backup 托管控制面板集成授权错误
  description: "导致 Linux 上的敏感信息泄露；厂商 CVSS 3.0 向量不要求权限或用户交互。已确认 cPanel 与 WHM 部署遭利用，未单独确认 Plesk 遭攻击。"
fixed:
- status: 已热修复的构建
- status: 修复待发布；回退到已热修复的 1.9.3.1031
- status: 已修复构建；也写作 1.8.12-659
timeline:
- date: 2026年12月3日 10:30 UTC
  title: "厂商发布 SEC-12645 及分支对应处置方案"
  body: "公告说明 cPanel 与 WHM 部署遭有限定向利用，并提供 1.9.3 热修复、1.9.4 回退及 Plesk 更新方案。厂商 API 和 Atom 源提供了该发布时间。"
- date: 2026年12月3日
  title: "CISA 将漏洞加入 KEV"
  body: "目录列出 12 月 17 日的处置截止日期，并要求遵循厂商缓解措施及适用的 BOD 26-04 指引。是否用于勒索活动未知；该条目不要求取证分诊。"
checklist:
- title: 检查每台 Linux 托管服务器的集成及完整构建号
  hint: "盘点 cPanel 与 WHM 中的 Acronis Backup 插件，以及 Plesk 中的 Acronis Backup 扩展，不能只凭备份代理版本判断安全。CNA 列出的受影响范围为 cPanel 早于 1.9.3.1031 的构建、1.9.4 至 1.9.4.1022，以及 Plesk 早于 1.8.12.659 的构建。在修复构建发布前，应按厂商指引回退 cPanel 1.9.4。"
- title: 修补 cPanel 1.9.3 或回退受影响的 1.9.4
  hint: "将 1.9.3 更新到构建 1.9.3.1031。对于 1.9.4，厂商提供以下须以 root 权限执行的回退命令，按需使用 sudo：rpm -Uvh --oldpackage 'https://dl.acronis.com/u/ci/cpanel/stable/rpm/acronis-backup-cpanel-1.9.3-1031.el7.x86_64.rpm'。核实最终完整插件构建号；回退到任意旧版 1.9.3 并不足够。"
- title: 即使目录尚未上架，也要将 Plesk 更新到 1.8.12-659
  hint: "以 Plesk 管理员身份打开 Extensions > Updates，检查并安装 Acronis Backup 更新。如果 Extension Catalog 尚未提供更新，链接中的厂商指南说明了如何将匹配的 ZIP 下载到服务器，再以系统管理员或 root 身份运行 plesk bin extension -g <package-file-name>。对应安装包为 https://download.acronis.com/plesk-extension/acronis-backup-1.8.12-659.zip。安装后核实构建 1.8.12.659；目录显示没有更新，不代表已安装此热修复。"
- title: 检查保护计划及前后置命令
  hint: "按 SEC-12645 的附加建议，检查保护计划中的意外变更，以及 Backup Options 中未知的 pre/post 命令。保存相关控制面板、认证及备份任务记录，将不明变更交由 Acronis 支持或事件响应团队调查。公告未公布具体攻击 IP、域名、哈希或受害者数量；意外条目本身不能证明失陷，安装更新也不能解决此前滥用的证据。"
sources:
- name: Acronis SEC-12645 原始公告数据
  says: "厂商公告页使用的公开数据确认 CVE-2026-87887、CVSS 3.0 7.5、针对 cPanel 的利用、1.9.3 热修复和 1.9.4 回退、Plesk 构建 1.8.12-659，以及两项备份配置检查。"
- name: Acronis 编写的 CVE 记录及 CISA 补充信息
  says: "CNA 提供 Linux 受影响构建范围及无需认证的网络攻击 CVSS 向量；CISA 补充信息确认活跃利用。本漏洞为 CVE-2026-87887，与较早的 CVE-2026-87886 权限漏洞不同。"
- name: CISA 实时已知被利用漏洞目录
  says: "12 月 3 日新增条目确认已知利用、12 月 17 日截止日期、勒索用途未知且不要求取证分诊，并指向 SEC-12645 及适用的 BOD 26-04 指引。"
- name: Acronis Plesk 扩展安装及更新指南
  says: "说明 Extensions Catalog 更新路径，以及使用厂商 ZIP 命名规则和 plesk bin extension -g <package-file-name> 进行管理员／root CLI 安装的方式。"
---

Acronis 于 12 月 3 日发布 [SEC-12645](https://security-advisory.acronis.com/advisories/SEC-12645)，披露 Linux 托管控制面板备份集成中的授权错误漏洞 **CVE-2026-87887**。厂商确认 **Acronis Backup plugin for cPanel & WHM** 部署遭到有限的定向攻击。Plesk 扩展同样存在漏洞，但公告没有单独确认针对 Plesk 的攻击。CISA 同日将其加入 KEV，因此本事件评为 L4。

公告列出的影响是**敏感信息泄露**。Acronis 按 CVSS 3.0 评为 7.5 分，向量为网络访问、低复杂度、无需预先权限或用户交互。厂商未公布请求路径、具体泄露信息、受害者数量或技术利用链。检查备份前后置命令的建议，本身不能证明此 CVE 可导致远程代码执行。不要将本次授权问题与 9 月的 **CVE-2026-87886** 不安全权限漏洞混淆。

不同分支的处置方式不同。**cPanel 1.9.3 必须达到完整构建号 1.9.3.1031**。CNA 还将 **1.9.4 至 1.9.4.1022** 列为受影响范围；Acronis 表示 1.9.4 的修复构建仍在准备中，要求这些用户回退到已热修复的 1.9.3 构建。此时不能只选择数字更高的版本。**Plesk 应安装 1.8.12.659**，更新说明中也写作 **1.8.12-659**。若 Plesk Extension Catalog 尚未上架，厂商提供手动安装途径。

安装正确构建后，检查保护计划的变更及 **Backup Options** 下未知的 pre/post 命令。可疑配置或活动的调查应与补丁核实分别进行。KEV 条目列出的处置截止日期是 **12 月 17 日**，并引用适用的 BOD 26-04 指引；该目录日期不是所有组织统一适用的截止期限。公告没有公布可用于排查的具体指标或损失总额，不能凭单次日志搜索就认定安全。
