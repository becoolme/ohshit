---
title: Keycloak 修复外部身份代理账户接管漏洞
summary: Keycloak 身份代理绕过漏洞也影响 Siemens Industrial Edge Management。Cloud 已于 1 月 1 日集中修复；配置外部 IdP 的 Pro V1/V2 及 Virtual 尚无修复。攻击者凭有效代理账户可冒充本地用户，包括管理员。受影响 IEM 应关闭外部 IdP、注销会话并检查关联用户。
splash: 使用外部 IdP 的 Keycloak 部署，包括所有配置外部 IdP 的 Siemens IEM Pro V1/V2 及 Virtual 版本。
wipe: 使用 Keycloak 26.8.3+ 或 Red Hat 对应修复。尚无修复的 Siemens IEM Pro/Virtual 应关闭外部 IdP、注销会话并检查用户。
inTheWildNote: 厂商和 CERT-EU 公告均未确认有实际攻击利用。
cves:
- name: 身份代理认证绕过
  description: 在受影响部署中，拥有有效外部代理账户并知道目标用户名的人员可冒充 Keycloak 本地用户。
fixed:
- product: Community Keycloak
- product: Red Hat build of Keycloak 26.4（独立部署／OpenShift）
- product: Red Hat build of Keycloak 26.6 for OpenShift
- product: Red Hat Single Sign-On for OpenShift
- product: Siemens Industrial Edge Management Cloud
  status: 自 2027 年 1 月 1 日起集中修复，无需用户操作
- product: Siemens Industrial Edge Management Pro V1
  status: 所有配置外部 IdP 的版本；尚无修复，须采取缓解措施
- product: Siemens Industrial Edge Management Pro V2
  status: 所有配置外部 IdP 的版本；尚无修复，须采取缓解措施
- product: Siemens Industrial Edge Management Virtual
  status: 所有配置外部 IdP 的版本；尚无修复，须采取缓解措施
timeline:
- date: '2026-12-15'
  title: 厂商与项目发布更新
  body: Red Hat 披露漏洞，社区版发布说明确认 26.8.3 包含修复。
- date: '2026-12-17'
  title: CERT-EU 建议更新
  body: CERT-EU 提醒注意身份代理这一影响前提，并建议尽快升级受影响部署。
- date: 2027年1月1日
  title: Siemens 披露 IEM 范围及临时处置
  body: SSA-252411 V1.0 在 Industrial Edge Management 中识别同一 CVE。Cloud 自当天起集中修复，无需用户操作；Pro V1、Pro V2 及 Virtual 中所有配置外部 IdP 的版本均尚无修复。Siemens 在准备后续修复期间提供关闭 IdP、注销会话及检查用户和关联的缓解措施。
checklist:
- title: 遏制尚无修复的 Siemens IEM 部署
  hint: 盘点使用外部 IdP 的 IEM Pro V1、Pro V2 及 Virtual 实例，所有版本均被列为尚无修复。在 Keycloak Admin Console 选择 IEM Realm，打开 Identity providers，将每个外部 IdP 的 Enabled 设为 off。作为运维预防措施，关闭 SSO 前先验证本地管理员可登录；停用 IdP 期间使用本地账户，并通知用户 SSO 不可用。IEM Cloud 已有 1 月 1 日集中修复，无需用户为该修复操作。
- title: 优先修补使用外部身份代理的部署
  hint: 对社区版 Keycloak 或 Red Hat 部署，逐个检查 Realm 中的身份提供方设置并盘点每个节点的运行版本。安装社区版修复或对应 Red Hat 更新，确认镜像已替换，并在部署后验证正常登录。不能认为上游 Keycloak 发布即已更新 Siemens IEM 产品，其产品修复及缓解路径须分别核对。
- title: 注销 Siemens Realm 会话并检查代理用户
  hint: 在受影响 IEM Realm 中使用 Sessions > Sign out all active sessions。检查通过每个 IdP 创建或关联的用户，包括 federated identity links 和首次登录时创建的用户。保全相关审计证据，并停用或删除无法解释的用户或关联。只有安装适用的 IEM 修复版本并确认修复后，才重新启用 IdP；SSA-252411 V1.0 尚未列出此类 Pro/Virtual 版本。
