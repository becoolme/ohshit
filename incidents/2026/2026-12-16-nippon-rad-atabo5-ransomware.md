---
title: Nippon RAD confirms ransomware in two ATaBO 5 on Azure customer environments
summary: Nippon RAD confirmed ransomware in two customer environments of its managed ATaBO 5 on Azure analytics service. All data within those environments was unavailable at disclosure. The company is investigating possible data theft.
splash: Customers of Nippon RAD’s managed ATaBO 5 on Azure service
wipe: Coordinate recovery with Nippon RAD, validate restored data, and patch separately managed affected IIS servers.
inTheWildNote: Nippon RAD confirmed intrusion and ransomware in two customer environments.
level: 4
date: '2026-12-16'
tags:
- ransomware
- saas
- azure
inTheWild: 'yes'
timeline:
- date: '2026-12-11'
  title: Attack timed by Nippon RAD
  body: Nippon RAD dates the attack to December 11 at 21:06 in its Japanese notice, ahead of its weekly Sunday update schedule.
- date: '2026-12-14'
  title: Investigators isolate servers
  body: Nippon RAD found some servers unavailable, announced emergency maintenance and isolated all service servers for investigation. It found ransomware in two customer environments.
- date: '2026-12-16'
  title: Incident publicly disclosed
  body: The provider confirmed the two environments’ data was unavailable and reported plans for recovery in new environments and an independent forensic investigation.
checklist:
- title: Confirm scope and recovery with Nippon RAD
  hint: Use security-team@nippon-rad.co.jp to confirm whether your environment was affected and request a recovery point and progress update. Validate restored data before resuming downstream processing.
- title: Investigate your connected systems
  hint: Preserve relevant logs, review service-linked activity and coordinate credential rotation with your incident response team if investigation indicates exposure.
- title: Patch any independently managed IIS workloads
  hint: Use Microsoft’s guidance to select the applicable December 8 .NET Framework and December 10 out-of-band Windows IIS updates, or their applicable successors. Keep systems with suspected compromise isolated for incident response before returning them to service.
sources:
- name: Nippon RAD’s December 16 incident filing
  says: Confirms two affected customer environments, service impact and the recovery and investigation plans.
  url: https://www.nippon-rad.co.jp/ir/release/data/20261216.pdf
  primary: true
- name: Microsoft IIS and ASP.NET security guidance
  says: Identifies the vulnerabilities and applicable defensive updates.
  url: https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
  primary: true
---

Nippon RAD provides ATaBO 5 on Azure as a managed business analytics service. The provider cited both CVE-2026-142748 and CVE-2026-105519 in its account of the IIS-related incident. The published facts do not attribute entry in either environment to a specific one of the two. Its weekly Windows Update schedule did not deploy the emergency security updates before the reported attack.

At disclosure, all service data for both affected customers was unavailable and Nippon RAD had seen no spread from the service. It contacted those customers, kept affected systems isolated, and expected to restore the service, including data, in new environments within the week of its December 16 notice. That was a target, with recovery still in progress at disclosure. Data leakage remains under investigation. Customers can ask the provider for current restoration and forensic findings.

The underlying vulnerabilities and self-managed deployment prerequisites are covered separately in the [December IIS and ASP.NET advisories](/incidents/iis-december-server-flaws/) and the [IIS Forms authentication advisory](/incidents/iis-forms-auth-bypass/).
