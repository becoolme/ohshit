---
title: WindowsHostService malware targets AI-tool credentials and browser sessions while mining
level: 3
date: 2026-12-28
tags: [Windows, malware, Claude Code, Cursor, credentials]
summary: CVERC reports Windows malware found in China that mines with CPU/GPU resources and can steal Claude Code, Cursor, messaging and browser credentials. Its report supplies network, file and persistence indicators. Isolate infected hosts, revoke exposed sessions and credentials, and restore tampered security settings.
splash: Infected Windows AI-development endpoints; Claude Code, Cursor, browser and messaging sessions stored on those hosts are at risk.
wipe: Isolate infected hosts, revoke exposed sessions and tokens from a trusted device, and clean persistence and tampered security settings.
inTheWild: 'yes'
inTheWildNote: CVERC reports malware detections in China; victim and stolen-data totals are unknown.
timeline:
  - date: Dec 28, 2026
    title: CVERC publishes its warning and full sample analysis
    body: The response centre and national engineering laboratory report detections in China and publish indicators and cleanup guidance. No infection start date, distribution channel or victim total is given.
checklist:
  - title: Isolate suspected hosts and preserve evidence
    hint: Use endpoint and network telemetry to investigate WindowsHostService.exe activity. The analysed sample SHA-256 is 7e27e46563f57cd18db382d6ff6b4e8f68b90e669376e9776b4f8b0c13662e95 and MD5 is 210c695869c707399f0332ec58d25350. Isolate confirmed infections before recovery, retain relevant files/logs for incident response and review the full CVERC report. A filename or other indicator match alone does not prove compromise.
  - title: Hunt and block the published network endpoints
    hint: 'The report gives 11 endpoints: wss[:]//2-shared-ai[.]com:443/ws and https[:]//1xx2-ai-xx[.]giize[.]com/data.txt, https[:]//2xx2-ai-xx[.]giize[.]com/data.txt, https[:]//3xx2-ai-xx[.]giize[.]com/data.txt, https[:]//4xx2-ai-xx[.]giize[.]com/data.txt, https[:]//5xx2-ai-xx[.]giize[.]com/data.txt, https[:]//6xx2-ai-xx[.]giize[.]com/data.txt, https[:]//7xx2-ai-xx[.]giize[.]com/data.txt, https[:]//8xx2-ai-xx[.]giize[.]com/data.txt, https[:]//9xx2-ai-xx[.]giize[.]com/data.txt and https[:]//10xx2-ai-xx[.]giize[.]com/data.txt. Correlate proxy/DNS/firewall history with host evidence; CVERC also recommends blocking *.giize[.]com, which requires checking legitimate dependencies. Request markers are /api/boot/event, /api/tasks/update-exe, /api/tasks/run-file, /api/tasks/payload?minerType=, /api/cookies/upload?device=, /api/cookies/tool-info/, /api/cookies/tools/, /api/discord/upload?device=, /api/cursor/upload, /api/claude/upload and /api/telegram/upload?device=. Headers include User-Agent MinerClient/1.0, X-Device-Ts, X-Device-Auth, X-Proxy-Ts and X-Proxy-Auth. A match alone is not proof.'
  - title: Check the full host marker set and remove verified persistence
    hint: 'Beyond the two sample hashes, CVERC lists many host/request indicators in its complete PDF IoC and cleanup sections. Check Microsoft\Windows\Caches\1C212048 under LOCALAPPDATA, APPDATA and ProgramData; NtSvcF753.exe, RuntimeBroker6A2D.exe, UpdXXOCVGPM.exe, WindowsHostService.exe, RuntimeHost.exe, NtSvcF753.lnk, wsc.ps1, wsc.cmd, client.pid, c.dat, m.dat, p.dat, su.dat, d.id, identity.key, cache.bin, csroot_*.cer, ccv.exe and mzcv.exe. Also check desktop.ini:msid, Global\{D4E7F2A1-3B5C-4E6D-8A9F-1C2D3E4F5A6B}, Global\MS_*, Global\WSHU* and window class N8F3A1C2B9D04E17. Correlate the four tasks Windows Update Monitor, Windows Update Background Worker, Windows Update Health Handler and System Security Initialization, SYSTEM tasks running wsc.ps1/wsc.cmd, HKCU\Software\Microsoft\Windows\CurrentVersion\Run and Startup links. Investigate abnormal InstallUtil.exe, RegAsm.exe, RegSvcs.exe, MSBuild.exe, AppLaunch.exe, AddInProcess.exe and aspnet_compiler.exe WebSocket/Stratum activity; terminate and remove verified malicious processes/persistence, not legitimate tools merely sharing a name. Use the full PDF YARA rule; its strings include WindowsHostService.pdb, HXPROF=share2, WUBE40, CertAddEncodedCertificateToStore, SetPerTcpConnectionEStats, sqlite3_open_v2, BCryptDecrypt and SetKernelObjectSecurity. Further reported command markers are --jrdzqihe and --byqepa=, alongside SecurityHealthHost-StratumLock. A match alone does not prove infection.'
  - title: Restore security controls and remove forged trust anchors
    hint: Review unauthorized Defender exclusions, especially C:\ and Caches, plus HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions and Notifications\DisableNotifications. Restore the approved UAC baseline; CVERC gives ConsentPromptBehaviorAdmin=5 and PromptOnSecureDesktop=1 as defaults. Remove malicious RuntimeCache, RuntimeCache-v6 and SecurityHealthHost* firewall rules. In certlm.msc/certmgr.msc inspect trusted roots for forged NVIDIA Corporation certificates, OU=WUBE40 and csroot_*.cer; verify provenance before removing them. The forged name is not evidence NVIDIA distributed the malware.
  - title: Revoke copied sessions and credentials before resuming work
    hint: From a trusted device, reset and revoke affected browser sessions, Discord tokens, Telegram sessions, Claude Code/Anthropic API or OAuth credentials and Cursor account tokens. The malware targets .claude\.credentials.json under USERPROFILE and Cursor\User\globalStorage\state.vscdb under APPDATA, as well as browser cookies. Reissue necessary credentials and review account activity, private-repository access and token usage. Removing the executable does not invalidate copied credentials. Complete backup and system recovery after isolation and credential response, obtain tools through official channels, and review the linked security-maintenance checklist when accessible.
