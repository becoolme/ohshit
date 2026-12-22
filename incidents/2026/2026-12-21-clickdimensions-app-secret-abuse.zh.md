---
title: "客户租户的应用密钥遭滥用，Click 暂停平台服务"
tags: [ClickDimensions, Entra ID, SaaS, 凭据窃取]
summary: "Huntress 在其监控的 18 个租户中观察到 ClickDimensions 应用密钥遭滥用。Click 暂停平台服务，要求在线客户删除 Entra 应用密钥，并要求本地部署客户修改 Click 服务账户密码。Click 随后说明，CRM 服务用户权限需在服务恢复后重新授予。"
splash: "使用 Entra 应用密钥接入 Click 的 Dynamics 365 Online 客户。本地部署客户收到的是预防性处置指引。"
wipe: "在线客户删除 Click 应用密钥并等待公告再替换。本地部署客户修改 Click 服务账户密码。审计访问记录。"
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
checklist:
  - title: "按部署方式处置凭据"
    hint: "在线客户应在 Microsoft Entra ID 中删除 Click 应用注册的客户端密钥。等 Click 确认安全后再创建替代密钥或将其录入 Click。本地部署客户应修改 Click 关联服务账户的密码。"
  - title: "排查租户活动并遏制未授权访问"
    hint: "保留 Entra 服务主体登录与审计日志。检查 12 月 18 日以来的活动，包括 Dynamics 365 文件下载。将可疑登录与 38.179.74.0/24、149.126.93.0/24、154.64.155.0/24 和用户代理 Python-urllib/3.12、python-requests/2.34.2 关联分析。仅匹配指标不足以证明入侵。移除未获授权的凭据和授权，检查受影响所有者管理的其他应用，并以多因素认证保护相关账户。"
  - title: "确认服务恢复后再重新连接"
    hint: "等待 Click 确认服务恢复。如果 CRM 服务用户的权限已被移除，待 Click 服务上线后重新授予所需权限。核对最小权限并在重连后监测登录及操作。"
sources:
  - name: "Click 状态页事件与客户处置措施"
    says: "确认预防性停服、受影响地区，不同部署方式的凭据处置措施，以及 CRM 服务用户权限的后续公告。"
  - name: "Huntress 公开事件报告"
    says: "披露对 18 个受监控租户的直接观察、密钥撤销及租户排查建议。"
  - name: "Huntress 12 月 21 日首条公告（公开副本）"
    says: "给出 Huntress 首次公报的时间、活动起始日期和观察到的租户数。"
  - name: "eSentire 独立观测报告"
    says: "确认观察到相符的凭据滥用及 Dynamics 365 文件下载，并列出指标和处置建议。"
---

Click 原名 ClickDimensions，提供集成至 Microsoft Dynamics 365 的营销自动化服务。Click 为调查异常活动预防性暂停平台服务。状态公告列出美国、加拿大、欧洲和澳大利亚的服务中断。12 月 22 日，Click 表示正尝试移除 CRM 服务用户的权限，客户需在服务恢复后重新授权。

[Huntress 原始公告](https://x.com/HuntressLabs/status/2135095973110235579)称，其在监控的 18 个租户中观察到 Click 应用密钥被未经授权地使用，并看到 Dataverse、Azure Resource Manager 和 Microsoft Graph 的访问令牌被签发。攻击者还在一个租户中接管了一名应用所有者仅使用密码保护的账户，在三个应用中新增了六个密钥。潜在影响取决于受影响应用身份此前获授的权限。

eSentire 独立观察到相符的滥用，并报告部分环境的 Dynamics 365 文件被下载。这些环境与 Huntress 所述的 18 个租户是否重叠仍未知。Click 尚未公布总体范围或密钥被获取的途径。已查阅的公开来源尚未证实 Click 自身系统遭入侵。
