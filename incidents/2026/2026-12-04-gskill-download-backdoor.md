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
summary: G.SKILL’s official download links distributed a trojanized lighting-software installer, according to original malware analysis. The checked RGB download page now lists only a manual; that does not establish completed remediation.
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
checklist:
- title: Stop using the affected download route
  hint: Do not run previously downloaded suspect installers. Await verified clean vendor distribution; a familiar filename or signed inner executable is insufficient.
- title: Investigate endpoints and network history
  hint: 'Hunt gskill[.]cfd, 91.219.238[.]66 and privatel11ayer[.]com; TechMaxliteTechSoft, Twake.exe, resources/app.asar, gui/main.js and gskill03. SHA-256: app.asar bf878c05d10404c1f778c4e72771f7dd3d5488e008ad1c1ad80fd6e21f556d29; gui/main.js 9ee40187db95128483518fb102b432e15ee9383c404342733c666a8d11d3d281. Correlate downloads, execution and logon persistence; a match alone does not prove compromise, and no match does not establish safety.'
- title: Recover machines that ran the malicious installer
  hint: Disconnect networking, preserve evidence, scan for additional payloads and favor a clean Windows installation. Change passwords from a clean device; removing the lighting utility alone cannot undo unknown remote commands.
sources:
- name: BleepingComputer original verification and malware analysis
  url: https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/
  primary: true
  says: Author independently verified altered links and analyzed the backdoor; vendor had not responded at publication.
- name: G.SKILL live RGB lighting-software download page
  url: https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family
  primary: true
  says: 'Read December 5: only the 2019 user guide remains in the download table; no incident statement or clean installer is established by this page.'
---

BleepingComputer analyzed an installer posing as Trident Z Lighting Control: an unsigned MSI used legitimate, unmodified Twake.exe to load malicious resources/app.asar and gui/main.js. The backdoor persists at logon, reports host/user identifiers and polls roughly every three minutes; commands can execute JavaScript or fetch more payloads. A signed host executable does not authenticate its adjacent archive. This demonstrated malicious distribution supports L4; RAM ownership or merely visiting the website does not establish infection.

No affected-user total, intrusion start, final payload inventory or verified clean software release is available in these sources. Domain registration is not the intrusion date. The live download-page change does not prove that previously affected machines are clean.
