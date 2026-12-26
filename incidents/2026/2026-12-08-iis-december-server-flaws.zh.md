---
title: 荷兰 NCSC 报告 NemesIIS 蠕虫活动，CISA 将 iis2bleed 纳入 KEV
summary: NemesIIS 可导致 ASP.NET Framework 未认证远程代码执行。荷兰 NCSC 报告蠕虫，JPCERT/CC 确认日本出现入侵。Unit 42 在 Exchange 观察到 Sorry 勒索软件，Huntress 统计至少 3,395 台服务器受影响。CISA 将独立的 iis2bleed 纳入 KEV，该漏洞可导致 HTTP.sys 内存泄露或崩溃。须修补重启、排查持久化、轮换机密、恢复云身份并吊销会话。
splash: 启用 ASP.NET Framework 的 IIS；使用 HTTP/2 或 HTTP/3 的 HTTP.sys 服务。窃取 web.config 及 RCE 还需额外前提。
wipe: 安装匹配的 .NET Framework 和 Windows 两套更新，重启、调查入侵，再更换暴露密钥及凭据。
inTheWildNote: CISA 和微软均确认两项漏洞遭利用；HTTP.sys API 仍存在不一致的 No 标志。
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
- date: 2026年12月9日 09:22 UTC
  title: Acronis 标明自身最早识别到的恶意活动
  body: 12 月 10 日第二版更正活动起点，报告后续植入、机密窃取及不含常见测试标记的第二波；这是该公司遥测边界，不是全球攻击起点。
- date: 2026年12月10日
  title: Acronis 扩充恢复及持久化指引
  body: 第二版基于截至 12 月 10 日 10:00 UTC 的遥测，描述密码窃取器、借签名 Zoom／DLL 侧加载且由五分钟看门狗重装的植入物、云身份凭据请求及备份恢复后的密钥处置。
- date: 2026年12月11日
  title: 微软区分新增 IIS 带外修复并要求整机重启
  body: 微软确认 NemesIIS 已遭利用，并在许多攻击中直接观察到 ARTEX；预测该框架将用于独立 IIS 漏洞不等于已观察到归属。指引区分 NemesIIS 与由 12 月 10 日 Windows 带外更新修复的 CVE-2026-105519。仍须安装适用 .NET Framework 更新；带外 Windows 累积包替代 12 月 8 日 Windows 包，不替代 .NET 修复。服务器更新路径不能仅重启 IIS 或回收应用池。
- date: 2026年12月11日
  title: Health-ISAC 转述 iis2bleed 在野利用的会员报告
  body: 公开告警称收到 CVE-2026-145705 利用报告，但未提供该个案的技术证据。当时微软仍标记未遭利用，CISA KEV 尚未收录该编号。
- date: 2026年12月11日 22:31 UTC
  title: Huntress 报告扩大后的有限遥测范围及持续访问风险
  body: 最新更新称至少 3,374 台服务器、约 3,051 家组织及 1,591 家合作伙伴涉及，近三分之一出现初始利用以外的活动。这是 Huntress 观察，不是全球受害者总数，也不能与其他厂商数字相加。初稿将观察起点列为 9 日，后续回溯改称 8 日。
- date: 2026年12月12日
  title: 研究者报告 Sorry 勒索加密及修订后的遥测范围
  body: Unit 42 将其 Exchange 活动关联到 CVE-2026-142748；加载器与加密器驻留内存，通过 w3wp.exe 与 MSBuild.exe 执行。扩展名及勒索信与 Sorry 家族相符；Unit 42 未观察到本次活动横向移动或数据外传，不代表其他攻击均无此行为。另一次 Mallox 尝试被端点防护阻断。Huntress 另报告停止支持的 Server 2012 R2 主机重新上线后遭勒索攻击；截至 13:33 UTC，其遥测至少 3,395 台服务器、约 3,066 家组织、1,584 家合作伙伴涉及，非全球总计。
- date: 2026年12月12日
  title: 不同攻击者记录补充无文件加载器及更深层凭据恢复风险
  body: SOCRadar 的全球报告及首份报告的 12 月 12 日更新区分两次行动。规模数字来自攻击者记录，并非独立确认的受害总量。全球报告补充 IIS 内存加载器，仅扫描文件及打补丁不能证明已清除。
- date: 2026年12月13日
  title: 微软补充 Application Gateway 门户正则修正
  body: 微软在 WAF 公告回复中修正第一个门户正则，正文示例尚待更新。应用该修正并保留其余规则结构，验证实际阻断；这一临时措施不能替代修补。
- date: 2026年12月13日
  title: Unit 42 在蜜罐观察到重复加密及利用隐藏
  body: 未修补 Exchange 蜜罐上新增四组活动，包括再次部署 Sorry、创建隐藏管理员、伪装且持久化的矿工，以及一次失败的矿工尝试。部分攻击者未修补就抑制利用响应，探测失败不代表处置完成。新的 Sorry 抓包确认进度信标包含主机名和用户名，不是已量化的客户数据窃取。
- date: 2026年12月13日
  title: Unit 42 图示补充纯文本清单之外的排查信息
  body: 12 月 12–13 日集群图给出来源地址、FTP 暂存、挖矿中继及仅检查执行的扫描者，并显示矿工改名为 csc_worker.exe。另一命令图展示被阻止的 certutil 下载及 Base64 分块重建尝试。扫描执行检查和投递失败应与植入物成功运行区分。
- date: 2026年12月14日 06:17 UTC
  title: Etherscan 披露部分服务器遭利用
  body: 原始状态事件同时提及 NemesIIS 和 IIS2Bleed，确认服务器遭利用，并称已启动修补、密钥／凭据轮换及基础设施加固。范围和潜在影响仍在调查；未提供逐个 CVE 的利用轨迹，也未证实用户数据被窃、钱包失陷或资金损失。
- date: 2026年12月15日
  title: 荷兰 NCSC 报告 NemesIIS 蠕虫活动
  body: 该机构报告 CVE-2026-142748 遭大规模利用，且有蠕虫从失陷系统发起攻击。未公布蠕虫受害数量，不能据此确认 CVE-2026-145705 遭利用。
- date: 2026年12月15日
  title: Trend Micro 确认合作伙伴门户凭据泄露
  body: Trend Micro 称，NemesIIS 攻击导致一台 IIS 服务器上的部分客户信息泄露。公司已重置全部受影响的门户密码，公告发布时未发现攻击者使用泄露信息进行未授权登录。
- date: 2026年12月15日
  title: 卢森堡确认一起涉及 NemesIIS 的政府系统入侵
  body: 卢森堡称一台面向互联网的社会保障监察机构服务器于 12 月 9 日遭入侵，其他系统也被访问。响应团队隔离受影响系统、展开调查并采取服务器重装措施。
- date: 2026年12月16日 12:17 UTC
  title: Etherscan 披露服务器处置进度和 12 月 9 日至 11 日访问时段
  body: Etherscan 称已安装补丁、轮换凭据及密钥、加固配置并扩展监控，受影响网页服务器已得到保护。截至 12 月 14 日未发现攻击者继续活动的迹象，文件审查仍在进行。
- date: 2026年12月16日
  title: CISA 将 CVE-2026-145705 纳入 KEV
  body: iis2bleed 的美国联邦机构整改期限为 12 月 19 日，取证分诊标记为否，勒索使用情况未知。微软 12 月 16 日修订也确认利用，但 API 顶层标志仍为否。
