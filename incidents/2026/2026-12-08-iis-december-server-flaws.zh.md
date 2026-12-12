---
title: IIS 十二月漏洞可致未认证 RCE 及机密泄露；NemesIIS 已有利用报告
summary: NemesIIS 可在启用 ASP.NET Framework 的 IIS 上实现认证前 RCE；Searchlight 转述 GreyNoise 已观测到利用。另一漏洞 iis2bleed 可读取 HTTP.sys 内存，可能泄露 web.config 密钥或令主机崩溃。须同时安装十二月 .NET Framework 和 Windows 更新，调查入侵后再轮换暴露机密。
splash: 启用 ASP.NET Framework 的 IIS；使用 HTTP/2 或 HTTP/3 的 HTTP.sys 服务。窃取 web.config 及 RCE 还需额外前提。
wipe: 安装匹配的 .NET Framework 和 Windows 两套更新，重启、调查入侵，再更换暴露密钥及凭据。
inTheWildNote: Searchlight 转述 GreyNoise 记录到 NemesIIS 利用；HTTP.sys 漏洞利用尚未确认。
cves:
- name: NemesIIS ASP.NET 运行时编译代码注入
  description: 未认证请求可将代码注入 ASP.NET Framework 动态编译。研究人员在启用 ASP.NET 的默认 IIS 上展示 RCE，无需自定义 ASP.NET 网站。.NET Core 和 .NET 5+ 不受影响。
- name: iis2bleed HTTP.sys 范围响应越界读取
  description: HTTP/2 或 HTTP/3 范围处理可泄露服务进程内存。web.config 路径需要存在 8.3 短文件名且 runAllManagedModulesForAllRequests 不为 true；RCE 还需显式 machineKey。崩溃及其他缓存文件泄露不要求该密钥。
fixed:
- product: 受支持 Windows 上的 .NET Framework 3.5 及 4.6.2–4.8.1
  status: 同时匹配操作系统及已安装 Framework 分支；完整 Microsoft KB／构建对应表见下方；须重启
- product: 受影响 Windows HTTP.sys，包括 Server Core
  status: 需另装操作系统更新；标准更新及所列热补丁 KB／构建对应表见下方
- product: 启用 ASP.NET Framework 的 Windows Server 2012／2012 R2 IIS
  status: 研究人员确认受影响；这些厂商公告未列修复，应隔离或退役
timeline:
- date: 2026年12月2日
  title: Searchlight 与 OpenAI 向 Microsoft 报告 NemesIIS
  body: 研究人员联合报告运行时编译利用链；12 月 8 日初次披露暂缓完整细节，给防守方修补时间。
- date: 2026年12月8日
  title: Microsoft 分别发布 .NET Framework 和 Windows 修复
  body: NemesIIS 与 iis2bleed 公开。Microsoft 最初均标记为未遭利用；研究人员公开 HTTP.sys 泄露、RCE 前提及崩溃发现。
- date: 2026年12月9日
  title: NemesIIS 技术链及利用报告公开
  body: VulnCheck 发布 PoC 后，Searchlight 公布完整链，转述 GreyNoise 已记录在野利用。CERT-EU 发布 2026-024，建议两套补丁、入侵调查及机密轮换。所引资料未证实 iis2bleed 遭在野利用或受害者人数。
- date: 2026年12月9日
  title: CISA 将 NemesIIS 加入 KEV
  body: CVE-2026-142748 被收录，联邦机构修复期限为 12 月 12 日，并要求取证分诊；这不证明 CVE-2026-145705 已遭利用，也不是受害者数量。
- date: 2026年12月11日
  title: 微软区分新增 IIS 带外修复并要求整机重启
  body: 微软确认 NemesIIS 已遭利用，并在许多攻击中直接观察到 ARTEX；预测该框架将用于独立 IIS 漏洞不等于已观察到归属。指引区分 NemesIIS 与由 12 月 10 日 Windows 带外更新修复的 CVE-2026-105519。仍须安装适用 .NET Framework 更新；带外 Windows 累积包替代 12 月 8 日 Windows 包，不替代 .NET 修复。服务器更新路径不能仅重启 IIS 或回收应用池。
