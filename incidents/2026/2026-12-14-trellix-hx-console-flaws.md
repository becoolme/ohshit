---
title: Trellix confirms exploitation of an HX appliance flaw and publishes emergency hotfix guidance
level: 4
date: '2026-12-14'
updated: '2026-12-30'
tags:
- Trellix
- endpoint security
- management console
summary: CISA now lists all three HX Console CVEs as exploited. Verify security content against the exact Primary or DMZ build; older 5.3 builds need higher content versions. Isolate HX-DMZ and apply HF1. Preserve evidence and follow Trellix compromise checks and recovery guidance.
splash: HX appliances with a reachable agent web service, especially internet-facing controllers. Patch all
  configurations.
wipe: Isolate HX-DMZ and install HF1. For HX, verify build-specific security content, check for compromise with Trellix and follow its recovery guidance.
inTheWild: 'yes'
inTheWildNote: CISA now confirms exploitation of all three HX Console CVEs.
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
- date: Dec 30, 2026
  title: CISA lists all three HX Console CVEs as exploited
  body: KEV adds CVE-2026-13403, CVE-2026-107101 and CVE-2026-107105, all due January 2 for FCEB agencies; 13403 is specifically marked for forensic triage.
checklist:
- title: Isolate and patch HX-DMZ appliances
  hint: Trellix asks HX-DMZ customers to disconnect appliances from the network immediately and apply HX-DMZ HF1. Coordinate the isolation and recovery with Trellix support.
- title: Verify exact build and channel against the vendor package matrix
  hint: Record the Primary or DMZ role and version, inspect installed hotfixes with show images hotfix, then use the table below and the vendor matrix. Primary 10.0.1/10.0.2/10.0.4/10.0.5 and 5.3.3 need content 999.108/999.208 or higher; Primary 5.3.0–5.3.2 need 999.109/999.209 or higher. For the documented manual alternative on Primary 10.0.5, install HF22, HF24 and HF25. DMZ 10.0.4/10.0.5 needs content 999.110/999.210 or higher with HX-DMZ HF1 as the manual alternative. Security Content at the correct matrix threshold includes the previous hotfixes; if it has already updated the controller, no additional manual patch installation is required. This does not replace isolation or compromise checks. Hotfix 25 disables and uninstalls the HX Host Remediation Module. Ask Trellix to confirm other builds and packages; patch installation does not require a reboot, but the compromise-check procedure does.
- title: Check for compromise and recover with Trellix support
  hint: Request the vendor’s indicators and check procedure. Preserve evidence and use the supported check
    or offline disk images because checks on a compromised appliance may be unreliable. Trellix requires a
    reboot before treating the compromise check as clean. Preserve evidence first and follow its verification
    guidance. If compromise is suspected, install the applicable security content, then rotate PKI keys and redeploy agents. Use a clean image if rebuilding and follow Trellix recovery guidance.
- title: Reduce unauthorized reachability
  hint: Review agent-service exposure on internet-facing appliances and VIPs with your Trellix contact. Restrict
    WebUI, SSH and management port 3000 to trusted networks, and use the vendor’s segmentation and proxy guidance
    for services that agents need to reach. The vendor advises taking DMZ appliances and agent VIPs off the internet or using an inspecting proxy to block /femex/ and other non-agent paths.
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
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: December 30 additions identify all three Console CVEs as exploited; January 2 FCEB deadline; 13403 has forensic triage Yes, the two bypass flaws No.
fixed:
- product: HX Primary 10.0.1/10.0.2/10.0.4/10.0.5 and 5.3.3
  version: 999.108 / 999.208 or higher
  status: Security Content; Primary 10.0.5 manual alternative requires HF22, HF24 and HF25
- product: HX Primary 5.3.0–5.3.2
  version: 999.109 / 999.209 or higher
  status: Higher Security Content threshold for these builds
- product: HX-DMZ 10.0.4/10.0.5
  version: HX-DMZ HF1
  status: Disconnect immediately; Security Content 999.110 / 999.210 or higher; HF1 required

---

Trellix says it confirmed exploitation of an HX appliance zero-day on December 5 after receiving reports from a small number of customers. Its December 14 public advisory says unauthenticated access to the agent-facing web service was required and recommends patching every configuration. The vendor has not published an exact victim count. L4 reflects exploitation confirmed by Trellix.

An earlier revision listed CVE-2026-13404, which the public record assigns to a different product. The December 16 revision names CVE-2026-13403, CVE-2026-107101 and CVE-2026-107105, in agreement with Trellix’s HX Console filings and Ireland NCSC. The three records list HX Console 10.0.5 and earlier as affected. Their CVSS 4.0 scores are 10.0, 9.2 and 9.2. Earlier reports did not establish which identifier corresponded to the exploited flaw. On December 30, CISA added all three to KEV, establishing exploitation for each; it does not establish that every attack used them together.

The earlier table grouped fixes under broad 5.3.x/10.0.x hotfix labels. The current vendor matrix instead requires the exact Primary/DMZ build and Security Content thresholds shown above; the Primary 10.0.5 manual route requires HF22, HF24 and HF25. The December 16 advisory tells HX-DMZ customers to disconnect appliances immediately and apply HX-DMZ HF1. Confirm separate HX Console fixes and appliance-specific instructions through [Trellix support bulletin 000015975](https://support.trellix.com/s/article/000015975), which requires sign-in.

CISA sets a **January 2, 2027** remediation deadline for FCEB agencies. It marks CVE-2026-13403 for forensic triage; the other two entries do not have that flag. Trellix’s existing compromise checks and recovery instructions still apply across relevant HX deployments. No ransomware campaign, attacker identity or new victim count is established by these KEV entries.
