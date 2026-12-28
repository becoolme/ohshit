---
title: Movable Type RCE and Data API flaws are both under attack
updated: '2026-12-28'
level: 4
date: 2026-12-22
tags:
- Movable Type
- Six Apart
- PowerCMS
- Data API
- exploitation
summary: Six Apart confirms CVE-2026-139968 RCE and CVE-2026-144980 attacks. Upgrade Movable Type to 9.3.3, 9.0.13 or 8.8.9, or matching Premium fixes; Six Apart says its Cloud Edition is patched. PowerCMS has three related flaws, excludes this RCE, and has no announced fixed build.
splash: Unpatched Movable Type/Premium (Advanced/AMI/EOL) and affected PowerCMS; MT RCE/Data API need no login; PowerCMS SQL needs login.
wipe: 'Update Movable Type/Premium; restrict both CGI entry points if delayed. PowerCMS: restrict admin access and disable or restrict Data API.'
inTheWild: 'yes'
inTheWildNote: Six Apart confirms CVE-2026-139968 and CVE-2026-144980 attacks; others unconfirmed.
cves:
- id: CVE-2026-139968
  score: 9.8
  name: Listing framework code execution
  description: 'A remote unauthenticated attacker may execute arbitrary Perl code in Movable Type (JVN CVSS 3.0: 9.8). PowerCMS says this RCE does not affect its product.'
- id: CVE-2026-144980
  score: 7.5
  name: Data API information disclosure
  description: 'A remote unauthenticated attacker may read hidden information in Movable Type (JVN CVSS 3.0: 7.5). PowerCMS also confirms Data API impact.'
- id: CVE-2026-150519
  score: 5.3
  name: Password reset email content manipulation
  description: 'A remote unauthenticated attacker may tamper with password reset email content in Movable Type (JVN CVSS 3.0: 5.3). PowerCMS also confirms Data API impact.'
- id: CVE-2026-154040
  score: 7.3
  name: Content field listing SQL injection
  description: 'A remote unauthenticated attacker may execute arbitrary SQL in Movable Type (JVN CVSS 3.0: 7.3). PowerCMS confirms its corresponding admin-screen issue requires login.'
fixed:
- product: Movable Type 9.3.x
  version: 9.3.3
- product: Movable Type 9.0.x
  version: 9.0.13
- product: Movable Type 8.8.x
  version: 8.8.9
- product: Movable Type Premium 9.3.x
  version: 9.3.3
- product: Movable Type Premium 9.0.x
  version: 9.0.13
- product: Movable Type Premium 2.x
  version: '2.21'
- product: PowerCMS 7.2 / 6.84 / 5.44 and earlier including EOL
  version: pending
  status: Vendor plans a future fixed release; no date announced
- product: PowerCMS Cloud
  version: planned suspension
  status: Data API stop planned; completion and resumption not announced
timeline:
- date: Dec 22, 2026
  title: Six Apart ships fixes and confirms attacks against the information disclosure flaw
  body: JPCERT/CC issues an alert. Six Apart patches Cloud Edition, including instances with automatic updates disabled, and says it contacted customers when it suspected attacks.
- date: Dec 23, 2026
  title: CISA adds the known exploited vulnerability to KEV
  body: CISA lists CVE-2026-144980 with a December 26 catalog due date. This catalog entry does not flag forensic triage; it does not establish that a deployment is clean.
- date: Dec 24, 2026
  title: Vendor also confirms attacks exploiting the listing-framework RCE
  body: Six Apart adds CVE-2026-139968 exploitation confirmation. Fixes remain the same December 22 builds; no confirmed attacks on the other two flaws are stated.
- date: Dec 24, 2026
  title: PowerCMS confirms three related flaws and temporary controls
  body: Alfasado excludes CVE-2026-139968 RCE, confirms three other CVEs, plans a later fix and a cloud Data API suspension. Neither fixed-release timing nor completed suspension is stated.
- date: Dec 28, 2026
  title: CISA adds the separately exploited RCE to KEV
  body: CVE-2026-139968 receives a December 31 catalog due date and forensic-triage flag. This differs from CVE-2026-144980, added December 23 with a December 26 date and no triage flag. Fixed releases are unchanged.
checklist:
- title: Apply the fixed Movable Type or Premium release
  hint: Preserve evidence before changes where feasible when responding under forensic-triage requirements. Identify the installed product and series in your deployment inventory. Back up the database. For the software edition, Six Apart strongly recommends installing in a separate directory instead of overwriting the current install. Follow the vendor’s AMI update manual for existing instances. Migrate unsupported systems to a fixed release or isolate them until you can.
- title: Restrict access while an update is pending
  hint: Disable the Data API in the administration settings and restrict access to mt.cgi and mt-data-api.cgi at the server or network boundary. Authenticated system administrators retain Data API access even when it is disabled. Verify the restrictions from an untrusted network and apply the fix as soon as possible.
- title: Review logs and investigate unexpected access
  hint: For software and AMI editions, preserve web and application logs and review suspicious requests to mt-data-api.cgi and mt.cgi, the two entry points the vendor says to restrict. Correlate requests with application activity and host evidence, including unexpected processes, files, accounts or exposed credentials; do not assume disabling the Data API alone contains the RCE. One request alone is insufficient to establish compromise. Managed cloud customers should check for an official notice from Six Apart and verify it through their usual support channel.