checklist:
- title: 盘点暴露的运行时及 HTTP.sys 服务
  hint: 检查 IIS Windows 功能是否启用 .NET Framework 上的 ASP.NET，包括 Exchange、SharePoint 主机；无需部署自定义 ASP.NET 网站。确认操作系统版本／架构及已安装 Framework 分支，再匹配下方厂商产品行。针对 HTTP.sys 泄露，在源站检查 HTTP/2、HTTP/3、每个站点／应用的 web.config 及 configSource 文件、dir /x 显示的 8.3 名称、runAllManagedModulesForAllRequests 及显式 machineKey。CDN 协议测试只检查 CDN，不代表源站。ASP.NET Core 不在 NemesIIS 及 machineKey 路径范围内，但不能据此排除其他 HTTP.sys 内存／崩溃风险。 适用时还须安装 CVE-2026-105519 的独立 12 月 10 日带外修复，十九行 Windows／Visual Studio 对应见关联事件；此处 12 月 8 日阈值不能证明已防护该后续漏洞。
- title: 同时安装适用的两套补丁并重启
  hint: 使用两份 Microsoft CVE 公告及下方完整十二月 CVRF KB／构建对应表。同时按 Windows 和已安装 Framework 分支选择 .NET Framework 更新，再安装 Windows HTTP.sys 更新；一套不能修复另一漏洞。遵循第三方应用更新要求，重启受影响系统。按适用厂商行核对已安装 KB 及实际运行时／操作系统构建，包括是否符合热补丁条件，不要使用一个通用版本阈值。对无修复的受影响停止支持系统应隔离或退役。
- title: 等待补丁期间仅使用临时控制
  hint: 针对 NemesIIS，按 Azure Front Door 或 Application Gateway／Containers 及 CRS／DRS 版本，应用所引 Microsoft 自定义 WAF 规则；JSON 部署使用原始定义，门户使用 JSON 解码后的匹配值。验证阻断及源站覆盖；已知模式规则可能漏过变种。无需 ASP.NET Framework 时可移除该 IIS 组件。针对 iis2bleed，先记录当前注册表值，再将 HKLM\SYSTEM\CurrentControlSet\Services\HTTP\Parameters 下 DWORD EnableHttp2Tls、EnableHttp2Cleartext、EnableHttp3 均设为 0 并重启。这影响全机，强制 HTTP/1.1 并中断 gRPC；核实源站回退为 1.1。修补后仅恢复此前记录的设置并重启。只拦截 ~ 或移除 8.3 名称仅关闭短名路径，越界读取／崩溃仍存在。
- title: 先保留日志并调查，再依赖密钥轮换
  hint: NemesIIS 排查线索包括异常长 URL、/.../、反斜杠加两个点再加反斜杠的序列、(X(A))、编码 Unicode 引号 %E2%80%9C／%E2%80%9D 及 %E2%80%A8 等换行符；检查 IIS／HTTP.sys 日志和 EDR 中 w3wp.exe 的意外子进程、新文件及 Webshell。iis2bleed 应将 WEB~1.CON 等 8.3 名称的 404 与同一客户端后续 206 关联；畸形 multipart Content-Range 以 N-(N-2) 结束也是线索。这些是研究排查模式，不是经过验证的通用 IoC：单一命中不能证明失陷，未命中也不能排除。保留证据，可疑执行升级至事件响应。
- title: 关闭泄露路径后再轮换密钥和其他机密
  hint: 修补或关闭泄露路径后，调查并更换显式 ASP.NET machine key、连接串密码，以及 web.config／configSource 中或应用池身份可读取的其他机密。修补后被盗密钥仍可使用；未关闭泄露就轮换可能再次泄露新密钥。先备份并确认应用影响：旧 ViewState／表单认证票据会失效，旧密钥加密资料可能无法读取。单服务器可评估受支持的自动生成密钥；Web 场须在所有节点使用同一新密钥。遵循应用厂商流程并复查功能；仅轮换不会清除已有 Webshell。 移除显式密钥不能证明注册表中既有自动生成密钥已被替换，应按微软支持的流程核实有效替换。
