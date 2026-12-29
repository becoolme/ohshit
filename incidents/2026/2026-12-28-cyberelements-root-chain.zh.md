---
title: CyberElements 已利用漏洞可串联实现未认证远程 root 执行
tags: [Systancia, CyberElements, RCE, 权限提升]
summary: Systancia CyberElements Gate 8.9.1 及更早版本、Cleanroom 4.6.1 及更早版本存在远程代码执行与本地提权链。Orange Cyberdefense 的 CVE 记录确认两项漏洞均已遭在野利用。应安装客户门户提供的补丁；仅显示上述版本号的未打补丁安装仍受影响。
splash: 可访问的 CyberElements Gate 8.9.1 及更早版本、Cleanroom 4.6.1 及更早版本；本地提权需要控制 zope 账户。
wipe: 限制中介服务器访问，从 Systancia 客户门户获取两项修复，并调查历史暴露情况。
inTheWildNote: Orange Cyberdefense 的 CVE 记录明确报告两项漏洞均已遭在野利用。
cves:
- name: 未认证远程代码执行
  description: 本地文件包含漏洞允许远程执行命令。Systancia 的 CVSS 4.0 评分为 9.3，Orange Cyberdefense 的 CVE 记录为 10.0。串联第二项漏洞可提升至 root。
- name: 以高权限执行 zope 可写脚本
  description: 控制 zope 账户的攻击者可以修改 systemd 服务以 root 身份执行的脚本。单独利用属于本地提权，与第一项漏洞串联后可产生远程影响。
fixed: []
timeline:
- date: 2026年12月28日
  title: Systancia 发布公告并指引客户获取补丁
  body: 厂商将 Gate 8.9.1、Cleanroom 4.6.1 及各自更早版本列为受影响范围，更早版本已停止支持。公开公告未给出独立的修复版本号或补丁标识。
- date: 2026年12月28日
  title: Orange Cyberdefense 发布两份 CVE 记录并确认利用
  body: 两份记录均描述在野利用，并说明可通过 Systancia 客户账户取得用于 Gate 8.9.1 和 Cleanroom 4.6.1 的补丁。记录未指明受害者或攻击起始日期。
checklist:
- title: 识别受影响服务器并在打补丁期间限制访问
  hint: 盘点 Gate 8.9.1 及更早版本、Cleanroom 4.6.1 及更早版本，包括中介服务器。与 Systancia 支持协调门户补丁期间，将网络访问限制为必要的可信来源。网络限制属于预防措施，不是厂商确认可替代补丁的方案。
- title: 安装门户中的两项修复并保留安装证据
  hint: 登录 SYSTANCIA 客户账户，获取覆盖 CVE-2026-145722 和 CVE-2026-145723 的修复，与支持人员确认所需安装包及安装检查。CVE 记录说的是用于 Gate 8.9.1 和 Cleanroom 4.6.1 的补丁，并不表示这些裸版本号已安全。更早版本应向支持人员确认受支持的升级路径。
- title: 调查此前可访问的安装
  hint: 修复前保留中介服务器访问日志、systemd 及认证日志。与事件响应人员一起，按可信基线检查异常命令、zope 所有脚本的变更及高权限服务执行。公开厂商公告和 CVE 记录未提供攻击专用 IoC；没有匹配不能证明没有入侵。
- title: 遏制已确认入侵并检查暴露凭据
  hint: 若发现未经授权执行，应隔离服务器、保全证据，并与 Systancia 和响应人员协调可信恢复。检查主机可访问的凭据与下游权限，从干净系统撤销暴露会话并轮换受影响凭据。安装补丁不会清除攻击者已有访问权限。
sources:
- name: Systancia 12 月 28 日原始安全公告
  says: 列出受影响及停止支持版本、漏洞链的未认证 root 影响、门户补丁，以及 9.3 和 8.5 的 CVSS 4.0 评分。
- name: Orange Cyberdefense CVE-2026-145722 记录
  says: 确认在野利用、受影响范围、现有版本的补丁及 CVSS 4.0 10.0 评分，与 Systancia 的 9.3 不同。
- name: Orange Cyberdefense CVE-2026-145723 记录
  says: 确认在野利用、zope 可写脚本经 systemd 以 root 执行的前提、受影响范围、门户补丁及 CVSS 4.0 8.5 评分。
---

Systancia 披露两项漏洞，影响 **CyberElements Gate**（原 IPdiva）**8.9.1** 及更早版本、**CyberElements Cleanroom 4.6.1** 及更早版本。第一项允许未经认证远程执行命令；第二项需要控制 `zope` 账户，可修改 `systemd` 服务以 root 身份执行的脚本。两者串联可实现未认证远程 root 执行。

Orange Cyberdefense 发布的 CVE 记录明确表示，两项漏洞均已遭利用，因此评为 L4；公开厂商公告本身未描述已观察到的攻击。这三项来源均未提供受害人数、攻击者归属、攻击起始日期或攻击专用指标。厂商给 RCE 的 CVSS 4.0 评分为 9.3，CVE 记录为 10.0；两者给本地提权的评分均为 8.5。这是来源评分差异，并非额外漏洞。

Systancia 要求立即安装客户门户提供的补丁。CVE 记录说的是**用于** Gate 8.9.1 和 Cleanroom 4.6.1 的补丁。两项来源都没有证明仅运行这些版本就已安全；厂商还说明更早版本已停止支持。公开材料未给出修复构建阈值或补丁标识，应向支持人员确认实际安装包与完成情况。

上述调查与恢复步骤是针对已确认利用、可能取得 root 权限的防御建议，不代表某个特定客户已遭入侵，也不是声称 Systancia 发布了这些具体流程。打补丁可阻断已报告路径，此前可访问的系统仍需进行事件评估。
