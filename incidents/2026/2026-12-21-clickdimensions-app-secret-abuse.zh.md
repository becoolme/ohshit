---
title: "Click 将客户凭据滥用调查起点提前至 12 月 16 日"
tags: [ClickDimensions, Entra ID, SaaS, 凭据窃取]
summary: "Click 要求客户调查 12 月 16 日以来活动，核对其身份实际权限，并审查 CRM、Entra 及关联应用。厂商对客户环境的可见性有限。十四类连接器凭据处置仍有效；Huntress 监控的 18 个租户不是厂商全部受害数量。"
splash: "Click 的 Dynamics 客户及被要求排查十四类指定连接器凭据的客户；实际暴露取决于已获授权限。"
wipe: "在各供应商侧撤销 Click 及指定连接器凭据；本地部署修改密码，审计 12 月 16 日以来活动，获准后再重连。"
inTheWildNote: "Huntress 在 18 个受监控租户中观察到应用密钥被未经授权地使用。"
timeline:
  - date: 2026年12月18日
    title: "Huntress 将观察到的应用密钥滥用追溯至 12 月 18 日"
  - date: 2026年12月21日
    title: "Click 公布服务中断和凭据处置措施"
    body: "UTC 01:25，Click 报告四个地区出现身份验证和安全错误。UTC 15:53，Click 公布预防性停服，并分别说明在线和本地部署客户的处置步骤。"
  - date: 12月21日 19:32 UTC
    title: "Huntress 报告滥用及凭据撤销措施"
    body: "Huntress 表示已撤销检测到遭滥用的密钥。eSentire 在同日发布的独立公告中报告，部分环境的 Dynamics 365 文件被下载。"
  - date: 12月22日 11:41 UTC
    title: "Click 公布 CRM 服务用户权限处置说明"
    body: "Click 表示正尝试移除其访问客户 CRM 所用服务用户的权限。Click 服务恢复后，客户需要重新授予这些权限。"
  - date: 12月23日 18:12 UTC
    title: "Click 将凭据处置扩大至十四类连接器"
    body: "厂商称涉及的凭据可能不限于 Dynamics，并列出各供应商撤销步骤、两类连接器排除项及更广的日志检查要求。这是预防性处置范围，并不证明所有连接器均已失陷。"
  - date: 12月30日 19:24 UTC
    title: Click 要求追溯 12 月 16 日并按实际权限调查
    body: 厂商无法确定客户环境中的完整活动或被访问资料，要求保全 CRM、Entra 及连接器日志、核查实际身份角色，并调查访问、查看、修改及提取。先前凭据处置措施仍须完成。
checklist:
  - title: "撤销 Dynamics 凭据，替代凭据仍须等待安全确认"
    hint: "在 Microsoft Entra ID 中删除 Click 应用注册现有客户端密钥。12 月 21 日指引要求安全确认前不要创建或录入替代密钥。12 月 23 日要求轮换并删除旧密钥，却未明确解除该限制。先立即撤销旧密钥，创建替代密钥或向 Click 录入之前，应向厂商取得澄清及安全确认。本地部署客户须修改 Click 服务账户密码。"
  - title: "删除相关短信及 Twilio API 凭据"
    hint: "BulkSMS：进入 Settings > Developer Settings > API Tokens，删除 Click 使用的令牌。MessageMedia（Sinch Engage）：账户管理员进入 Settings > API Settings，选中密钥并执行 Delete selected > Delete keys。Twilio：进入 Settings > Account settings > API keys & auth tokens > API keys，选择 Click 使用的密钥并确认 Delete this key。"
  - title: "分别移除使用中的两类 Cvent 集成凭据"
    hint: "Cvent REST：在开发者门户的 Applications 中记录 Click 应用权限范围，再删除该应用。若无法删除，先在 Settings 关闭 Termination Protection；应用删除之前，既有凭据仍然有效。Cvent SOAP（Legacy）：进入 Admin > Integrations > SOAP API Usage，编辑并停用 Click API 用户。找不到该页面时联系 Cvent 支持或客户经理。"
  - title: "断开 Eventbrite、Google 及 Zoom 集成"
    hint: "Eventbrite：在 Organization settings > Apps 使用删除图标移除应用，找不到时联系 Eventbrite 支持。Google Analytics 与 Google Search Console 均须在 Google 账户的关联应用中选择 ClickDimensions > See details 并移除访问权限。Zoom：在 Zoom App Marketplace > Added Apps 中移除 ClickDimensions。"
  - title: "修改 MessageNet 密码"
    hint: "在 MessageNet by Sinch 中修改 ClickDimensions 使用的密码；无法操作时，请 Sinch 支持停用该凭据。"
  - title: "移除两类 Teams 连接器密钥"
    hint: "针对 Microsoft Teams Meetings 与 Microsoft Teams Webinars，进入 Microsoft Entra > App Registrations > 相应应用 > Certificates & secrets，删除客户端密钥，并按厂商要求检查各应用登录日志。"
  - title: "卸载 Shopify 自定义应用，不要永久删除"
    hint: "在 Shopify 管理后台 Settings > Apps 中卸载 Click 使用的自定义应用。厂商明确区分卸载与永久删除；日后重新安装会产生新令牌，重连前应等待安全指引。"
  - title: "由管理员撤销 Webex Webinars 访问"
    hint: "Webex 管理员进入 Control Hub > Management > Apps > Integrations，对相应集成选择 Revoke Access。该撤销操作会影响此集成的所有用户。"
  - title: "仅按公告范围理解连接器排除项"
    hint: "12 月 23 日厂商指引称，Oktopost Social Marketing（含 LinkedIn／Facebook）和 GoToWebinar 当时无需采取连接器处置措施；这不代表其他凭据安全，也不证明租户未失陷。重连前仍须检查最新官方指引。"
  - title: "审计 12 月 16 日以来所有相关身份及连接器"
    hint: "立即导出 Entra 服务主体登录与审计日志，并保全 12 月 16 日以来的 Dynamics 365 下载记录及各连接器供应商的活动／审计日志。关联排查 38.179.74.0/24、149.126.93.0/24、154.64.155.0/24 与 Python-urllib/3.12、python-requests/2.34.2。这些用户代理也用于正常自动化，仅匹配指标不足以证明入侵，没有匹配也不能排除暴露。检查新增密钥／证书、应用注册、所有者、权限／同意授权，以及供应商侧的用户／集成／密钥／设置变更。移除未授权变更，检查受影响所有者管理的其他应用，启用 MFA，并在发现陌生登录时重置所有者密码。仅删除原始 Click 密钥不会清除另行添加的访问途径。12 月 30 日厂商将审查起点从 12 月 18 日提前至 12 月 16 日，这不确认入侵始于更早日期。除下载外，也应检查访问、查看、修改及提取。核对应用注册及服务账户的实际角色：Click 称设置指引只要求 Dynamics 365 System Administrator。如另授 Entra 管理员角色或更广 Microsoft 365 权限，应扩大审查同一时期这些日志，并考虑减少权限。这是核查既有授权，不是要求新增权限。"
  - title: "确认恢复后再重新连接"
    hint: "12 月 29 日公告仍称服务停用，先前处置要求继续有效。等待 Click 确认服务可安全恢复并可录入凭据。如果 CRM 服务用户权限被移除，须待服务上线后只恢复必需权限；重连后核对最小权限并监测登录及供应商活动。"
