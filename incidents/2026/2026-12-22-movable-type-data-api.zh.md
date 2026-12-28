---
title: Movable Type RCE 与 Data API 漏洞均已遭攻击
tags:
- Movable Type
- Six Apart
- PowerCMS
- Data API
- 在野利用
summary: Six Apart 确认 CVE-2026-139968 RCE 和 CVE-2026-144980 遭利用。Movable Type 应升级至 9.3.3、9.0.13、8.8.9 或对应 Premium 修复版；其云版已修复。PowerCMS 确认三个相关漏洞，不受该 RCE 影响，尚未公布修复版。
splash: 未修复的 Movable Type／Premium（含 Advanced、AMI、EOL）及受影响 PowerCMS；MT RCE／Data API 无需登录，PowerCMS SQL 需登录。
wipe: 升级 Movable Type／Premium，暂缓时限制两个 CGI 入口。PowerCMS 应限制管理后台，并禁用或限制 Data API。
inTheWildNote: Six Apart 确认 CVE-2026-139968 和 CVE-2026-144980 遭利用，另两个尚未确认。
cves:
- name: 列表框架代码执行
  description: 远程未认证攻击者可在 Movable Type 执行任意 Perl 代码（JVN CVSS 3.0：9.8）。PowerCMS 明确不受此 RCE 影响。
- name: Data API 信息泄露
  description: 远程未认证攻击者可读取 Movable Type 隐藏信息（JVN CVSS 3.0：7.5）；PowerCMS 也确认 Data API 受影响。
- name: 密码重置邮件内容篡改
  description: 远程未认证攻击者可篡改 Movable Type 密码重置邮件内容（JVN CVSS 3.0：5.3）；PowerCMS 也确认 Data API 受影响。
- name: 内容字段列表 SQL 注入
  description: 远程未认证攻击者可在 Movable Type 执行任意 SQL（JVN CVSS 3.0：7.3）；PowerCMS 对应管理后台问题需登录。
fixed:
- product: Movable Type 9.3.x
- product: Movable Type 9.0.x
- product: Movable Type 8.8.x
- product: Movable Type Premium 9.3.x
- product: Movable Type Premium 9.0.x
- product: Movable Type Premium 2.x
- product: PowerCMS 7.2／6.84／5.44 及更早版本（含 EOL）
  status: 厂商计划后续发布修复版；尚无日期
- product: PowerCMS Cloud
  status: 计划暂停 Data API；未宣布完成或恢复
timeline:
- date: 2026年12月22日
  title: Six Apart 发布修复，并确认观察到针对信息泄露漏洞的攻击
  body: JPCERT/CC 发布警报。Six Apart 修补云版，包括已禁用自动更新的实例，并表示已联系疑似遭攻击的客户。
- date: 2026年12月23日
  title: CISA 将已利用漏洞加入 KEV
  body: CISA 列入 CVE-2026-144980，目录到期日为 12 月 26 日。此目录条目未标记取证分诊，但不能据此认定部署干净。
- date: 2026年12月24日
  title: 厂商也确认列表框架 RCE 遭攻击
  body: Six Apart 补充确认 CVE-2026-139968 遭利用。修复仍为 12 月 22 日的版本；公告未确认另外两个漏洞遭攻击。
- date: 2026年12月24日
  title: PowerCMS 确认三个相关漏洞及临时控制
  body: Alfasado 排除 CVE-2026-139968 RCE，确认另三个 CVE，计划后续修复及暂停云版 Data API；未给出修复时间，也未宣布暂停完成。
- date: 2026年12月28日
  title: CISA 将另一个已遭利用的 RCE 加入 KEV
  body: CVE-2026-139968 的目录期限为 12 月 31 日，并标记取证分诊。这不同于 12 月 23 日加入、期限为 12 月 26 日且未标记分诊的 CVE-2026-144980；修复版本未变。
checklist:
- title: 安装 Movable Type 或 Premium 对应修复版
  hint: 按取证分诊要求响应时，尽可能在变更前保全证据。从部署清单确认已安装的产品和版本分支。先备份数据库。Six Apart 强烈建议软件版安装到独立目录，避免覆盖现有安装。现有 AMI 实例按厂商升级手册操作。停止支持的系统应迁移至已修复版本，迁移前先隔离。
- title: 等待升级期间限制访问
  hint: 在管理设置中禁用 Data API，并在服务器或网络边界限制访问 mt.cgi 和 mt-data-api.cgi。即使禁用 Data API，已通过身份验证的系统管理员仍能访问。确认非受信网络无法访问，并尽快安装修复。
- title: 检查日志并调查异常访问
  hint: 软件版和 AMI 用户应保全 Web 与应用日志，排查对厂商要求限制的两个入口 mt-data-api.cgi、mt.cgi 的可疑请求，并关联应用活动及异常进程、文件、账户或暴露凭据等主机证据；不能假定仅禁用 Data API 就能遏制 RCE。单条请求不足以证明入侵。托管云客户应查阅 Six Apart 通知，并通过平时使用的支持渠道核实。