- title: 排查异常账户活动
  hint: 检查已记录的认证和管理事件，查找异常的本地或特权会话。发现可疑会话时按安全事件响应流程处置，并保留现有日志。
sources:
- name: Keycloak 26.8.3 发布说明
  says: 列出上游社区版的修复。
- name: Red Hat CVE 记录
  says: 说明影响前提、严重程度和 Red Hat 处置方式。
- name: Red Hat Keycloak 容器更新公告
  says: 发布修复后的 Keycloak 及 Operator 镜像。
- name: Red Hat Single Sign-On 容器更新公告
  says: 发布修复后的 Single Sign-On 镜像。
- name: CERT-EU 公告 2026-029
  says: 概述受影响配置并建议升级。
- name: Siemens SSA-252411 V1.0
  says: 1 月 1 日对同一 CVE 的公告列出已集中修复的 IEM Cloud、所有使用外部 IdP 且尚无修复的 Pro V1/V2 和 Virtual 版本，以及关闭 IdP、检查用户／关联、注销 Realm 全部会话和使用本地账户的缓解措施。
- name: Red Hat Keycloak 26.6.10 容器更新公告
  says: 12 月 15 日的 RHSA-2026:115627 明确在 26.6.10 Keycloak 及 Operator 镜像更新中列出 CVE-2026-127227，补齐此前遗漏的 26.6 镜像路径。
- name: Red Hat Keycloak 26.4.19 独立部署更新公告
  says: 12 月 15 日的 RHSA-2026:115617 明确在独立部署 26.4.19 安装包中列出同一 CVE，与既有 OpenShift 镜像公告分别对应。
---

CVE-2026-127227 影响使用外部身份提供方进行代理登录的 Keycloak 部署。Red Hat 表示，已拥有该提供方有效访问权限并知道目标用户名的人可获得任意本地用户的会话，包括 Realm 管理员。攻击者无需知道目标用户的密码或通过其多因素认证。Red Hat 将漏洞评为严重，CVSS 3.1 评分为 9.6。厂商及 CERT-EU 公告均未确认存在实际攻击利用。

社区项目确认 26.8.2 受影响，26.8.3 已包含修复。Red Hat 发布了 Keycloak 26.4.19 独立部署安装包及 OpenShift 镜像、Keycloak 26.6.10 OpenShift 镜像，以及 Single Sign-On 7.6.15 OpenShift 镜像。本文此前表格遗漏了 26.6.10 镜像路径，其 12 月 15 日更新公告明确包含本 CVE。通过 CVE 页面找到适用于实际发行版及平台的更新公告。检查各 Realm 配置的身份提供方，并在部署后核实运行版本和正常登录流程。这些针对具体发行版的行不能构成完整的受支持分支检查器，因此不提供检查器。

**Siemens 于 1 月 1 日披露的产品范围。** SSA-252411 在 **Industrial Edge Management** 中识别同一 Keycloak CVE，因此应纳入现有事件。Siemens 称 **Cloud** 服务自 1 月 1 日起集中修复，无需用户为该修复操作。相对地，**IEM Pro V1、Pro V2 及 Virtual** 的**所有配置外部身份提供方的版本**均受影响，尚无产品修复。这不表示仅使用本地账户的部署受影响，也不表示每台连接的边缘设备均已被攻破。

对于这些尚无修复的部署，Siemens 要求关闭外部 IdP、检查代理用户及 federated links、注销 Realm 全部活动会话，并在 SSO 不可用期间使用本地账户。只有安装适用的 IEM 修复版本并确认修复后，才重新启用 IdP。上游与 Siemens 处置路径须分开，上游已有修复版本不能证明设备或托管产品已集成修复。V1.0 未提供 Pro/Virtual 修复版本或可用期限。公告补充的是产品影响及处置，并非确认实际利用或受害者数量，事件维持 L3。

这起 12 月身份代理漏洞与[11 月的 SAML 重定向事件](/zh/incidents/keycloak-saml-redirect/)是两个独立事件。
