---
title: NCSC-NL reports a NemesIIS worm and CISA adds iis2bleed to KEV
level: 5
date: '2026-12-08'
tags:
- IIS
- ASP.NET
- HTTP.sys
- RCE
- secret exposure
summary: NemesIIS enables unauthenticated ASP.NET Framework RCE. NCSC-NL reports a worm. JPCERT/CC confirms cases in Japan. Unit 42 saw Sorry ransomware on Exchange. Huntress counted 3,395+ hosts. CISA lists the iis2bleed HTTP.sys leak and crash flaw. Patch, reboot, hunt persistence, rotate secrets, recover cloud identities and revoke sessions.
splash: IIS with ASP.NET Framework; HTTP.sys HTTP/2 or HTTP/3 services, with additional conditions for web.config theft and RCE.
wipe: Install both matching .NET Framework and Windows updates; reboot, investigate compromise, then replace exposed keys and credentials.
inTheWild: 'yes'
inTheWildNote: CISA lists both CVEs; Microsoft confirms both in revision history despite an HTTP.sys flag.
cves:
- id: CVE-2026-142748
  score: 9.8
  name: NemesIIS ASP.NET runtime-compilation code injection
  description: An unauthenticated request can inject code into ASP.NET Framework dynamic compilation. Researchers demonstrate RCE on stock IIS with ASP.NET enabled, without a custom ASP.NET site. .NET Core and .NET 5+ are not affected.
- id: CVE-2026-145705
  score: 7.5
  name: iis2bleed HTTP.sys range-response over-read
  description: HTTP/2 or HTTP/3 range handling can disclose serving-process memory. The web.config route requires an 8.3 short name and runAllManagedModulesForAllRequests not true; RCE additionally needs an explicit machineKey. Crashes and other cached-file leaks do not require that key.
fixed:
- product: .NET Framework 3.5 and 4.6.2–4.8.1 on supported Windows
  version: December 2026 .NET Framework security update
  status: Match both OS and installed Framework branch; full Microsoft KB/build mapping below; restart
- product: Affected Windows HTTP.sys, including Server Core
  version: December 2026 Windows security update
  status: Separate OS update required; standard and listed hotpatch KB/build mappings below
- product: Windows Server 2012 / 2012 R2 IIS with ASP.NET Framework
  version: none
  status: Researcher-affected; no fix listed in these vendor advisories; isolate or decommission
timeline:
- date: Dec 2, 2026
  title: Searchlight and OpenAI report NemesIIS to Microsoft
  body: The researchers jointly report the runtime-compilation chain; the December 8 initial disclosure withholds full details while defenders patch.
- date: Dec 8, 2026
  title: Microsoft releases separate .NET Framework and Windows fixes
  body: NemesIIS and iis2bleed become public. Microsoft initially marks both as not exploited; the researchers publish the HTTP.sys leak, RCE prerequisites and crash findings.
- date: Dec 9, 2026
  title: NemesIIS technical chain and exploitation report published
  body: Searchlight releases the full chain after a VulnCheck PoC and reports GreyNoise-recorded in-the-wild exploitation. CERT-EU issues advisory 2026-024 and recommends both patch families, compromise investigation and secret rotation. The cited material does not establish iis2bleed exploitation or a victim count.
- date: Dec 9, 2026
  title: CISA adds NemesIIS to KEV
  body: CVE-2026-142748 is added with a December12 federal remediation deadline and required forensic triage. This does not establish exploitation of CVE-2026-145705 or a victim count.
- date: Dec 9, 2026, 09:22 UTC
  title: Acronis dates its earliest identified malicious activity
  body: Its December10 version2 corrects the campaign start and reports follow-on implants, secret theft and a second wave without the common test marker. This is its telemetry boundary, not the global start.
- date: Dec 10, 2026
  title: Acronis expands recovery and persistence guidance
  body: Version2 is based on telemetry through December10 10:00 UTC. It describes a password stealer, a signed-Zoom/DLL-side-loading implant reinstalled by a five-minute watchdog, requests for cloud-identity credentials and key recovery after restoring backups.
- date: Dec 11, 2026
  title: Microsoft distinguishes the additional IIS OOB fix and full reboot
  body: Microsoft confirms active NemesIIS exploitation and directly observed ARTEX in many attacks; predicted ARTEX use against the separate IIS flaw is an assessment, not observed attribution. Its guidance distinguishes NemesIIS from CVE-2026-105519, fixed by the December10 Windows OOB update. Install the applicable .NET Framework update as well; the cumulative OOB Windows package supersedes the December8 Windows package, not the .NET fix. Restarting IIS or recycling pools is insufficient for the server update path.
- date: Dec 11, 2026
  title: Health-ISAC relays an iis2bleed exploitation report from a member
  body: The public alert reports CVE-2026-145705 exploitation but supplies no case-specific technical evidence. At the time, Microsoft marked the flaw unexploited and it had yet to appear in KEV.
- date: Dec 11, 2026, 22:31 UTC
  title: Huntress reports a larger bounded impact and continuing persistence
  body: Latest update reports at least3,374 servers in about3,051 organizations under1,591 partners; nearly a third had activity beyond initial exploitation. These are Huntress observations, not a global victim total or an independently combined count. Its initial text dates observations to Dec9; the later update retrospectively says Dec8.
- date: Dec 12, 2026
  title: Researchers report Sorry ransomware and revised bounded impact
  body: Unit 42 links its Exchange activity to CVE-2026-142748; the loader and encryptor run in memory through w3wp.exe and MSBuild.exe. The extension and note match the Sorry family. Unit 42 observed no lateral movement or exfiltration in this activity, not a finding about every attack. A separate Mallox attempt was blocked by endpoint protection. Huntress separately reports ransomware on unsupported Server 2012 R2 hosts returned to service; its 13:33 UTC snapshot covers at least3,395 servers in about3,066 organizations under1,584 partners, not a global total.
- date: Dec 12, 2026
  title: Separate operator records add fileless loaders and deeper credential-recovery risks
  body: SOCRadar’s global report and December 12 update to its first report distinguish two operations. Their scale figures come from attacker records, not independently confirmed victim totals. The global report adds an in-memory IIS loader; file scans and patching alone cannot establish eviction.
- date: Dec 13, 2026
  title: Microsoft supplies an Application Gateway portal regex correction
  body: A Microsoft reply on the WAF advisory corrects the first portal regex while the main example awaits revision. Use that correction, preserve the remaining rule structure and verify effective blocking; this temporary control does not replace patching.
- date: Dec 13, 2026
  title: Unit 42 observes repeat encryption and exploit hiding on its honeypot
  body: Four additional clusters on an unpatched Exchange honeypot include another Sorry deployment, hidden administrator creation, a disguised persistent miner and a failed miner attempt. Some attackers suppress exploit responses without patching; probe failures do not establish remediation. New Sorry capture confirms progress beacons with host and user names, not a quantified customer-data theft.
- date: Dec 13, 2026
  title: Unit 42 figures extend hunting beyond the text-only inventory
  body: The December12–13 cluster diagram supplies source addresses, FTP staging, mining relays and check-only scanners; it also depicts the miner changing to csc_worker.exe. A separate command diagram shows a blocked certutil download and attempted Base64 reconstruction. Scanner execution checks and failed payload delivery are distinct from successful implant execution.
- date: Dec 14, 2026, 06:17 UTC
  title: Etherscan discloses exploitation on some servers
  body: Its original status incident names NemesIIS and IIS2Bleed, confirms server exploitation and says patching, key/credential rotation and infrastructure hardening have begun. Scope and potential impact remain under investigation; it does not provide a per-CVE exploit trace or establish user-data theft, wallet compromise or financial loss.
