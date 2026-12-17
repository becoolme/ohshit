---
title: Trellix confirms exploitation of an HX appliance flaw and publishes emergency hotfix guidance
level: 4
date: '2026-12-14'
updated: '2026-12-16'
tags:
- Trellix
- endpoint security
- management console
summary: Trellix confirmed exploitation of an internet-facing HX appliance flaw and recommends Hotfix 25 for
  5.3.x and 10.0.x. Its December 16 advisory adds an immediate isolation and HF1 patch instruction for HX-DMZ. The exploited CVE is not established.
splash: HX appliances with a reachable agent web service, especially internet-facing controllers. Patch all
  configurations.
wipe: Verify Hotfix 25, request Trellix indicators, and follow vendor recovery guidance for appliances with
  suspected compromise.
inTheWild: 'yes'
inTheWildNote: Trellix confirms HX appliance exploitation. The exact exploited CVE is unclear.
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
- date: Dec 5, 2026
  title: Trellix confirms exploitation in customer environments
  body: The company reports a small number of customer reports and does not give an exact victim count.
- date: Dec 7, 2026
  title: Trellix releases a manual hotfix
  body: Hotfix 22 was issued before the later automatic rollout. Trellix says it also patched its own HX infrastructure.
- date: Dec 12, 2026
  title: Trellix rolls out Hotfix 25
  body: The company automatically deployed the update to online appliances and told HX customers. It says the
    update removes the HX Host Remediation Module.
- date: Dec 14, 2026
  title: Trellix publishes its appliance incident account and HX Console records
  body: Trellix distributed Security Content packages 999.108 and 999.208. Its public incident page and the
    Console CVE records list different identifiers.
- date: Dec 15, 2026
  title: Trellix updates its notice and Ireland NCSC advises patching
  body: The vendor gives verification and recovery steps. NCSC lists the three public HX Console CVEs and directs
    organizations to Trellix’s support bulletin.
- date: Dec 16, 2026
  title: Trellix adds emergency HX-DMZ guidance and corrects its CVE list
  body: The current advisory calls for immediate network disconnection and HX-DMZ HF1. Its three CVEs now match the public HX Console records.
checklist:
- title: Isolate and patch HX-DMZ appliances
  hint: Trellix asks HX-DMZ customers to disconnect appliances from the network immediately and apply HX-DMZ HF1. Coordinate the isolation and recovery with Trellix support.
- title: Check Hotfix 25 and security content on every appliance
  hint: Run show images hotfix and confirm 5.3.x HF2 or 10.0.x HF3 for the documented appliance incident. Check
    content 999.108 or 999.208 for the applicable channel, or a newer approved package. Apply the vendor update
    if automatic rollout did not reach your device. Hotfix 25 removes the HX Host Remediation Module and does
    not require reboot for installation. Use support bulletin 000015975 or Trellix support to verify the fixes
    applicable to the separate Console CVE records.
- title: Check for compromise and recover with Trellix support
  hint: Request the vendor’s indicators and check procedure. Preserve evidence and use the supported check
    or offline disk images because checks on a compromised appliance may be unreliable. Trellix requires a
    reboot before treating the compromise check as clean. Preserve evidence first and follow its verification
    guidance. If compromise is suspected, install the applicable security content, then rotate PKI keys and redeploy agents. Use a clean image if rebuilding and follow Trellix recovery guidance.
- title: Reduce unauthorized reachability
  hint: Review agent-service exposure on internet-facing appliances and VIPs with your Trellix contact. Restrict
    WebUI, SSH and management port 3000 to trusted networks, and use the vendor’s segmentation and proxy guidance
    for services that agents need to reach.
sources:
- name: Trellix HX appliance incident advisory
  url: https://www.trellix.com/trust/security-advisory/
  primary: true
  says: Confirms exploitation, lists Hotfix 25 and content updates, and supplies defensive and recovery steps.
    The December 16 revision lists the same three CVEs as the public Console records and adds specific HX-DMZ isolation and patch guidance.
- name: Trellix CNA record for CVE-2026-13403
  url: https://www.cve.org/CVERecord?id=CVE-2026-13403
  primary: true
  says: Lists command execution and affected Console versions.
- name: Trellix CNA record for CVE-2026-107101
  url: https://www.cve.org/CVERecord?id=CVE-2026-107101
  primary: true
  says: Lists authentication bypass and affected Console versions.
- name: Trellix CNA record for CVE-2026-107105
  url: https://www.cve.org/CVERecord?id=CVE-2026-107105
  primary: true
  says: Lists authorization bypass with file upload and affected Console versions.
- name: Ireland NCSC HX Console advisory
  url: https://www.ncsc.gov.ie/pdfs/2612150220_Trellix_Multiple_CVEs.pdf
  primary: true
  says: Lists the three Console CVEs and links the sign-in-gated Trellix bulletin.
- name: Public CNA record for CVE-2026-13404
  url: https://www.cve.org/CVERecord?id=CVE-2026-13404
  says: The identifier listed in an earlier revision of the incident notice is assigned to a different product.
  primary: true
fixed:
- product: HX 5.3.x
  version: 5.3.x HF2
  status: Hotfix 25, vendor appliance incident guidance
- product: HX 10.0.x
  version: 10.0.x HF3
  status: Hotfix 25, vendor appliance incident guidance
- product: HX-DMZ
  version: HX-DMZ HF1
  status: December 16 isolation and emergency patch guidance
---

Trellix says it confirmed exploitation of an HX appliance zero-day on December 5 after receiving reports from a small number of customers. Its December 14 public advisory says unauthenticated access to the agent-facing web service was required and recommends patching every configuration. The vendor has not published an exact victim count. L4 reflects exploitation confirmed by Trellix.

An earlier revision listed CVE-2026-13404, which the public record assigns to a different product. The December 16 revision names CVE-2026-13403, CVE-2026-107101 and CVE-2026-107105, in agreement with Trellix’s HX Console filings and Ireland NCSC. The three records list HX Console 10.0.5 and earlier as affected. Their CVSS 4.0 scores are 10.0, 9.2 and 9.2. The public reports do not establish which identifier corresponds to the exploited flaw.

The table shows the emergency appliance hotfixes Trellix specifies. The December 16 advisory tells HX-DMZ customers to disconnect appliances immediately and apply HX-DMZ HF1. Confirm separate HX Console fixes and appliance-specific instructions through [Trellix support bulletin 000015975](https://support.trellix.com/s/article/000015975), which requires sign-in.
