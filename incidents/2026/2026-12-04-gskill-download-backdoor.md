---
title: G.SKILL download links redirected Windows users to a JavaScript backdoor
level: 4
date: '2026-12-04'
tags:
- G.SKILL
- supply chain
- Windows
- backdoor
ecosystems: []
summary: 'G.SKILL confirms malicious software-download redirection and says it removed links December 5 (UTC+8). Precautions cover downloads on/after November 30, not a confirmed intrusion start: do not run them; change passwords from a trusted device with the affected PC off. Users who executed files are strongly advised to clean-install Windows.'
splash: Windows users who ran a malicious installer reached through altered G.SKILL software download links.
wipe: Pause downloads; isolate affected PCs, preserve evidence and rebuild from trusted media. Change passwords from a clean device.
inTheWild: 'yes'
inTheWildNote: Original analysis confirms malicious distribution; the infection count is unknown.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Altered downloads and backdoor independently analyzed
  body: BleepingComputer publishes its own verification and sample analysis; intrusion onset and downloader count remain unknown.
- date: Dec 5, 2026
  title: Checked RGB download page lists only the user guide
  body: The live vendor page has no software rows. This observation is not a vendor recovery announcement.
- date: Dec 7, 2026
  title: Vendor confirms malicious downloads and issues dated precautions
  body: G.SKILL says it removed affected links on December 5 (UTC+8), with no exact time. It applies precautions to software downloaded on or after November 30; that is not a finding that compromise began then. Investigation continues and no verified clean installer or completed endpoint remediation is announced.
checklist:
- title: Stop using the affected download route
  hint: G.SKILL’s December 7 notice applies to software downloaded from its official website on or after November 30. Do not run those installers or executable files; preserve suspect downloads for investigation. This precautionary cutoff does not prove a November 30 intrusion start. Await verified clean vendor distribution; a familiar filename or signed inner executable is insufficient. For this download group, the vendor also advises changing potentially affected account passwords from a separate trusted device while the affected PC is powered off, even if execution has not been established.
- title: Investigate endpoints and network history
  hint: 'Hunt gskill[.]cfd, 91.219.238[.]66 and privatel11ayer[.]com; TechMaxliteTechSoft, Twake.exe, resources/app.asar, gui/main.js and gskill03. SHA-256: app.asar bf878c05d10404c1f778c4e72771f7dd3d5488e008ad1c1ad80fd6e21f556d29; gui/main.js 9ee40187db95128483518fb102b432e15ee9383c404342733c666a8d11d3d281. Correlate downloads, execution and logon persistence; a match alone does not prove compromise, and no match does not establish safety.'
- title: Recover machines that ran the malicious installer
  hint: Disconnect networking, preserve evidence and scan for additional payloads. G.SKILL strongly recommends a clean Windows installation if files downloaded during the precautionary period were executed. Change potentially affected account passwords on a separate, trusted device while the affected computer is powered off. Removing the lighting utility alone cannot undo unknown remote commands.
sources:
- name: BleepingComputer original verification and malware analysis
  url: https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/
  primary: true
  says: Author independently verified altered links and analyzed the backdoor; vendor had not responded at publication.
- name: G.SKILL live RGB lighting-software download page
  url: https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family
  primary: true
  says: 'Read December 5: only the 2019 user guide remains in the download table; no incident statement or clean installer is established by this page.'
- name: G.SKILL December 7 original security notice
  url: https://www.gskill.com/community/1502239313/1796637082/G.SKILL-Issues-Security-Notice-Regarding-Website-Software-Downloads
  primary: true
  says: Confirms malicious software-download redirection, removal of affected links December 5 (UTC+8), precautions for downloads on/after November 30, trusted-device password changes with the affected PC off, and clean Windows installation after execution. Investigation continues; no exact intrusion start, victim count or clean release.
updated: '2026-12-08'
---

BleepingComputer analyzed an installer posing as Trident Z Lighting Control: an unsigned MSI used legitimate, unmodified Twake.exe to load malicious resources/app.asar and gui/main.js. The backdoor persists at logon, reports host/user identifiers and polls roughly every three minutes; commands can execute JavaScript or fetch more payloads. A signed host executable does not authenticate its adjacent archive. This demonstrated malicious distribution supports L4; RAM ownership or merely visiting the website does not establish infection.

No affected-user total, intrusion start, final payload inventory or verified clean software release is available in these sources. Domain registration is not the intrusion date. The live download-page change does not prove that previously affected machines are clean.


**December 7 vendor confirmation:** G.SKILL confirms unauthorized modification of its official software-download links and says it removed the affected links on **December 5 (UTC+8)**. The notice gives no exact removal time. Its advice covers software downloaded **on or after November 30** as a precaution, not as a confirmed compromise-onset date. Do not execute those files. For this download group, it advises changing potentially affected account passwords from a separate trusted device while the affected PC is powered off. If the files were executed, it additionally strongly recommends a clean Windows installation. Link removal does not clean an already affected endpoint; the investigation and the extent of additional payloads or commands remain unresolved.
