---
title: WindowsHostService 木马边挖矿边窃取 AI 工具凭据和浏览器会话
summary: CVERC 报告在中国境内发现 Windows 木马，可利用 CPU／GPU 挖矿，并窃取 Claude Code、Cursor、即时通信及浏览器凭据。报告给出网络、文件和持久化指标。应隔离感染主机，撤销暴露的会话和凭据，恢复被篡改的安全设置。
splash: 受感染的 Windows AI 开发终端；主机保存的 Claude Code、Cursor、浏览器及即时通信会话存在风险。
wipe: 隔离感染主机，在可信设备撤销暴露的会话和令牌，清理持久化并恢复被篡改的安全设置。
inTheWildNote: CVERC 报告在中国境内检测到木马；受害者及被盗数据总量未知。
timeline:
  - date: 2026年12月28日
    title: CVERC 发布预警及完整样本分析
    body: 应急中心与国家工程实验室报告在中国境内的检测发现，公布指标和清理指引；没有给出感染起始日期、传播渠道或受害者总量。
checklist:
  - title: 隔离可疑主机并保全证据
    hint: 结合终端及网络遥测调查 WindowsHostService.exe 活动。所分析样本的 SHA-256 为 7e27e46563f57cd18db382d6ff6b4e8f68b90e669376e9776b4f8b0c13662e95，MD5 为 210c695869c707399f0332ec58d25350。恢复前隔离已确认感染的主机，保留相关文件／日志用于事件响应，并阅读 CVERC 完整报告。仅文件名或其他指标命中不能证明失陷。
  - title: 排查并封锁已公布网络端点
    hint: '报告给出 11 个端点：wss[:]//2-shared-ai[.]com:443/ws，以及 https[:]//1xx2-ai-xx[.]giize[.]com/data.txt、https[:]//2xx2-ai-xx[.]giize[.]com/data.txt、https[:]//3xx2-ai-xx[.]giize[.]com/data.txt、https[:]//4xx2-ai-xx[.]giize[.]com/data.txt、https[:]//5xx2-ai-xx[.]giize[.]com/data.txt、https[:]//6xx2-ai-xx[.]giize[.]com/data.txt、https[:]//7xx2-ai-xx[.]giize[.]com/data.txt、https[:]//8xx2-ai-xx[.]giize[.]com/data.txt、https[:]//9xx2-ai-xx[.]giize[.]com/data.txt 和 https[:]//10xx2-ai-xx[.]giize[.]com/data.txt。结合主机证据关联代理／DNS／防火墙历史；CVERC 另建议封锁 *.giize[.]com，须核对合法依赖。请求标记为 /api/boot/event、/api/tasks/update-exe、/api/tasks/run-file、/api/tasks/payload?minerType=、/api/cookies/upload?device=、/api/cookies/tool-info/、/api/cookies/tools/、/api/discord/upload?device=、/api/cursor/upload、/api/claude/upload 和 /api/telegram/upload?device=。请求头包括 User-Agent MinerClient/1.0、X-Device-Ts、X-Device-Auth、X-Proxy-Ts 和 X-Proxy-Auth。单独命中不构成失陷证明。'
  - title: 核对完整主机标记并清除已确认的持久化
    hint: '除两个样本哈希，CVERC 完整 PDF 的指标和清理章节还列有多项主机／请求标记。检查 LOCALAPPDATA、APPDATA 和 ProgramData 下的 Microsoft\Windows\Caches\1C212048；以及 NtSvcF753.exe、RuntimeBroker6A2D.exe、UpdXXOCVGPM.exe、WindowsHostService.exe、RuntimeHost.exe、NtSvcF753.lnk、wsc.ps1、wsc.cmd、client.pid、c.dat、m.dat、p.dat、su.dat、d.id、identity.key、cache.bin、csroot_*.cer、ccv.exe 和 mzcv.exe。另核对 desktop.ini:msid、Global\{D4E7F2A1-3B5C-4E6D-8A9F-1C2D3E4F5A6B}、Global\MS_*、Global\WSHU* 及窗口类 N8F3A1C2B9D04E17。关联四项任务 Windows Update Monitor、Windows Update Background Worker、Windows Update Health Handler、System Security Initialization，以及以 SYSTEM 运行 wsc.ps1／wsc.cmd 的任务、HKCU\Software\Microsoft\Windows\CurrentVersion\Run 和启动目录链接。调查 InstallUtil.exe、RegAsm.exe、RegSvcs.exe、MSBuild.exe、AppLaunch.exe、AddInProcess.exe、aspnet_compiler.exe 的异常 WebSocket／Stratum 活动，仅终止并清除已确认的恶意进程和持久化，不能只因同名就删除合法工具。使用 PDF 完整 YARA 规则；其字符串包括 WindowsHostService.pdb、HXPROF=share2、WUBE40、CertAddEncodedCertificateToStore、SetPerTcpConnectionEStats、sqlite3_open_v2、BCryptDecrypt 和 SetKernelObjectSecurity。另有命令标记 --jrdzqihe、--byqepa=，以及 SecurityHealthHost-StratumLock。单独命中不能证明感染。'
  - title: 恢复安全控制并清除伪造信任锚
    hint: 检查未授权 Defender 排除项，尤其是 C:\ 和 Caches，以及 HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions 和 Notifications\DisableNotifications。恢复经批准的 UAC 基线；CVERC 给出的默认值为 ConsentPromptBehaviorAdmin=5、PromptOnSecureDesktop=1。清除恶意 RuntimeCache、RuntimeCache-v6 和 SecurityHealthHost* 防火墙规则。在 certlm.msc／certmgr.msc 的受信任根证书中检查伪造 NVIDIA Corporation 证书、OU=WUBE40 和 csroot_*.cer，核实来源后再移除。伪造名称不代表 NVIDIA 分发了木马。
  - title: 恢复工作前撤销已复制的会话和凭据
    hint: 在可信设备重置并撤销受影响的浏览器会话、Discord 令牌、Telegram 会话、Claude Code／Anthropic API 或 OAuth 凭据，以及 Cursor 账户令牌。木马针对 USERPROFILE 下的 .claude\.credentials.json、APPDATA 下的 Cursor\User\globalStorage\state.vscdb 及浏览器 Cookie。重新签发必要凭据，并检查账户活动、私有代码库访问及令牌用量。移除可执行文件不会使已复制凭据失效。隔离及凭据处置后完成备份与系统恢复，通过官方渠道获取工具，并在可访问时参考所链接的安全保养清单。