- date: Dec 15, 2026
  title: NCSC-NL reports NemesIIS worm activity
  body: The agency reports large-scale exploitation of CVE-2026-142748 and a worm launching attacks from compromised systems. It gives no worm victim count. This does not confirm exploitation of CVE-2026-145705.
- date: Dec 15, 2026
  title: Trend Micro confirms partner portal credential exposure
  body: Trend Micro says a NemesIIS attack exposed some customers’ information from one IIS server. It reset every affected portal password and had identified no unauthorised logins using the leaked information as of its notice.
- date: Dec 15, 2026
  title: Luxembourg confirms a government intrusion tied to NemesIIS
  body: Luxembourg says an internet-facing social security inspectorate server was compromised on December 9 and additional systems were reached. Responders isolated affected systems, investigated and took steps to reinstall affected servers.
- date: Dec 16, 2026, 12:17 UTC
  title: Etherscan reports server remediation and a December 9–11 access window
  body: Etherscan says the affected web servers have been secured with patches, credential and key rotation, hardening and expanded monitoring. It reports no further sign of attacker activity as of December 14. The file review remains open.
- date: Dec 16, 2026
  title: CISA adds CVE-2026-145705 to KEV
  body: The iis2bleed entry has a December 19 U.S. federal remediation deadline, a forensic triage flag of No and unknown ransomware use. Microsoft’s December 16 revision also confirms exploitation, although its top-level API flag remains No.
- date: Dec 17, 2026
  title: Trend Micro clarifies the affected portal cohort
  body: Its revised notice identifies some registered users of the business Partner Portal as the affected group. It gives no total number of affected registrants.
- date: Dec 22, 2026
  title: JPCERT/CC reports NemesIIS compromises in Japan
  body: The response team found confirmed intrusions in two sets of targeted systems and reports internal data theft in a December 10 case.
- date: Dec 23, 2026
  title: Microsoft fixes NemesIIS update offering for Hyper-V systems
  body: The vendor corrected metadata that had prevented the December .NET Framework security updates from being offered to Hyper-V systems. Already-installed updates require no additional action for this correction; systems missing them must install the applicable updates.
- date: Dec 25, 2026
  title: CVERC publishes captured NemesIIS worm indicators
  body: The Chinese response centre reports self-propagation against exposed vulnerable IIS hosts, recurring scheduled tasks and HTTP/FTP payload retrieval. Its sample and indicator attachment add hunting evidence, not a new global victim or loss total.
checklist:
- title: Investigate exposed IIS hosts before returning them to service
  hint: Follow NCSC-NL’s decision tree and linked hunting guide. Identify systems exposed before the patches took effect, including direct-origin access, and treat exposed unpatched hosts as suspected compromises. Preserve available memory and logs from at least December 8; correlate IIS, WAF, proxy, endpoint, firewall and directory evidence. Check for unexpected configuration or application-pool changes, persistence, anomalous outbound traffic and access to key stores. An indicator match needs corroboration, and clean logs alone do not rule out memory-only activity. Isolate suspected hosts, investigate connected systems, and follow the existing patch, full restart, credential replacement and trusted recovery steps before reconnecting.
- title: Inventory the exposed runtime and HTTP.sys services
  hint: Check IIS Windows features for ASP.NET on .NET Framework, including Exchange and SharePoint hosts; a custom ASP.NET site is not required. Identify OS version/architecture and installed Framework branch, then match the vendor product rows below. For the HTTP.sys leak, check HTTP/2 and HTTP/3 at the origin, every site/application web.config and any configSource files, 8.3 names with dir /x, runAllManagedModulesForAllRequests and explicit machineKey settings. A CDN protocol test checks the CDN, not the origin. ASP.NET Core is outside NemesIIS and the machineKey route, but does not clear other HTTP.sys memory/crash exposure. The separate December10 OOB fix for CVE-2026-105519 is also required where applicable; see the linked companion incident for its nineteen Windows/Visual Studio mappings. These December8 thresholds do not prove protection against that later flaw.
- title: Install both applicable patch families and restart
  hint: Use the two Microsoft CVE advisories and the complete December CVRF KB/build mappings below. Install the .NET Framework update matching both Windows and the installed Framework line, plus the Windows HTTP.sys update; one does not fix the other. Follow third-party application update requirements and restart affected systems. Verify installed KBs and actual runtime/OS builds against the applicable Microsoft row, including eligibility for hotpatch alternatives. Do not use a single universal version threshold. Isolate or decommission affected unsupported systems with no listed fix. The CISA deadline for CVE-2026-145705 is December 19 for covered U.S. federal civilian agencies. Investigate possible compromise regardless of the KEV triage flag. Microsoft corrected the Hyper-V update offering on December 23. Recheck affected Hyper-V systems for missing December .NET Framework updates rather than treating an earlier empty update offer as proof of installation. Already-installed December updates need no additional action for this metadata correction; retain the existing investigation and recovery requirements.
- title: Use temporary controls only while arranging patching
  hint: For NemesIIS, use the linked Microsoft Azure WAF custom rule matching Front Door or Application Gateway/Containers and its CRS/DRS version; use the original JSON for deployment and JSON-decoded match values in the portal. For Application Gateway portal entry, Microsoft's December13 comment corrects the first regex; replace \342\200\234 with \x{e2}\x{80}\x{9c}, retaining the rest and the rule structure. The main example still has the old sequence. Confirm blocking and origin coverage; known-pattern rules can miss variants. If ASP.NET Framework is unnecessary, remove that IIS component. For iis2bleed, record current registry values, then set DWORD EnableHttp2Tls, EnableHttp2Cleartext and EnableHttp3 to 0 under HKLM\SYSTEM\CurrentControlSet\Services\HTTP\Parameters and reboot. This is host-wide, forces HTTP/1.1 and breaks gRPC; verify origin fallback to 1.1. Restore only recorded settings after patching and reboot. Blocking ~ or stripping 8.3 names alone only closes the short-name route and leaves over-read/crash paths.
- title: Preserve logs and investigate before relying on key rotation
  hint: 'NemesIIS hunting leads include unusually long URL paths, /.../, backslash-dot-dot-backslash sequences, (X(A)), encoded Unicode quotes %E2%80%9C/%E2%80%9D and line separators such as %E2%80%A8; inspect IIS/HTTP.sys logs and EDR for unexpected children of w3wp.exe, new files and web shells. For iis2bleed, correlate WEB~1.CON or other 8.3-name 404s with subsequent 206 replies to the same client; a malformed multipart Content-Range ending N-(N-2) is another clue. These are research hunting patterns, not validated universal IoCs: a match alone does not prove compromise and absent matches do not clear a host. Preserve evidence and escalate suspicious execution to incident response.'
- title: Close the leak, then rotate keys and other exposed secrets
  hint: 'After patching or closing the leak, investigate and replace explicit ASP.NET machine keys, connection-string passwords and other secrets in web.config/configSource or readable by the application-pool identity. A stolen key remains usable after patching; rotating before closing the leak can expose the replacement. Back up and check application-specific consequences: old ViewState/forms-auth tickets stop validating and old-key encrypted data may become unreadable. Single-server deployments can consider supported auto-generated keys; web farms need the same new key on every node. Follow application-vendor procedures and recheck functionality; rotation alone does not remove an existing web shell. Removing explicit keys does not prove existing registry-backed auto-generated keys were replaced; verify effective replacement using Microsoft-supported procedures.'
