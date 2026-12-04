---
title: CNCERT reports SilverFox G04 fake installers controlling 42,540 devices
level: 4
date: '2026-12-04'
tags:
- SilverFox
- Gh0st
- fake installers
- Windows
summary: CNCERT reports 42,540 controlled devices in China during November 17–29 in the SilverFox G04 campaign. Fake VPN and
  office installers deliver an in-memory Gh0st RAT; functional decoy software and code signatures do not establish safety.
splash: Windows users who run G04’s fake VPN, translation or office installers from poisoned search results; vendor compromise
  is not shown.
wipe: Isolate suspected endpoints, preserve evidence, scan all listed indicators and remove persistence; obtain software through
  verified channels.
inTheWild: 'yes'
inTheWildNote: CNCERT reports observed G04-controlled devices and analyzes deployed Gh0st samples.
cves: []
fixed: []
timeline:
- date: Nov 18, 2026
  title: Daily online controlled-IP count peaks
  body: CNCERT’s later report gives 8,062 for the peak day inside its November 17–29 monitoring interval; this is not a count
    of people.
- date: Nov 29, 2026
  title: Reported monitoring interval ends
  body: Across November 17–29 CNCERT reports 42,540 controlled devices in China, 69 related domains and 36 active C2s. These
    are window-specific observations, not a global final victim total or proof every endpoint is still controlled.
- date: Dec 4, 2026
  title: CNCERT publishes G04 analysis and response guidance
  body: The report groups related fake-installer chains using shared loading, persistence and infrastructure evidence, and
    publishes detection indicators. Earlier activity traces to May; December 4 is this public report’s date, not the intrusion
    start.
checklist:
- title: Stop suspect installers and isolate affected hosts
  hint: Use verified app stores or an independently checked vendor source, not a search advertisement or lookalike download.
    A working VPN/office client can be a decoy. If the suspect package ran or its abnormal shortcuts/directories appear, disconnect
    the host, preserve evidence for your response team and scan it. Do not execute a sample to check it.
- title: Hunt and block the complete published network set
  hint: 'Section 8’s three indicator tables contain 79 rows: 18 delivery entries, 29 C2 entries and 32 SHA-256 entries. Use
    the original report for every hash and description; the network list here also includes explicit names/IPs from the narrative
    tables. 2026yiwaiwai.oss-cn-hongkong.aliyuncs.com; 888.xasf03.com; 9.vmnet.bond; aahjx210.oss-ap-southeast-1.aliyuncs.com;
    aidownfo.oss-cn-hongkong.aliyuncs.com; clashmetawep.com.cn; dgwhxgnf.com; downforhello.oss-cn-hongkong.aliyuncs.com; fynniu.timezoneapi.net;
    fypo.icchina.net; fypo.timezoneapi.net; ghxc5sjg.com; gwditjdcgrbz.com; hamihuimi.com; haonan8.com; laicaishuli.com; lioqx.mscld.me;
    mtjudxk.com; pobaby3.com; quickq.beer; quickqim.com; quickqvpngw.oss-accelerate.aliyuncs.com; rfndfwerhfgnsdg40.com; rytnfcbrtenc45.com;
    sangbiao11.com; traneasygw.com.cn; vmnet.date; www.ghxc5sjg.com; www.jtf21tmx.com; www.mtjudxk.com; www.qulckq.net; www.xiakjhhg.com;
    www.xqggwah3.com; xasf35.com; xasf37.com; xasf38.com; xbxhjdnnx.com; xiazailianjie.com; xqggwah3.com. IPs: 103.116.133.154;
    104.143.33.9; 104.143.42.100; 143.92.36.169; 143.92.36.193; 154.86.20.253; 154.86.20.75; 154.86.20.79; 154.92.5.69; 180.178.33.246;
    206.119.101.129; 206.119.101.229; 206.119.101.231; 206.119.101.232; 206.119.102.16; 206.119.102.17; 217.20.50.153. Delivery
    entries (including the earlier download-chain table): quickqim[.]com/download.html; quickqim[.]com; quickqim[.]com/download.php?page_id=62&version=windows-win10-11;
    quickqvpngw.oss-accelerate.aliyuncs[.]com/Win-quickq.zip; xiazailianjie[.]com/Win-quickq.zip; quickqim.com/xiazai.html;
    www.qulckq.net/xiazai.html; quickq[.]beer; traneasygw.com[.]cn; traneasygw.com[.]cn/download.php?page_id=80&version=windows-win10-11;
    clashmetawep.com[.]cn; lioqx.mscld[.]me/3kCAjK.zip?OSSAccessKeyId=LTAI5tNqDJQa1TbJB9axfYxa&Expires=1789528019&Signature=R5vTz2uXRzUE8jRH%2BKvDqrT6g4s%3D&response-content-disposition=attachment%3B%20filename%3D%223kCAjK.zip%22;
    xiazailianjie[.]com/Win-ClashX64.zip; xiazailianjie[.]com/SurfharkVPN.zip; xiazailianjie[.]com/WPS_Setup_X64.zip; aahjx210.oss-ap-southeast-1.aliyuncs[.]com/x64_YiEwaiwai_win10-11_2.7.81.zip;
    aidownfo.oss-cn-hongkong.aliyuncs[.]com/aisafe_Eyychat_ver554_fd_win64.zip; downforhello.oss-cn-hongkong.aliyuncs[.]com/tom_YIwaiwai_ainstaller_x64_win10_11.zip;
    2026yiwaiwai.oss-cn-hongkong.aliyuncs[.]com/todesk4.3.62.zip. The report also describes xasf04/05/11/12/13/15/17/22/23/27/28
    variants without spelling out full hostnames; do not invent suffixes. Domain and hardcoded-IP paths are alternatives:
    www.ghxc5sjg.com:80 uses roughly 30-second heartbeats, while 206.119.101.229:22 can bypass DNS blocking. A match alone
    is not proof of compromise; correlate process, file and connection evidence. Block specific malicious hosts/objects rather
    than entire shared cloud-storage providers.'