- title: 核实 KEV 处置并保存调查证据
  hint: CISA 列出 CVE-2026-144980（12 月 23 日加入，目录期限 12 月 26 日，未标记取证分诊）和 CVE-2026-139968 RCE（12 月 28 日加入，目录期限 12 月 31 日，标记取证分诊）。适用的联邦机构应遵循链接中的 BOD 26-04，按风险和暴露情况判断义务。分诊时确定系统范围，尽可能在变更前保全易失及相关持久证据，再修补并稳定系统、遏制、分析和升级响应。各步骤目标时段为建议。这两个目录日期都不是所有读者的统一期限；Data API 条目未标记分诊也不代表系统干净。
- title: 对 PowerCMS 应用其专属临时措施
  hint: PowerCMS 7.2、6.84、5.44 及更早版本（含 EOL）应使用 IP 限制或 HTTP 认证，仅允许可信来源访问管理后台。Data API 必须继续使用时，对 mt-data-api.cgi 同样限制；修复前应考虑禁用。CGI／FastCGI 应删除 API 脚本或移除执行权限，确保不再运行；DataAPIScript 改名时应处理改名后的文件。PSGI 应在 mt-config.cgi 添加 RestrictedPSGIApp data_api，保留已有应用限制，然后重启 PSGI 应用服务器。PowerCMS Cloud 计划全部环境暂停 API，可能影响集成，应核实实际厂商通知及恢复。Movable Type 版本号不是 PowerCMS 修复版，本文未独立确认 PowerCMS 遭利用。
sources:
- name: Six Apart 日文安全更新
  says: 12 月 24 日补充后确认两个漏洞遭利用，并列出六个修复版本、旧版范围、缓解措施及云版／AMI 处置。
- name: JPCERT/CC 12 月 22 日警报
  says: 转述 Six Apart 的在野利用发现，并说明禁用 Data API 后系统管理员仍可访问。
- name: JVN 协调披露公告
  says: 列出 Movable Type 的四个 CVE、未认证影响、CVSS 评分及 Movable Type／Premium 修复版本。
- name: CISA 原始已知在野利用漏洞目录
  says: CVE-2026-144980 于 12 月 23 日加入，目录期限 12 月 26 日，未标记分诊；CVE-2026-139968 于 12 月 28 日加入，期限 12 月 31 日，标记分诊。二者均遭利用，RCE 条目不涵盖 PowerCMS。
- name: CISA BOD 26-04 实施指引
  says: 机构分诊指引包括界定范围、可行时先取证再变更、打补丁、遏制、分析及升级响应；步骤目标时间是建议，并非单独的强制期限。
- name: Alfasado 12 月 24 日 PowerCMS 影响及缓解公告
  says: 列出 PowerCMS 范围、RCE 排除、SQL 需认证的前提、CGI／FastCGI／PSGI 措施、待发布修复及云端 API 暂停计划；未独立确认针对 PowerCMS 的攻击。
---

Six Apart 表示已观察到 **CVE-2026-144980** 遭攻击者利用。该漏洞可能使未经身份验证的攻击者通过 Data API 读取隐藏信息。厂商尚未公布受影响的安装数量或攻击者取走了哪些信息。JVN 还列出同批另外三个无需身份验证即可触发的漏洞，其中包括一个 Perl 代码执行漏洞。更新涵盖全部四个漏洞。

受影响的软件版分支分别截至 **9.3.2**、**9.0.12** 和 **8.8.8**，Premium 分支分别截至 **9.3.2**、**9.0.12** 和 **2.20**，包括 Advanced 版本。Six Apart 还指出，Movable Type 5.1 起的部分停止支持分支，以及较早的 Premium 1.x 和 2.x 版本也受影响。厂商表示已在 12 月 22 日的云版维护中应用修复，包括已关闭自动更新的环境。厂商表示新镜像准备就绪后会发布至 AWS Marketplace。既有实例应按厂商的 [AMI 升级手册](https://www.movabletype.jp/documentation/mt9/installation/aws/update/)操作。Six Apart 表示，独立的 MovableType.net SaaS 产品不受影响。

这批漏洞与 12 月 1 日的[安装向导漏洞](/zh/incidents/movable-type-install-wizard/)属于不同批次。删除向导用于处置此前漏洞。12 月 22 日的更新与缓解措施针对新的 Data API 和列表框架漏洞。

**12 月 24 日更新：** Six Apart 进一步确认列表框架 Perl 代码执行漏洞 **CVE-2026-139968** 已遭攻击。同一批版本修复全部四个漏洞；公告仍未确认 CVE-2026-150519 和 CVE-2026-154040 遭利用，未给出受害者总数或资料获取范围。

**PowerCMS：** Alfasado 确认 CVE-2026-154040、CVE-2026-144980 和 CVE-2026-150519 影响其产品，但排除该 RCE。其 SQL 问题要求登录管理后台，Data API 问题有各自的影响面。修复计划在后续版本提供，尚无日期；云端 API 暂停也是计划，不能视为已经完成。不能套用 Six Apart 的修复版本号或利用确认。

12 月 28 日，CISA 将 **CVE-2026-139968** 单独加入 KEV，目录期限为 12 月 31 日，并标记取证分诊。应与 Data API 条目的 12 月 23 日收录、12 月 26 日期限及未标记分诊区分。既有修复版本，以及厂商确认这两个漏洞遭利用的结论均未变。适用时遵循链接中的联邦指引；打补丁或未标记分诊不能证明系统干净。此次 RCE 收录不延伸至被厂商排除在该漏洞之外的 PowerCMS。
