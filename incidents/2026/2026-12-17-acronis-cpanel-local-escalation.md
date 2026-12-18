---
title: CISA confirms exploitation of two Acronis Backup cPanel privilege-escalation flaws
level: 4
date: '2026-12-17'
tags: [Acronis, cPanel, backup, exploitation]
summary: Two Acronis Backup plugin flaws allow local privilege escalation on Linux cPanel & WHM hosts. Acronis lists build 1.9.3.1039 as patched. CISA added both flaws to KEV on December 18.
splash: Linux cPanel & WHM hosts with the affected Acronis Backup plugin. Both flaws require low-privileged local access.
wipe: Verify the installed plugin build, install 1.9.3.1039 or an Acronis-confirmed successor, and investigate unexpected privileged changes.
inTheWild: 'yes'
inTheWildNote: CISA lists both CVEs in KEV. The vendor advisories do not give a victim count.
cves:
  - id: CVE-2026-152070
    score: 8.8
    name: Improper authorization
    description: A flaw in system log collection allows local privilege escalation.
  - id: CVE-2026-152079
    score: 8.8
    name: OS command injection
    description: A second vulnerability allows a local user to gain elevated privileges.
fixed:
  - product: Acronis Backup plugin for cPanel & WHM (Linux)
    version: 1.9.3.1039
    status: Patched build listed by Acronis for both CVEs
timeline:
  - date: Dec 17, 2026, 12:00 UTC
    title: Acronis publishes two cPanel plugin advisories
    body: SEC-12765 and SEC-12778 identify the same patched build for two distinct flaws.
  - date: Dec 18, 2026
    title: CISA adds both flaws to KEV
    body: The remediation deadline for US federal civilian agencies is January 1, 2027. Both entries show ransomware use as unknown and carry no forensic-triage flag.
checklist:
  - title: Verify the build and apply Acronis’s fix
    hint: Check the installed Acronis Backup plugin build in WHM or your package inventory. Install build 1.9.3.1039 or a build Acronis confirms fixes both CVEs, following its supported update path. Confirm the package version and backup operation after updating. Ask Acronis support for the applicable upgrade or rollback path if your branch differs from the documented patch.
  - title: Limit local access and check past exposure
    hint: While arranging the update, limit untrusted local accounts and workloads on affected hosts. Review archived host authentication, privileged processes, backup-job changes and administrative logs for unexpected activity. Preserve evidence and escalate suspected compromise. The advisories do not provide public indicators.
sources:
  - name: Acronis SEC-12765
    url: https://security-advisory.acronis.com/api/v1/advisories/SEC-12765
    says: Identifies the authorization flaw and fixes it in 1.9.3.1039.
    primary: true
  - name: Acronis SEC-12778
    url: https://security-advisory.acronis.com/api/v1/advisories/SEC-12778
    says: Identifies the command injection flaw and fixes it in the same build.
    primary: true
  - name: CISA Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    says: Lists both CVEs as exploited and sets the January 1 deadline.
    primary: true
---

Acronis disclosed two privilege-escalation flaws affecting its Backup plugin for cPanel & WHM on Linux. The vendor assigns each CVSS 3.0 score 8.8 with a local attack vector and low privileges required. The advisory scope covers this plugin. CISA’s December 18 additions confirm exploitation without specifying the actors, number of victims or whether the flaws were used together.

This is a separate patch batch from [CVE-2026-87887](/incidents/acronis-backup-authorization/). Acronis listed 1.9.3.1031 for the earlier cPanel flaw and a separate Plesk fix. Check the new Linux cPanel plugin build for these two CVEs and confirm the applicable path with Acronis if your installed branch is different.
