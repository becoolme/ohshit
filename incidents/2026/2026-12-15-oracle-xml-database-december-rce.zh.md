---
title: Oracle 修复 XML Database 未经身份验证的远程代码执行漏洞
summary: Oracle 12 月更新修复 Oracle Database Server 的 XML Database 组件漏洞 CVE-2026-127507。攻击者可在无需身份验证的情况下从网络攻陷可达的受影响服务器。NHS England 通报已有公开演示。
splash: 受影响的服务器版本包括 19.3–19.32、21.3–21.24 和 23.4.0–23.26.3。
wipe: 安装适用于当前服务器版本的 Oracle 12 月补丁。完成修补前限制非必要的网络访问。
inTheWildNote: 已有公开演示，所引用的公告尚未确认有实际攻击利用。
cves:
- name: Oracle XML Database 远程代码执行
  description: 影响 Oracle Database Server 受支持版本 19.3–19.32、21.3–21.24 和 23.4.0–23.26.3。
timeline:
- date: '2026-12-15'
  title: Oracle 发布补丁
  body: Oracle 在 12 月服务器风险矩阵中列出 CVE-2026-127507。
- date: '2026-12-16'
  title: NHS England 发布预警
  body: 预警提到已有公开演示，并建议尽快安装补丁。
checklist:
- title: 盘点 Oracle Database Server
  hint: 通过内部资产和补丁记录识别受影响的服务器版本及包含 Oracle Database Server 的部署，并确认访问是否限于预期的客户端。
- title: 安装并验证 12 月安全补丁
  hint: 依据 Oracle 公告链接中的 Database 补丁可用性文档，为当前版本和平台选择补丁。NHS England 建议在 72 小时内安装补丁。安装后检查补丁清单并验证应用运行状态。
- title: 等待修补期间限制访问
  hint: 通过网络访问控制将受影响服务的访问权限限制在必要的客户端。测试规则对应用的影响，并尽快完成修补。
sources:
- name: Oracle 12 月关键安全补丁更新公告
  says: 列出受影响的组件、受支持版本和补丁可用性文档。
- name: Oracle 补丁发布公告
  says: 确认 12 月补丁的发布日期。
- name: NHS England Digital 预警 CC-4922
  says: 确认已有公开演示，并提供修补及临时缓解指引。
---

Oracle 于 12 月 15 日在关键安全补丁更新公告中披露 CVE-2026-127507。漏洞影响 Oracle Database Server 的 XML Database 组件，CVSS 3.1 评分为 9.8。当受影响组件可通过 HTTPS 从网络访问时，攻击者无需凭据或用户交互即可远程攻陷该组件。Oracle 列出的受影响版本范围为 19.3–19.32、21.3–21.24 和 23.4.0–23.26.3。Database Server 补丁不适用于仅安装客户端的环境。

NHS England 在 12 月 16 日的预警中提到已有公开演示，并认为后续遭利用的可能性较高。所引用的公告尚未确认实际攻击利用或受害者人数。

安装 Oracle 为当前服务器版本和平台提供的补丁。如果需要等待修补，先测试访问控制，再将访问权限限制在必要的客户端。完成变更后验证补丁安装和应用运行状态。NHS England 建议受影响组织在 72 小时内安装更新。