- title: 仅在修补期间按运行时范围应用 .NET 配置防护
  hint: 微软 12 月 11 日指引要求限制访问，并分别应用两个 CVE 的 WAF 规则。NemesIIS 的 .NET Framework4.x 应用中，测试关闭所有已启用的 Switch.System.IO.UseLegacyPathHandling：包括 runtime AppContextSwitchOverrides、appSettings 的 AppContext.SetSwitch:Switch.System.IO.UseLegacyPathHandling、HKLM\SOFTWARE\Microsoft\.NETFramework\AppContext 及启动代码 AppContext.SetSwitch。若 httpRuntime targetFramework 缺失或 ≤4.6.1，应使用已安装且支持的 ≥4.6.2 目标或显式 false 开关；compilation targetFramework 不足以关闭它，Server2016／2019 也不能使用 4.8.1。Framework2.0–3.5 无法关闭旧路径处理。所有适用应用（包括站点根）中，关闭已设为 true 的 compilation urlLinePragmas 及 Page／Control／Master LinePragmas，默认值原为 false。这些设置仅针对 NemesIIS，可能改变应用行为，不能替代修补及重启。保留 Defender 云保护／EDR 阻止模式，核查两个框架路径及 tempDirectory 覆盖并移除 ASP.NET 编译目录的杀毒排除。Exchange 应安装适用更新、保持 AMSI 集成，并核实 HttpRequestFilteringModule 仍存在。SharePoint 应安装适用更新并完成产品配置向导；逐个 Web 应用核查 AMSI，对旧版可配置构建启用 Antimalware Scanning 功能。自 2025 年 9 月公共更新起集成为强制要求。Defender Antivirus 应以活动模式作为 AMSI 提供方。
sources:
- name: Searchlight 初次 NemesIIS 披露
  says: 12 月 8 日披露：启用 ASP.NET 的默认 IIS 无需自定义应用即可被利用，影响 Server 2012–2025，12 月 2 日联合报告并暂缓技术细节。
- name: Searchlight 完整 NemesIIS 研究
  says: 12 月 9 日技术链、已有 Windows ASPX 利用组件、公开 PoC，以及 Searchlight 转述 GreyNoise 的利用记录。未将仅给出 UTC 时钟的记录推定到某个日期。
- name: Microsoft CVE-2026-142748 公告 API
  says: 关键 9.8 代码注入、运行时编译前提、重启要求及 .NET Core／.NET 5+ 排除项。12 月 8 日初始元数据标记未利用，后续研究报告不同。
- name: 发现者的 iis2bleed 原始研究
  says: 12 月 8 日 HTTP.sys 越界读取原始发现、缓存 web.config／显式密钥 RCE 前提、其他文件泄露及崩溃，完整临时措施、轮换、检测及 KB／构建表。实验展示不能证明在野攻击。
- name: Microsoft CVE-2026-145705 公告 API
  says: 重要 7.5 堆内存泄露，初始标记未利用。需要独立的 Windows 更新，不能用 .NET Framework 更新替代。
- name: Microsoft Azure WAF 及升级指引
  says: 12 月 8 日更新／重启指引，按 Azure 服务及 CRS／DRS 代际区分辅助自定义规则；WAF 不能替代修补。
- name: CERT-EU 公告 2026-024
  says: 12 月 9 日公开公告交叉说明两项不同漏洞，转述后续 NemesIIS 利用，区分前提并要求修补、调查和修补后轮换。网页阅读工具失败后通过普通公开 HTTP 读取。
- name: Microsoft 2026 年十二月 CVRF 产品／更新清单
  says: 仅阅读 CVRF，提供下方所有产品映射、标准／热补丁 KB 及修复构建；未执行利用或修改生产系统。
- name: CISA 12 月 9 日 NemesIIS KEV 条目
  says: NemesIIS 于 12 月 9 日收录，12 月 12 日到期，要求取证分诊；未确认 HTTP.sys 利用。
- name: 微软 12 月 11 日利用及响应指引
  says: 区分两个已遭利用 CVE、两类适用更新、整机重启及失陷后密钥／持久化处置。
---