- title: Apply the scoped .NET configuration controls only while patching
  hint: 'Microsoft’s Dec11 guidance says to restrict access and apply the separate WAF rules for both CVEs. For NemesIIS on .NET Framework4.x, test disabling Switch.System.IO.UseLegacyPathHandling wherever enabled: runtime AppContextSwitchOverrides, appSettings AppContext.SetSwitch:Switch.System.IO.UseLegacyPathHandling, HKLM\SOFTWARE\Microsoft\.NETFramework\AppContext and startup AppContext.SetSwitch calls. If httpRuntime targetFramework is missing or ≤4.6.1, use an installed supported ≥4.6.2 target or an explicit false switch; compilation targetFramework alone does not disable it, and 4.8.1 is unavailable on Server2016/2019. Framework2.0–3.5 cannot disable legacy path handling. In all relevant apps, including site roots, turn off any compilation urlLinePragmas=true and Page/Control/Master LinePragmas=true. The default is false. These settings only address NemesIIS, can change app behavior and do not replace patch/reboot. Keep Defender cloud protection/EDR block mode and remove ASP.NET compilation-directory AV exclusions, checking both framework paths and tempDirectory overrides. For Exchange, install applicable updates, keep AMSI integration enabled and verify HttpRequestFilteringModule remains present. For SharePoint, install applicable updates and complete the Products Configuration Wizard; verify AMSI on every web application, activating the Antimalware Scanning feature on older configurable builds. Integration is mandatory from the September2025 Public Update. Keep Defender Antivirus active as the AMSI provider.'
- title: Correlate carrier access, compilation and key discovery
  hint: Preserve IIS logs, generated compiler files and EDR before cleanup. SACLs record access; they do not grant or deny permissions. Huntress recommends successful File System auditing plus a ReadData SACL on the relevant WinSxS aspnet_webadmin/default.aspx carrier; Event4663 AccessList %%4416 is more robust than requiring AccessMask exactly0x1. Add inheritable WriteData/AppendData SACLs on actual Temporary ASP.NET Files directories (both Framework/Framework64 and tempDirectory overrides); %%4417/%%4418 and Sysmon1/11/23 help correlate compiler writes and optional deleted-file archives. Correlate host, SubjectLogonId and a roughly10-second window rather than identical worker/compiler PIDs. ASP.NET registry key hunts need successful Registry auditing/SACLs, %%4416/%%4419 and same-process correlation with w3wp ancestry. Ordinary compilation or a carrier read alone is not proof; the benign read canary validated telemetry only, while compilation/YARA correlations remain candidate detections. Absence of a child process or a test marker does not clear a server.
- title: Remove reinstatement mechanisms and recover every exposed trust boundary
  hint: As a precaution, Acronis calls for investigation and supported machine-key replacement on every affected ASP.NET Framework IIS server exposed to the internet while unpatched or awaiting its required restart after December8, even without an alert; this does not prove every such host was compromised. Isolate suspected hosts and preserve volatile/log evidence before rebooting. Review Security4720/4732, unknown svc_iis<6hex> accounts, WinRM/RDP, IIS modules, web shells and Defender exclusions. Acronis lists WinComponent, WinUpdate and five-minute WinWatchdog tasks, WinComponent Run values/Startup link, winsvc.exe and signed zoom.exe loading WINMM.dll from %TEMP%\W<digits>; remove reinstatement tasks before deleting payloads and verify they do not return. Huntress also reports %TEMP%\EdgeComponentStaging Python, %Startup%\MicrosoftEdgeUpdate.cmd, <8hex>_svc.cmd and MicrosoftEdgeUpdateTask<4hex>. Patch/reboot before reconnecting; unsupported Server2012/2012R2 must remain isolated or migrate. Use supported recovery to replace explicit and auto-generated ASP.NET keys for every affected site, including after backup restoration. If the stealer ran, reset accounts used there, revoke sessions/tokens and check VPN/2FA enrollment. Investigate and contain exposed AWS/Azure/GCP workload identities with issuer-specific revocation/replacement and cloud-log review. Replace application/service secrets and certificates, check lateral movement, and prefer a trusted rebuild when integrity is uncertain; a restored image also needs patches and fresh keys. Assess applicable notification obligations without assuming all hosts or users suffered every observed action.
- title: Compare the complete Acronis campaign inventory
  hint: 'Acronis version2 lists22 network rows and9 SHA-256 hashes plus host artifacts; use the full linked PDF for hashes, paths and User-Agents. Network inventory: hxxp://149.104.111[.]71/x; hxxp://38.33.137[.]165:30858/Wmdrb; 38.33.137[.]165:21053 (/Swagger/Display/ver2/, /Swagger/Define/ver2/); hxxp://95.179.136[.]140:8443/ and /f; hxxp://132.243.175[.]158:8008/FinalNimAgent.exe and /filebase64; hxxp://45.39.198[.]18/install.ps1; c05.45-39-198-18.sslip[.]io:443; 151.2.181[.]218:443; hxxp://130.94.92[.]168/test.txt; hxxp://38.242.137[.]130:7000/get/J4I2BWp1pD/netsrv.exe; 129.226.91[.]205:8081; hxxps://webcast-lou-operating-fellowship.trycloudflare[.]com/py2bd/install_user.ps1; hxxps://github[.]com/BeichenDream/GodPotato/releases/download/V1.20/; 144.31.6[.]10:7444 and :443; hxxps://filebin[.]net/nemesiis2026/<name>.ps1; 179.43.175[.]22:443 and 179.43.175.22.nip[.]io; hxxps://179.43.175.22.nip[.]io/dl/avkiller_2d.zip, /dl/v8agent.exe, /dl/credscan6.ps1; hxxp://45.86.68[.]64/1.ps1; hxxp://130.94.109[.]54/x.ps1; friend-longest-interested-clients.trycloudflare[.]com; hxxp://182.255.88[.]100/install-1.bat; hxxp://2.57.122[.]129:9099/inst<digits>.hta. Also investigate application-pool requests to cloud metadata 169.254.169.254 and management.azure.com as legitimate endpoints abused for credential access, not malicious destinations. Match source, time, host and process; a match alone does not prove compromise and no match is not clearance. Scope controls to malicious URLs/paths; do not block all GitHub, filebin, Zoom or shared cloud services.'
- title: Compare Huntress indicators without treating every listed service as malicious
  hint: 'The linked Huntress CSV has45 distinct network-field values and20 SHA-256 rows representing19 distinct hashes; the blog supplies request/command patterns and later persistence context. Use both full originals for all non-network indicators. Network-field values: c05.45-39-198-18.sslip[.]io; kaquanhao.oss-cn-hongkong.aliyuncs[.]com; td-pool-01.f1push-eino.workers[.]dev; watchtowr[.]com; 129.226.91[.]205; 149.104.111[.]71; 194.36.178[.]241; 38.102.85[.]181; 45.39.198[.]18; 45.86.68[.]64; 104.243.43[.]115:443; 129.226.91[.]205:8081; 132.243.175[.]158:8008; 134.255.225[.]217:8082; 149.56.17[.]168:8384; 180.71.194[.]241:4999; 180.71.194[.]241:5999; 193.239.166[.]54:81; 38.242.137[.]130:7000; 59.96.60[.]100:6767; ftp://194.36.178[.]241/upsupx3.txt; hxxp://132.243.175[.]158:8008/FinalNimAgent.exe; hxxp://134.255.225[.]217:8082/get/IQUdpHFmpA/tesst.json; hxxp://134.255.225[.]217:8082/get/uicaNWXeUJ/netsrv.exe; hxxp://149.104.111[.]71/nw.exe; hxxp://149.104.111[.]71/x; hxxp://149.56.17[.]168:8384/t/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/Administrator_svc.ps1; hxxp://149.56.17[.]168:8384/t/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/EfsRuntime.cs.gz?v=904f2ba6d5a4d7d1; hxxp://149.56.17[.]168:8384/t/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/recovery-stage.ps1; hxxp://149.56.17[.]168:8384/u/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/Administrator_svc-result.json; hxxp://149.56.17[.]168:8384/u/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/recovery-stage.err; hxxp://149.56.17[.]168:8384/u/9bafd61523102b2ea0501f3a7b56f53a547aecbee3e5d180aaa85c265ae9aef5/recovery-stage.ok; hxxp://180.71.194[.]241:4999/s; hxxp://180.71.194[.]241:5999/s; hxxp://193.239.166[.]54:81/ip; hxxp://193.239.166[.]54:81/report; hxxp://193.239.166[.]54:81/report.php; hxxp://193.239.166[.]54:81/upsupx3.txt; hxxp://38.242.137[.]130:7000/get/J4I2BWp1pD/netsrv.exe; hxxp://45.39.198[.]18/install.ps1; hxxp://59.96.60[.]100:6767/f; hxxps://kaquanhao.oss-cn-hongkong.aliyuncs[.]com/svchost.exe; hxxps://pub-9156483da38d45109355f96a7ae12cc1.r2[.]dev/agent-windows.exe; hxxps://pub-9156483da38d45109355f96a7ae12cc1.r2[.]dev/agent-windows-stable; hxxps://un.info[.]np/users/app_protected_files/af8edbbd-f352-4266-b02d-8c58c5c2206b/profile/20261294730111.aspx. The blog additionally names MoneroOcean as a mining pool. This is a source inventory, not a block-all list: legitimate/shared domains and normal tools appear, including watchtowr[.]com; context and process ancestry matter. Single matches do not prove compromise. The CSV has truncated generic path fields and one URL-associated hash with an extra trailing A; use valid typed SHA-256 rows and the blog for that artifact, not the malformed association. Never retrieve listed payloads or alleged stolen material.'
