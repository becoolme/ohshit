---
title: SonicWall patches a critical SMA 1000 management authentication bypass
level: 3
date: 2026-12-17
tags: [SonicWall, VPN, edge, authentication]
summary: SonicWall patched an SMA 1000 management API flaw that can expose configuration and allow unauthorized changes. Reachable SSH can also put the underlying OS at risk. SonicWall reports suspected exploitation attempts.
splash: "SMA 1000 models 6210, 7210 and 8200v on affected 12.4.x builds with a reachable management interface."
wipe: Install the 12.4.3-04052 platform hotfix or later. Restrict management and SSH upstream, and review logs and configuration for changes.
inTheWild: disputed
inTheWildNote: SonicWall reports suspected attempts. Successful customer compromise is unconfirmed.
cves:
  - id: CVE-2026-152654
    score: 9.8
    name: SMA 1000 management API authentication bypass
    description: An unauthenticated party who can reach the management interface can read configuration and change security settings. OS takeover may be possible when SSH is also reachable.
fixed:
  - { product: SMA 1000 12.4.x, version: 12.4.3-04052, status: Platform hotfix }
timeline:
  - date: Dec 17, 2026
    title: SonicWall discloses the flaw and supplies a hotfix
    body: The vendor publishes SNWLID-2026-0024 and the CVE record.
  - date: Dec 18, 2026
    title: NHS England warns of suspected exploitation
    body: The NHS alert relays SonicWall's report of suspected attempts and urges patching.
checklist:
  - title: Patch every affected appliance
    hint: Record installed builds and back up configurations. Install 12.4.3-04052 or a later supported build from MySonicWall, then verify the reported firmware and service health after restart.
  - title: Restrict management and SSH at an upstream device
    hint: Allow TCP 8443 only from trusted administration networks. Block TCP 22 unless needed, or restrict it to approved administrator addresses. Keep those restrictions while patching.
  - title: Review administrative activity and configuration
    hint: Check management API successes without corresponding logins, unexpected configuration exports, unexplained SSH settings or allowed-host changes, unknown authorized keys, unusual SSH or root logins, and new accounts, schedules or startup scripts. For appliances whose management interface was reachable from untrusted networks, review centrally retained logs as well as local records. Compare with approved work. A match alone is not proof of compromise.
  - title: Investigate unexplained changes
    hint: Preserve logs and appliance state before cleanup. Follow your incident response process, rotate potentially exposed credentials and keys, and review connected authentication and logging systems.
sources:
  - name: SonicWall PSIRT SNWLID-2026-0024
    url: https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024
    primary: true
    says: Lists the platform hotfix, mitigation and suspected exploitation.
  - name: SonicWall CNA CVE record
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/152xxx/CVE-2026-152654.json
    primary: true
    says: Describes the prerequisites, affected builds and possible configuration and OS impact.
  - name: NHS England CC-4927
    url: https://digital.nhs.uk/cyber-alerts/2026/cc-4927
    says: Relays SonicWall's suspected-exploitation statement and identifies affected models.
  - name: Ostorlab defensive analysis
    url: https://blog.ostorlab.co/sonicwall-sma-1000-auth-bypass-cve-2026-152654.html
    says: Corroborates the fixed build, access restrictions and checks for suspected compromise.
---

The affected range includes platform hotfix 12.4.3-03670 and older 12.4.x builds on the listed models. SonicWall specifically lists the 12.5.0-03082 platform hotfix and earlier 12.5.x builds as unaffected. The management interface must be reachable for the bypass. Takeover of the operating system also depends on SSH reachability. SonicWall disclosed suspected attempts without confirming successful compromise on customer systems. Patch affected devices even when their management interfaces are already restricted.
