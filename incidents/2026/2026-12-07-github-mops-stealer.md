---
title: Thousands of GitHub lure repositories distribute Mops Stealer installers
level: 3
date: '2026-12-07'
tags:
- GitHub
- Mops Stealer
- Windows
- malware
summary: Socket found at least 3,560 malicious GitHub repositories distributing a Windows installer that loads Mops Stealer to steal credentials, sessions, wallet files and AI-tool configuration. Infection requires running the payload. GitHub removed the campaign accounts by publication; 2,446 observed downloads do not establish infections.
splash: Windows 10/11 x64 users who execute fake setup files from password-protected GitHub lure ZIPs; browsing a repository alone is insufficient.
wipe: Isolate hosts that ran the installer, remediate persistence and Defender changes, and revoke sessions and exposed secrets from a clean device.
inTheWild: 'yes'
inTheWildNote: Socket observed malicious distribution; download counts do not establish infections.
cves: []
fixed: []
timeline:
- date: Nov 24, 2026
  title: Observed lure repositories begin appearing
  body: Socket dates its first confirmed example to November 24. Lures impersonate game tools, cracked applications, local AI tools and other popular downloads.
- date: Nov 25, 2026
  title: Research scan measures the campaign
  body: The scan finds at least 3,560 malicious repositories across more than 350 accounts and 220 lure families. It observes at least 2,446 ZIP downloads, without determining resulting infections.
- date: Dec 7, 2026
  title: Socket publishes its investigation
  body: Socket reports that GitHub has deleted the campaign accounts and payload ZIPs no longer download by publication. Takedown does not clean already infected endpoints.
checklist:
- title: Determine whether someone actually ran the installer
  hint: Look for password-protected lure ZIPs using password 2026 and fake setup executables. The analysed Rust stub runs a modular Mops loader and stealer plugin on Windows 10/11 x64; merely viewing a repository or its README is not the infection prerequisite. Stars, forks and frequent commits were fabricated trust signals, not evidence of safety.
- title: Isolate and remediate affected endpoints before rotating secrets
  hint: If the installer ran, isolate the host and preserve incident evidence. Use trusted incident response or a clean rebuild, review unauthorised Defender exclusions (Get-MpPreference is a read-only inspection), and investigate persistence. From a clean device, revoke stolen sessions and exposed API/access tokens, reset affected passwords and assess wallet-key exposure through established wallet procedures. Deleting the download or relying on GitHub takedown is insufficient; never enter a seed phrase into an unsolicited recovery site.
- title: Hunt network and sample indicators with the complete report
  hint: 'The report contains more than ten indicators, including 3 primary SHA-256s, one C2 domain, one IP, 64 fallback domains and additional sample/section hashes and repository inventory. Network: moooooooooooops[.]cv; 192.162.199[.]167; fallback pattern (lav|ini){6}.duckdns[.]org. TCP 406 is WebSocket C2, 408 plugin HTTP download and 1488 exfiltration; published request details include GET /, Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ== and /task/<plugin>. Stub SHA-256 548bf4f4baf538e7edab61afa5d56aa0e7fd1b55c23dae3b0670b1a9a66d6a53; loader 9cfbc29f6d8e2487da7a477186963b8c1074b506e1251902c00b87f027af6b3a; plugin 83923ae73da008cd76e3691a1c69e8214651c9cf43e2eee556f6226ca7df751b. Import the full Socket report’s IoCs and Appendix C for the remaining hashes and repository indicators. A match alone is not proof of infection; do not treat all DuckDNS hosts as malicious.'
- title: Check host persistence and sensitive configuration exposure
  hint: 'Look for C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe, mutexes Global\RuntimeBrokerAds and Global\\StealerLib, HKCU\Software\Microsoft\EventSystem, HKCU\Software\WinRAR\Libs and Applications/Debug/TimesExecutions.txt. The stub uses Application.exe in %LocalAppData%, %Temp% or %ProgramData% with pkgcache_, appdata_, localapp_ or pkg_ directories. Scheduled-task capability, not observed task creation: SvcRestartTaskWindowsLogins (\Microsoft\Windows\SoftwareProtectionPlatform), ProgramDataUpdate (\Microsoft\Windows\RegisterDeviceAccountChange), ScheduledDef (\Microsoft\Windows\EDP) and MicrosoftUpdaterMachineCore (\Microsoft\Location). The stealer also collects %USERPROFILE%\.claude, .codex and .gemini folders; assess actual exposed credentials rather than assuming every wallet or configuration item was stolen. Correlate these clues with execution and network evidence.'
sources:
- name: Socket original Mops Stealer investigation
  url: https://socket.dev/blog/github-mops-stealer
  says: First-party malware research published December 7 details the November 25 scan, Windows execution chain, theft capabilities, samples, network/persistence indicators and account takedown. The full public page was readable by ordinary GET; its download counts are not victim counts.
  primary: true
---

Socket’s December 7 investigation describes **at least 3,560 malicious GitHub repositories** distributing Mops Stealer through fake Windows installers. This is observed malware distribution at L3, not evidence that GitHub itself or the impersonated applications were compromised. Infection requires executing the payload; browsing a lure repository alone is insufficient.

The campaign targets Windows 10/11 x64 users with password-protected ZIP files promoted as game tools, cracked software, local AI tools, emulators and cryptocurrency bots. Socket downloaded 104 differently named archives containing the same executable. Its November 25 scan found more than 350 accounts and 220 lure families; the **2,446 visible ZIP downloads do not reveal how many systems became infected**. By publication, GitHub had deleted the campaign accounts and the ZIPs no longer downloaded. Neither takedown nor a disappearing repository removes malware from a host.

The analysed Rust stub launches a modular loader, which downloads a plugin identifying itself as Stealer v1.0.2 / Mops Stealer V3. These are malware identifiers, not fixed software releases. It can collect browser passwords, cookies and session tokens, wallet files, other application credentials and entire `.claude`, `.codex` and `.gemini` configuration folders. Capability is not proof that every target or every victim’s secret was collected. Defender exclusions and installation as RuntimeBroker.exe are described; the report identifies scheduled-task creation capability but explicitly did not observe those functions execute.

If someone ran the installer, isolate and remediate the endpoint, then revoke sessions and exposed credentials from a clean device. Password changes alone may leave stolen sessions usable. Assess actual wallet-key exposure before any recovery action. The checklist gives the network indicators and three primary SHA-256 hashes, with a pointer to the full report’s larger sample, host and repository inventories. No CVE, software patch or confirmed victim count is supplied.