- title: Correlate the Sorry indicators and in-memory execution chain
  hint: 'Preserve memory, IIS/EDR and process evidence; correlate w3wp.exe starting MSBuild.exe, the X-ATOUXL request header, short-lived project files, SQL Server/MySQL service stops and encryption. Absence of a ransomware executable on disk does not clear the host. Unit 42 publishes 13 indicator rows; network items and the complete associated inventory are: 168.144.137[.]247; 198.211.104[.]54; hxxp://198.211.104[.]54/data[.]js; X-ATOUXL; single_any; FileEncryptor20; C:\ProgramData\DeviceHealth_<10 hex characters>\project.xml; C:\Windows\SystemTemp\nemesis_url\main_<PID>.txt; C:\Windows\Temp\H_<6 hex characters>\*.txt; \Microsoft\Windows\DeviceHealth\D<ID>; README.md SHA-256 c172cb49d6d903249d222772f912abe5b8f0334d402eb0a7f8011ad4c949a7fe; qTox 7584478F2ACF7AA64AFFAA5A6D486B83706F1602B2C2617A60287B1FB12E9A284B369A2AD0F4; .sorry (.tmpab/.tmpac temporary files). Character counts, PID and ID in paths are patterns, not literal filenames. A single match does not prove compromise and no match does not clear a host; never retrieve payloads. Apply the isolation, patching, key/session recovery and trusted-restoration steps above; a blocked Mallox attempt does not establish that all ransomware chains were blocked.'
- title: Check Huntress one-shot launchers and Sorry recovery risks
  hint: 'Correlate immediate DeviceHealth task execution after registration, MSBuild.exe running its project as SYSTEM, csc.exe reading a temporary command file, cvtres.exe and schtasks.exe /Delete; creating that privileged task requires administrator rights. New artifacts include payload.dat, project.xml and task.xml under C:\ProgramData\DeviceHealth_<ID>\; C:\ProgramData\DeviceHealth_marker_<id>.txt; command files in randomly named C:\Windows\TEMP folders; FileEncryptor20.dll (WindowsUpgrade.Upgrade); mutex Global\WinSingle; and leftover C:\test\ paths. Investigate raw HTTP GET /favicon.ico to 198.211.104[.]54 with Host: google[.]com and a User-Agent beginning Chrome-; google[.]com is a spoofed Host value, not a thereby-established malicious destination. The port was not recovered and host/key data in the User-Agent is researcher inference. Use the complete Sorry inventory above and original analysis; never retrieve payload.dat. Tasks and staging files can self-delete. This is a one-shot launcher, not a reboot/logon persistence task or the other implants’ recurring watchdog. Keep unpatched/unsupported hosts isolated; complete trusted rebuild/migration, patches and key/session recovery before reconnecting. A match alone does not prove compromise and no match is not clearance. The published example is task D4fa56c1087 and C:\ProgramData\DeviceHealth_4fa56c1087\project.xml.'
- title: Investigate hidden access and ASP.NET-cache persistence
  hint: Unit 42’s December12–13 honeypot follow-up adds nms/nmsadm, dllhost.exe with EfsPotato, enabled RDP/WinRM and a self-deleting task renaming WinSxS default.aspx to defauIt.aspx (capital I); inspect those with logs and memory. For the YK/PHOENIX miner, inspect Temporary ASP.NET Files and preStartInitList.web for a DLL loaded at application-pool start; correlate ASPNET_Cache\iisexpress_worker.exe, renamed XMRig 6.27.0 and private TLS relays on ports such as 80/443/3000. No service/task/Run key is required for this cache persistence. Additional Sorry payload-URL headers are X-BEEWOS, X-XPRKPD and X-JBWHIR alongside X-ATOUXL; do not rely on a fixed header. Progress /favicon.ico requests to the previously listed payload host carry status/host/user in User-Agent. Chrome-2.exe miner/worm download attempts failed in this case and are not confirmed worm execution. HTTP 404 or empty HTTP 200 can reflect attacker lock-out, not patching; absence of alerts or a single indicator is not clearance, and one match alone is not proof. Preserve evidence, complete the patch/reboot/key/session-recovery steps above and verify trusted restoration before reconnecting.
- title: Follow the Etherscan incident through verified channels
  hint: Independently open status.etherscan.io and its security incident detail page for material updates. Etherscan says it will never request private keys, seed phrases or wallet recovery phrases; verify official sites and messages and treat unsolicited links or requests cautiously. Its server disclosure does not establish that user wallets or blockchain assets were compromised, and is not an instruction to send assets or disclose wallet secrets.
- title: Include the original diagram indicators in retrospective hunting
  hint: 'Unit 42 Figure2 lists 13 distinct addresses/ranges: hidden-admin source 112.25.169[.]110; Sorry sources 198.211.104[.]54 and 168.144.137[.]247; disguised-miner source 104.28.248[.]88; failed-delivery sources 89.40.145[.]75 and 135.148.169[.]50; anonymous-FTP second-stage host 45.12.53[.]205 with /gps[.]enc; payload/C2 198.211.104[.]54:80/data[.]js; mining relays 47.84.15[.]227:80, 210.91.119[.]144:80 and 149.28.144[.]228:443; check-only scanners 194.5.82[.]0/24, 132.243.219[.]70 and 91.121.223[.]40. Treat these as dated observations, not universally malicious ownership. The same figure adds csc_worker.exe after iisexpress_worker.exe. The chunk-delivery diagram shows hxxp://45.248.9[.]172:8518/image/tools/cve[.]exe, C:\Windows\Temp\svc.exe and %TEMP%\cve.exe_0.b64 / cve.exe_1.b64. The direct certutil download was blocked and reconstruction was attempted; do not label either a confirmed executed backdoor. Correlate logs, processes and network context, preserve evidence and never retrieve payloads. A match alone does not prove compromise; no match is not clearance. Keep all earlier indicators and patch/reboot/key/session/rebuild guidance.'
