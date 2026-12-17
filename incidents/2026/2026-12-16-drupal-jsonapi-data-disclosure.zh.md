---
title: Drupal 修复已被利用的 JSON:API 信息泄露漏洞
summary: Drupal 报告核心 JSON:API 访问控制漏洞 CVE-2026-154269 已被利用。受影响站点须安装了该模块。CISA 于 12 月 17 日将漏洞纳入 KEV。
splash: 安装了核心 JSON:API 模块且运行受影响版本的 Drupal 站点。
wipe: 修补至 10.6.24、11.4.15、11.5.1 或 12.0.1。无法立即更新时可临时卸载 JSON:API。
inTheWildNote: Drupal 确认有实际攻击利用，CISA 已将漏洞纳入 KEV。
cves:
- name: Drupal 修复已被利用的 JSON:API 信息泄露漏洞
  description: 安装了核心 JSON:API 模块且运行受影响版本的 Drupal 站点。
fixed:
- product: Drupal 10.6
- product: Drupal 11.4
- product: Drupal 11.5
- product: Drupal 12.0
timeline:
- date: '2026-12-16'
  title: Drupal 发布安全公告
  body: Drupal 安全团队发布修复并确认实际利用。
- date: '2026-12-17'
  title: CISA 将漏洞纳入 KEV
  body: 目录列出的适用美国联邦处置期限为 12 月 20 日。
checklist:
- title: 核查受影响站点并修补
  hint: 盘点核心版本并检查是否已安装 JSON:API。部署对应分支的修复版本，上线后验证受限内容的访问控制及正常集成。
- title: 安排更新期间降低暴露风险
  hint: 无法立即更新时临时卸载 JSON:API。检查依赖该模块的集成并测试变更。Drupal Steward 仅覆盖部分攻击路径。其他 Web 服务模块需单独更新。
- title: 迁离停止支持的分支
  hint: 10.6.24 是 Drupal 10 的例外修复。请计划迁移至 Drupal 11.4 或更高版本。Drupal 11.3 及更早的 Drupal 11 分支已停止安全维护。
sources:
- name: Drupal 安全团队公告 SA-CORE-2026-020
  says: 确认影响前提、修复版本、实际利用和临时缓解措施。
- name: CISA 已知遭利用漏洞目录
  says: 记录 CVE-2026-154269 和 12 月 20 日的美国联邦处置期限。
---

在受影响版本中，Drupal 核心 JSON:API 模块因访问检查不完整，可能暴露受限数据或字段值。Drupal 确认漏洞已被实际利用，并说明漏洞要求站点安装该模块。这是独立于[11 月安装器漏洞](/zh/incidents/drupal-installer-incomplete-fix/)的另一个问题。

Drupal 列出的受影响版本为低于 10.6.24、11.0.0 至低于 11.4.15、11.5.0 至低于 11.5.1，以及 12.0.0 至低于 12.0.1。修复版本为 10.6.24、11.4.15、11.5.1 和 12.0.1。Drupal 10 已停止支持，此次属于例外修复。站点应尽快迁移至 Drupal 11.4 或更高版本。无法立即修补时，Drupal 建议临时卸载 JSON:API。Drupal Steward 不能覆盖所有已知路径。

检查相关 HTTP 和应用日志，排查异常访问受限信息的行为，并根据站点访问策略核查可疑请求。CISA 为适用的美国联邦机构列出 12 月 20 日的处置期限。
