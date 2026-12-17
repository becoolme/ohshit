---
title: Keycloak 修复外部身份代理账户接管漏洞
summary: Keycloak 修复了外部身份代理部署中的认证绕过漏洞 CVE-2026-127227。攻击者需拥有有效的代理账户，随后可冒充包括 Realm 管理员在内的本地用户。
splash: 优先检查允许通过外部身份提供方登录的部署。
wipe: 社区版 Keycloak 升级至 26.8.3 或更高版本。Red Hat 发行版安装对应的安全更新。
inTheWildNote: 厂商和 CERT-EU 公告均未确认有实际攻击利用。
cves:
- name: 身份代理认证绕过
  description: 在受影响部署中，拥有有效外部代理账户的人员可冒充 Keycloak 本地用户。
fixed:
- product: Community Keycloak
- product: Red Hat build of Keycloak for OpenShift
- product: Red Hat Single Sign-On for OpenShift
timeline:
- date: '2026-12-15'
  title: 厂商与项目发布更新
  body: Red Hat 披露漏洞，社区版发布说明确认 26.8.3 包含修复。
- date: '2026-12-17'
  title: CERT-EU 建议更新
  body: CERT-EU 提醒注意身份代理这一影响前提，并建议尽快升级受影响部署。
checklist:
- title: 优先修补使用外部身份代理的部署
  hint: 逐个检查 Realm 中的身份提供方设置并盘点每个节点的运行版本。安装社区版修复或对应 Red Hat 更新，确认镜像已替换，并在部署后验证正常登录。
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
---

CVE-2026-127227 影响使用外部身份提供方进行代理登录的 Keycloak 部署。Red Hat 表示，已拥有该提供方有效访问权限的人可获得任意本地用户的会话，包括 Realm 管理员。攻击者无需知道目标用户的密码或通过其多因素认证。Red Hat 将漏洞评为严重，CVSS 3.1 评分为 9.6。厂商及 CERT-EU 公告均未确认存在实际攻击利用。

社区项目确认 26.8.2 受影响，26.8.3 已包含修复。Red Hat 发布了 Keycloak 26.4.19 与 Single Sign-On 7.6.15 的 OpenShift 更新镜像。通过 CVE 页面找到适用于实际发行版及平台的更新公告。检查各 Realm 配置的身份提供方，并在部署后核实运行版本和正常登录流程。

这起 12 月身份代理漏洞与[11 月的 SAML 重定向事件](/zh/incidents/keycloak-saml-redirect/)是两个独立事件。
