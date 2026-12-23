---
title: Exalate Cloud 确认节点数据库遭访问并要求轮换 ServiceNow 凭据
summary: Exalate 确认云节点数据库遭未授权访问并被创建备份。调查仍在进行，厂商按客户数据已被复制处理。ServiceNow 管理员应立即轮换集成凭据。Zendesk 可重新授权。
splash: Exalate Cloud 客户及所连接系统的管理员，包括 Jira Cloud、Salesforce、ServiceNow 和 Zendesk。
wipe: 立即轮换 ServiceNow 凭据。审计自 12 月 16 日 18:27 UTC 起的活动，保留已暂停的集成。
inTheWildNote: Exalate 确认其部分云托管环境遭未授权访问。
timeline:
- date: 2026年12月16日
  title: Exalate Cloud 部分托管环境遭未授权访问
  body: Exalate 随后确认此次访问，并称已关闭查明的访问路径，阻断经这些路径的进一步访问。
- date: 2026年12月17日 06:29 UTC
  title: Exalate 确认发生安全事件
  body: 厂商最初将前一晚的告警判断为服务中断，随后关闭了查明的访问路径。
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
- date: 2026年12月21日 19:12 UTC
  title: Exalate 要求立即轮换 ServiceNow 凭据
  body: 标注为 19:10 UTC 的更新称旧凭据可能仍有效，确认 ServiceNow 仍暂停，并计划再发布一个云安全更新。
- date: 2026年12月22日
  title: Exalate 发布 Classic for Jira Cloud 5.39.2
  body: 发布说明确认包含本事件相关的安全修复，但不能证明所有节点已部署或连接器已恢复。
- date: 2026年12月22日 20:15 UTC
  title: Exalate 报告云端部署并要求 Docker 用户升级
  body: 事件公告称 Exalate Cloud 已部署 5.39.2，其他连接器运行该版。Jira Cloud、Salesforce 和 ServiceNow 仍停用且恢复日期未定；Zendesk 仍须重新授权。
checklist:
- title: 保留已暂停的集成
  hint: 保留 Jira Cloud（含 Forge）、ServiceNow 的 Exalate 应用及 Salesforce 软件包。Exalate 称停用期间无法重新安装。等待官方重新授权指引，恢复访问后验证同步。
- title: 重新授权 Zendesk 并验证同步
  hint: 在 Classic 节点或新版 Exalate 工作区打开 Zendesk 连接。新版在 System Authentication 中选择 Update authentication。以 Zendesk 管理员身份登录并批准新的访问请求。手动同步一张测试工单；如授权失败，通过 Exalate 支持门户联系厂商。
- title: 立即轮换 ServiceNow 凭据
  hint: 即使同步仍暂停，也应设置新的 ServiceNow 客户端密钥并重置集成用户密码。使用 OAuth 时，应在更换密钥之前打开已登录的节点控制台。节点控制台可访问时，在 General Settings 保存新密钥。在 ServiceNow 撤销旧令牌，连接器恢复后重新授权并测试同步。使用基本身份验证时，在 Exalate 控制台可用后重新验证集成用户。
- title: 轮换 Azure DevOps 及 Microsoft Entra 集成凭据
  hint: 保持已登录的 Exalate 控制台打开。按连接方式移除旧 Entra 应用客户端密钥或撤销 Azure DevOps PAT。撤销集成用户的 Entra 会话，创建替换凭据并保存到 Exalate，同步可用后验证。通过既有支持渠道提交撤销时间、时区及审计结果。
- title: 更换 Freshdesk 和 Freshservice 密钥并重新授权 GitHub
  hint: 保持 Exalate 控制台打开，移除旧 Freshdesk 或 Freshservice 凭据，为代理用户创建新 API 密钥并在 General Settings → Configure 填入。Exalate 已撤销 GitHub 令牌访问，应在 Classic 的 General Settings 或新版 Exalate 的 System Properties 中重新授权。同步可用后验证，并通过已核实的支持渠道提交 Freshdesk 或 Freshservice 的撤销时间、时区及审计结果。
- title: 盘点节点上保存的数据
  hint: 通过 Exalate 支持请求使用安全链接获取工单清单。根据常见问题说明核对交换字段、失败的同步记录和附件。评估披露义务时按数据已被复制处理。Jira 审计日志即使没有异常记录，也无法排除数据被读取。
- title: 审计并保留集成活动证据
  hint: 查阅所连接系统自 12 月 16 日 18:27 UTC 起的审计日志，排查无法解释的 Exalate 集成用户活动。保存记录并经 Exalate 支持门户报告。更换写在同步脚本里的凭据，并在需要时通知相关监管机构。Exalate 通过 Trust Center 在保密协议下提供本事件的入侵指标。请由组织授权联系人申请访问。回复邮件时勿发送凭据或令牌。
- title: 分别核实 Classic 连接器更新与服务状态
  hint: 12 月 22 日事件公告称 Exalate Cloud 已部署 5.39.2，并要求 Docker 用户立即升级。通过官方支持核实托管节点，或将自托管系统更新至 5.39.2。Jira Cloud、Salesforce 和 ServiceNow 仍停用，恢复日期未定。重新授权或测试同步前先确认连接器状态，不要卸载暂停的应用。
