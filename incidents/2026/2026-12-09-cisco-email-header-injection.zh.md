---
title: Cisco 邮件头注入已遭利用，组合攻击链可取得 root 权限
summary: Cisco 确认 Secure Email Gateway 的 CVE-2026-131530 已遭利用。应将 Anti-Spam 更新至 3.13.3-118 或更高版本，检查全部集群成员，恢复前保全证据。云端引擎已修补，但收到失陷通知的云客户仍需处理凭据及密码学材料。
splash: Anti-Spam 低于 3.13.3-118 的实体及虚拟 Cisco Secure Email Gateway，无论设备配置如何。
wipe: 更新 Anti-Spam 引擎；疑似失陷时保全证据，按 Cisco TAC 或重建指引恢复，包括受影响集群全部成员。
inTheWildNote: Cisco PSIRT 确认在野利用；CISA 于 12 月 9 日收录。
cves:
- name: SMTP 邮件头代码注入
  description: 未认证攻击者发送特制邮件触发 Anti-Spam 解析缺陷，组合攻击链可执行 root 命令。
fixed:
- status: 此引擎版本及后续版本阻断攻击链；更新引擎无需升级 AsyncOS 或重启。
timeline:
- date: 2026年12月9日 16:00 UTC
  title: Cisco 发布公告并确认利用
  body: 单项 CVSS 3.1 为 6.5，但厂商将完整攻击链评为 Critical；没有可解决漏洞的临时措施。
- date: 2026年12月9日
  title: CISA 将漏洞加入 KEV
  body: 联邦机构修复期限为 12 月 12 日，并要求取证分诊；此记录不是受害者数量。
checklist:
- title: 核对并更新实际 Anti-Spam 引擎
  hint: 按所用引擎运行 antispamstatus ironport 或 antispamstatus multiscan。低于 3.13.3-118 时运行 antispamupdate ironport force 或 antispamupdate multiscan force，随后再次核对。自动更新会应用引擎修复，无需升级 AsyncOS 或重启。按需在 Security Services > Service Updates > Edit Update Settings 勾选 Automatic Updates，Submit 后 Commit Changes。
- title: 检查全部成员并保全外部证据
  hint: 对每个集群设备运行 grep "System Security" system_logs。出现 "Suspected compromise indicator was found" 应执行公告恢复步骤；"Security scan did not complete" 应联系 TAC；"No compromise indicator was found" 仍须更新。Cisco 另列出 Snort 3 规则 301784。root 权限可隐藏证据，应交叉检查外部防火墙／网络日志的异常上传和下载。单一消息或流量命中不能独立证明失陷，本机无记录也不代表安全。
- title: 分别处理疑似失陷的实体及虚拟设备
  hint: 实体设备应联系 Cisco TAC，按其受控远程支持指引处理。虚拟设备应在升级、重启或重载前保全取证资料，然后部署新 VM、更新引擎、重建配置、更新已安装凭据及密码学材料并监控。集群 SSH 私钥可能被复制：若一个成员失陷，应恢复整个集群的全部成员。无法恢复时联系 TAC。
- title: 区分云端修补与失陷恢复
  hint: Cisco 称云端引擎已修复，客户无需自行应用该补丁。收到恶意活动通知的客户仍应在可行时更新凭据及密码学材料，限制设备访问，并通过 Cisco 支持完成恢复。引擎已修补不等于既有攻击者访问已移除。
- title: 限制管理面并保留日志
  hint: 按 Cisco 加固指引限制到可信主机及必要端口，将邮件与管理功能分置不同接口，过滤管理流量，关闭不必要的 HTTP／FTP，采用强认证和独立管理员账户，并将日志发送到外部服务器。一般加固还包括按支持指引升级 AsyncOS、使用受支持 TLS 证书及强收件人验证，并替换默认管理员凭据。这些措施不能替代引擎修复或失陷恢复。
sources:
- name: Cisco 原始公告及完整恢复指引
  says: 12 月 9 日 16:00 GMT 发布：受影响引擎、完整攻击链修复、命令、日志消息、实体／虚拟／云端响应、集群密钥风险、无临时解决方案及已确认利用。
- name: CISA KEV 目录
  says: CVE-2026-131530 于 12 月 9 日收录，12 月 12 日到期，要求取证分诊；未提供受害者人数或勒索软件确认。
---

Cisco 确认，Anti-Spam 引擎的未认证邮件头解析漏洞已遭利用。单项评分为 **6.5**，但组合缺陷可导致 root 命令执行，因此 Cisco 将完整攻击链评为 **Critical**。攻击链涉及基础设施信任边界；尚未公布攻击者或受害者数量。这与早期 AsyncOS 事件属于不同公告。

引擎低于 **3.13.3-118** 的实体及虚拟网关均受影响，与设备配置无关。应核对引擎，不能仅凭 AsyncOS 版本判断安全。厂商列明 Secure Email and Web Manager 及 Secure Web Appliance 不受影响。修复引擎可阻断完整攻击链，但无法撤销此前失陷。

破坏性恢复前应保全证据。root 权限可隐藏本机痕迹并暴露集群 SSH 密钥，干净的日志结果不能排除全部成员失陷。云端补丁部署与个别客户的失陷恢复是两项不同工作。