- date: 2026 年 12 月 17 日
  title: Trend Micro 明确受影响的门户注册者范围
  body: 修订后的公告明确，受影响的是企业合作伙伴门户的部分注册者。公司未公布受影响注册者总数。
- date: 2026 年 12 月 22 日
  title: JPCERT/CC 报告日本的 NemesIIS 入侵
  body: 应急团队在两组被瞄准的系统中确认入侵，并报告 12 月 10 日一起事件中的内部数据被盗。
- date: 2026年12月23日
  title: 微软修正 Hyper-V 系统的 NemesIIS 更新分发
  body: 厂商修正了阻止向 Hyper-V 系统提供十二月 .NET Framework 安全更新的元数据。已安装这些更新的系统无需因本次修正采取额外操作；尚未安装的系统须安装适用更新。
- date: 2026年12月25日
  title: CVERC 公布已捕获的 NemesIIS 蠕虫指标
  body: 国家计算机病毒应急处理中心报告了针对暴露且存在漏洞的 IIS 主机的自传播、周期性计划任务及 HTTP/FTP 载荷下载。样本及指标附件补充了排查依据，并未提供新的全球受害者或损失总数。
checklist:
- title: 恢复上线前排查曾暴露的 IIS 主机
  hint: 按荷兰 NCSC 的决策树及所链接的排查指南处理。确认补丁生效前曾暴露的系统，包括源站直连；将暴露且未修补的主机视为疑似失陷。保全可用内存及至少从 12 月 8 日起的日志，关联 IIS、WAF、代理、终端、防火墙与目录证据，排查异常配置或应用池变更、持久化、异常出站流量和密钥存储访问。单项指标命中须进一步核实，未见日志异常也不能排除仅在内存中的活动。隔离可疑主机并排查连接系统，重新接入前按既有步骤修补、整机重启、更换凭据并验证可信恢复。
- title: 盘点暴露的运行时及 HTTP.sys 服务
  hint: 检查 IIS Windows 功能是否启用 .NET Framework 上的 ASP.NET，包括 Exchange、SharePoint 主机；无需部署自定义 ASP.NET 网站。确认操作系统版本／架构及已安装 Framework 分支，再匹配下方厂商产品行。针对 HTTP.sys 泄露，在源站检查 HTTP/2、HTTP/3、每个站点／应用的 web.config 及 configSource 文件、dir /x 显示的 8.3 名称、runAllManagedModulesForAllRequests 及显式 machineKey。CDN 协议测试只检查 CDN，不代表源站。ASP.NET Core 不在 NemesIIS 及 machineKey 路径范围内，但不能据此排除其他 HTTP.sys 内存／崩溃风险。 适用时还须安装 CVE-2026-105519 的独立 12 月 10 日带外修复，十九行 Windows／Visual Studio 对应见关联事件；此处 12 月 8 日阈值不能证明已防护该后续漏洞。
- title: 同时安装适用的两套补丁并重启
  hint: 使用两份 Microsoft CVE 公告及下方完整十二月 CVRF KB／构建对应表。同时按 Windows 和已安装 Framework 分支选择 .NET Framework 更新，再安装 Windows HTTP.sys 更新；一套不能修复另一漏洞。遵循第三方应用更新要求，重启受影响系统。按适用厂商行核对已安装 KB 及实际运行时／操作系统构建，包括是否符合热补丁条件，不要使用一个通用版本阈值。对无修复的受影响停止支持系统应隔离或退役。CISA 对受约束的美国联邦文职机构设定的 CVE-2026-145705 整改期限为 12 月 19 日。无论 KEV 分诊标记为何，都应排查既往失陷。 微软于 12 月 23 日修正 Hyper-V 的更新分发。重新核对受影响的 Hyper-V 系统是否缺少十二月 .NET Framework 更新，不能将此前没有更新可用当作已安装的证据。已安装十二月更新的系统无需因本次元数据修正采取额外操作；仍须遵循现有调查及恢复要求。
- title: 等待补丁期间仅使用临时控制
  hint: 针对 NemesIIS，按 Azure Front Door 或 Application Gateway／Containers 及 CRS／DRS 版本，应用所引 Microsoft 自定义 WAF 规则；JSON 部署使用原始定义，门户使用 JSON 解码后的匹配值。Application Gateway 门户录入时，按微软 12 月 13 日回复修正第一个正则：将 \342\200\234 替换为 \x{e2}\x{80}\x{9c}，保留其余内容和规则结构；正文示例仍有旧序列。验证阻断及源站覆盖；已知模式规则可能漏过变种。无需 ASP.NET Framework 时可移除该 IIS 组件。针对 iis2bleed，先记录当前注册表值，再将 HKLM\SYSTEM\CurrentControlSet\Services\HTTP\Parameters 下 DWORD EnableHttp2Tls、EnableHttp2Cleartext、EnableHttp3 均设为 0 并重启。这影响全机，强制 HTTP/1.1 并中断 gRPC；核实源站回退为 1.1。修补后仅恢复此前记录的设置并重启。只拦截 ~ 或移除 8.3 名称仅关闭短名路径，越界读取／崩溃仍存在。
- title: 先保留日志并调查，再依赖密钥轮换
  hint: NemesIIS 排查线索包括异常长 URL、/.../、反斜杠加两个点再加反斜杠的序列、(X(A))、编码 Unicode 引号 %E2%80%9C／%E2%80%9D 及 %E2%80%A8 等换行符；检查 IIS／HTTP.sys 日志和 EDR 中 w3wp.exe 的意外子进程、新文件及 Webshell。iis2bleed 应将 WEB~1.CON 等 8.3 名称的 404 与同一客户端后续 206 关联；畸形 multipart Content-Range 以 N-(N-2) 结束也是线索。这些是研究排查模式，不是经过验证的通用 IoC：单一命中不能证明失陷，未命中也不能排除。保留证据，可疑执行升级至事件响应。
- title: 关闭泄露路径后再轮换密钥和其他机密
  hint: 修补或关闭泄露路径后，调查并更换显式 ASP.NET machine key、连接串密码，以及 web.config／configSource 中或应用池身份可读取的其他机密。修补后被盗密钥仍可使用；未关闭泄露就轮换可能再次泄露新密钥。先备份并确认应用影响：旧 ViewState／表单认证票据会失效，旧密钥加密资料可能无法读取。单服务器可评估受支持的自动生成密钥；Web 场须在所有节点使用同一新密钥。遵循应用厂商流程并复查功能；仅轮换不会清除已有 Webshell。 移除显式密钥不能证明注册表中既有自动生成密钥已被替换，应按微软支持的流程核实有效替换。
