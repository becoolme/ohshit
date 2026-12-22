---
title: "客户租户的应用机密遭滥用，Click 暂停平台服务"
level: 4
date: 2026-12-21
tags: [ClickDimensions, Entra ID, SaaS, 凭据窃取]
summary: "Huntress 在其监控的 18 个租户中观察到 ClickDimensions 应用机密遭滥用。Click 暂停平台服务，要求在线客户删除 Entra 应用机密，并要求本地部署客户修改 Click 服务账户密码。"
splash: "使用 Click 集成的客户。Huntress 在 18 个受监控租户中发现滥用，整体范围仍未知。"
wipe: "在线客户删除 Click 应用机密并等待公告再替换。本地部署客户修改 Click 服务账户密码。审计访问记录。"
inTheWild: 'yes'
inTheWildNote: "Huntress 在 18 个受监控租户中观察到应用机密被未经授权地使用。"
timeline:
  - date: Dec 18, 2026
    title: "Huntress 将观察到的应用机密滥用追溯至 12 月 18 日"
  - date: Dec 21, 2026
    title: "Click 公布服务中断和凭据处置措施"
    body: "UTC 01:25，Click 报告四个地区出现身份验证和安全错误。UTC 15:53，Click 公布预防性停服，并分别说明在线和本地部署客户的处置步骤。"
  - date: Dec 22, 2026
    title: "Huntress 在公开报告中说明观察范围及遏制措施"
    body: "Huntress 表示，已为其保护的客户租户撤销检测到遭滥用的机密。"
checklist:
  - title: "按部署方式处置凭据"
    hint: "在线客户应在 Microsoft Entra ID 中删除 Click 应用注册的客户端机密。等 Click 确认安全后再创建替代机密或将其录入 Click。本地部署客户应修改 Click 关联服务账户的密码。"
  - title: "排查租户活动并遏制未授权访问"
    hint: "保留服务主体登录日志和 Entra 审计日志。检查 Click 应用及其所有者是否有陌生的登录、权限、所有者或新增凭据。撤销未经授权的变更，保护受影响的所有者账户并要求使用多因素认证。审查资源审计日志中受影响身份的操作。"
  - title: "确认服务恢复后再重新连接"
    hint: "关注 Click 状态页和支持通知，确认应用仅保留所需权限，并在重连后监测登录及操作。"
sources:
  - name: "Click 状态页事件与客户处置措施"
    url: https://status.clickdimensions.com/incidents/ssjkfrq1f1h4
    says: "确认预防性停服、受影响地区，以及不同部署方式的凭据处置措施。"
    primary: true
  - name: "Huntress 公开事件报告"
    url: https://www.reddit.com/r/msp/comments/1yqg1fr/clickdimensions_secret_abuse_across_multiple/
    says: "披露对 18 个受监控租户的直接观察、机密撤销及租户排查建议。"
    primary: true
---

Click 原名 ClickDimensions，提供集成至 Microsoft Dynamics 365 的营销自动化服务。Click 为调查异常活动预防性暂停平台服务。状态公告列出美国、加拿大、欧洲和澳大利亚的服务中断。

Huntress 在其监控的 18 个租户中观察到 Click 应用机密被未经授权地使用，并看到 Dataverse、Azure Resource Manager 和 Microsoft Graph 的访问令牌被签发。攻击者还在一个租户中接管了一名应用所有者的账户，在三个应用中新增了六个机密。潜在影响取决于受影响应用身份此前获授的权限。

18 个租户是 Huntress 的观测范围。Click 仍未公布整体受影响范围、机密被获取的途径，或是否有客户数据被取走及具体范围。令牌记录证实了凭据滥用，后续访问范围仍在调查。
