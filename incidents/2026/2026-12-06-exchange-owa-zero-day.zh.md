---
title: Exchange OWA 零日漏洞遭利用；Microsoft 重新启用紧急缓解措施
tags:
- Exchange
- Microsoft
- OWA
- 零日漏洞
summary: Microsoft 确认本地 Exchange OWA 的 CVE-2026-145693 已遭利用；所有 SE 更新级别受影响，Exchange Online 不受影响。新版 EOMT 已直接支持本次 CVE，EEMS 仍在分发。缓解存在浏览器限制及已知副作用；永久 SE 更新仍待发布。
splash: 本地 Exchange SE OWA 用户打开特制邮件并满足交互条件时受影响；已停止支持的 2016／2019 版本也仍有风险。
wipe: 逐台应用并验证 Microsoft 紧急缓解；避免 IE／IE 模式，跟踪待发布的 Exchange SE 更新。
inTheWildNote: Microsoft 12 月 6 日 Exchange 团队公告明确表示已检测到利用。
cves:
- name: 特制邮件触发 Exchange OWA 脚本执行
  description: 在 OWA 中打开特制邮件并满足额外交互条件时，可在浏览器上下文执行 JavaScript。
fixed:
- product: Exchange Server Subscription Edition——所有更新级别
  status: 永久安全更新待发布；已有紧急缓解
- product: Exchange Server 2016 和 2019
  status: 已停止支持；Microsoft 要求视为持续存在漏洞
timeline:
- date: 2026年12月6日
  title: Microsoft 披露已检测到利用，重新启用此前缓解
  body: Exchange 团队公布 CVE-2026-145693，复用 CVE-2026-42897 的缓解，并表示后续将发布永久 Exchange SE 安全更新，未给出发布日期。
- date: 2026年12月7日
  title: Microsoft 员工说明缓解元数据仍在分发
  body: 在公告回复中，Microsoft 员工 Bhalchandra_Atre-MSFT 表示缓解 XML 仍在部署。EOCS 1.0.21 为旧版本，1.0.23 应允许应用缓解。这用于检查分发进度，不能证明某台服务器已经应用保护。
- date: 2026年12月7日
  title: Microsoft 更新 EOMT 及推荐使用的 CVE 参数
  body: Exchange 团队称 EOMT 已针对 Exchange SE 更新，现要求管理员直接使用 CVE-2026-145693。EEMS XML 仍在分发，预计数小时内全面可用，未确认完成。EOMT 文档说明 5 月和 12 月共用 IIS 规则，回滚必须使用最初应用规则时的 CVE 备份；尚未宣布永久 SE 修复。
checklist:
- title: 检查每台受影响服务器及缓解状态
  hint: 盘点本地 Exchange SE 及已停止支持的 2016／2019。在 Exchange Management Shell 使用 Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked，并查看 https://aka.ms/ExchangeHealthChecker 当前 HTML 报告中的 EEMS 结果。同时检查已应用和已阻止项；Microsoft Learn 将此保护对应为 M2。仅有 2026 年 6 月或之后的版本，不能证明已缓解 12 月漏洞。
- title: 应用紧急保护，确认实际生效
  hint: Microsoft 建议在已更新至 2026 年 6 月或之后的 Exchange SE 上启用 Exchange EM Service；更早版本无法通过该服务获取新缓解。检查组织和服务器的 MitigationsEnabled 设置及 Office Config Service 连通性。核对 M2／M2.1.0 已应用和已阻止项，只移除相关阻止项，保留其他项，再让 EM 重新应用保护。Exchange SE 无法使用 EM 时，通过 https://aka.ms/UnifiedEOMT 下载最新 EOMT，在提权 Exchange Management Shell 中运行 .\EOMT.ps1 -CVE "CVE-2026-145693"。全组织命令为 Get-ExchangeServer | Where-Object { $_.ServerRole -ne "Edge" } | .\EOMT.ps1 -CVE "CVE-2026-145693"。12 月 7 日的新指引取代了先前的 5 月 CVE 命令。在每台目标上使用 .\EOMT.ps1 -ShowMitigationStatus -CVE "CVE-2026-145693" 及 Health Checker 核实；目标被跳过或只有 5 月代码修复结果，不能证明已保护 12 月漏洞。持续失败时应升级处理。