- title: 仅在修补期间按运行时范围应用 .NET 配置防护
  hint: 微软 12 月 11 日指引要求限制访问，并分别应用两个 CVE 的 WAF 规则。NemesIIS 的 .NET Framework4.x 应用中，测试关闭所有已启用的 Switch.System.IO.UseLegacyPathHandling：包括 runtime AppContextSwitchOverrides、appSettings 的 AppContext.SetSwitch:Switch.System.IO.UseLegacyPathHandling、HKLM\SOFTWARE\Microsoft\.NETFramework\AppContext 及启动代码 AppContext.SetSwitch。若 httpRuntime targetFramework 缺失或 ≤4.6.1，应使用已安装且支持的 ≥4.6.2 目标或显式 false 开关；compilation targetFramework 不足以关闭它，Server2016／2019 也不能使用 4.8.1。Framework2.0–3.5 无法关闭旧路径处理。所有适用应用（包括站点根）中，关闭已设为 true 的 compilation urlLinePragmas 及 Page／Control／Master LinePragmas，默认值原为 false。这些设置仅针对 NemesIIS，可能改变应用行为，不能替代修补及重启。保留 Defender 云保护／EDR 阻止模式，核查两个框架路径及 tempDirectory 覆盖并移除 ASP.NET 编译目录的杀毒排除。Exchange 应安装适用更新、保持 AMSI 集成，并核实 HttpRequestFilteringModule 仍存在。SharePoint 应安装适用更新并完成产品配置向导；逐个 Web 应用核查 AMSI，对旧版可配置构建启用 Antimalware Scanning 功能。自 2025 年 9 月公共更新起集成为强制要求。Defender Antivirus 应以活动模式作为 AMSI 提供方。
- title: 关联载体访问、编译及密钥查找
  hint: 清理前保留 IIS 日志、生成的编译文件及 EDR。SACL 记录访问，不授予或拒绝权限。Huntress 建议启用成功 File System 审计，并为相应 WinSxS aspnet_webadmin/default.aspx 载体设置 ReadData SACL；Event4663 的 AccessList %%4416 比要求 AccessMask 恰为 0x1 更稳妥。为实际 Temporary ASP.NET Files 目录设置可继承 WriteData／AppendData SACL，核查 Framework／Framework64 及 tempDirectory 覆盖；%%4417／%%4418 与 Sysmon1／11／23 可关联编译写入及可选的删除文件归档。按主机、SubjectLogonId 及约十秒窗口关联，不要求工作进程和编译器 PID 相同。ASP.NET 注册表密钥排查另需成功 Registry 审计／SACL、%%4416／%%4419，并与 w3wp 后代的同一进程关联。普通编译或单一载体读取不是失陷证明；良性读取金丝雀只验证了遥测，编译／YARA 关联仍属候选检测。没有子进程或测试标记不能排除失陷。
- title: 清除重装机制并恢复各暴露信任边界
  hint: 作为预防措施，Acronis 要求对 12 月 8 日后在未修补或等待所需重启期间暴露互联网、运行受影响 ASP.NET Framework 的每台 IIS 服务器调查，并按支持的流程替换 machineKey，即使没有告警；这不证明所有此类主机均已失陷。疑似主机应先隔离并保留易失证据和日志，再重启。检查 Security4720／4732、陌生 svc_iis<6hex> 账户、WinRM／RDP、IIS 模块、Webshell 及 Defender 排除。Acronis 列出 WinComponent、WinUpdate、每五分钟 WinWatchdog 任务，WinComponent Run 值／启动快捷方式、winsvc.exe，以及从 %TEMP%\W<digits> 加载 WINMM.dll 的签名 zoom.exe；先清除重装任务再删除载荷，核实不会回生。Huntress 另报告 %TEMP%\EdgeComponentStaging Python、%Startup%\MicrosoftEdgeUpdate.cmd、<8hex>_svc.cmd 及 MicrosoftEdgeUpdateTask<4hex>。重新联网前须修补及整机重启，停止支持的 Server2012／2012R2 应保持隔离或迁移。按支持的恢复流程替换每个受影响站点的显式及自动生成 ASP.NET 密钥，备份恢复后也须处理。密码窃取器执行时，重置曾在主机使用的账户、吊销会话／令牌并核查 VPN／双因素登记。按签发方流程吊销／替换暴露 AWS／Azure／GCP 工作负载身份并检查云日志。替换应用／服务机密及证书、排查横向移动，完整性不确定时优先可信重建；恢复镜像也须修补并使用新密钥。按适用情况评估通知义务，不能假定所有主机或用户均经历全部观察活动。
- title: 对照完整 Acronis 活动清单
  hint: Acronis 第二版列出 22 行网络指标、9 个 SHA-256 及主机痕迹；哈希、路径及 User-Agent 完整清单见所引 PDF。网络清单：hxxp://149.104.111[.]71/x；hxxp://38.33.137[.]165:30858/Wmdrb；38.33.137[.]165:21053 (/Swagger/Display/ver2/, /Swagger/Define/ver2/)；hxxp://95.179.136[.]140:8443/ and /f；hxxp://132.243.175[.]158:8008/FinalNimAgent.exe and /filebase64；hxxp://45.39.198[.]18/install.ps1；c05.45-39-198-18.sslip[.]io:443；151.2.181[.]218:443；hxxp://130.94.92[.]168/test.txt；hxxp://38.242.137[.]130:7000/get/J4I2BWp1pD/netsrv.exe；129.226.91[.]205:8081；hxxps://webcast-lou-operating-fellowship.trycloudflare[.]com/py2bd/install_user.ps1；hxxps://github[.]com/BeichenDream/GodPotato/releases/download/V1.20/；144.31.6[.]10:7444 and :443；hxxps://filebin[.]net/nemesiis2026/<name>.ps1；179.43.175[.]22:443 and 179.43.175.22.nip[.]io；hxxps://179.43.175.22.nip[.]io/dl/avkiller_2d.zip, /dl/v8agent.exe, /dl/credscan6.ps1；hxxp://45.86.68[.]64/1.ps1；hxxp://130.94.109[.]54/x.ps1；friend-longest-interested-clients.trycloudflare[.]com；hxxp://182.255.88[.]100/install-1.bat；hxxp://2.57.122[.]129:9099/inst<digits>.hta。另排查应用池请求云元数据 169.254.169.254 及 management.azure.com，这是被滥用来访问凭据的合法端点，不是恶意目的地。关联来源、时刻、主机及进程；单一命中不能证明失陷，未命中也不能排除。按恶意 URL／路径限定控制，不要整体封禁 GitHub、filebin、Zoom 或共享云服务。
