---
title: IIS Forms 认证绕过已遭利用，微软发布带外修复
summary: 微软确认 CVE-2026-105519 已遭利用，发布 IIS 带外补丁。暴露需同时使用 ASP.NET Forms 认证及受保护端点的配置访问限制。应安装适用 Windows／.NET 更新并重启；12 月 11 日另补充 Visual Studio 修复。App Service Windows 应用及槽位须重启，自定义镜像须重建。
splash: 采用 ASP.NET Forms 认证及配置型受保护端点限制的 IIS 应用，以及公告所列适用 Windows／VS 产品。
wipe: 安装适用 IIS 带外及 .NET 安全更新，完成重启要求，调查失陷并替换暴露的 machineKey。
inTheWildNote: 微软确认在野利用；CISA 于 12 月 10 日收录。
cves:
- name: IIS 路径等价解析导致授权绕过
  description: 特制网络请求在特定 Forms 认证设置下绕过应用限制，最严重可导致远程代码执行。
fixed:
- status: KB5143581；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143582；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143583；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143583；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143579；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143587；热补丁；核对适用资格及具体包说明
- status: KB5143579；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143587；热补丁；核对适用资格及具体包说明
- status: KB5143578；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143579；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143587；热补丁；核对适用资格及具体包说明
- status: KB5143584；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143580；适用厂商安全更新；遵循包说明及重启指引
- status: KB5143588；热补丁；核对适用资格及具体包说明
- status: 适用厂商安全更新；遵循包说明及重启指引
- status: 适用厂商安全更新；遵循包说明及重启指引
- status: 适用厂商安全更新；遵循包说明及重启指引
- status: 适用厂商安全更新；遵循包说明及重启指引
- status: 适用厂商安全更新；遵循包说明及重启指引
timeline:
- date: 2026年12月10日 16:00 UTC
  title: 微软公布独立 IIS 漏洞及带外更新
  body: MSRC 报告公开披露及利用，发布时刻为 UTC−08:00 的 08:00。累积 Windows 带外更新替代 12 月 8 日 Windows 更新，不替代独立 .NET Framework 修复。
- date: 2026年12月10日
  title: CISA 将漏洞加入 KEV
  body: 联邦机构修复期限为 12 月 13 日，并要求取证分诊；期限不是失陷日期或受害者数量。
- date: 2026年12月11日
  title: 微软补充五个 Visual Studio 发布分支
  body: 修订列出 VS2017 15.9、VS2019 16.11、VS2022 17.14 及 VS2026 18.11／18.13，修复构建见表格。
- date: 2026年12月11日
  title: App Service 报告 Windows 平台修补完成
  body: 内置平台工作节点已修补；可能保留旧已加载组件的应用及受影响槽位应重启。自定义 Windows 容器仍须修补镜像、重建、测试及重新部署。
checklist:
- title: 清点影响前提并安装两类适用更新
  hint: 核对实际 Windows／构建、IIS 应用认证及有效的配置型端点授权，并清点 Visual Studio 产品。按下方 CVE／CVRF 对应关系核对架构、标准及热补丁适用性，不存在通用版本检查器。核对生命周期及 ESU 资格；无适用更新的停止支持配置应隔离或迁移。安装 12 月 10 日 IIS 带外 Windows 更新及最新适用 .NET Framework 安全更新，包括相关的 12 月 8 日 NemesIIS 修复。带外累积包包含 12 月 8 日 Windows 修复，不替代独立 .NET 更新。按微软要求重启服务器，仅重启 IIS 或回收应用池不够；用更新管理工具核验包及构建。
- title: 分别重启托管应用及修补自定义镜像
  hint: 内置 Azure App Service for Windows 的 OS 补丁由微软管理：逐个打开 Azure 门户应用 > Overview > Restart，确认后核验健康；受影响部署槽位也应处理，并安排短暂停机。Azure CLI 可用 az webapp restart，指定 --resource-group、--name，槽位另加 --slot。平台修补不会更新自定义 Windows 容器镜像内部组件，须应用镜像更新、重建、测试及重新部署。
