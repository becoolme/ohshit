---
title: "Mitel warns of active MiCollab and MiVB SVI exploitation while fixes are pending"
level: 4
date: 2026-12-02
updated: 2026-12-04
tags: [Mitel, MiCollab, MiVB SVI, exploitation]
ecosystems: [mitel]
summary: >-
  Mitel confirms exploitation affecting MiCollab and MiVoice Business Solution Virtual Instance. Restrict exposure and apply vendor hardening; security updates are still in development, and the mitigations affect service functionality.
splash: "MiCollab 10.3.0.18 and earlier; MiVB SVI R2.1.0.9-2 and earlier, especially on untrusted networks."
wipe: "Restrict access; use KB000129466 to update to the mitigation baseline and apply hardening. Track the pending security updates."
inTheWild: yes
inTheWildNote: "Mitel confirms active exploitation in its December 2 advisory."
cves: []
fixed:
  - product: MiCollab / MiVB SVI
    version: none
    status: "Security updates pending; vendor hardening reduces exposure."
timeline:
  - date: Dec 2, 2026
    title: Mitel publishes critical exploitation warning
    body: "MISA-2026-0015 provides interim hardening for both products while security updates are developed."
  - date: Dec 3, 2026
    title: CERT-FR expands its alert
    body: "The update adds MISA-2026-0015 to the December 2 alert about earlier MiCollab AWV compromises."
checklist:
  - title: Restrict access and obtain the vendor procedure
    hint: "Contact your Mitel authorized partner for KB000129466. Restrict affected services from untrusted networks and assess the service impact of hardening."
  - title: Apply the mitigation baseline and hardening
    hint: "Mitel specifies MiCollab 10.3 (10.3.0.18) plus its hardening scripts, or MiVB SVI R2.1.0.9-2 plus its hardening measures. These are mitigation baselines, not fixed releases; follow the KB for your deployment."
  - title: Hunt for the earlier MiCollab intrusion indicators
    hint: "CERT-FR lists 15 indicator entries, including network indicators 204[.]76[.]203[.]204, 204-76-203-204[.]sslip[.]io, hxxps://204[.]76[.]203[.]204/ and hxxps://204-76-203-204[.]sslip[.]io/. Use the complete Linux/Windows artifact, alias and SHA-256 lists in CERTFR-2026-ALE-018. A match alone does not prove compromise; preserve evidence and contact CERT-FR if found."
  - title: Check for the security updates
    hint: "Monitor MISA-2026-0015 and KB000129466 with your partner. Hardening is interim; apply the security updates when Mitel releases them."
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
---

Mitel's December 2 warning covers supported MiCollab and MiVB SVI deployments. The vendor rates the risk critical and confirms exploitation, warranting L4. The public advisory does not describe the new flaws' exact authentication requirements or assign CVE identifiers. Exposure to untrusted networks is a particular concern. End-of-support products are outside the vendor's assessment.

Keep the two advisories separate when checking remediation. MISA-2026-0012 concerns five earlier MiCollab Audio, Web and Video Conferencing vulnerabilities, with a patch for 10.3.0.18 or an upgrade to a later release. That patch does not establish that MISA-2026-0015 is fixed. CERT-FR's intrusion artifacts accompany its earlier AWV findings; they do not establish the new flaws' mechanism or a MiVB-specific intrusion chain. Obtain the detailed KB000129466 procedure from your authorized partner if you cannot access it; installing the baseline alone is insufficient.
