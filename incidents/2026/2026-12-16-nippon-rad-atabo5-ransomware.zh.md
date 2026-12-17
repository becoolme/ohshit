---
title: Nippon RAD 确认 ATaBO 5 on Azure 两套客户环境遭勒索软件攻击
summary: Nippon RAD 确认，其托管分析服务 ATaBO 5 on Azure 的两套客户环境遭勒索软件攻击。公告发布时，这两套环境中的全部服务数据不可用，数据是否被窃仍在调查。
splash: 使用 Nippon RAD 托管服务 ATaBO 5 on Azure 的企业客户
wipe: 与 Nippon RAD 协作恢复，核验恢复数据，并修补自行管理的受影响 IIS 服务器。
inTheWildNote: Nippon RAD 确认两套客户环境遭入侵并感染勒索软件。
timeline:
- date: '2026-12-11'
  title: Nippon RAD 确定攻击时间
  body: Nippon RAD 在日本公告中称，攻击发生于 12 月 11 日 21:06，早于其每周日执行的例行更新。
- date: '2026-12-14'
  title: 调查期间隔离服务器
  body: Nippon RAD 发现部分服务器不可用，宣布紧急维护并隔离所有服务服务器进行调查，确认两套客户环境感染勒索软件。
- date: '2026-12-16'
  title: 公开披露事件
  body: 服务商确认两套环境的数据不可用，并公布在新环境中恢复及委托独立取证的计划。
checklist:
- title: 向 Nippon RAD 确认范围和恢复安排
  hint: 通过 security-team@nippon-rad.co.jp 核实自身环境是否受影响，询问恢复点和进度，并在恢复下游处理前核验恢复的数据。
- title: 排查关联的自有系统
  hint: 保留相关日志并核查与该服务关联的活动。若调查发现凭据可能暴露，请与事件响应团队协作轮换。
- title: 修补自行管理的 IIS 工作负载
  hint: 按微软指引选择适用的 12 月 8 日 .NET Framework 更新和 12 月 10 日 Windows IIS 带外更新，或适用的后继更新。疑似遭入侵的系统应继续隔离并开展事件响应，完成处置后再恢复服务。
sources:
- name: Nippon RAD 12 月 16 日事件公告
  says: 确认两套客户环境受影响，并说明服务影响、恢复和调查计划。
- name: 微软 IIS 和 ASP.NET 安全指引
  says: 说明漏洞和适用的防护更新。
---

Nippon RAD 将 ATaBO 5 on Azure 作为托管企业分析服务提供。服务商在说明这起与 IIS 有关的事件时提及 CVE-2026-142748 与 CVE-2026-105519。其公告未将任一环境的入侵入口归因于其中某个漏洞。按周执行的 Windows 更新未能赶在所报告的攻击前部署紧急安全更新。

公告发布时，两家受影响客户在该服务中的数据全部不可用，Nippon RAD 尚未发现感染经该服务扩散。服务商已联系两家客户，继续隔离受影响系统，预计在 12 月 16 日公告发布当周于新环境中恢复服务及数据。公告发布时恢复仍在进行。数据是否泄露仍在调查。客户可向服务商查询最新恢复进度和取证结果。

底层漏洞及自管部署的影响前提另见 [12 月 IIS 与 ASP.NET 公告](/zh/incidents/iis-december-server-flaws/)和 [IIS Forms 身份验证公告](/zh/incidents/iis-forms-auth-bypass/)。