- title: Check the KEV response and preserve investigation evidence
  hint: CISA lists CVE-2026-144980 (added December 23, catalog due December 26, no forensic-triage flag) and CVE-2026-139968 RCE (added December 28, catalog due December 31, forensic triage flagged). Covered federal agencies should apply the linked BOD 26-04 risk/exposure-based requirements. For triage, scope systems and preserve volatile and relevant persistent evidence before changes where feasible, then patch/stabilize, contain, analyze and escalate. Step target times are recommendations. Neither catalog date is a universal deadline for all readers; the Data API entry’s absent flag is not a clean-host finding.
- title: Apply PowerCMS-specific interim controls
  hint: For PowerCMS 7.2, 6.84, 5.44 and earlier including EOL, restrict the admin screen to trusted sources using IP restrictions or HTTP authentication. Restrict mt-data-api.cgi similarly if it must remain in use; consider disabling it until the vendor fix. For CGI/FastCGI, delete the API script or remove execution permission so it cannot run; if DataAPIScript renamed it, act on that filename. For PSGI, add RestrictedPSGIApp data_api to mt-config.cgi without removing existing app restrictions, then restart the PSGI application server. PowerCMS Cloud plans an all-environment API stop that may interrupt integrations; verify the actual provider notice and later resumption. Movable Type version numbers are not PowerCMS fixes; no PowerCMS exploitation is independently confirmed here.
sources:
- name: Six Apart Japanese security update
  url: https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html
  says: Confirms two exploited CVEs after the December 24 addition, six fixed builds, legacy scope, mitigation and Cloud/AMI handling.
  primary: true
- name: JPCERT/CC December 22 alert
  url: https://www.jpcert.or.jp/english/at/2026/at260042.html
  says: Relays Six Apart’s exploitation finding and explains the remaining administrator access when the Data API is disabled.
  primary: true
- name: JVN coordinated advisory
  url: https://jvn.jp/en/jp/JVN87281170/
  says: Lists the four Movable Type CVEs, unauthenticated impact, CVSS ratings and fixed Movable Type/Premium versions.
  primary: true
- name: CISA original Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: 'CVE-2026-144980: December 23 inclusion, December 26 catalog date, no triage flag. CVE-2026-139968: December 28 inclusion, December 31 date, triage flagged. Both are known exploited; the RCE entry does not cover PowerCMS.'
- name: CISA BOD 26-04 implementation guidance
  url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
  primary: true
  says: 'Agency triage guidance: scope, preserve evidence before changes when feasible, patch, contain, analyze and escalate. Its step target times are recommendations, not separate mandatory deadlines.'
- name: Alfasado December 24 PowerCMS impact and mitigation notice
  url: https://www.powercms.jp/news/jvn87281170_powercms.html
  primary: true
  says: PowerCMS scope, RCE exclusion, authenticated SQL prerequisite, CGI/FastCGI/PSGI controls, pending fix and planned cloud API stop. Does not independently confirm PowerCMS attacks.
---

Six Apart says it observed attacks exploiting **CVE-2026-144980**, which can expose hidden information through the Data API without authentication. On December 24, Six Apart also confirmed attacks exploiting **CVE-2026-139968**, the listing-framework Perl code execution flaw. The vendor has not published a victim total or what information attackers obtained. The same releases fix all four issues; attacks on CVE-2026-150519 and CVE-2026-154040 remain unconfirmed in the notice.

Affected software branches run through **9.3.2**, **9.0.12** and **8.8.8**, and Premium branches through **9.3.2**, **9.0.12** and **2.20**. Advanced variants are included. Six Apart also identifies affected end-of-life branches dating back to Movable Type 5.1 and older Premium 1.x and 2.x releases. It reports that the December 22 Cloud Edition maintenance applied the fixes even where automatic updates were disabled. The vendor said it would publish new images to AWS Marketplace when ready. For existing instances follow its [AMI upgrade guide](https://www.movabletype.jp/documentation/mt9/installation/aws/update/). Six Apart says the separate MovableType.net SaaS product is unaffected.

This batch is separate from the December 1 [installation wizard vulnerability](/incidents/movable-type-install-wizard/). Removing the wizard addresses that earlier issue. The December 22 update and containment steps address the new Data API and listing framework flaws.

**PowerCMS:** Alfasado confirms CVE-2026-154040, CVE-2026-144980 and CVE-2026-150519 affect its product, but excludes the RCE. Its SQL issue requires admin-screen login; the Data API issues have their own exposure. A fix is planned for a later release without a date. The announced cloud API suspension is a plan, not evidence it has happened. Do not apply Six Apart’s fixed version numbers or exploitation confirmation to PowerCMS.

On December 28, CISA separately added **CVE-2026-139968** to KEV, with a December 31 catalog due date and a forensic-triage flag. Keep it distinct from the Data API entry’s December 23 addition, December 26 date and absent triage flag. The existing fixed builds and vendor-confirmed exploitation of both flaws remain unchanged. Apply the linked federal guidance where applicable; a patch or absent triage flag does not establish a clean system. This RCE listing does not extend to PowerCMS, which the vendor excludes from that flaw.
