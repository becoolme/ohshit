---
title: "ServiceNow reports limited exploitation of AI Platform flaw CVE-2026-138442"
level: 4
date: 2026-12-17
tags: [servicenow, rce, enterprise]
summary: >-
  ServiceNow's CVE record reports limited exploitation of a critical AI Platform sandbox escape before remediation. ServiceNow says it deployed an update to hosted instances. Partner-managed and self-hosted customers should confirm their exact build against the vendor advisory.
splash: "Network-reachable ServiceNow AI Platform on affected Yokohama, Zurich, Australia and Brazil builds. No login required."
wipe: "Verify each instance's patched build with ServiceNow and investigate activity from before remediation."
inTheWild: disputed
inTheWildNote: "ServiceNow reports limited exploitation. CISA's Dec 18 SSVC marks it as none."
cves:
  - id: CVE-2026-138442
    score: 9.3
    name: Pre-authentication script sandbox escape
    description: An unauthenticated actor with network access to an affected instance could execute arbitrary code on that instance.
timeline:
  - date: Dec 17, 2026
    title: ServiceNow publishes the CVE at 19:46 UTC
    body: The vendor's record reports limited exploitation before remediation and direct notice to customers it identified as affected.
  - date: Dec 18, 2026
    title: CISA adds an SSVC assessment
    body: The CISA assessment attached to the CVE classifies exploitation as none, in contrast with ServiceNow's account.
checklist:
  - title: Verify the exact build of every instance
    hint: Include hosted, partner-managed and self-hosted instances. Ask ServiceNow or the operator to confirm the build and installation time against KB3241765.
  - title: Apply a supported fixed build promptly
    hint: Follow KB3241765 for the instance's release and hotfix line. If a patch is delayed, coordinate restricted access and compensating controls with ServiceNow or the operator.
  - title: Review activity from before remediation
    hint: Preserve instance, access and audit logs. Review unexpected administrative changes, script activity and data access. Open a support or incident-response case if you received a notice or find anomalies.
  - title: Contain and recover any compromised instance
    hint: Coordinate isolation with the operator, revoke affected sessions, rotate exposed credentials and integration secrets, and validate the instance before restoring normal access.
sources:
  - name: ServiceNow CNA record and CISA SSVC assessment
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/138xxx/CVE-2026-138442.json
    primary: true
  - name: ServiceNow remediation advisory KB3241765
    url: https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765
  - name: Cloud Security Alliance analysis of the conflicting signals
    url: https://labs.cloudsecurityalliance.org/research/csa-research-note-servicenow-cve-2026-138442-sandbox-escape/
---

An unauthenticated actor with network access to an affected instance could execute code on that instance. The ServiceNow CNA record assigns a CVSS 4.0 base score of 9.3. It says ServiceNow deployed the update to hosted instances and made it available to partners and self-hosted customers. The company has not specified a customer count or named the affected customers in the record.

The CVE lists custom affected-version cutoffs at Yokohama Patch 13 Hot Fix 5a, Zurich Patch 10 Hot Fix 4b and patches 12, 12a and 13, Australia patches 5, 5a, 6, 7 and 8, and Brazil patches 1 and 2. Compare the exact patch and hotfix line with KB3241765 or confirm it with ServiceNow support. A patch number by itself does not identify the build installed on an instance.

Cloud Security Alliance also notes that secondary coverage quotes the vendor's batch advisory as reporting no evidence of malicious exploitation, without directly verifying that wording. The vendor's CVE-specific statement and CISA's attached assessment remain the directly verifiable accounts.