- title: 对照 Huntress 指标，不将所有列出的服务当作恶意
  hint: 所引 Huntress CSV 有 45 个不同网络字段值、20 行 SHA-256（19 个不同哈希）；博客另提供请求／命令模式及后续持久化语境。全部非网络指标应对照两份完整原文。网络字段值：c05.45-39-198-18.sslip[.]io；kaquanhao.oss-cn-hongkong.aliyuncs[.]com；td-pool-01.f1push-eino.workers[.]dev；watchtowr[.]com；129.226.91[.]205；149.104.111[.]71；194.36.178[.]241；38.102.85[.]181；45.39.198[.]18；45.86.68[.]64；104.243.43[.]115:443；129.226.91[.]205:8081；132.243.175[.]158:8008；134.255.225[.]217:8082；149.56.17[.]168:8384；180.71.194[.]241:4999；180.71.194[.]241:5999；193.239.166[.]54:81；38.242.137[.]130:7000；59.96.60[.]100:6767；ftp://194.36.178[.]241/upsupx3.txt；hxxp://132.243.175[.]158:8008/FinalNimAgent.exe；hxxp://134.255.225[.]217:8082/get/IQUdpHFmpA/tesst.json；hxxp://134.255.225[.]217:8082/get/uicaNWXeUJ/netsrv.exe；hxxp://149.104.111[.]71/nw.exe；hxxp://149.104.111[.]71/x；hxxp://149.56.17[.]168:8384/t/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/Administrator_svc.ps1；hxxp://149.56.17[.]168:8384/t/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/EfsRuntime.cs.gz?v=904f2ba6d5a4d7d1；hxxp://149.56.17[.]168:8384/t/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/recovery-stage.ps1；hxxp://149.56.17[.]168:8384/u/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/Administrator_svc-result.json；hxxp://149.56.17[.]168:8384/u/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/recovery-stage.err；hxxp://149.56.17[.]168:8384/u/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/recovery-stage.ok；hxxp://180.71.194[.]241:4999/s；hxxp://180.71.194[.]241:5999/s；hxxp://193.239.166[.]54:81/ip；hxxp://193.239.166[.]54:81/report；hxxp://193.239.166[.]54:81/report.php；hxxp://193.239.166[.]54:81/upsupx3.txt；hxxp://38.242.137[.]130:7000/get/J4I2BWp1pD/netsrv.exe；hxxp://45.39.198[.]18/install.ps1；hxxp://59.96.60[.]100:6767/f；hxxps://kaquanhao.oss-cn-hongkong.aliyuncs[.]com/svchost.exe；hxxps://pub-9156483da38d45109355f96a7ae12cc1.r2[.]dev/agent-windows.exe；hxxps://pub-9156483da38d45109355f96a7ae12cc1.r2[.]dev/agent-windows-stable；hxxps://un.info[.]np/users/app_protected_files/af8edbbd-f352-4266-b02d-8c58c5c2206b/profile/20261294730111.aspx。博客另列 MoneroOcean 矿池。这是来源清单，不是全部封禁列表，其中包含合法／共享域及普通工具，包括 watchtowr[.]com；需结合上下文和进程祖先，单一命中不能证明失陷。CSV 有截断的通用路径字段，一处 URL 关联哈希另带多余末尾 A；该产物应使用有效的独立 SHA-256 行及博客，不要采用畸形关联值。不要下载所列载荷或所谓被盗资料。
- title: 对照 Sorry 指标并关联内存执行链
  hint: 保全内存、IIS／EDR 和进程证据，关联 w3wp.exe 启动 MSBuild.exe、X-ATOUXL 请求头、短暂项目文件、SQL Server／MySQL 服务停止与加密；不要仅凭磁盘上没有勒索程序排除。Unit 42 列出 13 行指标，网络项及完整关联清单为：168.144.137[.]247; 198.211.104[.]54; hxxp://198.211.104[.]54/data[.]js; X-ATOUXL; single_any; FileEncryptor20; C:\ProgramData\DeviceHealth_<10 hex characters>\project.xml; C:\Windows\SystemTemp\nemesis_url\main_<PID>.txt; C:\Windows\Temp\H_<6 hex characters>\*.txt; \Microsoft\Windows\DeviceHealth\D<ID>; README.md SHA-256 c172cb49d6d903249d222772f912abe5b8f0334d402eb0a7f8011ad4c949a7fe; qTox 7584478F2ACF7AA64AFFAA5A6D486B83706F1602B2C2617A60287B1FB12E9A284B369A2AD0F4; .sorry (.tmpab/.tmpac temporary files)。路径中的字符数、PID 和 ID 是模式，不是固定文件名。单一命中不能证明失陷，未命中也不能排除；不要获取载荷。先按前述隔离、修补、密钥／会话处置及可信恢复流程响应，不能把 Mallox 被阻断当作所有勒索链均被阻断。
- title: 核查 Huntress 的一次性任务与 Sorry 恢复风险
  hint: '关联 DeviceHealth 任务注册后立即触发、MSBuild.exe 以 SYSTEM 运行项目、csc.exe 读取临时命令文件、cvtres.exe 和 schtasks.exe /Delete；创建该高权限任务本身要求管理员权限。新增痕迹包括 C:\ProgramData\DeviceHealth_<ID>\ 下 payload.dat、project.xml、task.xml，C:\ProgramData\DeviceHealth_marker_<id>.txt、C:\Windows\TEMP 下随机目录的命令文件、FileEncryptor20.dll（WindowsUpgrade.Upgrade）、Global\WinSingle 互斥体及残留 C:\test\ 路径。排查发往 198.211.104[.]54 的原始 HTTP GET /favicon.ico、Host: google[.]com 和 Chrome- 开头的 User-Agent；google[.]com 是伪造 Host 值，不是据此确定的恶意目的地。端口未恢复，User-Agent 携带主机／密钥资料仅是研究者推测。结合前项完整 Sorry 指标及原文，不获取 payload.dat；任务和暂存文件可被自行删除。此任务是一次性启动器，不会在重启／登录后重跑，不能与前述其他植入物的循环看门狗混同。保持未修补／停止支持系统隔离，按可信重建或迁移、完整补丁及密钥／会话恢复流程完成后再联网；单一命中不能证明失陷，未命中也不能排除。 原文示例为任务 D4fa56c1087 及 C:\ProgramData\DeviceHealth_4fa56c1087\project.xml。'
- title: 调查隐藏访问及 ASP.NET 缓存持久化
  hint: Unit 42 的 12 月 12—13 日蜜罐后续新增 nms／nmsadm、EfsPotato 注入 dllhost.exe、启用 RDP／WinRM，以及将 WinSxS 中 default.aspx 改名为 defauIt.aspx（大写 I）的自删除任务；结合日志及内存排查。针对 YK／PHOENIX 矿工，检查 Temporary ASP.NET Files 和 preStartInitList.web 中在应用池启动时加载的 DLL，关联 ASPNET_Cache\iisexpress_worker.exe、改名的 XMRig 6.27.0 以及 80／443／3000 等端口的私有 TLS 中继。该缓存持久化不需要服务、任务或 Run 键。除 X-ATOUXL 外，Sorry 载荷地址请求头还有 X-BEEWOS、X-XPRKPD、X-JBWHIR，不应依赖固定头名。发往此前所列载荷主机的 /favicon.ico 进度请求在 User-Agent 中携带状态／主机／用户。Chrome-2.exe 矿工／蠕虫下载尝试在此个案失败，不是已确认蠕虫执行。HTTP 404 或空 HTTP 200 可能来自攻击者锁定，而非修补；没有告警或某个指标不代表安全，单一命中也不能定案。保留证据，完成上述修补／重启／密钥及会话恢复步骤，重新联网前验证可信恢复。
- title: 通过核实过的渠道跟进 Etherscan 事件
  hint: 自行打开 status.etherscan.io 及其安全事件详情页，跟进实质更新。Etherscan 称绝不会索取私钥、助记词或钱包恢复短语；核实官方网站和消息，对主动发来的链接或请求保持谨慎。服务器披露未证实用户钱包或链上资产失陷，也不意味着应转移资产或提供钱包机密。
