---
title: Exploited CyberElements flaws chain unauthenticated code execution to root
level: 4
date: '2026-12-28'
tags: [Systancia, CyberElements, RCE, privilege escalation]
summary: Systancia's CyberElements Gate through 8.9.1 and Cleanroom through 4.6.1 have a remote code-execution and local privilege-escalation chain. Orange Cyberdefense's CVE records confirm exploitation of both flaws. Apply the customer-portal patches; an unpatched installation with either version number remains affected.
splash: Reachable CyberElements Gate through 8.9.1 and Cleanroom through 4.6.1; the local escalation requires control of the zope account.
wipe: Restrict mediation-server access, obtain both fixes from Systancia's customer portal and investigate prior exposure.
inTheWild: 'yes'
inTheWildNote: Orange Cyberdefense's CVE records explicitly report both flaws exploited in the wild.
cves:
- id: CVE-2026-145722
  score: 10
  name: Unauthenticated remote code execution
  description: A local-file-inclusion flaw permits remote command execution. Systancia rates it CVSS 4.0 9.3; the Orange Cyberdefense CVE record gives 10.0. The second flaw can extend execution to root.
- id: CVE-2026-145723
  score: 8.5
  name: Privileged execution of a zope-writable script
  description: An attacker controlling the zope account can change a script that a systemd service executes as root. This is local privilege escalation on its own, with remote impact when chained with the first flaw.
fixed: []
timeline:
- date: Dec 28, 2026
  title: Systancia publishes the advisory and directs customers to patches
  body: The vendor lists Gate 8.9.1 and Cleanroom 4.6.1 and earlier releases as affected; earlier releases are unsupported. The public advisory does not supply a distinct fixed release or patch identifier.
- date: Dec 28, 2026
  title: Orange Cyberdefense publishes both CVE records with exploitation confirmation
  body: Both records describe in-the-wild exploitation and patches for Gate 8.9.1 and Cleanroom 4.6.1 through the Systancia customer account. They do not identify victims or an attack-start date.
checklist:
- title: Identify affected servers and restrict reachability while patching
  hint: Inventory Gate through 8.9.1 and Cleanroom through 4.6.1, including mediation servers. Restrict network access to necessary trusted sources while coordinating the portal patches with Systancia support. Network restriction is a precaution, not a vendor-confirmed substitute for installing the fixes.
- title: Apply both portal fixes and retain installation evidence
  hint: Sign in to your SYSTANCIA customer account and obtain the fixes covering CVE-2026-145722 and CVE-2026-145723. Confirm the required package and installation checks with support. The CVE records specify patches for Gate 8.9.1 and Cleanroom 4.6.1, not that those bare version numbers are safe. Ask support for a supported upgrade path for older releases.
- title: Investigate previously reachable installations
  hint: Preserve mediation-server access, systemd and authentication logs before remediation. With incident responders, check unexpected commands, zope-owned script changes and privileged service execution against trusted baselines. The public vendor notice and CVE records provide no attack-specific IoCs; an absence of matches is not evidence of no compromise.
- title: Contain confirmed compromise and review exposed secrets
  hint: If unauthorized execution is found, isolate the server, preserve evidence and coordinate trusted recovery with Systancia and your responders. Review secrets and downstream access available to the compromised host, revoke exposed sessions and rotate affected credentials from a clean system. Installing patches does not remove existing attacker access.
sources:
- name: Systancia December 28 original security advisory
  url: https://www.systancia.com/cstd-rce-pre-authentifiee-avec-elevation-de-privilege-pour-les-produits-cyberelements-gate-et-cyberelements-cleanroom/
  primary: true
  says: Lists affected and unsupported versions, unauthenticated root impact through the chain, portal patch availability, and CVSS 4.0 scores of 9.3 and 8.5.
- name: Orange Cyberdefense CVE-2026-145722 record
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/145xxx/CVE-2026-145722.json
  primary: true
  says: Confirms exploitation, affected ranges, patch availability for existing versions and CVSS 4.0 10.0, differing from Systancia's 9.3.
- name: Orange Cyberdefense CVE-2026-145723 record
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/145xxx/CVE-2026-145723.json
  primary: true
  says: Confirms exploitation and the zope-writable script/systemd root prerequisite, affected ranges, portal patches and CVSS 4.0 8.5.
---

Systancia disclosed two flaws affecting **CyberElements Gate** (formerly IPdiva) through **8.9.1** and **CyberElements Cleanroom** through **4.6.1**. The first permits unauthenticated remote command execution. The second requires control of the `zope` account and lets an attacker modify a script executed by a `systemd` service as root. Chaining them can yield unauthenticated remote root execution.

Orange Cyberdefense's published CVE records explicitly say both vulnerabilities have been exploited. This supports L4; the public vendor notice does not itself describe observed attacks. No victim count, actor attribution, attack-start date or attack-specific indicators appear in these three sources. The vendor rates the RCE 9.3 under CVSS 4.0, while the CVE record gives 10.0; both give the local escalation 8.5. These are source differences, not separate flaws.

Systancia urges immediate installation of patches from the customer portal. The CVE records describe patches **for** Gate 8.9.1 and Cleanroom 4.6.1. Neither source establishes that merely running those versions is safe, and the vendor says earlier releases are unsupported. No public fixed-build threshold or patch identifier is supplied, so verify the actual patch package and completion with support.

The investigation and recovery steps above are defensive precautions for confirmed exploitation and possible root access, not an assertion that a particular customer was compromised or that Systancia published those exact procedures. Patching prevents the reported paths; previously reachable systems still need incident assessment.
