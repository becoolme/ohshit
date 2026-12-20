---
title: Exalate Cloud 确认遭未授权访问，多项主要连接器同步暂停
summary: Exalate 确认其部分云托管环境于 12 月 16 日遭未授权访问。相关平台撤销集成令牌，Jira Cloud、Salesforce、ServiceNow 和 Zendesk 同步暂停。客户数据是否被访问、受影响客户数及恢复日期仍未确认。
splash: Exalate Cloud 客户及所连接系统的管理员，包括 Jira Cloud、Salesforce、ServiceNow 和 Zendesk。
wipe: 保留已停用的应用，按连接器指引处理凭据，并审计自 12 月 16 日起的集成用户活动。
inTheWildNote: Exalate 确认其部分云托管环境遭未授权访问。
timeline:
- date: 2026年12月16日
  title: Exalate Cloud 部分托管环境遭未授权访问
  body: Exalate 随后确认此次访问，并称已关闭查明的访问路径，阻断经这些路径的进一步访问。
- date: 2026年12月17日 21:33 UTC
  title: Exalate 首次公开通报事件
  body: 公司称正更换受影响环境中的凭据，并直接联系受影响客户。
- date: 2026年12月18日
  title: Exalate 发布 Classic 5.39.1 安全热修复
  body: 厂商列出各连接器的发布说明。Salesforce 另行预防性停用 Exalate 至客户实例的连接。
- date: 2026年12月19日 11:15 UTC
  title: Exalate 汇总暂停及恢复指引
  body: 公司列出四项暂停集成，说明维护期间有更广泛的同步中断，并以新指引取代原卸载说明。
checklist:
- title: 保留已暂停的集成
  hint: 保留 Jira Cloud（含 Forge）、ServiceNow 和 Zendesk 的 Exalate 应用及 Salesforce 软件包。Exalate 称停用期间无法重新安装。等待官方重新授权指引，恢复访问后验证同步。ServiceNow 管理员应先向支持确认何时可执行较早发布的 OAuth 或基本身份验证凭据轮换步骤。
- title: 轮换 Azure DevOps 及 Microsoft Entra 集成凭据
  hint: 保持已登录的 Exalate 控制台打开。按连接方式移除旧 Entra 应用客户端密钥或撤销 Azure DevOps PAT。撤销集成用户的 Entra 会话，创建替换凭据并保存到 Exalate，同步可用后验证。通过既有支持渠道提交撤销时间、时区及审计结果。
- title: 更换 Freshdesk 和 Freshservice 密钥并重新授权 GitHub
  hint: 保持 Exalate 控制台打开，移除旧 Freshdesk 或 Freshservice 凭据，为代理用户创建新 API 密钥并在 General Settings → Configure 填入。Exalate 已撤销 GitHub 令牌访问，应在 Classic 的 General Settings 或新版 Exalate 的 System Properties 中重新授权。同步可用后验证，并通过已核实的支持渠道回复所要求的 Freshdesk 或 Freshservice 后续信息。
- title: 审计并保留集成活动证据
  hint: 查阅所连接系统自 12 月 16 日起的审计日志，排查无法解释的 Exalate 集成用户活动。保存记录并经 Exalate 支持门户报告。经授权的用户可通过 Exalate Trust Center 获取本事件的入侵指标。回复邮件时勿发送凭据或令牌。
- title: 分别核实 Classic 连接器更新与服务状态
  hint: 查阅所用连接器的 Classic 5.39.1 发布说明。重新授权和验证同步前，检查事件详情及平台公告。热修复部署完成仍须另行确认平台是否解除暂停。
sources:
- name: Exalate Cloud 安全事件详情
  says: 记录首次公开通报、凭据指引、集成暂停及取代旧说明的新指引。
- name: Exalate 状态及 Classic 5.39.1 部署信息
  says: 列出事件更新、基础设施维护窗口及各连接器发布说明。
- name: Exalate Classic Jira Cloud 热修复发布说明
  says: 确认 Classic 5.39.1 是与本事件相关的 Jira Cloud 安全热修复。
---

Exalate 称 12 月 16 日发生未授权访问，公司于 17 日发现入侵。公开公告明确涉及部分托管环境，未披露 CVE 或受影响客户数，也未证实所连接服务中的数据被复制。暂停同步属于遏制措施。Exalate 将应用及令牌限制归于 Atlassian、Salesforce 和 Zendesk，并将 ServiceNow 列为暂停的 Exalate 集成；公告未将单独的平台操作归于 ServiceNow。

12 月 19 日，Exalate 称扩大维护将中断所有 Exalate Cloud 节点的同步，包括其他连接器。单独的维护记录预计于 12 月 21 日 07:15 UTC 结束。该时间是维护计划，Exalate 尚未确认四项暂停集成的恢复日期。Classic 5.39.1 部署列表包含 Jira Cloud、GitHub、Azure DevOps、Salesforce、ServiceNow、Zendesk、Freshdesk、Freshservice 和 Asana。请核对所用连接器的发布说明。