- title: 回溯排查时纳入原始图示指标
  hint: Unit 42 图 2 共列出 13 个不同地址／网段：隐藏管理员来源 112.25.169[.]110；Sorry 来源 198.211.104[.]54 和 168.144.137[.]247；伪装矿工来源 104.28.248[.]88；投递失败来源 89.40.145[.]75 和 135.148.169[.]50；匿名 FTP 二阶段主机 45.12.53[.]205，路径 /gps[.]enc；载荷／C2 为 198.211.104[.]54:80/data[.]js；挖矿中继为 47.84.15[.]227:80、210.91.119[.]144:80、149.28.144[.]228:443；仅检查执行的扫描者为 194.5.82[.]0/24、132.243.219[.]70、91.121.223[.]40。这些是有日期的观察，不是对地址归属始终恶意的判断。同图补充 iisexpress_worker.exe 之后的 csc_worker.exe。分块投递图另给出 hxxp://45.248.9[.]172:8518/image/tools/cve[.]exe、C:\Windows\Temp\svc.exe 和 %TEMP%\cve.exe_0.b64／cve.exe_1.b64。certutil 直接下载被阻止，重建属于尝试，不能称为后门已确认执行。结合日志、进程和网络上下文核对，保全证据，不要下载载荷。命中本身不证明失陷，未命中也不能排除；保留此前全部指标及补丁／重启／密钥／会话／重建指引。
- title: 将 SOCRadar 两份公开指标表纳入排查
  hint: 两份原文共给出 23 条 SHA-256 记录（首份 13 条、全球报告 10 条）；全部哈希、别名及主机痕迹应对照两张完整表。公开网络／请求指标：User-Agent nemesiis-cve-2026-142748-poc；参数 p= 配合 c=whoami、c=host 或 c=mk；响应 NEMESIIS-RCE、NEMESIIS-PROBE-OK、WOK、NOAUTO、VK=、DK=；响应头 X-NemesIIS、X-Marker；全球行动响应标记值 zn[a-z0-9]{8} 或 zc[a-z0-9]{8}；加载器头 X-K、X-Op、X-Exe、X-Args、X-Cmd、X-Sid、X-Dst；路径 /a.aspx、/cache_y3rso1.aspx、/ui/resources/vcshell.jsp；POST 正文 application/octet-stream。另查隐藏 .aspx／.ashx、.q7x 映射、任务 \Microsoft\Network\svcn、SysSh2、SQL Agent 作业 hwmjob、zc 后至少 14 位数字的服务名，以及原文完整 Temp／ProgramData 路径。完整基础设施 IP 清单和精确利用 URL 模式需平台权限，公开正文不提供；不能把公开子集当作完整清单，也不能绕过访问限制。哈希表包含公开利用代码及双用途工具，部分痕迹在攻击者服务器而非受害主机。关联请求、内存、进程及主机证据，单次匹配不是失陷证明，未匹配也不能排除风险；绝不获取载荷或所谓被盗资料。
- title: 清除仅驻留内存的加载器，并界定域、云及相邻系统恢复范围
  hint: 疑似失陷主机保持隔离。由响应人员先保全 w3wp.exe 内存及日志，再回收／重启，以免破坏易失证据；随后完成适用补丁及重启，并回收每个暴露后端节点的全部应用池。全球报告中的加载器仅驻留内存，文件扫描可能漏检；回收不能撤销被盗密钥或凭据，也不能证明全面恢复。确认域凭据被盗时，协调 AD 恢复：重设特权／服务账户，审查并吊销受影响证书及票据；按微软 krbtgt 指引对可写 DC（非 RODC）执行两次重设，默认票据生命周期下间隔 10 小时；若最大生命周期已改，间隔应超过这些配置值。不能对每起 IIS 事件盲目连续重设。轮换受影响实例角色／应用凭据，撤销相关用户刷新令牌，检查 Entra 登录及 Graph 邮件／文件访问。相应系统遭访问时，排查 vCenter /ui/resources/ 下的 JSP、xp_cmdshell 滥用、未知 SQL Agent 作业及暴露的 sa 凭据。原文包含混合入口，不能认定所有相邻系统入侵均由 NemesIIS 导致。完成可信恢复并验证全部受影响身份边界后再联网。
- title: 更换在其他服务复用的 Trend Micro 合作伙伴门户密码
  hint: Trend Micro 已重置受影响的门户密码。若在其他服务复用了同一个密码，请分别更换。警惕冒充 Trend Micro 的邮件，通过既有书签进入日本合作伙伴门户，选择合作伙伴计划及门户相关类别，再选择合作伙伴计划综合问题联系支持。
- title: 核查 JPCERT/CC 在日本事件中公开的指标
  hint: 将 IIS、终端、网络及数据库证据与涉及 95.214.181[.]14 或 103.213.248[.]178 的连接、IIS 内容目录中异常的纯数字文件名 .aspx 文件关联分析。排查凭据使用、网络存储和数据库备份访问、异常外传。修复前保全证据。单一命中不足以证明入侵，未命中也不能排除。
- title: 排查 CVERC 蠕虫及周期性任务
  hint: 检查任务计划程序的定义和执行历史，关注 WinDefUpd、WinDefUpdBoot、.NET Framework NGEN v3.5.30729.5420、MicrosoftEdgeUpdateTaskMachineCore，以及每 30 分钟或每小时执行的情况；将对外 TCP 80/443 扫描、HTTP/FTP 下载与终端证据关联。域名： i.jiancai008[.]com, ftp.jiancai008[.]com, i.zhzy999[.]net, x.trustx[.]cc, x.tustx[.]cc. URL 路径： /sys/cba.txt, /sys/abc.txt, /iispost.php. 文件名： iis.exe, sihosts.exe, dllhost.exe, iisadmin.exe.exe. 文件路径： %TEMP%\iis.exe, %PUBLIC%\iis.exe, %PUBLIC%\Music\upd\dllhost.exe, %WINDIR%\Fonts\iisadmin.exe.exe, %TEMP%\MicrosoftEdgeUpdate\iisadmin.exe.exe. 文件哈希（32 位十六进制；图 1 确认首项为 MD5）：30e636d528db7ee819b965beb69abee1, 02275371e8403e24b85e649e7539f46e, d9cde4d1c2ecfcbcddba3d89990ff5f3, 9995b7fb1adbe6be3a6447393df5b733, 61c2f22fc4e39d3a80c7b7a0b747ce20, 0376a28fdb56621cfc2220eaf9e2c26d, 4d4931c8e685ba04ce269fda31245bd3, 99a5ef47b664cf1d7cb64726aacdb11b, af51c466dd0943d52dbbedb2866b06ac. 图 1 另列出样本 SHA-256 3915ffe2f8f9bf922b3c2932bc36567d3502eb3d4ea39c6227ebb178715e5647。附件包含超过十项指标；其他样本指纹请查阅完整附件和图 1。仅匹配名称、域名或哈希不能证明入侵。保全证据、隔离感染主机，并遵循现有补丁、完整重启、密钥与会话更换及可信恢复步骤；只删除任务并不足够。
sources:
- name: Searchlight 初次 NemesIIS 披露
  says: 12 月 8 日披露：启用 ASP.NET 的默认 IIS 无需自定义应用即可被利用，影响 Server 2012–2025，12 月 2 日联合报告并暂缓技术细节。
- name: Searchlight 完整 NemesIIS 研究
  says: 12 月 9 日技术链、已有 Windows ASPX 利用组件、公开 PoC，以及 Searchlight 转述 GreyNoise 的利用记录。未将仅给出 UTC 时钟的记录推定到某个日期。