这是 Microsoft 十二月八日发布批次中的两项不同平台漏洞，本文按 CERT-EU 2026-024 公告合并记录。**NemesIIS** 是 IIS 与 .NET Framework 上 ASP.NET 的认证前代码执行链，可使用 Windows 已有 ASPX 文件，因此没有自定义 ASP.NET 应用并不能排除风险。仍需启用 ASP.NET，不代表每台 Windows 都暴露。**ASP.NET Core 和 .NET 5+ 不在该漏洞范围内。**

**iis2bleed** 是另一项 HTTP.sys 越界读取。HTTP/2 或 HTTP/3 范围处理可泄露服务进程缓存资料或使主机崩溃。已展示的 web.config 路径需要该文件有 8.3 短名，且站点没有将每个请求交由 ASP.NET 处理；要进一步得到已展示的 ViewState RCE，还需显式 machineKey。自动生成密钥不在 web.config 中。拦截短名路径不能修复其他文件泄露或崩溃；HTTP.sys 上 IIS 之外的服务也可能受影响。

Searchlight 转述 GreyNoise 已记录 **NemesIIS 在野利用**，且主流服务器平台已有公开利用能力，因此评为 L4。Microsoft 在 12 月 8 日初始元数据中将两项均标为未遭利用。这一有日期的早期标记不能否定后续报告，也不能据此将 iis2bleed 认定为已遭在野利用；本文未确定受害者总数。Searchlight 的 UTC 时钟未另行注明日历日期，因此不推定具体攻击时刻。

NemesIIS 的 Microsoft .NET Framework 更新覆盖受支持 Windows 10／11 及 Server 2016–2025；研究人员还确认 Server 2012／2012 R2 受影响，但这些公告未列修复。iis2bleed 的厂商行覆盖 Windows 10 1809／21H2／22H2、Windows 11 24H2／25H2／26H1／26H2 和 Server 2019／2022／2025，包括 Core。第二项未列 Server 2016 或 Windows 11 23H2；研究人员未独立排除未经检查版本。

安装适用的**两套更新**。下表完整列出 Microsoft 十二月 CVRF 中 当前 12 行 .NET 更新映射及 13 行 Windows 标准／热补丁映射。仍须在所引公告核实产品／架构适用条件及应用专属要求。运行时与操作系统构建编号不能共用一个版本检查器；HTTP.sys 所需操作系统构建已满足，不代表匹配的 .NET 更新也已安装。

### CVE-2026-142748

| Microsoft product mapping | Update | Fixed build(s) |
| --- | --- | --- |
| Microsoft .NET Framework 3.5 on Windows 11 version 26H1 | KB5138063 | 2.0.50727.9192 |
| Microsoft .NET Framework 3.5 AND 4.6.2/4.7/4.7.1/4.7.2 on Windows 10 version 1607; Microsoft .NET Framework 3.5 AND 4.6.2/4.7/4.7.1/4.7.2 on Windows Server 2016 | KB5134786 | 2.0.50727.8990 AND 4.7.4152.0 |
| Microsoft .NET Framework 3.5 AND 4.6.2/4.7/4.7.1/4.7.2 on Windows Server 2019; Microsoft .NET Framework 3.5 AND 4.7.2 on Windows 10 version 1809 | KB5137290 | 2.0.50727.9077 AND 4.7.4152.0 |
| Microsoft .NET Framework 3.5 AND 4.8 on Windows 10 version 1809; Microsoft .NET Framework 3.5 AND 4.8 on Windows Server 2019 | KB5137289 | 2.0.50727.9077 AND 4.8.4813.0 |
| Microsoft .NET Framework 3.5 AND 4.8 on Windows 10 version 21H2; Microsoft .NET Framework 3.5 AND 4.8 on Windows 10 version 22H2 | KB5137288 | 2.0.50727.9192 AND 4.8.4813.0 |
| Microsoft .NET Framework 3.5 AND 4.8 on Windows Server 2022 | KB5137287 | 2.0.50727.9192 AND 4.8.4813.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 10 version 21H2; Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 10 version 22H2 | KB5137285 | 2.0.50727.9192 AND 4.8.9366.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 11 version 24H2; Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 11 version 25H2; Microsoft .NET Framework 3.5 AND 4.8.1 on Windows Server 2025 | KB5137282 | 2.0.50727.9192 AND 4.8.9366.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 11 version 26H2 | KB5137299 | 2.0.50727.9192 AND 4.8.10011.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows Server 2022 | KB5137284 | 2.0.50727.9192 AND 4.8.9366.0 |
| Microsoft .NET Framework 4.8 on Windows 10 version 1607; Microsoft .NET Framework 4.8 on Windows Server 2016 | KB5137295 | 4.8.4813.0 |
| Microsoft .NET Framework 4.8.1 on Windows 11 version 26H1 | KB5137297 | 4.8.9366.0 |