sources:
  - name: CVERC December 28 original warning
    url: https://www.cverc.org.cn/head/zhaiyao/news20261228-fhxmmbd.htm
    primary: true
    says: Reports detections in China, AI-development targeting, mining and credential risks, isolation, credential changes and recovery guidance. No scale, initial access channel or confirmed loss total.
  - name: CVERC full sample analysis
    url: https://www.cverc.org.cn/head/zhaiyao/fhxmmbd/CVERC-VAR-20261228.pdf
    primary: true
    says: Fifteen-page original identifies the sample, seven supported miners, AI/messaging/browser theft capabilities, all network/host/request indicators, persistence and security tampering, and session/credential revocation.
---

CVERC and the National Engineering Laboratory for Computer Virus Prevention and Control report finding a multifunction Windows malware sample in China. It masquerades as **WindowsHostService.exe** and targets AI-development environments. The sample can run seven mining programs across CPU/GPU resources, steal browser cookies and collect **Claude Code, Cursor, Discord and Telegram** credentials or sessions. These are observed sample capabilities; the report does not establish that every infected user lost each type of data.

The sample uses legitimate .NET host processes for injection and multiple persistence mechanisms. It can change Defender, UAC and firewall settings and install forged trusted-root certificates carrying a vendor name. Resource throttling and avoidance of monitoring tools mean low visible utilization does not clear a host. The report publishes defensive indicators and a YARA rule; the rule's December 14 metadata is not an established infection or public-disclosure date.

The public warning is dated **December 28**. The infection route, affected population, actor and confirmed stolen-data or financial-loss total remain unknown. This is L3 for detected malware targeting widely used development credentials; it is not evidence that Claude, Cursor, NVIDIA or their distribution infrastructure was compromised. The priority is host isolation, revocation of copied sessions/secrets and recovery of the altered security configuration, rather than treating it as a software-version patch.
