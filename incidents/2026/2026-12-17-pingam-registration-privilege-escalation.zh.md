---
title: CISA 确认 PingAM 注册权限提升漏洞已遭利用
summary: CISA 将 CVE-2026-133146 纳入 KEV。Ping Identity 表示，使用未加固的默认配置、自托管且在顶级 Realm 暴露自助注册的 PingAM 部署，可能因该漏洞授予临时的额外权限。
splash: 涉及在顶级 Realm 暴露自助注册且未加固的自托管 PingAM，包括部分 PingIDM 或 ForgeOps 部署。
wipe: 限制暴露的自助注册，获取适用于当前版本的 Ping 处置指引，并排查异常特权访问。
inTheWildNote: Ping Identity 标记该漏洞遭攻击，CISA 将其列为已利用并标记需取证分诊。
cves:
- name: CISA 确认 PingAM 注册权限提升漏洞已遭利用
  description: 涉及在顶级 Realm 暴露自助注册且未加固的自托管 PingAM，包括部分 PingIDM 或 ForgeOps 部署。
timeline:
- date: '2026-12-17'
  title: Ping Identity 发布 CVE 记录
  body: 记录列明受影响分支和自助注册这一前提。
- date: '2026-12-17'
  title: CISA 将漏洞纳入 KEV
  body: 目录条目标记需进行取证分诊，并列出适用美国联邦机构的 12 月 20 日处置期限。
checklist:
- title: 核查顶级自助注册是否暴露
  hint: 盘点 PingAM 版本并检查顶级 Realm 的自助注册流程。无法立即处置时，在可行情况下停用或限制暴露流程的公开访问，并测试依赖该流程的业务。
- title: 核实当前分支的处置方案
  hint: 通过 CVE 记录中的厂商安全公告及产品下载获取适用更新或支持指引。部署后在每个实例上核实版本和配置。
- title: 排查异常特权访问
  hint: 保全认证、注册和管理审计日志。关联异常注册、权限变更和会话活动。疑似失陷时按事件响应流程及适用的 CISA 取证分诊指引处理，并按响应流程核查及吊销可疑特权会话。
sources:
- name: Ping Identity CNA 记录 CVE-2026-133146
  says: 列出受影响区间、部署前提及 CVSS 4.0 评分。
- name: CISA 已知遭利用漏洞目录
  says: 确认纳入 KEV、美国联邦处置期限和取证分诊标记。
- name: PingAM 支持的升级路径
  says: 说明 PingAM 部署支持的升级路径。
---

Ping Identity 给 CVE-2026-133146 的 CVSS 4.0 评分为 9.5。其公开 CVE 记录指出，漏洞影响采用未加固默认配置的自托管 PingAM，且要求顶级 Realm 暴露自助注册。范围包括满足相同条件的配合 PingIDM 使用的独立 PingAM 和 ForgeOps 部署。该漏洞可能使注册获得临时额外权限。

CNA 列出的受影响版本为 7.0.0–7.0.2、7.1.0–7.1.4、7.2.0–7.2.2、7.3.0–7.3.3、7.4.0–7.4.2、7.5.0–7.5.3、8.0.0–8.0.2 和 8.1.0–8.1.1。向 Ping 确认适用于该分支且受支持的处置方案。公开记录未将这些版本区间对应到具体补丁包。

CISA 于 12 月 17 日将漏洞纳入 KEV，并标记需进行[取证分诊](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)。12 月 20 日的期限适用于相关美国联邦机构。如果无法立即实施厂商处置，请在可行范围内限制公开注册访问，并验证正常注册和登录仍可使用。
