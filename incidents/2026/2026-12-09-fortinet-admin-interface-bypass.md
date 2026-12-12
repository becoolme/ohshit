---
title: FortiManager authentication bypass exploited; FortiAnalyzer and cloud variants also need updates
level: 4
date: 2026-12-09
tags: [Fortinet, FortiManager, FortiAnalyzer, authentication bypass]
summary: Fortinet confirms FortiManager exploitation of CVE-2026-147577. FortiManager/FortiAnalyzer and their Cloud variants are affected in 8.0.1–8.0.2 and 7.6.8; fixes are 8.0.3 and 7.6.9. Restrict administrative HTTP(S), investigate indicators and rebuild compromised managers; rotate credentials for managed devices.
splash: FortiManager/FortiAnalyzer, including Cloud variants, on 8.0.1–8.0.2 or 7.6.8 with reachable administrative HTTP(S).
wipe: Restrict admin access, preserve evidence, upgrade to 8.0.3/7.6.9, rebuild compromised FortiManager and replace managed-device secrets.
inTheWild: 'yes'
inTheWildNote: Fortinet confirms FortiManager exploitation; CISA added the flaw on December 10.
cves:
  - id: CVE-2026-147577
    score: 9.6
    name: Administrative-interface authentication bypass
    description: Unauthenticated crafted HTTP or HTTPS requests can execute unauthorized code or commands.
fixed:
  - product: FortiManager / FortiAnalyzer 8.0, including Cloud variants
    branch: '8.0'
    version: 8.0.3
    status: Affected versions 8.0.1–8.0.2; upgrade and assess compromise
  - product: FortiManager / FortiAnalyzer 7.6, including Cloud variants
    branch: '7.6'
    version: 7.6.9
    status: Affected version 7.6.8; upgrade and assess compromise
timeline:
  - date: Dec 9, 2026
    title: Fortinet discloses exploitation, fixes and recovery guidance
    body: FG-IR-26-290 identifies FortiManager exploitation, four IP indicators and a temporary file, and covers FortiManager/FortiAnalyzer and Cloud variants. It provides containment, rebuild and credential-replacement requirements.
  - date: Dec 10, 2026
    title: CISA adds the flaw to its exploited-vulnerability catalog
    body: KEV lists December 13 as the applicable federal remediation deadline and requires forensic triage. It supplies no victim count or confirmed ransomware use.
checklist:
  - title: Close untrusted administrative HTTP(S) access immediately
    hint: For FortiManager, use local-in policies to allow only designated administrator IPs, or configure trusted hosts for every administrator. Leaving even one account unrestricted leaves administrative access exposed. Alternatively disable the HTTP/HTTPS interface. These are temporary exposure controls, not proof an already compromised manager is clean.
  - title: Preserve evidence and check all five published indicators
    hint: Search available network and event records for 166.88.100[.]226, 13.193.195[.]208, 96.126.191[.]254 and 107.149.105[.]246. Check /tmp/a_auth_keys.bak with the read-only command diagnose system filesystem list tmp. Correlate matches with administrative activity; a match alone is not proof of compromise, and no match does not clear a device. Preserve logs, configuration revisions and an isolated copy before rebuilding; review managed FortiGate event logs from the earliest identified indicator date for unauthorized access or configuration changes.
  - title: Apply the matching fixed release
    hint: Inventory FortiManager, FortiAnalyzer and both Cloud variants. For 8.0.1–8.0.2 install 8.0.3 or a later supported fixed 8.0 release; for 7.6.8 install 7.6.9 or a later supported fixed 7.6 release. Verify any move between trains against the vendor matrix and supported upgrade path. Fortinet lists 7.4 and 7.2 as unaffected for these products. An upgrade closes the flaw but does not remove existing attacker changes or invalidate exposed secrets.
  - title: Rebuild compromised FortiManager from a trusted baseline
    hint: Fortinet prefers a fresh VM or reinitialized hardware, followed by discovering devices again or restoring a backup from before the identified compromise indicators. Rebuild/resynchronize Device and Policy Package ADOM data as required. Restoring current configuration or selected sections is an alternative only after manually verifying their accuracy. Configuration backups exclude OS/system files but can still contain attacker changes. Verify managed-device configurations before trusting them. For comparison, keep the old VM isolated without Internet, with offline_mode enabled and fmupdate publicnetwork disabled; use the linked synchronization procedures.
  - title: Replace all relevant managed-device credentials
    hint: Because the FortiManager database may have been copied, urgently replace managed FortiGate and FortiManager administrator/local-user passwords; certificate private keys/passwords; VPN PSKs; TACACS, LDAP/AD, RADIUS and SNMP secrets; OSPF/BGP neighbor passwords; wireless SSID/mesh keys; automation-stitch secrets; PPPoE, SMTP and HA cluster passwords. The linked credential checklist also distinguishes SNMP v2 communities/v3 auth-privacy passwords and DDNS passwords. Coordinate replacement with dependent services; resetting only the manager login is insufficient.
sources:
  - name: Fortinet original FG-IR-26-290 advisory
    url: https://www.fortiguard.com/psirt/FG-IR-26-290
    primary: true
    says: December 9 disclosure, CVSSv3 score 9.6, exact product/version matrix, confirmed FortiManager exploitation, all indicators, temporary controls and full recovery guidance. Managed-device compromise is possible, not observed or confirmed by Fortinet.
  - name: CISA KEV catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: Adds CVE-2026-147577 on December 10, with December 13 federal due date and forensic triage required; ransomware use unknown.
  - name: Fortinet credential-maintenance checklist
    url: https://community.fortinet.com/t5/FortiGate/Technical-Tip-Best-Practices-for-Maintaining-Secure-Credentials/ta-p/352677
    primary: true
    says: General vendor procedure linked from the incident advisory; includes certificate/VPN/infrastructure secrets and separate SNMP/DDNS credentials. It predates this incident and is not evidence of a new attack.
  - name: Fortinet configuration and synchronization procedures
    url: https://community.fortinet.com/t5/FortiManager/Technical-Tip-FortiManager-data-configuration-and/ta-p/351748
    primary: true
    says: Linked recovery procedure index covers event-log review, fresh installation, device/configuration retrieval, ADOM policy synchronization and certificate renewal. It is supporting guidance, not another disclosure.
---

Fortinet's December 9 advisory confirms real-world exploitation of **CVE-2026-147577 on FortiManager**. An unauthenticated attacker can send crafted administrative HTTP(S) requests to execute code or commands. L4 reflects confirmed exploitation of a centralized management product. The same fix matrix covers FortiAnalyzer and the Cloud variants of both products, but the exploitation statement specifically names FortiManager; it does not establish confirmed attacks against every variant.

The affected versions are **8.0.1–8.0.2 and 7.6.8**, corrected in **8.0.3 and 7.6.9**. The listed 7.4 and 7.2 trains are unaffected. This is a separate advisory and vulnerability from the earlier [FortiManager November access issues](/incidents/fortimanager-november-access/).

Patching and restoring service are separate from recovering trust. Fortinet warns that configuration data may be altered even though configuration backups exclude OS-level files. Its preferred recovery is a fresh installation/reinitialization with device rediscovery or a pre-indicator backup, plus configuration validation and resynchronization. A quicker restore from a compromised configuration requires manual verification.

Fortinet has not observed or been told of compromise of devices managed by an affected FortiManager, but says it could occur and recommends urgent replacement of their credentials. Possible database exfiltration is the reason for this precaution, not proof that every secret or downstream device was stolen or compromised. No victim total, named attacker, loss total or completed customer remediation is published in the cited advisory.