- name: Microsoft CVE-2026-142748 公告 API
  says: 关键 9.8 代码注入、运行时编译前提、重启要求及 .NET Core／.NET 5+ 排除项；12 月 9 日确认利用，12 月 23 日修正 Hyper-V 更新分发。
- name: 发现者的 iis2bleed 原始研究
  says: 12 月 8 日 HTTP.sys 越界读取原始发现、缓存 web.config／显式密钥 RCE 前提、其他文件泄露及崩溃，完整临时措施、轮换、检测及 KB／构建表。实验展示不能证明在野攻击。
- name: Microsoft CVE-2026-145705 公告 API
  says: 重要性评级，评分 7.5，堆内存泄露。12 月 16 日修订确认在野利用，但顶层 Exploited 标志仍为 No。该漏洞需要独立的 Windows 更新。
- name: Microsoft Azure WAF 及升级指引
  says: 12 月 8 日更新／重启指引，按 Azure 服务及 CRS／DRS 代际区分辅助自定义规则；WAF 不能替代修补。微软 12 月 13 日回复在正文示例更新前修正第一个 Application Gateway 门户正则。
- name: CERT-EU 公告 2026-024
  says: 12 月 9 日公开公告交叉说明两项不同漏洞，转述后续 NemesIIS 利用，区分前提并要求修补、调查和修补后轮换。网页阅读工具失败后通过普通公开 HTTP 读取。
- name: Microsoft 2026 年十二月 CVRF 产品／更新清单
  says: 仅阅读 CVRF，提供下方所有产品映射、标准／热补丁 KB 及修复构建；未执行利用或修改生产系统。
- name: CISA NemesIIS 和 iis2bleed KEV 条目
  says: NemesIIS 于 12 月 9 日纳入，12 月 12 日到期，取证分诊标记为是。iis2bleed 于 12 月 16 日纳入，12 月 19 日到期，取证分诊标记为否，勒索使用情况未知。
- name: 微软 12 月 11 日利用及响应指引
  says: 区分两个已遭利用 CVE、两类适用更新、整机重启及失陷后密钥／持久化处置。
- name: Acronis TRU NemesIIS 活动报告第二版
  says: 12 月 10 日第二版，遥测截至 10:00 UTC；更正最早观察时间，列出密码窃取、自动重装植入、完整网络／哈希／主机指标，以及云身份／会话恢复；不代表所有主机均遭每种载荷。
- name: Huntress NemesIIS 原始调查及完整更新历史
  says: 更新历史保留 12 月 11 日 22:31 UTC 的 3,374 台快照，另于 12 月 12 日 13:33 UTC 报告 3,395 台、约 3,066 家组织及 1,584 家合作伙伴；新增 Server 2012 R2 上线后遭 Sorry 加密、一次性启动任务／加载器与带推测边界的通信分析，并保留持久化、源码／审计及密钥查找指引。早期未见窃取的有限观察不能覆盖后续活动，这些数字并非全球总计。
- name: Huntress 维护的公开指标 CSV
  says: 研究人员维护，含 19 个不同独立 SHA-256 及 45 个不同网络字段值；存在重复及噪声／截断条目，与博客同一来源，不是独立佐证。
- name: Unit 42 NemesIIS 调查及 12 月 12 日 Sorry 更新
  says: 12 月 12 日 Sorry 章节列出内存链和 13 行指标，先前未见外传仅限当时活动。12 月 12—13 日蜜罐后续新增重复加密、进度信标、创建隐藏管理员、ASP.NET 缓存矿工持久化及失败投递。另报 Mallox 尝试被阻断；暴露扫描不代表受害者总量，产品／修复范围仍以 Microsoft 为准。
- name: Health-ISAC 12 月 11 日告警的 AHA 公开副本
  says: 转述会员报告 CVE-2026-145705 正遭利用，未公开个案技术证据。12 月 11 日报告早于 CISA 在 12 月 16 日的收录。
- name: Etherscan 原始安全事件详情
  says: 发布于 12 月 14 日 06:17 UTC；在同时提及两个漏洞的背景下披露服务器遭利用，已启动处置，影响范围调查仍在继续，并提供用户反钓鱼建议。未提供逐个 CVE 的利用轨迹、用户数据或钱包损失总量。12 月 16 日 12:17 UTC 更新补充访问时段及服务器处置情况，文件审查仍在进行。
- name: Etherscan 原始公开披露帖
  says: 同一厂商声明及状态详情链接，不是独立证据来源。帖子所示编辑时间未附时区，不用作事件时间。
- name: Unit 42 四集群原始图 2
  says: 直接阅读原图：13 个不同来源／暂存／中继／扫描地址或网段、准确端口／路径、nmsadm／缓存持久化及矿工替换。仅检查执行的扫描流量和投递失败分别标注；不是受害者数量，也不代表地址始终恶意。
- name: Unit 42 分块投递原始命令图
  says: 给出 certutil 下载地址、svc.exe 路径及 Base64 分块文件名；配图说明／正文称直接下载被阻止并尝试重建，不是后门成功执行。
- name: SOCRadar 首次攻击者分析及公开指标
  says: 12 月 11 日报告、12 日更新及 13 日页面修订：攻击者记录统计、隐藏 Web shell、MachineKey 窃取及 13 条公开 SHA-256。统计明确未经独立确认，完整基础设施 IP 订阅源受限。
- name: SOCRadar 另一全球攻击者分析及公开指标
  says: 12 月 12 日报告：攻击者记录声称 56 国 532 台加载器主机、23 家组织更深层入侵且入口混合；内存路由、身份窃取及 10 条公开 SHA-256。部分判断仅依据文件名而非集合内容，AI 主要用于侦察。
- name: 微软支持的 krbtgt 林恢复流程
  says: 适用于可写 DC，不含 RODC；默认票据周期下两次密码重设间隔 10 小时，若配置改变则需超过其最大周期。仅用于已界定的域凭据失窃恢复，不是通用 IIS 处置。
- name: 荷兰 NCSC 12 月 15 日 NemesIIS 更新及所链接的响应指南
  says: 确认蠕虫活动和 NemesIIS 大规模利用，提供隔离、修补与重启、证据保全和凭据恢复指引，未量化蠕虫入侵数量。
- name: Trend Micro 合作伙伴门户信息泄露公告（12 月 17 日修订）
  says: 说明泄露信息来自一台 IIS 服务器，影响范围限于企业合作伙伴门户的部分注册者。记录密码重置、个别通知、复用密码更换及防钓鱼指引。
- name: TrendAI 客户保护基础设施状态
  says: 12 月 15 日技术公告称客户保护 SaaS 基础设施尚未受影响，面向客户的产品及服务服务器仍在排查。
- name: 卢森堡政府 12 月 15 日网络风险评估小组公告
  says: 确认 12 月 9 日社会保障监察机构发生 NemesIIS 入侵并波及其他系统，采取遏制措施后技术分析仍在继续。
- name: JPCERT/CC 12 月 22 日 NemesIIS 事件观察
  says: 报告日本的实际入侵、一起事件中的数据外传及两项网络指标，并区分目标清单和确认的攻击数。
- name: CVERC 12 月 25 日 NemesIIS 蠕虫预警
  says: 捕获自传播恶意程序，公布周期性任务名称、扫描及载荷下载特征；未提供受害者或损失总数。原始图片另提供样本指纹。
