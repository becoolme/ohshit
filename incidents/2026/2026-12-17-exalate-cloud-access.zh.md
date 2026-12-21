---
title: Exalate Cloud 遭未授权访问后恢复 Zendesk 同步
summary: Exalate 确认部分云托管环境于 12 月 16 日遭未授权访问，相关平台撤销了集成令牌。基础设施加固维护已完成。Zendesk 可重新授权，Jira Cloud 和 Salesforce 仍暂停。ServiceNow 恢复情况、客户数据访问及受影响人数仍未确认。
splash: Exalate Cloud 客户及所连接系统的管理员，包括 Jira Cloud、Salesforce、ServiceNow 和 Zendesk。
wipe: 重新授权 Zendesk 并用测试工单验证同步。保留仍暂停的集成，审计自 12 月 16 日起的集成用户活动。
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
- date: 2026年12月19日 00:15 UTC
  title: Exalate 标记 Classic 升级维护已完成
  body: 升级维护结束，外部平台暂停措施仍然有效。
- date: 2026年12月19日 11:15 UTC
  title: Exalate 汇总暂停及恢复指引
  body: 公司列出四项暂停集成，说明维护期间有更广泛的同步中断，并以新指引取代原卸载说明。
- date: 2026年12月20日 19:34 UTC
  title: Exalate 恢复 Zendesk 连接器
  body: Classic 和新版 Exalate Cloud 均可重新授权。Jira Cloud 和 Salesforce 仍不可用，公告未说明 ServiceNow 已恢复。
- date: 2026年12月21日 07:15 UTC
  title: Exalate 完成基础设施加固维护
  body: 维护记录覆盖云托管平台和连接服务。Classic 5.39.1 部署有单独的维护记录。安全事件公告仍未确认其他连接器恢复。
checklist:
- title: 保留已暂停的集成
  hint: 保留 Jira Cloud（含 Forge）、ServiceNow 的 Exalate 应用及 Salesforce 软件包。Exalate 称停用期间无法重新安装。等待官方重新授权指引，恢复访问后验证同步。
- title: 重新授权 Zendesk 并验证同步
  hint: 在 Classic 节点或新版 Exalate 工作区打开 Zendesk 连接。新版在 System Authentication 中选择 Update authentication。以 Zendesk 管理员身份登录并批准新的访问请求。手动同步一张测试工单；如授权失败，通过 Exalate 支持门户联系厂商。
- title: 确认 ServiceNow 凭据轮换时机
  hint: 同步暂停期间，通过已核实的 Exalate 支持渠道协调。OAuth 用户应在更换 ServiceNow 客户端密钥之前打开节点控制台。可轮换并重新授权时，在节点保存新密钥、授权并测试同步，再在 ServiceNow 撤销旧令牌。使用基本身份验证时，更换代理用户密码并在 Exalate 控制台重新验证该用户。
- title: 轮换 Azure DevOps 及 Microsoft Entra 集成凭据
  hint: 保持已登录的 Exalate 控制台打开。按连接方式移除旧 Entra 应用客户端密钥或撤销 Azure DevOps PAT。撤销集成用户的 Entra 会话，创建替换凭据并保存到 Exalate，同步可用后验证。通过既有支持渠道提交撤销时间、时区及审计结果。
- title: 更换 Freshdesk 和 Freshservice 密钥并重新授权 GitHub
  hint: 保持 Exalate 控制台打开，移除旧 Freshdesk 或 Freshservice 凭据，为代理用户创建新 API 密钥并在 General Settings → Configure 填入。Exalate 已撤销 GitHub 令牌访问，应在 Classic 的 General Settings 或新版 Exalate 的 System Properties 中重新授权。同步可用后验证，并通过已核实的支持渠道提交 Freshdesk 或 Freshservice 的撤销时间、时区及审计结果。
- title: 审计并保留集成活动证据
  hint: 查阅所连接系统自 12 月 16 日起的审计日志，排查无法解释的 Exalate 集成用户活动。保存记录并经 Exalate 支持门户报告。Exalate 通过 Trust Center 在保密协议下提供本事件的入侵指标。请由组织授权联系人申请访问。回复邮件时勿发送凭据或令牌。
- title: 分别核实 Classic 连接器更新与服务状态
  hint: 查阅所用连接器的 Classic 5.39.1 发布说明。重新授权和验证同步前，检查事件详情及平台公告。即使热修复部署或基础设施维护完成，也须在事件公告中核实对应连接器的状态。
sources:
- name: Exalate Cloud 安全事件详情
  says: 记录首次公开通报、凭据指引、集成暂停及 Zendesk 恢复后的重新授权步骤。
- name: Exalate Classic 5.39.1 升级记录
  says: 记录已完成的升级维护并链接各连接器发布说明。
- name: Exalate 状态及基础设施维护计划
  says: 列出事件更新及单独的基础设施加固窗口。
- name: Exalate Classic Jira Cloud 热修复发布说明
  says: 确认 Classic 5.39.1 是与本事件相关的 Jira Cloud 安全热修复。
- name: Exalate Cloud 基础设施维护记录
  says: 记录安全相关云维护于 12 月 21 日 07:15 UTC 完成。
---

Exalate 称 12 月 16 日发生未授权访问，公司于 17 日发现入侵。公开公告明确涉及部分托管环境，未披露 CVE 或受影响客户数，也未证实所连接服务中的数据被复制。暂停同步属于遏制措施。Exalate 将应用及令牌限制归于 Atlassian、Salesforce 和 Zendesk，并将 ServiceNow 列为暂停的 Exalate 集成；公告未将单独的平台操作归于 ServiceNow。

12 月 19 日，Exalate 称扩大维护将中断所有 Exalate Cloud 节点的同步，包括其他连接器。单独的维护记录预计于 12 月 21 日 07:15 UTC 结束。该时间是维护计划，当时 Exalate 尚未确认四项暂停集成的恢复日期。Classic 5.39.1 升级记录提供 Jira Cloud、GitHub、Azure DevOps、Salesforce、ServiceNow、Zendesk、Freshdesk、Freshservice 和 Asana 的发布说明。请核对所用连接器的说明。

12 月 20 日 19:34 UTC，Exalate 通报 Classic 和新版 Exalate Cloud 的 Zendesk 集成已恢复，管理员须重新授权并验证同步。Jira Cloud 和 Salesforce 仍不可用，公告未更新 ServiceNow 的恢复状态或客户数据调查范围。

12 月 21 日 07:15 UTC，Exalate 将单独的基础设施加固维护标记为完成，范围包括云映射服务、托管平台和连接服务。安全事件公告仍只确认 Zendesk 已恢复。为暂停的连接器重新授权或测试前，请继续核对事件公告及对应平台的状态。
