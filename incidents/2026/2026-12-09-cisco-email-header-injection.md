---
title: Cisco email-header injection is exploited through a chain that reaches root
level: 4
date: '2026-12-09'
tags:
- Cisco
- email security
- code injection
summary: Cisco confirms exploitation of CVE-2026-131530 in Secure Email Gateway. Update Anti-Spam to 3.13.3-118 or later, inspect every cluster member and preserve evidence before recovery. Cloud engine patching is complete, but contacted cloud customers still need credential and cryptographic-material recovery.
splash: Physical and virtual Cisco Secure Email Gateway appliances with Anti-Spam earlier than 3.13.3-118, regardless of configuration.
wipe: Update the Anti-Spam engine; preserve evidence and follow Cisco TAC or rebuild guidance if compromised, including every affected cluster member.
inTheWild: 'yes'
inTheWildNote: Cisco PSIRT confirms active exploitation; CISA added the flaw December 9.
cves:
- id: CVE-2026-131530
  score: 6.5
  name: SMTP-header code injection
  description: Unauthenticated crafted email triggers Anti-Spam parsing weaknesses; a chain can execute commands as root.
fixed:
- product: Cisco Secure Email Gateway Anti-Spam engine
  version: 3.13.3-118
  status: This engine release and later block the chain; no AsyncOS upgrade or restart is needed for this engine update.
timeline:
- date: Dec 9, 2026, 16:00 UTC
  title: Cisco publishes the advisory and confirms exploitation
  body: The advisory rates the complete chain Critical despite the individual CVSS 3.1 score of 6.5; no workaround addresses it.
- date: Dec 9, 2026
  title: CISA adds the flaw to KEV
  body: CISA sets December 12 as the federal remediation deadline and marks forensic triage required; this is not a victim count.
checklist:
- title: Check and update the actual Anti-Spam engine
  hint: Run antispamstatus ironport or antispamstatus multiscan for the engine in use. If below 3.13.3-118, run antispamupdate ironport force or antispamupdate multiscan force, then check again. Automatic updates apply the engine fix without an AsyncOS upgrade or restart. Enable Security Services > Service Updates > Edit Update Settings > Automatic Updates, Submit and Commit Changes if appropriate.
- title: Inspect every member and preserve external evidence
  hint: Run grep "System Security" system_logs on each cluster device. "Suspected compromise indicator was found" requires the advisory recovery steps; "Security scan did not complete" requires TAC; "No compromise indicator was found" still requires updating. Cisco also lists Snort 3 rule 301784. Root access can hide evidence, so cross-check external firewall/network logs for unusual uploads/downloads. A message or traffic match alone is not conclusive proof; an empty local result is not an all-clear.
- title: Recover suspected physical and virtual appliances differently
  hint: 'For physical appliances contact Cisco TAC and follow its controlled remote-access guidance. For virtual appliances preserve forensics before upgrading, rebooting or reloading; deploy a new VM, update the engine, rebuild configuration, renew installed credentials/cryptographic material and monitor. Cluster SSH private keys may have been copied: restore every member of a cluster with a compromised appliance. Contact TAC if restoration is not possible.'
- title: Distinguish cloud patching from compromise recovery
  hint: Cisco says the cloud engine is already fixed and no customer action is needed to apply that patch. Customers contacted about detected malicious activity should still renew credentials and cryptographic material where possible, restrict appliance access and follow Cisco recovery support. A patched engine does not remove established attacker access.
- title: Restrict management and retain logs
  hint: 'Apply Cisco hardening guidance: limit access to trusted hosts/required ports, separate mail and management interfaces, filter management traffic, disable unnecessary HTTP/FTP, use strong authentication and individual administrator accounts, and send logs to an external server. Follow supported AsyncOS upgrade guidance as general hardening, use supported TLS certificates and strong recipient validation, and replace default administrator credentials. These controls do not replace the engine fix or compromise recovery.'
sources:
- name: Cisco original advisory and full recovery instructions
  url: https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW
  primary: true
  says: 'Published December 9 16:00 GMT: affected engine, whole-chain fix, commands, log messages, physical/virtual/cloud response, cluster-key risk, no workaround and confirmed exploitation.'
- name: CISA KEV catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: CVE-2026-131530 added December 9, due December 12, forensic triage required; no victim count or ransomware confirmation.
---

Cisco confirms active exploitation of an unauthenticated email-header parsing flaw in the Anti-Spam engine. The individual score is **6.5**, but Cisco rates the complete chain **Critical** because combined weaknesses can lead to root command execution. The chain targets an infrastructure trust boundary; no actor or victim count is published. This is a separate advisory from earlier AsyncOS incidents.

Both physical and virtual gateways with an engine older than **3.13.3-118** are affected regardless of configuration. Inspect the engine rather than assuming an AsyncOS version proves protection. Secure Email and Web Manager and Secure Web Appliance are listed as unaffected. The fixed engine blocks the whole chain, but patching does not undo a prior compromise.

Preserve evidence before destructive recovery. Root access can conceal local traces and expose cluster SSH keys; a clean log result cannot clear every cluster member. Cloud patch deployment and individual customer compromise recovery are separate tasks.
