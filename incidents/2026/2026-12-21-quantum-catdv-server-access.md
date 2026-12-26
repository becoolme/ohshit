---
title: "Quantum confirms CatDV Server exploitation in a customer environment"
updated: 2026-12-26
level: 4
date: 2026-12-21
tags: [Quantum, CatDV, authentication, media]
summary: "Quantum confirmed exploitation against one CatDV Server 10.8.0 customer. Attackers created unauthorized administrator accounts and gained access to the application. Two published CVE records identify CatDV Server versions before 10.8.1 as affected."
splash: "CatDV Server before 10.8.1, especially internet-facing instances. One flaw requires no login, while the other requires elevated privileges."
wipe: "Upgrade to CatDV Server 10.8.1 or later. Take the server offline until patched and investigate unexpected administrator accounts and files."
inTheWild: 'yes'
inTheWildNote: "Quantum confirmed exploitation in one customer environment."
cves:
  - id: CVE-2026-156441
    score: 9.1
    name: "Unauthorized account creation"
    description: "A network attacker without an account can create a user with administrative access."
  - id: CVE-2026-156442
    score: 7.7
    name: "SQL injection with elevated privileges"
    description: "The CNA identifies a network-accessible confidentiality and integrity flaw requiring high privileges and classifies it as SQL injection."
fixed:
  - product: CatDV Server
    version: "10.8.1"
timeline:
  - date: Dec 4, 2026
    title: "CatDV Server 10.8.1 is released"
    body: "Quantum dates the fix to December 4 and lists taking the server offline as the interim workaround."
  - date: Dec 21, 2026
    title: "Two CVE records disclose exploited flaws"
    body: "The CNA dates both records to December 21. Quantum's bulletin confirms exploitation in one customer deployment running 10.8.0."
  - date: Dec 23, 2026
    title: CISA adds the known exploited vulnerability to KEV
    body: "CISA lists CVE-2026-156441 and CVE-2026-156442 with a December 26 catalog due date. It flags forensic triage for these entries."
checklist:
  - title: "Take unpatched CatDV Server offline"
    hint: "Inventory CatDV Server instances, prioritizing those reachable from the internet. Follow Quantum's workaround and take each affected instance offline until you can install the fix."
  - title: "Upgrade and check exposure before reconnecting"
    hint: "Use Quantum's CatDV Downloads or support to install 10.8.1 or later and verify the installed server version. Run the background service as a non-system user and restrict direct internet access before restoring service."
  - title: "Look for access that predated the fix"
    hint: "Preserve and review server logs, unexpected user accounts and administrative privileges, and unexpected executable files. If you find anomalies, isolate the host and investigate what the accounts accessed or changed. Assess credentials accessible to that host and rotate any that may have been exposed."
  - title: Check the KEV response and preserve investigation evidence
    hint: "CISA added CVE-2026-156441 and CVE-2026-156442 on December 23 and records December 26, 2026 as the catalog due date. The entry flags forensic triage: identify exposed systems, preserve volatile evidence and logs before altering or patching when feasible, document findings and escalate suspected compromise to incident response. Coordinate this with urgent vendor remediation; do not treat a patch as proof of cleanup. Covered federal agencies should use the linked BOD 26-04 guidance to determine risk/exposure-based obligations; the catalog date is not a universal deadline for every reader."
sources:
  - name: "Quantum CatDV security bulletin"
    url: https://www.quantum.com/en/service-support/security-bulletins/december-2026-zero-day-catdv-vulnerability
    says: "Confirms the customer incident, fix release, offline workaround and investigation steps."
    primary: true
  - name: "Quantum CatDV downloads"
    url: https://www.quantum.com/en/service-support/downloads-and-firmware/catdv/
    says: "Provides the upgraded server packages and distinguishes them from separate CatDV components."
    primary: true
  - name: "MITRE CNA record for CVE-2026-156441"
    url: https://cveawg.mitre.org/api/cve/CVE-2026-156441
    says: "Records publication time, affected versions, unauthenticated exposure and the CVSS v3.1 score."
    primary: true
  - name: "MITRE CNA record for CVE-2026-156442"
    url: https://cveawg.mitre.org/api/cve/CVE-2026-156442
    says: "Records affected versions, required privileges, weakness classification, exploitation and the CVSS v3.1 score."
    primary: true
  - name: CISA original Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: "December 23 inclusion, December 26 catalog due date and the entry-specific forensic-triage designation for CVE-2026-156441 and CVE-2026-156442."
  - name: CISA BOD 26-04 implementation guidance
    url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
    primary: true
    says: "Agency triage guidance: scope, preserve evidence before changes when feasible, patch, contain, analyze and escalate. Its step target times are recommendations, not separate mandatory deadlines."
---

Quantum investigated an intrusion in one customer environment running **CatDV Server 10.8.0**. It found unauthorized administrative accounts, authenticated access using those accounts, and writes to the underlying server. Quantum had no confirmed evidence of deletion or corruption in the bulletin. It gives no count of exposed records or evidence about exploitation in other environments.

The CNA records cover two issues in versions before **10.8.1**. The first is accessible without authentication. The second requires high privileges. Quantum's bulletin describes the observed compromise at a high level and does not map each step of its investigation to a CVE. Confirmed exploitation supports L4.

The patch was released on **December 4**. The two CVE records first published on **December 21** are the dated public exploitation disclosure used here. Apply the server update to affected systems, including internal instances, and investigate earlier access separately from patching.
