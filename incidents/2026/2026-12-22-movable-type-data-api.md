---
title: "Movable Type RCE and Data API flaws are both under attack"
updated: 2026-12-26
level: 4
date: 2026-12-22
tags: [Movable Type, Six Apart, CMS, Data API, exploitation]
summary: "Six Apart now confirms exploitation of CVE-2026-139968 RCE as well as CVE-2026-144980 Data API disclosure. The December 22 update also fixes two other flaws. Upgrade Movable Type to 9.3.3, 9.0.13 or 8.8.9, or use the matching Premium fix. Six Apart says Cloud Edition is patched."
splash: "Unpatched Movable Type/Premium (Advanced/AMI and affected EOL builds included); the RCE and Data API flaws need no login."
wipe: "Apply the matching release now. If delayed, disable the Data API and restrict access to both CGI entry points. Review access logs."
inTheWild: 'yes'
inTheWildNote: "Six Apart confirms CVE-2026-139968 and CVE-2026-144980 attacks; others unconfirmed."
cves:
  - id: CVE-2026-139968
    score: 9.8
    name: Listing framework code execution
    description: "A remote unauthenticated attacker may execute arbitrary Perl code. JVN gives a CVSS 3.0 score of 9.8."
  - id: CVE-2026-144980
    score: 7.5
    name: Data API information disclosure
    description: "A remote unauthenticated attacker may read hidden information. JVN gives a CVSS 3.0 score of 7.5."
  - id: CVE-2026-150519
    score: 5.3
    name: Password reset email content manipulation
    description: "A remote unauthenticated attacker may tamper with password reset email content. JVN gives a CVSS 3.0 score of 5.3."
  - id: CVE-2026-154040
    score: 7.3
    name: Content field listing SQL injection
    description: "A remote unauthenticated attacker may execute arbitrary SQL. JVN gives a CVSS 3.0 score of 7.3."
fixed:
  - { product: Movable Type 9.3.x, version: 9.3.3 }
  - { product: Movable Type 9.0.x, version: 9.0.13 }
  - { product: Movable Type 8.8.x, version: 8.8.9 }
  - { product: Movable Type Premium 9.3.x, version: 9.3.3 }
  - { product: Movable Type Premium 9.0.x, version: 9.0.13 }
  - { product: Movable Type Premium 2.x, version: '2.21' }
timeline:
  - date: Dec 22, 2026
    title: "Six Apart ships fixes and confirms attacks against the information disclosure flaw"
    body: "JPCERT/CC issues an alert. Six Apart patches Cloud Edition, including instances with automatic updates disabled, and says it contacted customers when it suspected attacks."
  - date: Dec 23, 2026
    title: CISA adds the known exploited vulnerability to KEV
    body: "CISA lists CVE-2026-144980 with a December 26 catalog due date. This catalog entry does not flag forensic triage; it does not establish that a deployment is clean."
  - date: Dec 24, 2026
    title: Vendor also confirms attacks exploiting the listing-framework RCE
    body: "Six Apart adds CVE-2026-139968 exploitation confirmation. Fixes remain the same December 22 builds; no confirmed attacks on the other two flaws are stated."
checklist:
  - title: "Apply the fixed release for your edition"
    hint: "Identify the installed product and series in your deployment inventory. Back up the database. For the software edition, Six Apart strongly recommends installing in a separate directory instead of overwriting the current install. Follow the vendor’s AMI update manual for existing instances. Migrate unsupported systems to a fixed release or isolate them until you can."
  - title: "Restrict access while an update is pending"
    hint: "Disable the Data API in the administration settings and restrict access to mt.cgi and mt-data-api.cgi at the server or network boundary. Authenticated system administrators retain Data API access even when it is disabled. Verify the restrictions from an untrusted network and apply the fix as soon as possible."
  - title: "Review logs and investigate unexpected access"
    hint: "For software and AMI editions, preserve web and application logs and review suspicious requests to mt-data-api.cgi and mt.cgi, the two entry points the vendor says to restrict. Correlate requests with application activity and host evidence, including unexpected processes, files, accounts or exposed credentials; do not assume disabling the Data API alone contains the RCE. One request alone is insufficient to establish compromise. Managed cloud customers should check for an official notice from Six Apart and verify it through their usual support channel."
  - title: Check the KEV response and preserve investigation evidence
    hint: "CISA added CVE-2026-144980 on December 23 and records December 26, 2026 as the catalog due date. The catalog does not flag triage for this Data API entry, but that is not a clean-host finding and does not cover the separately confirmed RCE. Preserve logs and investigate suspicious activity while applying the complete update. Covered federal agencies should use the linked BOD 26-04 guidance to determine risk/exposure-based obligations; the catalog date is not a universal deadline for every reader."
sources:
  - name: "Six Apart Japanese security update"
    url: https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html
    says: "Confirms two exploited CVEs after the December 24 addition, six fixed builds, legacy scope, mitigation and Cloud/AMI handling."
    primary: true
  - name: "JPCERT/CC December 22 alert"
    url: https://www.jpcert.or.jp/english/at/2026/at260042.html
    says: "Relays Six Apart’s exploitation finding and explains the remaining administrator access when the Data API is disabled."
    primary: true
  - name: "JVN coordinated advisory"
    url: https://jvn.jp/en/jp/JVN87281170/
    says: "Lists all four CVEs, unauthenticated impact, CVSS ratings and fixed edition versions."
    primary: true
  - name: CISA original Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: "December 23 inclusion, December 26 catalog due date and the entry-specific forensic-triage designation for CVE-2026-144980."
  - name: CISA BOD 26-04 implementation guidance
    url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
    primary: true
    says: "Agency triage guidance: scope, preserve evidence before changes when feasible, patch, contain, analyze and escalate. Its step target times are recommendations, not separate mandatory deadlines."
---

Six Apart says it observed attacks exploiting **CVE-2026-144980**, which can expose hidden information through the Data API without authentication. On December 24, Six Apart also confirmed attacks exploiting **CVE-2026-139968**, the listing-framework Perl code execution flaw. The vendor has not published a victim total or what information attackers obtained. The same releases fix all four issues; attacks on CVE-2026-150519 and CVE-2026-154040 remain unconfirmed in the notice.

Affected software branches run through **9.3.2**, **9.0.12** and **8.8.8**, and Premium branches through **9.3.2**, **9.0.12** and **2.20**. Advanced variants are included. Six Apart also identifies affected end-of-life branches dating back to Movable Type 5.1 and older Premium 1.x and 2.x releases. It reports that the December 22 Cloud Edition maintenance applied the fixes even where automatic updates were disabled. The vendor said it would publish new images to AWS Marketplace when ready. For existing instances follow its [AMI upgrade guide](https://www.movabletype.jp/documentation/mt9/installation/aws/update/).

This batch is separate from the December 1 [installation wizard vulnerability](/incidents/movable-type-install-wizard/). Removing the wizard addresses that earlier issue. The December 22 update and containment steps address the new Data API and listing framework flaws.
