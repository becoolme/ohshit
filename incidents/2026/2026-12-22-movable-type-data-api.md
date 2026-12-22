---
title: "Six Apart patches four Movable Type flaws after observing Data API exploitation"
level: 4
date: 2026-12-22
tags: [Movable Type, Six Apart, CMS, Data API, exploitation]
summary: "Six Apart observed exploitation of CVE-2026-144980, a Data API information disclosure flaw. The same update fixes three other flaws. Upgrade Movable Type to 9.3.3, 9.0.13 or 8.8.9, or use the matching Premium fix. Six Apart says its Cloud Edition is patched."
splash: "Self-managed Movable Type and Premium deployments, including Advanced and AMI installations. Affected unsupported releases also need action."
wipe: "Apply the matching release now. If delayed, disable the Data API and restrict access to both CGI entry points. Review access logs."
inTheWild: 'yes'
inTheWildNote: "Six Apart observed exploitation of CVE-2026-144980. The other three lack confirmation."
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
checklist:
  - title: "Apply the fixed release for your edition"
    hint: "Identify the installed product and series in your deployment inventory. Back up the database. For the software edition, Six Apart strongly recommends installing in a separate directory instead of overwriting the current install. Follow the vendor’s AMI update manual for existing instances. Migrate unsupported systems to a fixed release or isolate them until you can."
  - title: "Restrict access while an update is pending"
    hint: "Disable the Data API in the administration settings and restrict access to mt.cgi and mt-data-api.cgi at the server or network boundary. Authenticated system administrators retain Data API access even when it is disabled. Verify the restrictions from an untrusted network and apply the fix as soon as possible."
  - title: "Review logs and investigate unexpected access"
    hint: "For software and AMI editions, preserve web and application logs and review suspicious requests to mt-data-api.cgi. Correlate with application activity and the data the deployment exposed. One request alone is insufficient to establish compromise. Managed cloud customers should check for an official notice from Six Apart and verify it through their usual support channel."
sources:
  - name: "Six Apart Japanese security update"
    url: https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html
    says: "Confirms one exploited CVE, six fixed builds, affected legacy releases, mitigation and Cloud and AMI handling."
    primary: true
  - name: "JPCERT/CC December 22 alert"
    url: https://www.jpcert.or.jp/english/at/2026/at260042.html
    says: "Relays Six Apart’s exploitation finding and explains the remaining administrator access when the Data API is disabled."
    primary: true
  - name: "JVN coordinated advisory"
    url: https://jvn.jp/en/jp/JVN87281170/
    says: "Lists all four CVEs, unauthenticated impact, CVSS ratings and fixed edition versions."
    primary: true
---

Six Apart says it observed attacks exploiting **CVE-2026-144980**, which can expose hidden information through the Data API without authentication. The vendor has not published the number of affected installations or what information attackers obtained. JVN identifies three additional unauthenticated vulnerabilities in the same batch, including a Perl code execution issue. The releases address all four.

Affected software branches run through **9.3.2**, **9.0.12** and **8.8.8**, and Premium branches through **9.3.2**, **9.0.12** and **2.20**. Advanced variants are included. Six Apart also identifies affected end-of-life branches dating back to Movable Type 5.1 and older Premium 1.x and 2.x releases. It reports that the December 22 Cloud Edition maintenance applied the fixes even where automatic updates were disabled. The vendor said it would publish new images to AWS Marketplace when ready. For existing instances follow its [AMI upgrade guide](https://www.movabletype.jp/documentation/mt9/installation/aws/update/).

This batch is separate from the December 1 [installation wizard vulnerability](/incidents/movable-type-install-wizard/). Removing the wizard addresses that earlier issue. The December 22 update and containment steps address the new Data API and listing framework flaws.
