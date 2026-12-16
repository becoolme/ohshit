---
title: Trellix discloses three critical vulnerabilities in HX Console
level: 3
date: '2026-12-14'
tags: [Trellix, endpoint security, management console]
summary: Trellix lists HX Console 10.0.5 and earlier as affected by three critical CVEs involving unauthenticated command execution and authentication bypass. Restrict console access and obtain the applicable fix through Trellix support.
splash: Trellix HX Console 10.0.5 and earlier with a management interface reachable by an untrusted client.
wipe: Restrict console reachability, obtain the applicable fix from Trellix support and verify appliance integrity.
inTheWild: unknown
inTheWildNote: The cited public records do not establish exploitation of these three CVEs.
cves:
- id: CVE-2026-13403
  score: 10
  name: Unauthenticated execution through server-side request forgery
  description: A remote client that can reach the console may be able to execute commands without signing in.
- id: CVE-2026-107101
  score: 9.2
  name: Authentication bypass and protected-information exposure
  description: An unauthenticated remote client may be able to retrieve protected HX Console information.
- id: CVE-2026-107105
  score: 9.2
  name: Authorization bypass and unrestricted file upload
  description: An unauthenticated remote client may be able to bypass authorization checks and upload files.
timeline:
- date: Dec 14, 2026
  title: Trellix publishes three HX Console vulnerability records
  body: All three CVE records list HX Console 10.0.5 and earlier as affected.
- date: Dec 15, 2026
  title: Ireland’s NCSC issues a patch advisory
  body: The advisory urges prioritized testing and installation of the applicable vendor updates and points to Trellix’s customer support bulletin.
checklist:
- title: Identify exposed HX Console installations
  hint: Inventory the console version and whether it can be reached from public, user or partner networks. Use your firewall and management network inventory to restrict access to authorized administrators while arranging an update.
- title: Obtain and verify the vendor update
  hint: Use Trellix support bulletin 000015975 with the appliance version and configuration to obtain the correct update and instructions. The bulletin requires a Trellix account. Test the available update and verify the installed build and management functions afterward.
- title: Investigate suspected unauthorized console activity
  hint: Preserve administrative access, service and update logs. Ask incident responders or Trellix support to investigate unusual console access, commands or changes to security content. Handle exposed credentials and affected hosts through your usual incident response process.
sources:
- name: Trellix CNA record for CVE-2026-13403
  url: https://www.cve.org/CVERecord?id=CVE-2026-13403
  primary: true
  says: Records the December 14 publication, impacted HX Console versions and command execution risk.
- name: Trellix CNA record for CVE-2026-107101
  url: https://www.cve.org/CVERecord?id=CVE-2026-107101
  primary: true
  says: Records the authentication bypass, affected versions and protected-information risk.
- name: Trellix CNA record for CVE-2026-107105
  url: https://www.cve.org/CVERecord?id=CVE-2026-107105
  primary: true
  says: Records the authorization bypass, affected versions and file upload risk.
- name: Ireland NCSC HX Console advisory
  url: https://www.ncsc.gov.ie/pdfs/2612150220_Trellix_Multiple_CVEs.pdf
  primary: true
  says: Prioritizes installing tested official updates for all three CVEs and documents that the support bulletin requires sign-in.
---

Trellix’s CVE records give CVSS 4.0 scores of 10.0 for CVE-2026-13403 and 9.2 each for CVE-2026-107101 and CVE-2026-107105. The affected component is the HX management console. The reported risks depend on network access to a vulnerable console, and the three records list HX Console 10.0.5 and earlier. The public records do not identify confirmed exploitation or a victim count.

Ireland’s NCSC directs customers to [Trellix support bulletin 000015975](https://support.trellix.com/s/article/000015975) for the relevant update. The bulletin requires sign-in, and the public notices reviewed here do not specify the first fixed build or hotfix. L3 reflects exposure of the endpoint management console while exploitation remains unconfirmed in the cited records.