- name: CVERC 蠕虫完整指标附件
  says: 列出四个文件名、五个文件路径、九个 32 位十六进制文件哈希、五个域名和三个 URL 路径模式。图 1 将首个哈希标为 MD5，并提供其他样本指纹。
---

这是 Microsoft 十二月八日发布批次中的两项不同平台漏洞，本文按 CERT-EU 2026-024 公告合并记录。**NemesIIS** 是 IIS 与 .NET Framework 上 ASP.NET 的认证前代码执行链，可使用 Windows 已有 ASPX 文件，因此没有自定义 ASP.NET 应用并不能排除风险。仍需启用 ASP.NET，不代表每台 Windows 都暴露。**ASP.NET Core 和 .NET 5+ 不在该漏洞范围内。**

**iis2bleed** 是另一项 HTTP.sys 越界读取。HTTP/2 或 HTTP/3 范围处理可泄露服务进程缓存资料或使主机崩溃。已展示的 web.config 路径需要该文件有 8.3 短名，且站点没有将每个请求交由 ASP.NET 处理；要进一步得到已展示的 ViewState RCE，还需显式 machineKey。自动生成密钥不在 web.config 中。拦截短名路径不能修复其他文件泄露或崩溃；HTTP.sys 上 IIS 之外的服务也可能受影响。

Searchlight 转述 GreyNoise 已记录 **NemesIIS 在野利用**，且主流服务器平台已有公开利用能力，因此最初评为 L4。Microsoft 在 12 月 8 日初始元数据中将两项均标为未遭利用。这一有日期的早期标记不能否定后续报告。当时的材料未确立 iis2bleed 利用或全球受害者总数；后续 Health-ISAC 会员报告另见下文。Searchlight 的 UTC 时钟未另行注明日历日期，因此不推定具体攻击时刻。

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

**独立响应遥测：** Acronis 第二版（12 月 10 日，遥测截至 10:00 UTC）描述多种工具集，并将自身最早识别的恶意活动更正为 **12 月 9 日 09:22 UTC**。第二波不含常见测试标记；签名 Zoom 侧加载及每五分钟运行的任务看门狗说明，仅删除植入文件不够。被盗浏览器会话、工作负载身份及自动生成 machineKey 均须分别恢复，备份恢复后旧机密仍须替换。

Huntress 后续更新报告，截至 **12 月 11 日 22:31 UTC，至少 3,374 台服务器、约 3,051 家组织及 1,591 家合作伙伴**涉及。这些是该提供商的遥测范围，不是全球总计，不能与其他厂商数字相加。近三分之一出现后续载荷、持久化或人工命令。初始有限快照在当时资料中未见凭据窃取／横向移动，后续修订则记录机密访问及其他入侵后活动。初稿将观察起点列为 9 日，后续回顾改称 8 日；本文保留差异，不静默指定一个通用起点。最新更新称新增失陷趋缓，不代表恢复完成；未修补主机重新联网后曾在五至十五分钟内再次失陷。

载体读取审计仅使用良性金丝雀测试，并非已成功利用的验证。普通动态编译、复制的检测样本、矿池域或工具名不能独立定案；应关联请求、载体读取、编译及后续行为，没有 shell 子进程或磁盘 Webshell 也不能证明安全。这些研究针对 NemesIIS，不能独立证明 HTTP.sys 漏洞已遭利用，亦不确认其与后续 IIS 带外漏洞有关联。

**12 月 12 日勒索软件观察：** Unit 42 报告，一台存在 NemesIIS 漏洞的 Exchange 服务器遭利用并部署勒索软件，`.sorry` 扩展名和 `README.md` 勒索信与 Sorry 家族相符。攻击以请求头 `X-ATOUXL` 提供的地址加载 .NET 程序集，随后通过 `MSBuild.exe` 内联任务在内存中运行 `FileEncryptor20`；落地暂存文件很快被删除。其观察到的 Exchange 应用池使用 LocalSystem，攻击阶段在 Microsoft 签名进程中以 SYSTEM 运行；这不把所有 IIS 应用池身份一概视为 SYSTEM。数据库服务停止及 Exchange／IIS 目录加密可使邮件 Web 服务离线。

研究者在本次 Sorry 活动中**未观察到横向移动或数据外传**，不能据此排除其他攻击中的窃取或宣称整个环境恢复。另一次 Mallox 勒索尝试被端点防护阻断，与上述 Sorry 加密成功应分开。Unit 42 未将这些入侵后活动统一归属某个攻击者，也未给出全球受害者／损失总量；互联网暴露实例不是已失陷人数。本文保留原有 Microsoft 产品和补丁对应，不采用该报告中较宽或相互不一致的平台概述替代厂商清单。

**Huntress 的独立后续观察：** 12 月 12 日 Update #8 称，有限数量的 Windows Server 2012 R2 主机遭勒索攻击；这些主机此前已隔离并向组织告警，后续重新上线后遭加密。其截至 **12 月 12 日 13:33 UTC** 的累计遥测为**至少 3,395 台服务器、约 3,066 家组织、1,584 家合作伙伴**。这是新的提供商快照，不与保留的 12 月 11 日数字相加，也不代表全球范围；未将此主机组与 Unit 42 的 Exchange 个案认定为同一受害者。

Huntress 的分析区分 `task.xml`（任务定义）、`project.xml`（MSBuild 内联加载器）与 `payload.dat`。任务注册时即触发，以 SYSTEM 启动，之后删除自身及暂存文件；它是**一次性启动器，不是重启／登录后重跑的持久化任务**。分析指出创建此任务需要管理员权限，不能由此将每次 NemesIIS 初始利用的权限一概视为 SYSTEM。研究者观察到加密与数据库服务停止；其关于原始 HTTP User-Agent 可能携带主机／密钥资料的判断明确属于推测，不当作已确认数据外传。隔离告警不能替代实际下线、修补或迁移，未完成恢复前重新联网可能再次受害。

**12 月 11 日报告：** AHA 公开分发的 Health-ISAC 原始告警称，收到会员关于 **CVE-2026-145705 正遭利用**的报告，但未提供可供独立核实的个案技术证据。当时微软仍标记未遭利用，KEV 尚未收录此编号。


**12 月 14 日具名受害者披露：** Etherscan 在 **06:17 UTC** 发布的原始状态事件称，在排查 NemesIIS 和 IIS2Bleed 背景下审查基础设施，发现部分服务器遭利用。团队已启动修补、安全密钥及凭据轮换和基础设施加固；范围及潜在影响仍在调查。声明未提供服务器数量、逐个 CVE 的利用轨迹、已确认用户数据窃取、钱包失陷或资金损失总量。因此，这增加了具名受害者，但不能证明每台受影响服务器都分别遭两个漏洞利用。它与先前 Health-ISAC 会员报告分开，也不将提供商遥测转换为全球总数。

Etherscan 要求用户核实官方网站和联系渠道，警惕冒充与钓鱼，绝不会索取私钥、助记词或钱包恢复短语。区块浏览器运行正常不代表安全调查结束；披露并未要求用户转移资产、签署恢复交易或提供钱包机密。


