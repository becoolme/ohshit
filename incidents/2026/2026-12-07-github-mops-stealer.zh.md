---
title: 数千个 GitHub 诱饵仓库分发 Mops Stealer 安装器
tags:
- GitHub
- Mops Stealer
- Windows
- 恶意软件
summary: Socket 发现至少 3,560 个恶意 GitHub 仓库，分发会加载 Mops Stealer 的 Windows 安装器，窃取凭据、会话、钱包文件及 AI 工具配置。执行载荷才会感染。发布报告时 GitHub 已删除活动账户；观察到的 2,446 次下载不能证明感染人数。
splash: 执行来自 GitHub 诱饵加密 ZIP 内假安装器的 Windows 10/11 x64 用户；仅浏览仓库不足以触发感染。
wipe: 隔离运行过安装器的主机，清理持久化及 Defender 改动，再从干净设备撤销会话与暴露的凭据。
inTheWildNote: Socket 观察到恶意分发；下载量不能证明感染数量。
cves: []
fixed: []
timeline:
- date: 2026年11月24日
  title: 观察到诱饵仓库开始出现
  body: Socket 将其首个确认样本定于 11 月 24 日。诱饵冒充游戏工具、破解应用、本地 AI 工具及其他热门下载。
- date: 2026年11月25日
  title: 研究扫描统计活动规模
  body: 扫描发现至少 3,560 个恶意仓库，涉及超过 350 个账户和 220 个诱饵家族。观察到至少 2,446 次 ZIP 下载，未确定导致多少感染。
- date: 2026年12月7日
  title: Socket 发表调查
  body: Socket 称发表时 GitHub 已删除活动账户，载荷 ZIP 不再可下载。下架不会清理已感染终端。
checklist:
- title: 确认是否有人实际执行过安装器
  hint: 检查密码为 2026 的诱饵加密 ZIP 及假安装器。分析的 Rust 引导程序会在 Windows 10/11 x64 上运行模块化 Mops 加载器与窃密插件；仅浏览仓库或 README 不满足感染前提。星标、分叉及频繁提交是伪造的信任信号，不是安全证据。
- title: 先隔离及清理终端，再轮换凭据
  hint: 若执行过安装器，隔离主机并保存事件证据。采用可信事件响应或干净重装，检查未授权 Defender 排除项（Get-MpPreference 为只读检查），排查持久化。从干净设备撤销被盗会话及暴露的 API／访问令牌、重置受影响密码，并通过既有钱包流程评估私钥暴露。删除下载文件或依赖 GitHub 下架均不够；绝不向意外出现的追回网站输入助记词。
- title: 结合完整报告排查网络及样本指标
  hint: '报告包含十余项指标，包括 3 个主要 SHA-256、一个 C2 域名、一个 IP、64 个备用域名，以及其他样本／节区哈希和仓库清单。网络：moooooooooooops[.]cv；192.162.199[.]167；备用模式 (lav|ini){6}.duckdns[.]org。TCP 406 为 WebSocket C2，408 为插件 HTTP 下载，1488 为外传；公开请求细节包括 GET /、Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ== 及 /task/<plugin>。引导程序 SHA-256 548bf4f4baf538e7edab61afa5d56aa0e7fd1b55c23dae3b0670b1a9a66d6a53；加载器 9cfbc29f6d8e2487da7a477186963b8c1074b506e1251902c00b87f027af6b3a；插件 83923ae73da008cd76e3691a1c69e8214651c9cf43e2eee556f6226ca7df751b。其余哈希及仓库指标应导入 Socket 完整报告的 IoC 和附录 C。命中本身不是感染证明，不能将全部 DuckDNS 主机视为恶意。'
- title: 排查主机持久化及敏感配置暴露
  hint: 检查 C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe、互斥体 Global\RuntimeBrokerAds 和 Global\\StealerLib、HKCU\Software\Microsoft\EventSystem、HKCU\Software\WinRAR\Libs 及 Applications/Debug/TimesExecutions.txt。引导程序在 %LocalAppData%、%Temp% 或 %ProgramData% 的 pkgcache_、appdata_、localapp_、pkg_ 目录使用 Application.exe。仅确认计划任务能力，未观察到创建：SvcRestartTaskWindowsLogins（\Microsoft\Windows\SoftwareProtectionPlatform）、ProgramDataUpdate（\Microsoft\Windows\RegisterDeviceAccountChange）、ScheduledDef（\Microsoft\Windows\EDP）及 MicrosoftUpdaterMachineCore（\Microsoft\Location）。窃密插件还收集 %USERPROFILE%\.claude、.codex、.gemini 目录；应评估实际暴露凭据，不能假定每个钱包或配置项均被窃取。结合执行与网络证据核对这些线索。
sources:
- name: Socket 原始 Mops Stealer 调查
  says: 12 月 7 日发表的一手恶意软件研究详述 11 月 25 日扫描、Windows 执行链、窃取能力、样本、网络／持久化指标及账户下架。完整公开页面可通过普通 GET 阅读；下载数不是受害人数。
---

Socket 的 12 月 7 日调查描述了通过假 Windows 安装器分发 Mops Stealer 的**至少 3,560 个恶意 GitHub 仓库**。这是 L3 规模的已观察恶意分发，不是 GitHub 平台本身或被冒充应用失陷的证据。感染需要执行载荷；仅浏览诱饵仓库不够。

活动以加密 ZIP 冒充游戏工具、破解软件、本地 AI 工具、模拟器与加密货币机器人，针对 Windows 10/11 x64 用户。Socket 下载了 104 个不同名称的压缩包，内含同一个可执行文件。11 月 25 日扫描发现超过 350 个账户及 220 个诱饵家族；**可见的 2,446 次 ZIP 下载无法确定多少主机感染**。报告发表时，GitHub 已删除活动账户，ZIP 不再可下载。下架或仓库消失都不会移除主机上的恶意软件。

分析的 Rust 引导程序启动模块化加载器，再下载自称 Stealer v1.0.2／Mops Stealer V3 的插件。这些是恶意软件标识，不是修复版本。它能收集浏览器密码、Cookie 和会话令牌、钱包文件、其他应用凭据，以及整个 `.claude`、`.codex`、`.gemini` 配置目录。能力不代表每个目标或每名受害者的秘密均被收集。报告描述了 Defender 排除项及安装为 RuntimeBroker.exe；计划任务部分只确认代码能力，明确未观察到相关函数执行。

若有人执行过安装器，应先隔离及清理终端，再从干净设备撤销会话与暴露凭据。仅改密码可能仍允许被盗会话继续使用。进行任何钱包恢复行动前，应评估实际私钥暴露。排查清单给出网络指标与三个主要 SHA-256，并指向完整报告中更多样本、主机及仓库清单。来源未提供 CVE、软件补丁或已确认受害人数。
