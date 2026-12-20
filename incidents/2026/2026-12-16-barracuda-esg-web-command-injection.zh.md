---
title: Barracuda 修复 Email Security Gateway 已遭利用的命令注入漏洞
summary: Barracuda 确认少数 Email Security Gateway 设备上的 CVE-2026-151754 已遭利用。攻击需要能够访问 Web 界面。CISA 已将漏洞纳入 KEV，并标记需进行取证分诊。Barracuda 公布了六项网络指标。
splash: 涉及 Web 界面可达的 Barracuda Email Security Gateway 设备。
wipe: 确认已安装 BNSF-40690。将 9.1.x 或更早固件升级至 9.4.0.033 并安装补丁。排查可能的设备失陷。
inTheWildNote: Barracuda 在少数设备上观测到利用，CISA 已收录该漏洞。
cves:
- name: Barracuda 修复 Email Security Gateway 已遭利用的命令注入漏洞
  description: 涉及 Web 界面可达的 Barracuda Email Security Gateway 设备。
timeline:
- date: '2026-12-16'
  title: Barracuda 发布补丁并通报实际利用
  body: 公告所列受支持固件分支可安装 BNSF-40690。
- date: '2026-12-17'
  title: CISA 将漏洞纳入 KEV
  body: 目录标记需进行取证分诊，并列出 12 月 20 日的美国联邦处置期限。
- date: 2026 年 12 月 18 日 22:00 UTC
  title: Barracuda 公布六项网络指标
  body: 厂商列出四个攻击者节点及两个中继，其中一个与管理界面访问有关，另一个与侦察有关。
checklist:
- title: 限制访问并确认补丁
  hint: 将设备 Web 界面限制在可信网络。确认 9.2.x 至 9.4.x 已安装 BNSF-40690。较早的固件先升级到 9.4.0.033，再验证补丁。如果自动修补未安装补丁，请手动安装。可能需要分多次更新固件。
- title: 对可疑设备进行取证分诊
  hint: 按安全事件响应流程隔离可疑设备，保全现有日志与记录。排查异常文件、计划任务和原因不明的日志缺口。在可用的设备访问、防火墙及代理日志中搜索 58.241.7[.]174、123.203.135[.]164、103.40.172[.]18、180.158.190[.]248、45.76.52[.]198 和 149.54.250[.]15。单项命中不能证明设备失陷。应保全匹配记录并与设备活动交叉核对。发现可疑活动时立即联系 Barracuda 支持。适用的美国联邦机构还应遵循 KEV 条目所链接的取证分诊要求。修补无法移除攻击者已作出的变更。
sources:
- name: Barracuda 信任中心 CVE-2026-151754 公告
  says: 确认受影响固件、热修复、实际利用、分诊建议及 12 月 18 日新增的六项网络指标。
- name: CISA 已知遭利用漏洞目录
  says: 记录 CVE-2026-151754、美国联邦处置期限和取证分诊标记。
---

Barracuda 表示，无需身份验证的攻击者只要能够从网络访问设备的 Web 界面，就可能执行命令。厂商报告少数设备已遭利用，包括获得 root 权限、留下持久化变更及删除日志条目。公开公告未公布受影响客户数量。厂商确认涉及 Email Security Gateway 设备，尚未发现其他产品受到该漏洞影响。

Barracuda 为 ESG 9.2.x、9.3.x 和 9.4.x 发布热修复 BNSF-40690。9.1.x 及更早版本需升级至 9.4.0.033，并确认已安装热修复。即使启用了自动修补，也应检查设备补丁状态，并将 Web 界面限制在可信网络。发现可疑设备时保全证据并联系[厂商支持](https://www.barracuda.com/support/contact)。CISA 列出的 12 月 20 日期限适用于相关美国联邦机构，该条目也标记需进行取证分诊。

Barracuda 表示，正在联系设备出现失陷迹象的客户。12 月 18 日公布的指标可用于核查暴露设备及周边网络日志。成功安装热修复无法处置此前已经发生的入侵。

该漏洞需要独立于[11 月 Barracuda 设备公告](/zh/incidents/barracuda-appliance-admin-chain/)的补丁。