### CVE-2026-145705

| Microsoft product mapping | Update | Fixed build(s) |
| --- | --- | --- |
| Windows 10 Version 1809 for 32-bit Systems; Windows 10 Version 1809 for x64-based Systems; Windows Server 2019; Windows Server 2019 (Server Core installation) | KB5134640 | 10.0.17763.9623 |
| Windows 10 Version 21H2 for 32-bit Systems; Windows 10 Version 21H2 for ARM64-based Systems; Windows 10 Version 21H2 for x64-based Systems | KB5134642 | 10.0.19044.7940 |
| Windows 10 Version 22H2 for 32-bit Systems; Windows 10 Version 22H2 for ARM64-based Systems; Windows 10 Version 22H2 for x64-based Systems | KB5134642 | 10.0.19045.7940 |
| Windows Server 2022; Windows Server 2022 (Server Core installation) | KB5133464 | 10.0.20348.6016 |
| Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems | KB5135566 | 10.0.26100.10248 |
| Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems | KB5135659 (热补丁) | 10.0.26100.10185 |
| Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems | KB5135566 | 10.0.26200.10248 |
| Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems | KB5135659 (热补丁) | 10.0.26200.10185 |
| Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems | KB5135566 | 10.0.26300.10248 |
| Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems | KB5135659 (热补丁) | 10.0.26300.10185 |
| Windows Server 2025; Windows Server 2025 (Server Core installation) | KB5134635 | 10.0.26100.34029 |
| Windows Server 2025; Windows Server 2025 (Server Core installation) | KB5134633 (热补丁) | 10.0.26100.33917 |
| Windows 11 Version 26H1 for ARM64-based Systems; Windows 11 version 26H1 for x64-based Systems | KB5135564 | 10.0.28000.3779 |

另一项 [Exchange OWA 零日漏洞](/zh/incidents/exchange-owa-zero-day/)仍需其独立缓解；这些平台更新不代表 CVE-2026-145693 已得到永久修复。

**12 月 9–11 日复查：** CISA 于 12 月 9 日收录 CVE-2026-142748，联邦机构期限为 **12 月 12 日**，并要求取证分诊；这不确认独立 HTTP.sys 漏洞已遭利用。微软 12 月 11 日指引另区分 [CVE-2026-105519 及其 12 月 10 日 IIS 带外更新](/zh/incidents/iis-forms-auth-bypass/)。上方原始 12 月 8 日修复对其各自漏洞仍有效，但不能单独排除后续 IIS 风险。应安装适用 .NET Framework 更新及 Windows 带外累积包；后者包含 12 月 8 日 Windows 修复，不包含独立 .NET 包。应按整机重启指引处理，而非仅重启 IIS 或回收应用池，并在确认恢复前调查暴露机密及持久化。

微软还在许多 NemesIIS 攻击中直接观察到智能体攻击框架 ARTEX。其后用于 CVE-2026-105519 属于预测，不是已确认的框架归属。已观察到的入侵后活动包括搜索应用机密及尝试导出私钥；应关联编译、子进程与请求证据，不能仅凭框架标记认定失陷。

微软于 12 月 9 日修订 NemesIIS 更新清单，移除错误列出的行。当前 CVRF 有十二行 .NET 对应，本文删除此前 Windows11 23H2／KB5137286 行。移除不代表独立确认未列出的配置安全，应按实际主机核对当前公告及生命周期指引。
