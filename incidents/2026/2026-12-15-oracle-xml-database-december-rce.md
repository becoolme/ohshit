---
title: Oracle patches unauthenticated remote code execution in XML Database
summary: Oracle’s December update patches CVE-2026-127507 in Oracle Database Server’s XML Database component. A network-reachable affected server can be compromised without authentication. NHS England reported a public demonstration.
splash: Affected server versions include 19.3–19.32, 21.3–21.24 and 23.4.0–23.26.3.
wipe: Apply Oracle’s December patch for your server release. Restrict unneeded network access until you can patch.
inTheWildNote: Public demonstration reported. No confirmed in-the-wild exploitation in cited notices.
level: 3
date: '2026-12-15'
tags:
- Oracle
- database
- RCE
inTheWild: unknown
cves:
- id: CVE-2026-127507
  score: 9.8
  name: Oracle XML Database remote code execution
  description: Affects supported Oracle Database Server versions 19.3–19.32, 21.3–21.24 and 23.4.0–23.26.3.
timeline:
- date: '2026-12-15'
  title: Oracle publishes patches
  body: Oracle lists CVE-2026-127507 in the December server risk matrix.
- date: '2026-12-16'
  title: NHS England issues alert
  body: The alert reports a public demonstration and recommends urgent patching.
checklist:
- title: Inventory Oracle Database Server
  hint: Use internal inventory and patch records to identify affected server releases and deployments that ship Oracle Database Server. Check whether access is limited to expected clients.
- title: Install and verify the December security patch
  hint: Use the Database patch-availability document linked in Oracle’s advisory for your release and platform. NHS England advises applying it within 72 hours. Check the patch inventory and application health after installation.
- title: Restrict access while the patch is pending
  hint: Use network controls to limit access to the affected service to required clients. Test the controls for application impact and complete patching promptly.
sources:
- name: Oracle December Critical Security Patch Update advisory
  says: Identifies the affected component, supported versions and patch-availability documentation.
  url: https://www.oracle.com/security-alerts/cspudec2026.html#AppendixDB
  primary: true
- name: Oracle release announcement
  says: Dates the December patch release.
  url: https://blogs.oracle.com/security/december-2026-critical-security-patch-update-released
  primary: true
- name: NHS England Digital alert CC-4922
  says: Confirms a public demonstration and provides patching and temporary mitigation guidance.
  url: https://digital.nhs.uk/cyber-alerts/2026/cc-4922
  primary: true
---

Oracle disclosed CVE-2026-127507 on December 15 in its Critical Security Patch Update. It affects the XML Database component of Oracle Database Server and has a CVSS 3.1 score of 9.8. Compromise can occur remotely without credentials or user interaction when the affected component is reachable over HTTPS. Oracle lists supported affected versions as 19.3–19.32, 21.3–21.24 and 23.4.0–23.26.3. The Database Server patches do not apply to client-only installations.

NHS England’s December 16 alert reported a public demonstration and assessed future exploitation as likely. The cited notices do not establish real-world exploitation or a victim count.

Apply the patch Oracle provides for your server release and platform. If you need time to patch, test and restrict access to required clients, then verify installation and application health after the change. NHS England advises affected organisations to apply the updates within 72 hours.
