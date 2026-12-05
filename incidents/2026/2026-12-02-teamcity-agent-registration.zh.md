---
title: TeamCity 代理注册绕过可暴露构建密钥，watchTowr 报告攻击尝试
summary: CVE-2026-136858 允许未认证攻击者冒充已授权 TeamCity 代理，截获构建或篡改产物。watchTowr 报告 12 月 3 日蜜罐攻击尝试；应升级至 2026.1.7、2026.2.3 或 2026.3，或核实已安装本漏洞补丁插件。
splash: 攻击者可通过 HTTP(S) 访问的未修复 TeamCity 自管版；需猜中有效代理 ID。云版已修正。
wipe: 升级或核实补丁插件；保留日志、调查非空令牌不匹配，轮换可能暴露的构建密钥。
inTheWildNote: watchTowr 报告 12 月 3 日蜜罐利用尝试，并非已确认客户失陷。
cves:
- name: 冒充已授权构建代理
  description: 未认证代理注册绕过可顶替代理、暴露构建密钥并篡改构建结果或产物。
fixed:
- product: TeamCity 2026.1
  status: 已修复
- product: TeamCity 2026.2
  status: 已修复
- product: TeamCity 2026.3
  status: 已修复；使用厂商版本名称
- product: 较早的 TeamCity 自管版
  status: 升级；2021.2 及以后可使用本漏洞补丁插件
timeline:
- date: 2026年11月24日
  title: 研究人员私下报告
  body: JetBrains 致谢 Jiawei Guo；这不是公开披露日期。
- date: 2026年12月2日
  title: JetBrains 披露漏洞及修复版本
  body: 厂商发布修复、补丁插件替代方案和日志指引；称发布时尚不知道存在活跃利用。云版已修正。
- date: 2026年12月3日
  title: watchTowr 观察到利用尝试
  body: 后续原始报告将 Attacker Eye 蜜罐观察定于当日；攻击尝试不等于任何客户已成功失陷。
- date: 2026年12月4日
  title: 研究方发布原始攻击观察报告
  body: watchTowr 说明有效代理 ID 前提及攻击尝试，未给出具名受害者、受影响构建数量或已确认的下游产物入侵。
checklist:
- title: 逐台升级或核实本漏洞补丁
  hint: 升级至 JetBrains 的 2026.1.7、2026.2.3 或 2026.3。暂不能升级时，2021.2 及以后可安装官方安全补丁插件，无需重启服务器，但仅修复本 CVE。不在插件覆盖范围的旧版必须升级；云版客户无需为本漏洞操作。
- title: 核实补丁安装，不要假设已自动防护
  hint: 在 Administration > Updates，2024.03–2026.2.1 需检查并应用 Available security updates。2026.2.2 及以后，Security patches > Install automatically 才会自动安装经过验证且兼容的补丁；Download and notify 仍需应用下载的补丁，Ignore 则需手动检查安装。其他受插件支持版本使用厂商公告内的手动下载及安装入口。
- title: 保留日志，调查非空令牌不匹配
  hint: 在 teamcity-server.log 搜索：of the existing agent, but different authorization token "<token>"。非空令牌可能表示接管尝试；本项检查中的空令牌 "" 属正常情况。按时间核对代理连接历史、主机名、源 IP，再比对分配的构建、日志、结果和发布产物。仅匹配一行不能证明成功入侵。
- title: 处置可疑构建密钥及产物暴露
  hint: 保留相关日志及结果，修复服务器，轮换传给可能受影响构建的凭据。核实前将这些构建产物视为不可信，并追踪下游使用或部署。升级不能收回已泄露密钥，也不能验证修复前产物；厂商未提供已确认客户受害者清单。
- title: 完成修复期间限制代理路径
  hint: 通过反向代理或其他识别路径的控制，仅允许预期代理源 IP 访问 /app/agents 及全部子路径，包括云代理和 NAT 出口。服务器限制于可信网络，外部用户或代理使用 VPN／访问控制，并将服务器与代理分置主机。网络限制是修复的补充。
sources:
- name: JetBrains 原始 TeamCity 公告及完整处置指引
  says: 自管版范围、已修正云版、三个修复版本、插件覆盖及各更新模式、精确日志信号、有条件的密钥／产物处置和路径访问限制。
- name: watchTowr 12 月 4 日原始情报报告
  says: 报告 12 月 3 日 Attacker Eye 蜜罐利用尝试及有效代理 ID 前提，未确认客户受害者或下游失陷。
- name: JetBrains CNA 的 CVE 记录
  says: 12 月 2 日公开、代理注册认证绕过、受影响版本及 CVSS 3.1 的 9.1 分。
---

JetBrains 于 12 月 2 日披露 **CVE-2026-136858**。攻击者无需用户账户，只要能通过 HTTP(S) 访问未修复的 TeamCity 自管服务器，便可冒充已授权代理。watchTowr 称需猜中有效代理 ID，简单连续编号可能让此前提容易满足。成功接管可截获分配的构建及密钥、伪造结果，或投放供下游执行的篡改产物。

JetBrains 称发布时尚不知道存在活跃利用；watchTowr 的 12 月 4 日原始报告随后指出，**12 月 3 日其 Attacker Eye 蜜罐遭遇利用尝试**。针对高权限 CI 基础设施的活跃攻击支持评为 L4，但不能证明真实客户或下游发布已失陷。

厂商修复版本为 2026.1.7、2026.2.3 及 **2026.3**，后者沿用厂商两段式版本名称。无需重启的本漏洞插件覆盖 2021.2 及以后，但不能替代其他安全更新。此前未修复版本仍有风险，自动安装取决于版本及配置模式。云版已修正，JetBrains 未发现云版被利用的证据。日志匹配需调查，修复后还须单独处置可疑构建的密钥及产物。
