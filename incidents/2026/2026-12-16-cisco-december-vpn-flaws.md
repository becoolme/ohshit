---
title: Cisco confirms exploitation of an ASA and FTD VPN flaw and publishes four related fixes
level: 4
date: '2026-12-16'
tags:
- Cisco
- VPN
- firewall
ecosystems:
- cisco
summary: Cisco confirms exploitation of CVE-2026-131524 on vulnerable ASA or FTD VPN listeners. The December batch
  also fixes four separate SSL VPN flaws. Check your platform and installed build, apply the full batch fixes and
  investigate suspected compromise.
splash: Vulnerable ASA or FTD with reachable SSL VPN or IKEv2 remote access VPN with client services enabled.
wipe: Install the Cisco December batch fix for your platform and investigate exposure. Cisco lists no workaround.
inTheWild: 'yes'
inTheWildNote: Cisco and CISA confirm exploitation of CVE-2026-131524 in this batch.
cves:
- name: VPN web server remote code execution
  description: An unauthenticated remote attacker who can reach a vulnerable VPN listener could crash the device
    or gain root-level code execution.
  id: CVE-2026-131524
  score: 10.0
- name: SSL VPN authentication bypass
  description: A vulnerable remote access VPN can grant a connection without valid authentication.
  id: CVE-2026-131525
  score: 7.4
- name: SSL VPN login cancellation
  description: An unauthenticated remote attacker could interrupt another user’s pending login.
  id: CVE-2026-131526
  score: 5.3
- name: SSL VPN login hijack
  description: An attacker could take over another user’s in-progress VPN login.
  id: CVE-2026-131527
  score: 6.8
- name: SSL VPN username matching flaw
  description: A vulnerable login flow can let an attacker take over another user’s pending VPN session.
  id: CVE-2026-131529
  score: 5.3
fixed:
- product: ASA 9.18 and earlier
  version: none
  status: Migrate to a compatible fixed release
- product: ASA 9.20
  version: 9.20.4.54
  status: December advisory target
- product: ASA 9.22
  version: 9.22.3.50
  status: December advisory target
- product: ASA 9.23
  version: none
  status: Migrate to a compatible fixed release
- product: ASA 9.24
  version: 9.24.10.3
  status: December advisory target
- product: FTD 7.2 and earlier
  version: none
  status: Migrate to a compatible fixed release
- product: FTD 7.4
  version: 7.4.12-HZ-3
  status: Hotfix now. 7.4.13 planned for January 2027
- product: FTD 7.6
  version: 7.6.10-ES-1
  status: Hotfix now. 7.6.11 planned for January 2027
- product: FTD 7.7
  version: none
  status: Migrate to a compatible fixed release
- product: FTD 10.0
  version: none
  status: Migrate to a compatible fixed release
- product: FTD 10.1 on Secure Firewall 200 Series
  version: 10.1.1-F-2
  status: Platform-specific hotfix
- product: FTD 10.1 on other platforms
  version: 10.1.1-E-1
  status: Platform-specific hotfix
timeline:
- date: Nov 2026
  title: Cisco becomes aware of active exploitation
  body: Cisco PSIRT says it learned of exploitation of CVE-2026-131524 in November. It does not give a first attack
    date.
- date: Dec 16, 2026, 16:00 UTC
  title: Cisco publishes the December VPN advisories
  body: One advisory covers the exploited VPN listener flaw. The second addresses four separate SSL VPN authentication
    and login flaws.
- date: Dec 16, 2026
  title: CISA adds CVE-2026-131524 to KEV
  body: The federal remediation deadline is December 19 and the catalog requires forensic triage for the listed
    vulnerability.
checklist:
- title: Identify potentially exposed VPN listeners
  hint: Check show version and show running-config for remote access SSL VPN or IKEv2 client services. In FMC check
    Devices > VPN > Remote Access. In FDM check Device > Remote Access VPN. Match the model and release in Cisco
    Software Checker and confirm which listeners are reachable.
- title: Apply a platform-compatible fix for the whole batch
  hint: Use the December SSL VPN advisory’s fixed release table. Confirm the exact hotfix for your FTD model, follow
    Cisco’s upgrade guide, and verify the installed version and VPN operation after the change. Cisco publishes
    no workaround. If a device cannot run a fixed release, move the service to supported equipment or remove it
    from exposure.
- title: Investigate devices that were exposed before patching
  hint: Preserve available VPN authentication, system and configuration logs. Examine unexpected VPN sessions, configuration
    changes, service crashes or reloads and escalate suspicious changes to Cisco TAC or your incident response team.
    Follow CISA forensic triage guidance where applicable. A software update alone does not resolve prior compromise.
sources:
- name: Cisco VPN web server security advisory
  url: https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV
  primary: true
  says: Confirms the affected VPN features and active exploitation. Links the earlier hardening fix and the December
    upgrade guidance.
- name: Cisco SSL VPN companion advisory
  url: https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x
  primary: true
  says: Lists four additional CVEs and their authentication prerequisites, the December upgrade targets and Secure
    Access remediation.
- name: Cisco December 16 batch index
  url: https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-notice-j8koP0jH
  primary: true
  says: Groups the advisories and dates the December publication.
- name: Cisco September hardening advisory
  url: https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-hardening-asaftdfmc-uvpPROhN
  primary: true
  says: Contains earlier first-fixed releases for the vulnerability later identified as CVE-2026-131524.
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  primary: true
  says: Adds CVE-2026-131524 on December 16, with forensic triage and a December 19 federal deadline.
---

Cisco published two advisories on December 16. **CVE-2026-131524** affects vulnerable ASA and FTD software when remote access SSL VPN or IKEv2 remote access VPN with client services is enabled. An attacker who can reach the affected listener does not need a VPN account to trigger a crash or obtain root-level execution. Cisco Secure FMC is unaffected by this flaw. Cisco says it became aware of active exploitation in November. The advisories do not give a victim count.

The companion advisory covers four distinct flaws on remote access SSL VPN where the tunnel group uses interactive authentication such as LDAP, RADIUS or local authentication. Cisco excludes ASA and FTD deployments where all tunnel groups, including the default group, use certificate authentication with SCEP enrollment disabled. That exclusion applies to the companion advisory. Cisco says it has fixed the four companion issues in cloud-based Secure Access, which requires no customer action, and reports no known malicious use of those four issues.

The table follows the **December companion advisory** for patching the full batch. Cisco says the first-fixed builds in its September hardening advisory already address CVE-2026-131524. Those earlier builds do not include the four companion fixes. Cisco identifies vulnerable builds of ASA 9.19 and FTD 7.3 but does not provide a December table row for those branches. Use Cisco Software Checker and, if necessary, Cisco TAC to confirm a platform-compatible fixed destination. The October [ASA/FTD reload incident](/incidents/cisco-ssl-vpn-reload/) covers a separate flaw.