**12 月 12—13 日蜜罐后续：** Unit 42 在未修补的 Exchange 蜜罐观察到另外四组活动：再次 Sorry 加密、创建隐藏管理员、伪装且持久化的矿工，以及一次失败的矿工尝试。nms 攻击者改名 WinSxS 页面，令后续利用返回 HTTP 404；YK／PHOENIX 组件则在缺少秘密请求头时返回空 HTTP 200，以隐藏利用响应。这都不等于修补。该个案中 RDP 和 WinRM 无法从互联网访问，因此隐藏的 nmsadm 账户未被使用。PHOENIX 借 ASP.NET 编译缓存，在应用池启动时加载 DLL，不需要服务、计划任务或 Run 键。利用路径重新开放后曾再次遭加密，不能凭探测失败认定恢复完成。

新的 Sorry 网络抓包识别出会变化的载荷地址请求头，以及包含状态、主机名和用户名的进度信标。这进一步限定了先前 12 月 12 日未观察到外传的结论，但不能据此认定存在未披露的客户数据集损失。研究者未找到可用于解密的密码学弱点。Chrome-2.exe 矿工／蠕虫下载尝试及另一失败矿工组均未在该蜜罐成功执行载荷。这些是有限范围观察，不代表已确认互联网范围蠕虫，也未将所有组归为同一攻击者。

**原始图示排查补正：** 纯文本清单遗漏了 Unit 42 图示中的网络及文件指标。图 2 区分成功集群、投递失败及仅检查执行的扫描者；现已在清单补入其 13 个不同地址／网段和各自角色，以及另一张下载被阻止图中的地址及文件名。同图还显示后续矿工替换名 csc_worker.exe。这些是对既有有日期观察的补充，不是新增受害者数量，不证明每个扫描者都安装了恶意软件，也不表示所列基础设施当前仍由攻击者控制。此前补丁、隔离、密钥／会话恢复及可信重建要求继续适用。


**SOCRadar 的两份独立攻击者记录分析：**首份报告的 12 月 12 日更新记录 78 家组织的 92 台主机上有 150 个 shell，96 家组织有代码执行，其中 38 台主机达到 SYSTEM。全球报告声称 56 国 532 台主机存在内存加载器，另有 23 家组织遭更深层入侵，且入口混合。这些是未经独立核实的攻击者端记录，不是已独立确认的受害总量，也不能与 Huntress 遥测相加。部分资料收集判断仅依据文件名，而非研究者实际查看的内容。两份报告称基础设施、工具和受害者不同，未在这两次行动发现勒索软件，但不能因此撤回另有证据支持的 Sorry 活动。全球行动安装了 ARTEX，主要用于侦察，人工入侵在任务目录之外进行；中文笔记不能确立国籍。清除前先保全内存，检查全部后端节点，除补丁外还须恢复被盗的域／云身份。公开表共 23 条哈希，完整 IP 订阅源和精确利用模式需要权限。

**12 月 15 日后续：** 荷兰 NCSC 识别到 NemesIIS Autohunt 从已失陷主机发起攻击。这是独立于 Unit 42 蜜罐中蠕虫下载未遂的证据。预警确认存在传播活动，但未量化传播范围；Huntress 原有总数涵盖更广的 NemesIIS 活动。当时以已确认利用评为 L4，不能把该总数归于 Autohunt；下文 CVERC 的后续样本证据支持上调至 L5。核对原 .NET Framework 修复与之后适用的 Windows IIS 更新，再确认整机已重启；独立的 HTTP.sys 评估及补丁要求仍须分别处理。

**Trend Micro 合作伙伴门户：** 公司 12 月 15 日报告，一台 IIS 服务器在 NemesIIS 攻击期间泄露姓名、公司名、电子邮箱、用户名和门户登录密码。12 月 17 日修订的公告明确，受影响的是 Trend Micro 企业合作伙伴门户的部分注册者。公司称已采取防护措施，识别到集团内逾 5 万项资产可能受公布的攻击手法影响。该数字指潜在暴露资产，受影响注册者总数未公布。公司正逐一通知受影响的注册者，已重置全部受影响密码，公告发布时未发现利用泄露资料的未授权登录。公司事件公告称产品、服务及合同未受此泄露影响。同日技术公告称 TrendAI 客户保护 SaaS 基础设施尚未受影响，面向客户的产品及服务服务器仍在排查。

卢森堡政府于 12 月 15 日确认，攻击者在 12 月 9 日利用 NemesIIS 入侵其社会保障总监察署一台面向互联网的服务器。公告称，该机构其他系统和国家网络上的一台技术服务器也被访问。GOVCERT 和政府 IT 响应人员隔离受影响系统、展开调查并采取重装措施。政府未公布最终资料影响评估。这则公告独立证实了一起政府系统入侵，其他已报道活动的范围仍以各自证据为准。

**12 月 16 日更新：** Etherscan 将未授权访问时段确定为 12 月 9 日至 11 日。团队称已为受影响网页服务器安装微软补丁、轮换凭据及密钥、加固配置并扩展监控，截至 12 月 14 日未见攻击者继续活动。所涉文件仍在审查。Etherscan 说明其为只读浏览器，不持有用户资金、私钥或助记词。

CISA 同日将 **CVE-2026-145705** 纳入 KEV，确认该漏洞遭在野利用。美国联邦文职机构整改期限为 **12 月 19 日**，取证分诊标记为否，勒索使用情况未知。微软 12 月 16 日修订也表示已有可靠的利用证据。其 API 顶层标志仍显示 Exploited No，这是内部元数据不一致，并非缺少厂商确认。KEV 条目未改变微软公布的受影响产品或补丁对应关系，也未指认具体受害者。仍需调查修补前暴露的系统。

**JPCERT/CC 12 月 22 日报告。** JPCERT/CC 在一份涵盖 10,000 个地址的目标清单中找到三台系统遭成功攻击的证据，在另一份至少覆盖 145 台系统的清单中找到两台遭成功攻击的证据。这些是不同调查的观察结果，无法确定合计受害数。遭攻击的服务器出现了异常的纯数字文件名 ASPX 文件。在 12 月 10 日的一起事件中，应急团队报告发生网络凭据盗窃及数据库数据外传，从侦察至攻击结束不到五小时。团队在攻击者的服务器上发现自动化工具，但无法确定找到的所有文件是否实际使用。此报告涉及 CVE-2026-142748。独立的 HTTP.sys 修复与 12 月 10 日 IIS 修复未因此变更。

**12 月 25 日 CVERC 跟进。** 国家计算机病毒应急处理中心报告捕获了通过 NemesIIS 自传播的恶意程序，会扫描暴露且存在漏洞的 Windows/IIS 服务器，并通过 HTTP 或 FTP 下载其他载荷。周期性任务区别于此前报告的一次性勒索软件启动任务。该预警没有给出已确认受害者数量、损失总额，也未将这些样本归因于 NCSC-NL 报告的 Autohunt。捕获自传播蠕虫的证据使评级上调至 L5，尽管传播范围仍未量化；这不能证明另一项 HTTP.sys 漏洞被利用。新增排查项补充现有处置步骤及完整厂商补丁映射。

**12 月 23 日补丁分发修正。** 微软表示此前未向 Hyper-V 系统提供十二月 .NET Framework 安全更新，现已修正分发元数据。请核实适用更新是否实际安装。若已安装，无需因本次修正再做更新操作；这不撤销暴露主机的调查、重启或凭据恢复要求。本次修订未公布新的替代构建版本。