- title: Include both SOCRadar public indicator tables in hunting
  hint: 'The two original reports provide 23 SHA-256 rows (13 in the first, 10 in the global report); use both full tables for every hash, alias and host artifact. Public network/request indicators: User-Agent nemesiis-cve-2026-142748-poc; parameters p= with c=whoami, c=host or c=mk; responses NEMESIIS-RCE, NEMESIIS-PROBE-OK, WOK, NOAUTO, VK= and DK=; response headers X-NemesIIS and X-Marker; global response marker values zn[a-z0-9]{8} or zc[a-z0-9]{8}; loader headers X-K, X-Op, X-Exe, X-Args, X-Cmd, X-Sid and X-Dst; paths /a.aspx, /cache_y3rso1.aspx and /ui/resources/vcshell.jsp; POST bodies application/octet-stream. Also inspect hidden .aspx/.ashx and .q7x mappings, task \Microsoft\Network\svcn, task SysSh2, SQL Agent job hwmjob, services zc followed by at least 14 digits, and the full published Temp/ProgramData paths. The complete infrastructure IP list and exact exploit URL pattern are platform-gated, not available in the public text; do not treat this public subset as exhaustive or bypass access restrictions. Public exploit code and dual-use tools are included in the hash tables, and some artifacts belong to the operator server, not victims. Correlate request, memory, process and host evidence; a single match is not proof and absence is not clearance. Never retrieve payloads or alleged stolen collections.'
- title: Evict memory-only loaders and scope domain, cloud and adjacent-system recovery
  hint: 'Keep suspected hosts isolated. Have responders preserve w3wp.exe memory and logs before a recycle/restart destroys volatile evidence; then complete applicable patches/restarts and recycle every application pool on every exposed back-end node. The global report’s loader lives only in memory, so file scans can miss it; recycling does not revoke stolen keys or credentials and is not proof of full recovery. Where domain credentials were taken, use coordinated AD recovery: reset privileged/service accounts, review and revoke affected certificates and tickets, and follow Microsoft’s krbtgt procedure for writable DCs (not RODCs): two resets, 10 hours apart under default ticket lifetimes; with changed maximum ticket lifetimes, wait longer than those configured maxima. Do not apply a blind double reset to every IIS incident. Rotate affected instance-role/application credentials, revoke affected users’ refresh tokens, and review Entra sign-ins and Graph mail/file access. Investigate vCenter /ui/resources/ JSP files, xp_cmdshell abuse, unknown SQL Agent jobs and exposed sa credentials where those systems were reached. The report describes mixed initial footholds, not proof every adjacent-system intrusion used NemesIIS. Complete trusted restoration and verify the full affected identity boundary before reconnecting.'
- title: Change Trend Micro partner portal passwords reused elsewhere
  hint: Trend Micro reset the affected portal passwords. If you reused that password elsewhere, change it on each service. Watch for emails impersonating Trend Micro. Reach the Japan Partner Portal from a known bookmark, select the partner program and portal category, then the general partner program subcategory to contact support.
- title: Check the indicators from JPCERT/CC’s Japanese cases
  hint: Correlate IIS, endpoint, network and database evidence with connections involving 95.214.181[.]14 or 103.213.248[.]178 and unexpected numeric-named .aspx files in IIS content directories. Review credential use, access to network storage and database backups, and anomalous outbound transfers. Preserve evidence before remediation. A match alone is insufficient and absence of a match does not clear the host.
- title: Hunt the CVERC worm and recurring tasks
  hint: 'Review Task Scheduler definitions and execution history for WinDefUpd, WinDefUpdBoot, .NET Framework NGEN v3.5.30729.5420 and MicrosoftEdgeUpdateTaskMachineCore, recurring every 30 minutes or one hour; correlate outbound TCP 80/443 scanning and HTTP/FTP downloads with endpoint evidence. Domains: i.jiancai008[.]com, ftp.jiancai008[.]com, i.zhzy999[.]net, x.trustx[.]cc, x.tustx[.]cc. URL paths: /sys/cba.txt, /sys/abc.txt, /iispost.php. Files: iis.exe, sihosts.exe, dllhost.exe, iisadmin.exe.exe. Paths: %TEMP%\iis.exe, %PUBLIC%\iis.exe, %PUBLIC%\Music\upd\dllhost.exe, %WINDIR%\Fonts\iisadmin.exe.exe, %TEMP%\MicrosoftEdgeUpdate\iisadmin.exe.exe. File hashes (32 hex characters; first confirmed MD5 in Figure 1): 30e636d528db7ee819b965beb69abee1, 02275371e8403e24b85e649e7539f46e, d9cde4d1c2ecfcbcddba3d89990ff5f3, 9995b7fb1adbe6be3a6447393df5b733, 61c2f22fc4e39d3a80c7b7a0b747ce20, 0376a28fdb56621cfc2220eaf9e2c26d, 4d4931c8e685ba04ce269fda31245bd3, 99a5ef47b664cf1d7cb64726aacdb11b, af51c466dd0943d52dbbedb2866b06ac. Figure 1 additionally identifies sample SHA-256 3915ffe2f8f9bf922b3c2932bc36567d3502eb3d4ea39c6227ebb178715e5647. The attachment contains more than ten indicators; use its complete list and Figure 1 for additional sample fingerprints. Names, domains or hash matches alone do not prove compromise. Preserve evidence, isolate infected hosts and follow the existing patch, restart, secret/session replacement and trusted recovery steps; removing tasks alone is insufficient.'
sources:
- name: Searchlight initial NemesIIS disclosure
  url: https://www.slcyber.io/research/nemesiis
  primary: true
  says: 'December 8 disclosure: stock IIS with ASP.NET enabled is exploitable without a custom application; affected Server 2012–2025, joint December 2 report and delayed technical writeup.'
- name: Searchlight full NemesIIS research
  url: https://www.slcyber.io/research/nemesiis-writeup
  primary: true
  says: December 9 technical chain, existing Windows ASPX gadgets, public PoC and Searchlight report that GreyNoise recorded exploitation. The bare UTC clock is not assigned a guessed calendar day here.
- name: Microsoft CVE-2026-142748 advisory API
  url: https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2026-142748
  primary: true
  says: Critical 9.8 code injection, runtime-compilation prerequisites, restart requirement and .NET Core/.NET 5+ exclusion; December 9 exploitation confirmation and December 23 Hyper-V update-offering correction.
- name: Original iis2bleed research by the discoverers
  url: https://iis2bleed.com/
  primary: true
  says: December 8 original HTTP.sys over-read, conditions for cached web.config/explicit-key RCE, other cached-file exposure and crashes; full workaround, rotation, detection and KB/build tables. Lab demonstrations do not establish active attacks.
- name: Microsoft CVE-2026-145705 advisory API
  url: https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2026-145705
  primary: true
  says: Important 7.5 heap disclosure. December 16 revision confirms exploitation although the top-level Exploited field still says No. This CVE requires its own Windows update.
- name: Microsoft Azure WAF and upgrade guidance
  url: https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-142748-upgrade-guidance-and-azure-waf-mitigations/4580359
  primary: true
  says: December 8 upgrade/restart guidance and supplementary custom rules differentiated by Azure service and CRS/DRS generation; WAF complements patching. A December13 Microsoft reply corrects the first Application Gateway portal regex before the main example is updated.
- name: CERT-EU advisory 2026-024
  url: https://cert.europa.eu/publications/security-advisories/2026-024/
  primary: true
  says: December 9 public advisory corroborates the two distinct flaws, reports later NemesIIS exploitation, distinguishes prerequisites and requires patching, investigation and post-patch secret rotation. Read via ordinary public HTTP after web-reader failures.
- name: Microsoft December 2026 CVRF product/update inventory
  url: https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec
  primary: true
  says: Read-only CVRF inventory supplies every affected product mapping, standard update/hotpatch KB and fixed build reproduced below. No exploit or production-system change was executed.
- name: CISA KEV for NemesIIS and iis2bleed
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: NemesIIS added December 9, due December 12, forensic triage Yes. iis2bleed added December 16, due December 19, forensic triage No, ransomware use Unknown.
- name: Microsoft December11 exploitation and response guidance
  url: https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
  primary: true
  says: Distinguishes the two exploited CVEs, both applicable update families, full server reboot and post-compromise key/persistence handling.