- title: 检查前提并保留共用规则的备份
  hint: EOMT 需要管理员权限、PowerShell 3 或之后版本、IIS 及 URL Rewrite Module；远程目标还需要 Exchange Management Shell 和 WinRM。缺少前提或无法连接的目标可能被跳过。可用 .\EOMT.ps1 -WhatIf -CVE "CVE-2026-145693" 预览。离线系统先安装 URL Rewrite，并使用 -SkipAutoUpdate；下载 MSERT 需要联网。保留 %WINDIR%\System32\inetsrv\config\ 下按 CVE 保存的 JSON 备份。5 月和 12 月共用相同 IIS 规则：其中一项已启用时，应用另一项会跳过更改，不会创建第二份备份。回滚必须使用最初应用规则的 CVE；另一编号可能因缺少备份失败。移除共用规则会同时移除两个 CVE 的缓解，各自的永久修复必须分别检查；旧脚本创建的规则应使用其原有回滚机制。若返回 DISABLED 或 CONFLICT，应按文档使用原始备份回滚并重新应用，再核实新规则已启用。不要仅因 5 月已修补就撤销当前保护。
- title: 通过官方服务检查排查失败
  hint: Microsoft Learn 提供 Exchange V15\Scripts 目录中的 Test-MitigationServiceConnectivity.ps1，以及用于查看已应用、阻止或失败缓解的 Get-Mitigations.ps1。应在 Mailbox 服务器运行，不要在仅安装管理工具的系统运行。查看来源为 MSExchange Mitigation Service 的 Windows 应用程序事件，特别是错误 1008，以及 Exchange V15\Logging\MitigationService 日志目录。这些用于缓解诊断，不是厂商公布的攻击指标。 Microsoft 员工在 12 月 7 日回复中要求管理员从受影响 Exchange 服务器打开 https://officeclient.microsoft.com/getexchangemitigations：EOCS 1.0.21 表示元数据仍旧、分发尚在进行；1.0.23 应允许应用。之后仍要复查实际规则；看到某个元数据版本或连通测试成功，都不能单独证明已受保护。持续应用失败时应升级处理。
- title: 停止使用 IE 模式访问 OWA，并评估已知副作用
  hint: Microsoft 明确表示，基于 CSP 的缓解不能保护 Internet Explorer 或 Edge 的 Internet Explorer 模式，应使用受支持浏览器。已知问题包括 OWA 日历打印失败、内嵌图片显示异常、OWACalendar.Proxy 健康告警，以及已发布日历可能返回 HTTP 500。日历打印或图片问题可按 Microsoft 建议改用 Outlook Desktop，图片也可作为附件发送。只结合上下文评估公告所述健康告警，不要屏蔽无关安全告警。
- title: 确认永久修复前保留缓解
  hint: 通过 Exchange 团队跟踪待发布的 Exchange SE 安全更新；当前没有修复构建号或交付日期。Microsoft 要求将已停止支持的 Exchange 2016／2019 视为持续存在漏洞，应计划迁移到受支持版本，不要把仅适用于 SE 的工具步骤理解为恢复旧版支持。5 月缓解仍生效的服务器已得到缓解，但过去的补丁、服务运行状态或旧版移除缓解说明不能证明当前已覆盖。移除保护前应遵循新的厂商指导。
sources:
- name: Microsoft Exchange 团队 12 月 6 日披露及缓解步骤
  says: 确认利用、范围、EM／EOMT 方案、浏览器限制、已知问题及待发布的永久更新。12 月 7 日修订称 EOMT 已针对 Exchange SE 更新，命令改为 CVE-2026-145693，预计 EEMS XML 数小时内全面可用。先前员工回复说明 EOCS 1.0.21／1.0.23 分发检查，不能证明具体服务器已应用。
- name: Microsoft Learn Exchange Emergency Mitigation 服务文档
  says: 将 M2 对应到两个 CVE，说明已应用／阻止状态、设置、连通性、重新应用、脚本及服务日志。缓解适用表不等于永久修复版本表。