- title: 调查主机与请求遥测
  hint: 保全 IIS／WAF／SIEM、EDR 及配置证据。微软提示检查 cookieless 路径标记 (X(、遍历 /..? 或 %2e%2e、WebResource.axd、意外访问受保护页面、错误及崩溃；并检查 w3wp.exe 子进程、vbc.exe 编译、App_Web_*.dll 加载及 Webshell，以排查相关 .NET 利用。微软称该 IIS 请求路径利用可能不留下磁盘证据，因此请求日志尤为关键。Defender AV 列出 Exploit:Win32/IISMemLeak.BT 及 Exploit:Script/IISLeak.A；完整告警及查询见所引 Defender 原文。这些是行为排查线索，不是确定的活动指标集，单一命中不能证明失陷。
- title: 替换暴露的 machineKey 并恢复失陷主机
  hint: classic ASP.NET／.NET Framework 疑似遭利用时，应将其 machineKey 视为已暴露并替换。核查有效 system.web/machineKey，包括继承配置及其他暴露凭据。按微软支持的密钥生成／替换指引处理；固定密钥应生成新的验证及解密值，并在 Web 场一致部署。仅移除显式密钥不能证明注册表中的自动生成密钥已轮换。应规划认证／会话失效及受保护数据兼容与恢复。先修补关闭泄露途径，再替换暴露机密、调查并清除持久化；补丁或密钥轮换单独均不能移除攻击者访问。
- title: 仅将新版 WAF 指引作为临时防护层
  hint: 启用托管规则 930100、930110，并按实际 Front Door、Application Gateway 或 Gateway for Containers 服务应用微软 CVE-2026-105519 自定义 RequestUri 规则，使用原文所述 UrlDecode、Lowercase 转换。采用链接中的对应服务配置，不要认为此前 NemesIIS 规则自动覆盖本漏洞。已知及未来变种可能绕过 WAF；包括 Front Door 后方在内的全部受影响服务器仍须更新及核验重启。
sources:
- name: MSRC 原始 CVE 及 12 月 11 日修订
  says: 确认利用、CVSS3.1 8.1、Forms 认证／配置前提、重启要求、12 月 10 日发布及新增五个 Visual Studio 分支。
- name: 微软原始带外更新客户指引
  says: 适用 Windows／.NET 更新、必要重启、标准／热补丁 KB 系列、WAF 限制及失陷后的 machineKey 处理。
- name: 微软 12 月 CVRF 完整修复对应表
  says: 本 CVE 十九行厂商修复：十四行 Windows 标准／热补丁产品构建对应及五个 Visual Studio 分支。
- name: 微软 Azure WAF 规则指引
  says: 托管 930100／930110 及使用 UrlDecode／Lowercase 的服务特定自定义规则；仅部分防护，不替代补丁。
- name: Azure App Service 原始 Windows 服务更新
  says: 12 月 11 日平台修补完成；应用／槽位重启及自定义 Windows 容器镜像责任。
- name: 微软原始利用及 Defender 响应指引
  says: 区分 IIS 与 .NET 漏洞；整机重启、请求／主机行为排查、密钥替换限制及完整检测／查询清单。
- name: CISA KEV 目录
  says: 12 月 10 日收录，12 月 13 日到期，要求取证分诊；无受害者数量。
---

微软确认，12 月 10 日披露的独立 IIS 路径等价解析漏洞 **CVE-2026-105519** 已遭利用。**8.1** 评分包含较高攻击复杂度：应用必须同时采用 **ASP.NET Forms 认证及受保护端点的配置型访问限制**，并非所有 IIS 部署均暴露。依配置不同，绕过可泄露资料或访问受保护功能、导致进程崩溃或代码执行；尚无受害者数量。

它与 [NemesIIS 及 12 月 8 日 HTTP.sys 公告批次](/zh/incidents/iis-december-server-flaws/) 不同，还须安装独立适用的 .NET Framework 修复。12 月 10 日 Windows 带外累积包包含此前 Windows 修复，但此前的 .NET 补丁本身不能修复本 IIS 漏洞。表格保留全部十九行 CVRF 产品／构建对应，包括热补丁备选方案及 12 月 11 日新增五个 Visual Studio 分支；列出 IDE 不代表所有开发安装均可被远程利用。

云平台修补不等于应用已重启或自定义镜像已修补。同样，已修补服务器仍可能残留 Webshell 或已暴露的 machineKey。宣告恢复前应完成失陷评估及密钥替换。