- title: Check persistence and Defender exclusions before cleanup
  hint: Inspect random-name directories under C:\msys64, C:\Drivers and C:\DGLogs; system-component copies such as cmstp or
    SnippingTool running outside system directories; shortcut names containing U+200E; and HKLM\SOFTWARE\Classes random-extension
    associations whose Shell\Open\Command points to a loader. Correlate PendingFileRenameOperations and all-user Startup placement.
    The report gives the mapped directory as C:\ProgramData\Microsoft\Windows\StartMenu\Programs and the destination as {random
    drive}\Startup\; preserve that reported spelling when comparing its artifacts, rather than assuming it is every host’s
    canonical Startup path. Alert on PowerShell Add-MpPreference -ExclusionPath, especially exclusions covering C:\Users,
    C:\Users\Public, C:\ProgramData, C:\Windows\System32 or C:\msys64. Preserve settings and memory evidence before your response
    team removes malicious persistence/exclusions and cleans or rebuilds the host.
- title: Correlate sample and signing evidence without trusting a signature alone
  hint: 'Compare the report’s full 32-entry SHA-256 table, including Win-quickq.exe SHA-256 176fb83e690dd3c9e4d59717da9e18ee007cb402982e0c18c0df380e3c142059
    ; its sample-details table also gives MD5 ecc9beb3b58b9e97c1574319f237e397. Example paths/files: C:\msys64\JRz94U\I3y2H\XiN5;
    Bgtc8G.exe; 8PJ9EOdA4.FX; lpFMnyt.vc6; QuiskQ.exe; eeVO.ico; Plugin64.dll; sihost.exe. The observed handshake starts with
    488d6424 and 08050000, with 300–560-byte packets. Signer names: HIGH MORALE DEVELOPMENTS LIMITED; Beijing Beingfungames
    Technology Co., Ltd.; Perfect World (Beijing) Software Technology Development Co Ltd. The report describes expired HIGH
    MORALE signing and other samples reported as passing signature checks, without specifying each check’s date; neither an
    expired nor a valid signature alone establishes infection or safety.'
- title: Scope credential exposure and verify eradication
  hint: The analyzed RAT can record keys, capture screens, read/write the clipboard, execute commands and load plugins in
    memory. Review accounts used on affected endpoints and unexpected sessions with your security team; rotate exposed credentials
    and revoke sessions from a clean device as warranted by evidence. Removing the decoy application is insufficient because
    loader files can survive uninstall and run on login. Confirm endpoint, persistence and network cleanup before reconnecting;
    the report gives no product patch version, individual-loss total or completed campaign-wide eradication.
sources:
- name: CNCERT original December 4 SilverFox G04 analysis, including all technical sections and IOC tables
  url: https://www.cert.org.cn/portal/yjtb/eydmtb/2026/12/660bc25d696f4ab1ab8b396c4a7edc4f.htm
  primary: true
  says: 'CNCERT monitoring with DBAPPSecurity analysis: November 17–29 controlled-device/IP statistics, fake installers, Gh0st
    loading/persistence, dual C2, reused signing identities, 18 delivery/29 C2/32 SHA-256 rows and response guidance. Observed
    activity traces back to May; no legitimate-brand release compromise or universal fixed version is established.'
---

CNCERT’s December 4 report identifies the SilverFox “Grey Parrot (G04)” cluster through related fake-installer chains. It reports 42,540 controlled devices in China during November 17–29, with a daily online controlled-IP peak of 8,062 on November 18. Device counts, online IPs and people are different units; the report does not quantify unique people, financial losses or a global final total. This disclosure covers a specifically analyzed cluster and monitoring interval, not every SilverFox campaign.

Attackers poison search results for VPN, translation, customer-service and office tools. A user must run the attacker-supplied Windows installer; merely using the legitimate brand is not the stated prerequisite. The package supplies a usable decoy while altered system-component loaders decrypt a PNG-carried payload and inject Gh0st into memory. Random file associations and Startup placement provide persistence; Defender exclusions hinder scanning. Blocking a domain alone misses the hardcoded-IP fallback.

The report associates twelve delivery chains and three signing identities. It describes access to signing keys based on validated samples, but does not establish how those keys were obtained or that the named publishers’ infrastructure or legitimate releases were compromised. The example HIGH MORALE certificate expired in 2023; the report also lists the Beingfungames certificate ending November 8, 2026, while describing passing signature checks without their dates. Preserve those statements without turning them into a current certificate-validity or revocation assessment.

Earlier activity traces to May 2026. There is no CVE, supported-version matrix or universal software patch in the report: response is endpoint isolation, evidence preservation, indicator-based hunting, persistence/exclusion cleanup and credential scoping. A working decoy, a clean-looking signature or absence of a single listed indicator does not establish that a host is clean.