- name: Acronis TRU NemesIIS campaign report, version2
  url: https://staticfiles.acronis.com/downloads/f4ac6eeae76bb39628ca00a8a0aa0c42
  primary: true
  says: Version2 datedDec10; telemetry through10:00UTC; corrected earliest observed activity, password stealer, self-reinstalling implants, complete network/hash/host inventory and post-compromise/cloud/session recovery. Does not prove every server had every payload.
- name: Huntress original NemesIIS investigation and full update history
  url: https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet
  primary: true
  says: Preserves Dec11 22:31UTC 3374-server snapshot; Dec12 13:33UTC update reports3395 servers/about3066 organizations/1584 partners, Sorry on reconnected Server2012 R2, one-shot task/loader and bounded communication inference, plus persistence, compiled-source/auditing and machine-key discovery guidance. Earlier limited no-theft observation is superseded by later recorded activity; count is not global.
- name: Huntress maintained public indicator CSV
  url: https://raw.githubusercontent.com/huntresslabs/threat-intel/main/2026/2026-12/20261210_IoC_NemesIIS.csv
  primary: true
  says: Researcher-maintained19 distinct typed SHA-256 values and45 distinct network-field values, with duplicate and noisy/truncated entries; same origin as its blog, not independent corroboration.
- name: Unit 42 NemesIIS investigation and December12 Sorry update
  url: https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
  primary: true
  says: December12 Sorry section supplies the in-memory chain and 13 indicator rows; its earlier no-exfiltration observation is scoped to that activity. December12–13 honeypot follow-up adds repeat encryption, progress beacons, hidden administrator creation, ASP.NET-cache miner persistence and failed deliveries. Separately reports a blocked Mallox attempt; exposure scans are not victim totals. Microsoft remains authoritative for product/fix scope.
- name: Health-ISAC December11 alert, public AHA copy
  url: https://www.aha.org/system/files/media/file/2026/12/Actively-Exploited-Microsoft-IIS-and-HTTP-sys-Flaws-CVE-2026-105519-CVE-2026-145705.pdf
  primary: true
  says: Relays a member report of CVE-2026-145705 exploitation without public case-specific technical evidence. The December 11 report predates CISA’s December 16 listing.
- name: Etherscan original security incident detail
  url: https://status.etherscan.io/incidents/q6ybsk24b2rw
  primary: true
  says: Posted December14 06:17UTC; server exploitation disclosed in the context of both named vulnerabilities, remediation initiated, scope/impact investigation ongoing and user anti-phishing guidance. Does not provide per-CVE traces, user-data or wallet-loss totals. The December 16 12:17 UTC update adds the access window and completed server remediation, with file review still open.
- name: Etherscan original public disclosure post
  url: https://x.com/etherscan/status/2132367269229711599
  primary: true
  says: Same vendor disclosure and status-detail link; not an independent evidentiary origin. The displayed edit time has no timezone and is not used as the incident timestamp.
- name: Unit 42 original four-cluster diagram, Figure 2
  url: https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/NemesIIS-Figure-2.jpeg
  primary: true
  says: 'Original image read directly: 13 distinct source/staging/relay/scanner addresses or ranges, exact ports/path, nmsadm/cache persistence and miner replacement. Check-only scanner traffic and failed delivery are labeled separately; not a victim count or universal malicious-address assertion.'
- name: Unit 42 original chunked-delivery command diagram
  url: https://unit42.paloaltonetworks.com/wp-content/uploads/2026/12/f3.png
  primary: true
  says: Shows the certutil download address, svc.exe path and Base64 chunk filenames; caption/text describe blocked direct download and attempted reconstruction, not successful backdoor execution.
- name: SOCRadar first operator analysis and public indicators
  url: https://socradar.io/blog/us-government-exploitation-nemesiis-cve-2026-142748/
  primary: true
  says: 'December 11 report, December 12 update and December 13 page revision: attacker-record counts, hidden shells, MachineKey theft and 13 public SHA-256 rows. Counts are explicitly not independently confirmed; full infrastructure IP feed is restricted.'
- name: SOCRadar distinct global operator analysis and public indicators
  url: https://socradar.io/blog/global-nemesiis-campaign-cve-2026-142748/
  primary: true
  says: 'December 12 report: operator-record claims of 532 loader hosts in 56 countries and 23 deeper intrusions with mixed footholds; fileless routing, stolen identities and 10 public SHA-256 rows. File names, not collection contents, underpin some findings; AI mostly supported reconnaissance.'
- name: Microsoft supported krbtgt forest-recovery procedure
  url: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password
  primary: true
  says: Writable-DC procedure, excludes RODCs; two password resets separated by 10 hours at default ticket lifetimes, or longer than changed configured maximum lifetimes. Used only for scoped domain-credential compromise recovery, not universal IIS remediation.
- name: NCSC-NL December 15 NemesIIS update and linked response guides
  url: https://www.ncsc.nl/en/alerts/update-active-exploitation-of-a-vulnerability-in-microsoft-net-framework-nemesiis
  primary: true
  says: Confirms worm activity and large-scale NemesIIS exploitation, with isolation, patch and restart, evidence preservation and credential recovery guidance; does not quantify worm compromises.
- name: Trend Micro partner portal breach notice, revised December 17
  url: https://www.trendmicro.com/ja_jp/about/announce/announces-20261215-01.html
  primary: true
  says: Attributes the leak to one IIS server and limits the affected group to some business Partner Portal registrants. Documents the password resets and guidance on reuse, phishing and individual notices.
- name: TrendAI customer protection infrastructure status
  url: https://success.trendmicro.com/en-US/solution/KA-0025508
  primary: true
  says: December 15 technical advisory says its SaaS customer protection infrastructure had not been affected and customer-facing product and service servers remained under assessment.
- name: Luxembourg government CERC announcement, December 15
  url: https://gouvernement.lu/fr/actualites/toutes_actualites/communiques/2026/12-decembre/15-reunion-cerc.html
  primary: true
  says: Confirms a December 9 NemesIIS compromise at the social security inspectorate and further access, with technical analysis continuing after containment measures.
- name: JPCERT/CC December 22 NemesIIS incident observations
  url: https://blogs.jpcert.or.jp/en/2026/12/ai_using_nemesiis.html
  primary: true
  says: Reports observed compromises in Japan, data theft in one investigated case and two network indicators. The target inventories are distinct from the confirmed attack counts.
- name: CVERC December 25 NemesIIS worm warning
  url: https://www.cverc.org.cn/head/zhaiyao/news20261225-NemesIIS.htm
  primary: true
  says: Captured self-propagating malware, recurring task names, scanning and payload retrieval; no victim or loss total. The original figures supply additional sample fingerprints.
- name: CVERC complete worm indicator attachment
  url: https://www.cverc.org.cn/head/zhaiyao/NemesIIS/iocs.txt
  primary: true
  says: Four filenames, five file paths, nine 32-hex file hashes, five domains and three URL path patterns. Figure 1 labels the first hash MD5 and supplies additional sample fingerprints.
updated: '2026-12-26'
---

These are two distinct platform vulnerabilities in the December 8 Microsoft release, grouped under CERT-EU advisory 2026-024. **NemesIIS** is a pre-authentication code-execution chain in IIS and ASP.NET on .NET Framework. It can use ASPX files already present on Windows, so the absence of a custom ASP.NET application is not a safe boundary. ASP.NET must be enabled; this does not mean every Windows installation is exposed. **ASP.NET Core and .NET 5+ are outside that flaw.**