sources:
  - name: CVERC 12 月 28 日原始预警
    says: 报告在中国境内检测到相关木马、AI 开发环境目标、挖矿及凭据风险，建议隔离、更换凭据和恢复。未给出规模、初始入口或已确认损失总量。
  - name: CVERC 完整样本分析
    says: 15 页原始报告给出样本身份、七款支持的挖矿程序、AI／即时通信／浏览器窃取能力、完整网络／主机／请求指标、持久化及安全设置篡改，以及会话／凭据撤销。
---

CVERC 与计算机病毒防治技术国家工程实验室报告在中国境内发现一款多功能 Windows 木马，伪装为 **WindowsHostService.exe**，针对 AI 开发环境。样本可利用 CPU／GPU 运行七款挖矿程序、窃取浏览器 Cookie，以及收集 **Claude Code、Cursor、Discord 和 Telegram** 的凭据或会话。这些是已观察到的样本能力，报告没有证明每名感染用户的每类数据都被盗。

样本向合法 .NET 宿主进程注入，使用多种持久化手段，可修改 Defender、UAC 和防火墙设置，并植入带有厂商名称的伪造受信任根证书。资源节流及避让监测工具意味着仅凭可见负载低不能排除感染。报告公布了防御指标和 YARA 规则；规则的 12 月 14 日元数据不能确定感染或公开披露日期。

公开预警日期为 **12 月 28 日**。感染途径、受影响规模、攻击者及已确认被盗数据／经济损失总量仍未知。本文以 L3 记录针对常用开发凭据的已检测木马；不能据此认定 Claude、Cursor、NVIDIA 或其分发基础设施遭入侵。当前重点是隔离主机、撤销已复制会话／机密、恢复被修改的安全配置，而非将其作为软件版本补丁处理。
