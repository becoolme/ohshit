---
level: 4
date: '2026-12-14'
tags:
- Mailbird
- supply chain
- Windows
ecosystems: []
inTheWild: 'yes'
inTheWildNote: Mailbird confirms tampered official Windows packages delivered malware.
cves: []
title: Mailbird Next Windows installers and updates carried remote-access malware
summary: Mailbird confirms some Windows x64 4.38.2 installers and updates were tampered with. Version 4.39.1 detects and removes the identified malware, but cannot rule out other changes or prior access. Update, investigate affected hosts and protect accounts from a trusted device.
splash: Windows x64 users who installed or updated Mailbird Next 4.38.2; not every same-version package was malicious.
wipe: Install 4.39.1 or later, preserve alerts/logs, scan, secure accounts from a trusted device and consider a clean Windows reinstall.
fixed:
- product: Mailbird Next for Windows
  version: 4.39.1
  status: Detects/removes identified malware; does not establish complete host recovery
timeline:
- date: Dec 14, 2026
  title: Vendor discloses tampered Windows distribution packages
  body: The notice confirms some 4.38.2 x64 installers and in-app updates included broad-access malware. Version 4.39.1 is available for detection and removal; the complete malicious distribution window is not supplied.
checklist:
- title: Update through the official notice and stop using old installers
  hint: Independently open the vendor security notice and follow its official installation instructions for Mailbird Next 4.39.1 or later. Do not reinstall 4.38.2 or reuse an old installer. Preserve installer hashes, approximate installation/update dates, security alerts and logs with your IT team before cleanup. Both direct download and in-app updates can be involved; version 4.38.2 alone cannot identify an infected computer.
- title: Investigate alerts and restore affected Windows computers
  hint: The patch displays an in-app alert when it finds the identified malware. Update antivirus software, system security updates and threat definitions, then run a full scan without bypassing Windows warnings. A missing alert or clean scan is not proof of no compromise or prior data access. For an affected computer the vendor recommends a clean Windows reinstall from trusted media as an extra precaution; coordinate backups, evidence preservation and recovery with IT/security.
- title: Protect sensitive accounts from another trusted device
  hint: If malware is detected, change email and other sensitive passwords used on the computer from a trusted device. Revoke active sessions and app passwords where possible, review account activity and connected applications, and enable multifactor authentication. Malware removal does not itself invalidate copied credentials or sessions. The company cannot confirm whether potential access was used on any particular host.
- title: Hunt all three published indicators and block nonbrowser traffic
  hint: 'Block outbound access to bleakmidnight[.]com across applications and inspect endpoint, DNS and proxy logs. Separately monitor addwfdf[.]jkiuy[.]shop: it was embedded in the malware, but actual use is unconfirmed. Block the exact tampered x64 installer SHA-256 67d9798210bc4cd697856a794d58589d9a2209254bf036e773c282ab328ce91a. Replace literal [.] with dots only in security tools; do not visit these domains. Microsoft Defender for Endpoint domain blocking for nonbrowser applications needs Network Protection in block mode. Correlate matches with processes, timestamps and transfer evidence; a match alone does not prove compromise or data transfer, and incomplete logs can miss it.'
- title: Use official support and track the investigation
  hint: From a trusted device use the security notice’s Submit a request link and identify the Windows 4.38.2 incident. Supply approximate installation dates and alerts, never passwords or recovery codes. The vendor says potentially affected customers were informed, but publishes no victim total, complete compromise window, individual data-access finding or compensation result.
sources:
- name: Mailbird original Windows 4.38.2 security notice
  url: https://nextsupport.getmailbird.com/hc/en-us/articles/45749954894359-Security-notice-Mailbird-Next-for-Windows-4-38-2
  primary: true
  says: Full notice confirms tampered x64 download/update packages, corrected 4.39.1 detection/removal, account and Windows recovery guidance, all three indicators and limits on proving individual data access.
---

Mailbird confirms a supply-chain compromise of **some official Windows x64 installation and update packages for Mailbird Next 4.38.2**. Genuine and modified packages shared a version number, so that version alone is not an infection test. Both direct downloads and in-app updates were potentially affected; Mac and mobile were excluded. The December 14 vendor notice provides a primary confirmation of malicious distribution, supporting L4. It supplies no CVE or complete distribution window.

**4.39.1 is a targeted detection/removal patch**, not proof that an affected computer is fully recovered. It alerts on the specific malware it finds. The malware allowed broad potential access rather than automatically accessing email/data on installation, and Mailbird cannot establish whether that access was used on any individual computer. Do not convert infection into a confirmed data-theft count, or absence of an alert into proof that nothing was accessed.

The company removed identified affected downloads from their public URLs and notified Cloudflare and DNS providers. Its recovery advice includes current antivirus scans, account protection from a trusted device and a clean Windows reinstall as an extra precaution for affected hosts. Preserve evidence before cleanup. The notice lists two domains with different evidentiary roles and one exact installer hash; all three appear in the hunting step. No affected-user count, public technical root-cause detail or completed compensation is established.