sources:
  - name: "Click 状态页事件与客户处置措施"
    says: "确认预防性停服、受影响地区，不同部署方式的凭据处置措施，以及 CRM 服务用户权限的后续公告。"
  - name: "Huntress 公开事件报告"
    says: "披露对 18 个受监控租户的直接观察、密钥撤销及租户排查建议。"
  - name: "Huntress 12 月 21 日首条公告（公开副本）"
    says: "给出 Huntress 首次公报的时间、活动起始日期和观察到的租户数。"
  - name: "eSentire 独立观测报告"
    says: "确认观察到相符的凭据滥用及 Dynamics 365 文件下载，并列出指标和处置建议。"
  - name: "Click 事件更新 API 与 12 月 23 日连接器处置要求"
    says: "含 UTC 时间的完整厂商公告：十四类指定连接器、两类排除项、各供应商撤销步骤、扩大的 12 月 18 日起日志检查，以及 12 月 29 日仍停服。12 月 30 日 19:24 UTC 更新将客户审查起点提前至 12 月 16 日，说明可见性限制并要求核对实际角色及更广的访问。"
---

Click 原名 ClickDimensions，提供集成至 Microsoft Dynamics 365 的营销自动化服务。Click 为调查异常活动预防性暂停平台服务。状态公告列出美国、加拿大、欧洲和澳大利亚的服务中断。12 月 22 日，Click 表示正尝试移除 CRM 服务用户的权限，客户需在服务恢复后重新授权。本地部署修改密码仍属预防性指引。

[Huntress 原始公告](https://x.com/HuntressLabs/status/2135095973110235579)称，其在监控的 18 个租户中观察到 Click 应用密钥被未经授权地使用，并看到 Dataverse、Azure Resource Manager 和 Microsoft Graph 的访问令牌被签发。攻击者还在一个租户中接管了一名应用所有者仅使用密码保护的账户，在三个应用中新增了六个密钥。潜在影响取决于受影响应用身份此前获授的权限。

eSentire 独立观察到相符的滥用，并报告部分环境的 Dynamics 365 文件被下载。这些环境与 Huntress 所述的 18 个租户是否重叠仍未知。Click 尚未公布总体范围或密钥被获取的途径。已查阅的公开来源尚未证实 Click 自身系统遭入侵。

12 月 23 日，Click 扩大预防性处置范围：涉及的凭据可能还包括客户在 Click 中配置的连接器。厂商点名十四类连接器并分别要求撤销或替换凭据，同时说明 Oktopost 与 GoToWebinar 当时不需执行这些连接器处置。这并不证明所有指定连接器或客户都已失陷。除 Entra 外，还须逐一审计供应商记录；原始密钥与另行添加的访问途径需要分别遏制。

12 月 21 日指引要求安全确认前不要创建或录入替代密钥。12 月 23 日的轮换要求未明确解除该限制；创建替代密钥或把凭据交回 Click 前，应先取得澄清。12 月 29 日更新仍称服务停用，先前指引继续有效；应保留安全确认后再重连的前提，以及 CRM 服务用户权限的恢复步骤。Huntress 监控的 18 个租户只是其观察到的子集，不是厂商全部受害客户数。

**12 月 30 日调查更新。** **19:24 UTC**，Click 要求客户将活动审查追溯至 **12 月 16 日**，早于此前 12 月 18 日起点。这是要求调查的时间范围，不是新确认的攻击开始日期。Click 无法确定各客户 CRM 及关联应用内的完整未授权活动或数据范围；客户须自行调查并在日志留存到期前保全记录。核对实际权限，包括超出其设置指引所述 Dynamics 365 角色的 Entra 或更广 Microsoft 365 访问。更新重申既有网络／用户代理指标，以及凭据撤销和预防性措施，未宣布可安全重连，也未确认每个连接器失陷。