- name: Microsoft CSS-Exchange EOMT 文档
  says: 12 月 7 日文档将 CVE-2026-145693 列为默认项，给出直接应用／状态命令、前提及跳过目标、禁用规则／名称冲突处理和共用规则回滚。服务器已受保护时，应用另一 CVE 不创建第二份备份；回滚使用最初应用的 CVE，并移除共用保护。
- name: Microsoft 发布的 EOMT 脚本
  says: 仅阅读版本 26.12.07.1526 的脚本，确认有独立 CVE-2026-145693 定义及 12 月 CVE 命令支持。内部代码修复阈值不是已发布的 Exchange 修复版本公告；核实时未执行脚本。
- name: CERT-EU 公告 2026-023
  says: 12 月 7 日公告强调逐台核实缓解、检查 M2.1.0 已应用／阻止状态、避免 IE 模式及迁移停止支持版本。其 5 月 CVE 的 EOMT 示例反映先前 Microsoft 指引；更新的厂商修订已指定 12 月 CVE。
---

Microsoft 于 12 月 6 日披露 **CVE-2026-145693**，明确表示已检测到利用，支持评为 L4。用户需要在 Outlook Web Access 中打开特制邮件并满足额外交互条件；Exchange 团队未进一步说明这些条件。报告的结果是在浏览器上下文执行 JavaScript，不能据此认定无需认证即可执行服务器代码。

本地 Exchange Server Subscription Edition 的所有更新级别均受影响，Exchange Online 不受影响。Microsoft 将已停止支持的 Exchange 2016 和 2019 视为持续存在漏洞。永久 SE 安全更新尚未发布，目前响应是与 **CVE-2026-42897** 相同的临时缓解。这是独立的 12 月披露，不是对 5 月漏洞重复计数。

应逐台应用保护并核实结果。先前指引复用 5 月 CVE 的工具路径，管理员曾报告目标被跳过。12 月 7 日，Microsoft 更新 EOMT 及步骤，现改为**直接使用 CVE-2026-145693**。更新后的厂商流程明确适用于 Exchange SE，不代表恢复 Exchange 2016／2019 支持。应获取最新脚本，不要修改旧副本来绕过检查。核实时读取的发布脚本标记为 26.12.07.1526，并包含独立的 12 月 CVE 定义；这是工具版本，不是 Exchange 安全更新。仅有 5 月代码修复结果、目标被跳过或服务运行，不能证明已保护 12 月漏洞。应检查启用、阻止及实际缓解状态，失败时向 Microsoft 升级处理。

基于 CSP 的保护不适用于 IE 或 Edge 的 IE 模式，也会影响 OWA 日历打印、内嵌图片、OWACalendar.Proxy 健康状态和已发布日历。这些运行限制不改变 Microsoft 已确认的利用结论。所引厂商指导未公布受害者数量、攻击活动归属或攻击 IoC。

12 月 7 日，Microsoft 员工 Bhalchandra_Atre-MSFT 在厂商公告讨论区说明，缓解 XML 仍在部署。应从受影响 Exchange 服务器检查元数据：回复将 EOCS 1.0.21 指明为旧版本，1.0.23 为应允许应用的版本。无论版本检查还是 EM 服务正在运行，都不能替代对实际缓解已生效的核实。

更新后的主公告仍称 EEMS XML 正在分发，预计数小时内全面可用，未确认已完成，也没有准确完成时刻。CERT-EU 的 12 月 7 日公告同样要求立即核实，并确认 M2.1.0 未被阻止；其先前使用 5 月 CVE 的命令示例应结合 Microsoft 更新后的 12 月 CVE 指引阅读。

EOMT 的 5 月和 12 月缓解共用相同 IIS 规则。服务器已经通过这些规则获得保护时，应用另一个 CVE 会跳过更改，不会额外创建按 CVE 保存的备份。若按厂商指引修复禁用／冲突规则，或后续永久修复使回滚适用，必须使用最初应用规则的 CVE 及其备份；回滚将移除**两个 CVE** 的保护。12 月安全更新仍待发布，不能因为 5 月已修补就移除保护。工具文档中的通用回滚／状态说明及内部版本阈值，不能证明永久的 12 月修复已经发布。

