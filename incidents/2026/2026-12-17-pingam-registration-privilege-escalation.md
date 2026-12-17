---
title: CISA confirms exploitation of PingAM registration privilege escalation
summary: CISA added CVE-2026-133146 to KEV. Ping Identity says the flaw can grant temporary elevated access in default, unhardened self-hosted PingAM deployments that expose self-service registration in the top-level realm.
splash: Unhardened self-hosted PingAM with exposed top-level self-service registration, including certain PingIDM and ForgeOps deployments.
wipe: Limit exposed registration, obtain Ping’s remediation for your release and investigate for unexpected privileged access.
inTheWildNote: Ping Identity marks the flaw as attacked. CISA lists it as exploited and flags triage.
level: 4
date: '2026-12-17'
tags:
- PingAM
- identity
- privilege escalation
inTheWild: 'yes'
cves:
- name: CISA confirms exploitation of PingAM registration privilege escalation
  description: Unhardened self-hosted PingAM with exposed top-level self-service registration, including certain PingIDM and ForgeOps deployments.
  id: CVE-2026-133146
  score: 9.5
timeline:
- date: '2026-12-17'
  title: Ping Identity publishes the CVE record
  body: The record identifies affected branches and the self-service registration prerequisite.
- date: '2026-12-17'
  title: CISA adds the CVE to KEV
  body: The entry flags forensic triage and gives a December 20 deadline for covered US federal agencies.
checklist:
- title: Check top-level registration exposure
  hint: Inventory PingAM versions and review self-service registration journeys in the top-level realm. If you cannot remediate immediately, disable or restrict public access to the exposed journey where feasible and test dependent flows.
- title: Confirm remediation for the installed branch
  hint: Use the vendor security reference and product downloads linked from the CVE record to obtain the applicable update or support guidance. Verify version and configuration on every instance after rollout.
- title: Investigate privileged access
  hint: Preserve authentication, registration and administrative audit logs. Correlate unfamiliar registrations and privilege changes with session activity. Follow your incident response process and applicable CISA triage guidance if you suspect compromise. Review suspect privileged sessions and revoke them as your incident response process directs.
sources:
- name: Ping Identity CNA record CVE-2026-133146
  says: Lists the affected ranges, deployment conditions and CVSS 4.0 rating.
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/133xxx/CVE-2026-133146.json
  primary: true
- name: CISA Known Exploited Vulnerabilities Catalog
  says: Confirms the KEV addition, federal deadline and forensic-triage flag.
  url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  primary: true
- name: PingAM supported upgrade paths
  says: Describes upgrade paths for PingAM deployments.
  url: https://docs.pingidentity.com/pingam/8/upgrade-guide/supported-upgrades.html
  primary: true
---

Ping Identity rates CVE-2026-133146 9.5 under CVSS 4.0. Its public CVE record identifies default, unhardened self-hosted PingAM deployments with self-service registration exposed in the top-level realm. The scope includes standalone PingAM with PingIDM and ForgeOps deployments that meet the same conditions. The issue can allow a registration to gain temporary elevated access.

The CNA lists affected versions 7.0.0–7.0.2, 7.1.0–7.1.4, 7.2.0–7.2.2, 7.3.0–7.3.3, 7.4.0–7.4.2, 7.5.0–7.5.3, 8.0.0–8.0.2 and 8.1.0–8.1.1. Confirm the supported remediation for your branch with Ping. The public record does not map those ranges to named patch packages.

CISA added the CVE to KEV on December 17 and marked it for [forensic triage](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk). Its December 20 deadline applies to covered US federal agencies. If you cannot immediately apply vendor remediation, limit access to public registration where feasible and confirm intended registration and sign-in still work.