sources:
- name: Exalate Cloud 安全事件详情
  says: 记录首次公开通报、Zendesk 重新授权、ServiceNow 紧急轮换、连接器状态及计划中的热修复。
- name: Exalate Classic 5.39.1 升级记录
  says: 记录已完成的升级维护并链接各连接器发布说明。
- name: Exalate 状态及基础设施维护计划
  says: 列出事件更新及单独的基础设施加固窗口。
- name: Exalate Classic Jira Cloud 热修复发布说明
  says: 确认 Classic 5.39.1 是与本事件相关的 Jira Cloud 安全热修复。
- name: Exalate Cloud 基础设施维护记录
  says: 记录安全相关云维护于 12 月 21 日 07:15 UTC 完成。
- name: Exalate 事件常见问题及数据范围
  says: 说明数据库访问和备份时间窗、受影响字段、凭据暴露、遏制措施及自托管更新指引。
- name: Exalate Classic for Jira Cloud 5.39.2 发布说明
  says: 确认 12 月 22 日发布本事件相关安全修复，未确认全部节点部署或连接器恢复。
---

Exalate 称 12 月 16 日发生未授权访问，公司于 17 日发现入侵。最初的公开公告称部分托管环境遭访问。暂停同步属于遏制措施。后续常见问题说明确认 Atlassian、Salesforce 和 ServiceNow 停用了受影响的应用。Atlassian 已更换 Jira Cloud 凭据，Salesforce 和 Zendesk 已撤销各自的凭据。ServiceNow 管理员仍需采取行动。

12 月 19 日，Exalate 称扩大维护将中断所有 Exalate Cloud 节点的同步，包括其他连接器。单独的维护记录预计于 12 月 21 日 07:15 UTC 结束。该时间是维护计划，当时 Exalate 尚未确认四项暂停集成的恢复日期。Classic 5.39.1 升级记录提供 Jira Cloud、GitHub、Azure DevOps、Salesforce、ServiceNow、Zendesk、Freshdesk、Freshservice 和 Asana 的发布说明。请核对所用连接器的说明。

12 月 20 日 19:34 UTC，Exalate 通报 Classic 和新版 Exalate Cloud 的 Zendesk 集成已恢复，管理员须重新授权并验证同步。Jira Cloud 和 Salesforce 仍不可用，公告未更新 ServiceNow 的恢复状态或客户数据调查范围。

12 月 21 日 07:15 UTC，Exalate 将单独的基础设施加固维护标记为完成，范围包括云映射服务、托管平台和连接服务。安全事件公告仍只确认 Zendesk 已恢复。为暂停的连接器重新授权或测试前，请继续核对事件公告及对应平台的状态。

在 12 月 21 日标注为 19:10 UTC、于 19:12 UTC 发布的更新中，Exalate 确认 Jira Cloud、Salesforce 和 ServiceNow 仍处于停用状态，恢复时间未定。由于旧凭据可能仍有效，最新指引要求立即更换 ServiceNow 客户端密钥并重置集成用户密码。其他 Exalate Cloud 连接器运行在 5.39.1。厂商计划于 12 月 22 日向云端部署 5.39.2，并将在自托管 Docker 版可用时通知用户。厂商在 Trust Center 提供需签署保密协议才能查阅的根因摘要，并计划于 12 月 30 日发布详细报告。厂商的公开常见问题说明提供了下述数据范围。

Exalate 的公开常见问题说明称，托管隔离存在缺陷，攻击者于 12 月 16 日 18:27 UTC 至 12 月 17 日 04:47 UTC 访问了云节点数据库，并于 12 月 16 日 21:59 UTC 至 12 月 17 日 02:03 UTC 之间，在 Exalate 环境内触发创建了节点的完整备份。厂商仍在调查备份是否被传出，在此期间按客户资料已被复制处理。厂商未发现节点数据库中的数据被修改或删除的证据。受影响人数仍未知。Exalate 计划于 12 月 25 日前联系同步内容包含其他个人数据的客户。

涉及的数据包括集成凭据、连接设置、同步规则及其中保存的密钥、同步条目最近一次发送和接收的快照、附件元数据和仍处于待处理或失败状态的附件文件，以及同步失败的记录。Exalate 称应将所有云节点视为受影响，包括固定或定制版本以及新版 Exalate 使用的节点。遭访问的环境不包括自托管系统，但自托管系统与云节点交换的数据可能在云节点一侧暴露。厂商称已阻断查明的路径，于 12 月 18 日部署 Classic 5.39.1，并于 12 月 20 日完成使用新服务器和密钥重建受影响集群。常见问题说明指出，拥有管理员角色的 ServiceNow 集成用户的凭据在更换前仍有效。

12 月 22 日发布说明确认 **Exalate Classic for Jira Cloud 5.39.2** 发布，包含本事件相关的安全修复。**20:15 UTC** 的事件公告称 Exalate Cloud 已部署该版，要求 Docker 用户尽快升级至 5.39.2；这取代常见问题说明中仍为计划的表述。Jira Cloud、Salesforce 和 ServiceNow 仍停用，恢复日期未定；Zendesk 须重新授权。部署不会使被复制的集成或同步脚本凭据失效，也不能证明客户侧升级或调查已完成。详细报告仍计划于 12 月 30 日发布。