**iis2bleed** is a separate HTTP.sys over-read. HTTP/2 or HTTP/3 range processing can disclose cached serving-process data or crash the host. For the demonstrated web.config route, the file must have an 8.3 short name and the site must not send every request through ASP.NET. An explicit machineKey is additionally required to turn that leak into the demonstrated ViewState RCE. Auto-generated keys are not in web.config. Blocking the short-name route does not fix other file leaks or crashes; the issue can affect HTTP.sys services beyond IIS.

The initial L4 assessment reflected the later **NemesIIS exploitation report** from Searchlight citing GreyNoise, together with public exploitability of a mainstream server platform. Microsoft's December 8 metadata initially says neither vulnerability was exploited. That dated vendor flag does not erase the later report. At that stage no iis2bleed exploitation or global victim total was established; the later Health-ISAC member report is distinguished below. The UTC clock in Searchlight's report lacks a separately stated calendar date, so no exact attack time is inferred.

For NemesIIS, Microsoft lists .NET Framework updates on supported Windows 10/11 and Server 2016–2025; researchers also identify Server 2012/2012 R2, for which these advisories list no fix. For iis2bleed, the vendor rows cover Windows 10 1809/21H2/22H2, Windows 11 24H2/25H2/26H1/26H2 and Server 2019/2022/2025, including Core. Server 2016 and Windows 11 23H2 are not listed for that second flaw; unexamined versions are not independently cleared by the researchers.

Install **both** applicable update families. The tables below reproduce all 12 current .NET update mappings and all 13 Windows standard/hotpatch mappings from Microsoft's December CVRF. Product/architecture eligibility and application-specific instructions must still be checked in the linked advisories. These mixed runtime and OS build numbers cannot share a version checker. An OS build sufficient for HTTP.sys does not establish that the matching .NET update is installed.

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
| Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems | KB5135659 (Hotpatch) | 10.0.26100.10185 |
| Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems | KB5135566 | 10.0.26200.10248 |
| Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems | KB5135659 (Hotpatch) | 10.0.26200.10185 |
| Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems | KB5135566 | 10.0.26300.10248 |
| Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems | KB5135659 (Hotpatch) | 10.0.26300.10185 |
| Windows Server 2025; Windows Server 2025 (Server Core installation) | KB5134635 | 10.0.26100.34029 |
| Windows Server 2025; Windows Server 2025 (Server Core installation) | KB5134633 (Hotpatch) | 10.0.26100.33917 |
| Windows 11 Version 26H1 for ARM64-based Systems; Windows 11 version 26H1 for x64-based Systems | KB5135564 | 10.0.28000.3779 |

The separate [Exchange OWA zero-day](/incidents/exchange-owa-zero-day/) still requires its own mitigation; these platform updates do not establish that CVE-2026-145693 is permanently fixed.

**December9–11 follow-up:** CISA added CVE-2026-142748 on December9, with a **December12** federal remediation deadline and required forensic triage; this does not confirm exploitation of the separate HTTP.sys flaw. Microsoft’s December11 guidance also distinguishes [CVE-2026-105519 and its December10 IIS OOB update](/incidents/iis-forms-auth-bypass/). The original December8 fixes above remain relevant to their own flaws, but do not alone clear the later IIS issue. Install the applicable .NET Framework update and the cumulative Windows OOB update; the latter includes December8 Windows fixes, not the independent .NET package. Follow full-server reboot instructions, not only an IIS restart or application-pool recycle, and investigate exposed secrets and persistence before declaring recovery.

Microsoft also directly observed ARTEX, an agentic offensive framework, in many NemesIIS attacks. Its later use against CVE-2026-105519 is a forecast, not a confirmed framework attribution. The observed post-compromise activity includes application-secret searches and attempted private-key export; correlate compilation, child processes and request evidence rather than treating a framework marker alone as proof.

Microsoft revised the NemesIIS update inventory on December9 to remove incorrectly listed rows. The current CVRF has twelve .NET mappings; the earlier Windows11 23H2 / KB5137286 row is removed here. That removal is not an independent finding that an unlisted configuration is safe; use the current advisory and lifecycle guidance for the actual host.

**Independent response telemetry:** Acronis version2 (December10, through10:00UTC) describes several toolsets and corrects its own earliest identified malicious activity to **December9 09:22UTC**. A second wave omits the familiar test marker; signed Zoom side-loading and a five-minute scheduled watchdog show why deleting an implant alone is insufficient. Stolen browser sessions, workload identities and auto-generated machine keys require their own recovery. A restored backup retains old secrets until they are replaced.

Huntress’s later update reports **at least3,374 servers in about3,051 organizations under1,591 partners as of December11 22:31UTC**. These are that provider’s telemetry boundaries, not worldwide counts, and must not be added to another vendor’s figures. Nearly a third had follow-on payloads, persistence or hands-on commands. Its original limited snapshot saw no credential theft/lateral movement in the data then held; later revisions describe secret access and other post-exploitation. The original observation starts December9, while the later recap retrospectively dates its first observations to December8; that difference is preserved rather than silently assigning one universal start. The latest update observes slower new compromises, not completed recovery, and reports reinfection within5–15minutes when unpatched hosts are reconnected.

The carrier-read auditing test used a benign canary, not a successful exploit validation. Ordinary dynamic compilation, a copied detection sample, a mining-pool domain or a tool name alone is not conclusive. Correlate request, carrier-read, compiler and subsequent behavior; absence of a shell child or on-disk web shell does not establish safety. These research findings concern NemesIIS; they do not independently establish exploitation of the separate HTTP.sys flaw or a confirmed relationship to the later IIS OOB vulnerability.

**December12 ransomware observation:** Unit 42 reports exploitation of a vulnerable Exchange server through NemesIIS to deploy ransomware whose `.sorry` extension and `README.md` note match the Sorry family. The attack loads a .NET assembly from a URL supplied through `X-ATOUXL`, then runs `FileEncryptor20` in memory through an `MSBuild.exe` inline task; staging files are quickly deleted. The observed Exchange application pools use LocalSystem, so those stages run as SYSTEM inside Microsoft-signed processes; this is not a claim that every IIS application pool uses SYSTEM. Database-service stops and encryption of Exchange/IIS directories can take mail web services offline.

The researchers **did not observe lateral movement or data exfiltration in this Sorry activity**; that does not rule out theft in other attacks or establish recovery of the environment. A separately observed Mallox ransomware attempt was blocked by endpoint protection and must not be described as the same successful encryption chain. Unit 42 does not attribute all these post-exploitation clusters to one actor or supply a global victim/loss total; internet-exposure measurements are not confirmed compromises. The existing Microsoft product/update mappings remain authoritative here rather than the report’s broader or inconsistent platform summaries.

**Independent Huntress follow-up:** Its December12 Update #8 reports ransomware in a limited number of Windows Server2012 R2 incidents: hosts had been isolated and organizations warned, then were returned to service before ransomware was deployed. Its cumulative snapshot as of **December12 13:33UTC** is **at least3,395 servers in about3,066 organizations under1,584 partners**. This is a new provider snapshot, not a number to add to the retained December11 figures or a worldwide total; those hosts are not identified as the same victim as Unit42’s Exchange case.

Huntress separates `task.xml` (task definition), `project.xml` (MSBuild inline loader) and `payload.dat`. Registration immediately triggers a SYSTEM launcher that subsequently deletes itself and staging files: it is **one-shot, not persistence that re-runs at reboot/logon**. Creating that task requires administrative rights, so it does not establish that every initial NemesIIS exploitation runs as SYSTEM. The researchers observed encryption and database-service stops; their suggestion that the raw HTTP User-Agent may carry host/key material remains explicitly an inference, not confirmed data exfiltration. An isolation alert does not replace actual removal from service, patching or migration; reconnecting before recovery is complete can expose the host again.

