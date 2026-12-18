---
title: "Mitel patches 15 MiCollab and MiVB SVI flaws, eight confirmed exploited"
level: 4
date: 2026-12-02
updated: 2026-12-18
tags: [Mitel, MiCollab, MiVB SVI, exploitation]
ecosystems: [mitel]
summary: Mitel released fixes and confirmed eight of 15 vulnerabilities were exploited. Upgrade to MiCollab 10.3 HF1 (10.3.0.105) or MiVB SVI R2.1.0.9-06, and apply vendor hardening. CISA added the eight exploited flaws to KEV.
splash: Supported MiCollab through 10.3.0.18 and MiVB SVI through R2.1.0.9-5. Prioritize systems reachable from untrusted networks.
wipe: Upgrade to MiCollab 10.3.0.105 or MiVB SVI R2.1.0.9-06 and harden using KB000129466. Investigate prior exposure.
inTheWild: yes
inTheWildNote: Mitel confirms exploitation of eight CVEs. CISA lists all eight in KEV.
cves:
  - id: CVE-2026-146868
    score: 9.9
    name: Authenticated file upload
    description: Affects MiCollab and MiVB SVI. A remote authenticated user may achieve code execution in the web server context.
  - id: CVE-2026-155121
    score: 10.0
    name: NuPoint command injection
    description: May allow remote command execution without authentication.
  - id: CVE-2026-155120
    score: 10.0
    name: NuPoint command injection
    description: May allow remote command execution without authentication.
  - id: CVE-2026-155119
    score: 9.8
    name: NuPoint command injection
    description: May allow remote command execution without authentication.
  - id: CVE-2026-155117
    score: 7.8
    name: NuPoint local privilege escalation
    description: Requires authenticated local access.
  - id: CVE-2026-155116
    score: 7.7
    name: NuPoint authentication flaw
    description: Unauthenticated mailbox access requires prior knowledge of specific system information.
  - id: CVE-2026-155115
    score: 5.3
    name: NuPoint unrestricted file upload
    description: May allow unauthorized file placement without authentication.
  - id: CVE-2026-155114
    score: 9.1
    name: Conferencing command injection
    description: Requires an authenticated administrator.
  - id: CVE-2026-146888
    score: 9.0
    name: Conferencing command injection
    description: A remote attacker does not need to sign in but needs the identifier of an active conference.
  - id: CVE-2026-155112
    score: 8.8
    name: Conferencing command injection
    description: Requires an authenticated attacker.
  - id: CVE-2026-155111
    score: 8.1
    name: Insecure conferencing web server default
    description: May let an unauthenticated attacker execute malicious content already placed on the system.
  - id: CVE-2026-146857
    score: 7.2
    name: Conferencing SQL injection
    description: Requires an authenticated administrator.
  - id: CVE-2026-146859
    score: 7.2
    name: Conferencing command injection
    description: Requires an authenticated administrator.
  - id: CVE-2026-155104
    score: 6.7
    name: Conferencing command injection
    description: Requires an authenticated administrator with local access.
  - id: CVE-2026-146879
    score: 6.5
    name: Hard-coded conferencing credentials
    description: Allows unauthenticated access to conferencing functionality and metadata.
fixed:
  - product: MiCollab 10.3 HF1
    version: 10.3.0.105
    status: Patched. Apply vendor hardening.
  - product: MiVB SVI
    version: R2.1.0.9-06
    status: Patched. Apply vendor hardening.
timeline:
  - date: Dec 2, 2026
    title: Mitel publishes critical exploitation warning
    body: "MISA-2026-0015 provides interim hardening for both products while security updates are developed."
  - date: Dec 3, 2026
    title: CERT-FR expands its alert
    body: "The update adds MISA-2026-0015 to the December 2 alert about earlier MiCollab AWV compromises."
  - date: Dec 10, 2026
    title: Mitel expands hardening script compatibility
    body: Revision 2.0 broadens where the mitigation can be applied.
  - date: Dec 17, 2026
    title: Mitel publishes fixes and identifies 15 CVEs
    body: Revision 3.0 lists fixed releases and confirms exploitation of eight of the flaws.
  - date: Dec 18, 2026
    title: CISA adds eight vulnerabilities to KEV
    body: The deadline for US federal civilian agencies is December 21. Seven entries flag forensic triage.
checklist:
  - title: Restrict access and obtain the vendor procedure
    hint: Get KB000129466 from Mitel or your authorized partner. Limit access to affected interfaces from untrusted networks and assess how hardening affects conferencing, client and voice features.
  - title: Install the fixed release and apply hardening
    hint: Upgrade to MiCollab 10.3 HF1 (10.3.0.105) or MiVB SVI R2.1.0.9-06. Apply the additional hardening in KB000129466 and verify service operation. If you must defer upgrading, use the interim controls for your deployment. Earlier hardening baselines do not establish that the flaws are fixed.
  - title: Hunt for the earlier MiCollab intrusion indicators
    hint: "CERT-FR lists 15 indicator entries, including network indicators 204[.]76[.]203[.]204, 204-76-203-204[.]sslip[.]io, hxxps://204[.]76[.]203[.]204/ and hxxps://204-76-203-204[.]sslip[.]io/. Use the complete Linux/Windows artifact, alias and SHA-256 lists in CERTFR-2026-ALE-018. A match alone does not prove compromise; preserve evidence and contact CERT-FR if found."
  - title: Investigate past exposure and preserve evidence
    hint: Review unexpected conferences, account activity, system changes and network connections. If compromise is suspected, isolate the system, preserve logs and relevant evidence, and escalate to incident responders. US federal civilian agencies should follow CISA’s forensic triage guidance for the seven flagged entries and meet the December 21 remediation deadline.
sources:
  - name: Mitel MISA-2026-0015
    url: https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015
    primary: true
  - name: CERT-FR exploitation alert
    url: https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-018/
    primary: true
  - name: Mitel earlier AWV advisory
    url: https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012
    primary: true
  - name: CISA Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    says: Adds eight vulnerabilities on December 18 with seven forensic-triage flags and a December 21 deadline.
    primary: true
  - name: CISA BOD 26-04 forensic triage guidance
    url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
    says: Explains evidence collection, containment and escalation for agencies responding to flagged entries.
    primary: true
---

Mitel first reported exploitation affecting MiCollab and MiVB SVI on December 2. It expanded hardening compatibility on December 10. Its December 17 revision named 15 CVEs and provided patches, confirming exploitation of eight. For MiVB SVI, this advisory lists CVE-2026-146868, which requires authentication. MiCollab also has flaws reachable without signing in and others that require a valid account, administrative privileges or local access. The vendor’s assessment covers supported releases.

On December 18 CISA listed the eight CVEs Mitel confirmed exploited: CVE-2026-146857, CVE-2026-146859, CVE-2026-146868, CVE-2026-146879, CVE-2026-146888, CVE-2026-155111, CVE-2026-155112 and CVE-2026-155117. CVE-2026-146879 is the only one in this batch without a forensic-triage flag. CISA lists ransomware use as unknown and gives no victim count.

MiCollab 10.3 HF1 (10.3.0.105) includes the earlier MISA-2026-0012 fixes. The earlier advisory’s patch does not replace this upgrade. CERT-FR’s artifacts come from the earlier conferencing investigations and do not establish indicators for every CVE here. Apply hardening in KB000129466 after updating and investigate exposure that preceded the upgrade.
