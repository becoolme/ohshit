---
title: Trellix 披露 HX Console 三项严重漏洞
tags: [Trellix, 终端安全, 管理控制台]
summary: Trellix 将 HX Console 10.0.5 及更早版本列为受三项严重漏洞影响，涉及未认证命令执行及认证绕过。应限制控制台访问，并通过 Trellix 支持获取适用修复。
splash: 不可信客户端可以访问管理界面的 Trellix HX Console 10.0.5 及更早版本。
wipe: 限制控制台可达范围，通过 Trellix 支持获取适用修复并核验设备完整性。
inTheWildNote: 所引公开资料未证实这三个 CVE 已遭利用。
cves:
- name: 服务端请求伪造导致未认证执行
  description: 能访问控制台的远程客户端可能无需登录即可执行命令。
- name: 认证绕过与受保护资料暴露
  description: 未认证远程客户端可能读取受保护的 HX Console 资料。
- name: 授权绕过及不受限的文件上传
  description: 未认证远程客户端可能绕过授权检查并上传文件。
timeline:
- date: 2026年12月14日
  title: Trellix 公布三项 HX Console 漏洞记录
  body: 三份 CVE 记录均将 HX Console 10.0.5 及更早版本列为受影响。
- date: 2026年12月15日
  title: 爱尔兰 NCSC 发布修补公告
  body: 公告建议优先测试并安装适用的厂商更新，并指向 Trellix 客户支持公告。
checklist:
- title: 识别可达的 HX Console 部署
  hint: 盘点控制台版本，核实公网、用户网或合作伙伴网络能否访问。根据防火墙和管理网络清单将访问限制为获授权管理员，同时安排更新。
- title: 获取并核验厂商更新
  hint: 提供设备版本和配置，通过 Trellix 支持公告 000015975 获取正确更新及指引。该公告需要 Trellix 账户。测试适用更新，安装后核实版本及管理功能。
- title: 调查可疑控制台活动
  hint: 保全管理访问、服务及更新日志。请事件响应人员或 Trellix 支持调查异常控制台访问、命令或安全内容改动。按既有事件响应流程处置可能暴露的凭据及受影响主机。
sources:
- name: Trellix 发布的 CVE-2026-13403 记录
  says: 记录 12 月 14 日披露、受影响的 HX Console 版本及命令执行风险。
- name: Trellix 发布的 CVE-2026-107101 记录
  says: 记录认证绕过、受影响版本及受保护资料暴露风险。
- name: Trellix 发布的 CVE-2026-107105 记录
  says: 记录授权绕过、受影响版本及文件上传风险。
- name: 爱尔兰 NCSC HX Console 公告
  says: 要求优先安装经测试的官方更新以处置三项漏洞，并注明访问厂商支持公告需要登录。
---

Trellix 的 CVE 记录给出 CVSS 4.0 评分，CVE-2026-13403 为 10.0，CVE-2026-107101 和 CVE-2026-107105 各为 9.2。受影响组件是 HX 管理控制台。风险以能够经网络访问受影响控制台为前提，三份记录均列出 HX Console 10.0.5 及更早版本。公开记录未公布已确认的在野利用或受影响数量。

爱尔兰 NCSC 指引客户通过 [Trellix 支持公告 000015975](https://support.trellix.com/s/article/000015975) 获取适用更新。该公告需要登录，已核实的公开公告未列出首个已修复版本或热修复编号。终端管理控制台存在暴露风险，所引资料尚未证实在野利用，因此评为 L3。