**December11 report:** In its public alert distributed by the AHA, Health-ISAC says a member reported active exploitation of **CVE-2026-145705**. It gives no case-specific technical evidence for independent validation. Microsoft still marked the flaw unexploited and KEV had yet to list it at the time.


**December14 named-victim disclosure:** Etherscan’s original status incident, posted at **06:17 UTC**, says its infrastructure review found exploitation on some servers in the context of NemesIIS and IIS2Bleed. Patching, security-key and credential rotation, and infrastructure hardening have been initiated; the scope and potential impact remain under investigation. The statement supplies no server count, per-CVE exploit trace, confirmed user-data theft, wallet compromise or financial-loss total. It therefore adds a named victim without proving that each flaw was independently exploited on every affected server. This is separate from the earlier Health-ISAC member report and does not turn provider telemetry into a worldwide total.

Etherscan asks users to verify official sites and communication channels and be alert for impersonation and phishing. It will never request private keys, seed phrases or wallet recovery phrases. Operational explorer status does not close the security investigation. The disclosure does not direct users to move assets, sign recovery transactions or provide wallet secrets.


**December12–13 honeypot follow-up:** Unit 42 observed four additional clusters on its unpatched Exchange honeypot: another Sorry encryption run, hidden-administrator creation, a disguised persistent miner and a failed miner attempt. The nms attacker renamed a WinSxS page and blocked later exploitation with HTTP 404; the YK/PHOENIX component hid exploit responses with an empty HTTP 200 unless a secret header was present. Neither is a patch. The hidden nmsadm account was not used in this case because RDP and WinRM were unreachable from the internet. PHOENIX loads a DLL through the ASP.NET compilation cache at application-pool startup, without a service, scheduled task or Run key. Repeated encryption occurred after the exploit path reopened; recovery cannot be inferred from a failed probe.

New Sorry network capture identifies changing payload-URL headers and progress beacons containing status, host name and user name. That narrows the earlier December12 no-exfiltration observation; it is not evidence of an undisclosed customer-dataset loss. The researchers found no cryptographic weakness permitting decryption. Chrome-2.exe miner/worm download attempts and the separate failed miner cluster did not result in payload execution on this honeypot. These are bounded observations, not a confirmed internet-wide worm or attribution of every cluster to one actor.

**Original-figure hunting correction:** The text-only inventory omitted network and file indicators visible in Unit 42’s diagrams. Figure2 distinguishes successful clusters, failed delivery and check-only scanners; its 13 distinct addresses/ranges and roles are now included in the checklist, alongside the separate blocked-download diagram’s address and filenames. The diagram also depicts a later miner replacement named csc_worker.exe. These are additions to the existing dated observations, not new victim counts, proof that every scanner installed malware or a claim that any listed infrastructure remains attacker-controlled today. The prior patch, isolation, key/session recovery and trusted-restoration requirements remain unchanged.


**SOCRadar’s separate operator-record analyses:** The first report’s December 12 update records 150 shells on 92 hosts at 78 organizations and code execution at 96 organizations, with 38 SYSTEM hosts. The global report claims memory-only loaders on 532 hosts in 56 countries and deeper intrusions at 23 organizations, with mixed footholds. These are unverified attacker-side records, not independently established victim totals; do not add them to Huntress telemetry. Some collection findings rest on filenames, not contents the researchers inspected. The reports find different infrastructure, tooling and victims, and no ransomware in these two operations; that does not retract the separate Sorry evidence. ARTEX was installed for the global operation’s largely reconnaissance work; the hands-on intrusions ran outside its task folders. Chinese-language notes do not establish nationality. Preserve memory before eviction, check all back-end nodes, and recover any stolen domain/cloud identities as well as patching. The public tables have 23 hash rows; their complete IP feed and exact exploit pattern are access-restricted.

**December 15 follow-up:** NCSC-NL identifies NemesIIS Autohunt activity from already compromised hosts. This is separate evidence from the failed worm download on Unit 42’s honeypot. The alert establishes propagation activity but does not quantify its reach; the existing Huntress total covers broader NemesIIS activity. The L4 assessment at that point reflected confirmed exploitation without attributing that total to Autohunt; the later CVERC sample evidence supports the L5 reassessment below. Check both the original .NET Framework fix and the later applicable Windows IIS update, then verify the full-server restart. The separate HTTP.sys assessment and patch requirements remain distinct.

**Trend Micro partner portal:** On December 15, Trend Micro reported that one IIS server leaked names, company names, email addresses, usernames and portal login passwords during a NemesIIS attack. The December 17 revision explicitly identifies the affected people as some registrants of Trend Micro’s business Partner Portal. The company took defensive measures and identified more than 50,000 group assets potentially exposed to the published attack method. That is a potential asset count. The company did not disclose the number of affected registrants. It began contacting affected registrants individually, reset all affected passwords and reported no unauthorised logins using the leaked details at the time of the notice. Its breach notice says the leak did not affect its products, services or contracts. Its separate December 15 technical advisory says TrendAI’s SaaS customer protection infrastructure had not been impacted and assessment of customer-facing product and service servers continued.

Luxembourg’s government confirmed on December 15 that NemesIIS was used on December 9 against an internet-facing server run by its General Inspectorate of Social Security. The announcement says additional administration systems and a technical server on the state network were accessed. GOVCERT and state IT responders isolated affected systems, investigated and undertook reinstallation measures. The government did not give a final data-impact assessment. This independently confirms a government intrusion and does not establish the scope of other reported campaigns.

**December 16 update:** Etherscan dates unauthorized access to December 9–11. It says it secured the affected web servers by applying Microsoft patches, rotating credentials and keys, hardening configurations and expanding monitoring. It reports no further sign of attacker activity as of December 14. Its review of involved files continues. Etherscan describes its explorer as read-only and says it does not hold user funds, private keys or seed phrases.

CISA added **CVE-2026-145705** to KEV the same day, confirming in-the-wild exploitation. The U.S. federal civilian agency remediation deadline is **December 19**, the forensic triage flag is No and ransomware use is Unknown. Microsoft’s December 16 revision also states that it has reliable evidence of exploitation. Its top-level API flag still says Exploited No, an internal metadata inconsistency rather than a lack of vendor confirmation. The KEV entry does not change Microsoft’s affected-product or update mappings. It does not identify a victim or remove the need to investigate systems exposed before patching.

**December 22 JPCERT/CC report.** JPCERT/CC found evidence of successful attacks against three systems in one recovered target inventory of 10,000 addresses and two in another inventory covering at least 145 systems. These are observations from separate investigations and do not establish a combined victim count. The affected servers had unexpected numeric-named ASPX files. In a December 10 case, the response team reports network credential theft and database data exfiltration within a period of less than five hours from reconnaissance to the end of the attack. It found automated tooling on an attacker server and could not establish whether every recovered file had been used. The report concerns CVE-2026-142748. It does not revise the separate HTTP.sys or December 10 IIS fixes.

**December 25 CVERC follow-up.** The response centre reports captured malware that propagates through NemesIIS, scans exposed vulnerable Windows/IIS servers and retrieves further payloads over HTTP or FTP. Recurring tasks distinguish this observation from the previously reported one-shot ransomware launcher. The notice supplies no confirmed victim count, loss total or attribution tying these samples to NCSC-NL’s Autohunt. The captured self-propagating worm now warrants L5 despite its unquantified reach; this does not establish exploitation of the separate HTTP.sys flaw. The new hunting item supplements the existing remediation and complete vendor patch mappings.

**December 23 patch-offering correction.** Microsoft says the December .NET Framework security updates were not being offered to Hyper-V systems and corrected the offering metadata. Check actual installation of the applicable updates. If already installed, this correction requires no further update action; it does not cancel the investigation, reboot or credential-recovery requirements for exposed hosts. No new replacement build is announced in this revision.
