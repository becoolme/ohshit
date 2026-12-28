---
title: CISA confirms exploitation of SonicWall SMA 1000 management authentication bypass
level: 4
date: 2026-12-17
tags:
- SonicWall
- VPN
- edge
- authentication
summary: CISA now lists the SMA 1000 management API bypass as exploited, with forensic triage flagged. Patch to 12.4.3-04052 or later; management reachability enables configuration access and changes, and reachable SSH adds OS risk. The December 31 KEV date applies through CISA’s federal guidance.
splash: SMA 1000 models 6210, 7210 and 8200v on affected 12.4.x builds with a reachable management interface.
wipe: Install the 12.4.3-04052 platform hotfix or later. Restrict management and SSH upstream, and review logs and configuration for changes.
inTheWild: 'yes'
inTheWildNote: CISA added CVE-2026-152654 to KEV on December 28.
cves:
- id: CVE-2026-152654
  score: 9.8
  name: SMA 1000 management API authentication bypass
  description: An unauthenticated party who can reach the management interface can read configuration and change security settings. OS takeover may be possible when SSH is also reachable.
fixed:
- product: SMA 1000 12.4.x
  version: 12.4.3-04052
  status: Platform hotfix
timeline:
- date: Dec 17, 2026
  title: SonicWall discloses the flaw and supplies a hotfix
  body: The vendor publishes SNWLID-2026-0024 and the CVE record.
- date: Dec 18, 2026
  title: NHS England warns of suspected exploitation
  body: The NHS alert relays SonicWall's report of suspected attempts and urges patching.
- date: Dec 28, 2026
  title: CISA adds the bypass to KEV and flags forensic triage
  body: CVE-2026-152654 is now known exploited. The catalog records December 31 as its due date and forensic triage as required under the linked BOD 26-04 guidance; it gives no victim total or ransomware attribution.
checklist:
- title: Patch every affected appliance
  hint: Where forensic triage applies, preserve volatile and relevant persistent evidence before patching when feasible. Record installed builds and back up configurations. Install 12.4.3-04052 or a later supported build from MySonicWall, then verify the reported firmware and service health after restart.
- title: Restrict management and SSH at an upstream device
  hint: Allow TCP 8443 only from trusted administration networks. Block TCP 22 unless needed, or restrict it to approved administrator addresses. Keep those restrictions while patching.
- title: Review administrative activity and configuration
  hint: Check management API requests from outside trusted administration networks, especially successes without corresponding logins, unexpected configuration exports, unexplained SSH settings or allowed-host changes, unknown authorized keys, SSH logins from unfamiliar addresses especially as root, and new or modified accounts, schedules or startup scripts. For appliances whose management interface was reachable from untrusted networks, review centrally retained logs as well as local records. Compare with approved work. A match alone is not proof of compromise.
- title: Investigate unexplained changes
  hint: Preserve logs and appliance state before cleanup. Follow your incident response process, rotate potentially exposed credentials and keys, and review connected authentication and logging systems.
- title: Apply the KEV response and forensic-triage guidance
  hint: CISA added this CVE on December 28 with a December 31, 2026 catalog due date and forensic triage flagged. Covered federal agencies should determine risk/exposure-based obligations under BOD 26-04. Scope affected assets, collect evidence, patch/stabilize, contain, analyze and escalate suspected or confirmed compromise. The guidance’s step target times are recommendations, not extra mandatory deadlines; the catalog date is not a universal deadline for all readers.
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
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: December 28 entry confirms exploitation, December 31 catalog due date and forensic-triage flag for CVE-2026-152654. Ransomware use is unknown; no victim count supplied.
- name: CISA BOD 26-04 implementation guidance
  url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
  primary: true
  says: 'Federal-agency triage: scope, preserve evidence before changes where feasible, patch, contain, analyze and escalate; step target times are recommendations.'
- name: SonicWall original SMA 1000 product notice
  url: https://www.sonicwall.com/support/notices/product-notice-sma-1000-series-12-4-3-firmware-affected-by-vulnerability/kA1VN000002vTyb0AE
  primary: true
  says: Readable December 17 vendor notice corroborates models, unaffected 12.5 branch, fixed 12.4.3-04052, upstream 8443/22 restrictions and complete compromise checks when the PSIRT app returns only a shell.
updated: '2026-12-28'
---

The affected range includes platform hotfix 12.4.3-03670 and older 12.4.x builds on the listed models. SonicWall specifically lists the 12.5.0-03082 platform hotfix and earlier 12.5.x builds as unaffected. The management interface must be reachable for the bypass. Takeover of the operating system also depends on SSH reachability. SonicWall’s December 17 notice reported suspected attempts without confirmed customer compromise. CISA’s December 28 KEV inclusion now establishes known exploitation; it does not identify affected customers or a victim total. Patch affected devices even when their management interfaces are already restricted.

The event is now rated L4 because CISA confirms exploitation. Its KEV entry flags forensic triage and records a December 31, 2026 catalog due date. Covered federal agencies should follow BOD 26-04’s risk/exposure-based response and triage guidance. The step target times in that guidance are recommendations, and the catalog date is not a blanket deadline for every organization. Preserve evidence before disruptive changes where feasible; patching alone does not establish that an already exposed appliance is clean. CISA lists ransomware use as unknown.
