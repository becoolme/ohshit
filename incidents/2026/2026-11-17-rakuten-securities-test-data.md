---
title: Rakuten Securities confirms staging-data theft and discloses SQL injection and WAF gaps
level: 4
date: 2026-11-17
updated: 2026-12-06
tags: [Rakuten Securities, data breach, test environment]
summary: Rakuten Securities confirms staging theft involving about 4.41 million personal-data records and 11.98 million accounts with identifiers only. Its December 4 report describes SQL injection through a third-party API and WAF gaps. Password/PIN exposure and resulting account abuse remain unconfirmed; investigation continues.
splash: Current/former customers and applicants represented in staging data, including unmasked production records; check your individual notice
wipe: Open the official notice directly, set up a passkey and consider temporary trading or withdrawal restrictions in security settings
inTheWild: yes
inTheWildNote: Vendor confirms staging-data exfiltration and SQL injection through a third-party API.
timeline:
  - date: Oct 27, 2026
    title: Attacks on a staging API begin
    body: The December 4 report retrospectively dates unauthorized access attempts against an externally supplied staging API to this day.
  - date: Nov 8, 2026
    title: Attacker penetrates inward from staging
    body: The later report dates internal intrusion from the staging environment to this day; it does not confirm intrusion into the production core database.
  - date: Nov 11, 2026
    title: Customer data is extracted
    body: The initial notice suspected outflow on this date; the December 4 report confirms it retrospectively. This is not the discovery date.
  - date: Nov 15–16, 2026
    title: Further customer-data exfiltration
    body: The December 4 report confirms extraction on November 11 and November 15–16, revising the initial suspected-outflow account.
  - date: Nov 16, 2026
    title: The company detects suspicious access and blocks the affected area
    body: The initial notice reports blocking and corrections. The December 4 report specifies all staging servers were stopped and attack-source IPs blocked.
  - date: Nov 17, 2026
    title: Rakuten Securities publishes the affected data categories
    body: It has identified affected customers and plans individual notifications, with two upper-bound account counts.
  - date: Nov 24, 2026
    title: Second report confirms theft and revises the populations
    body: About 4.41 million personal-data records include 3.22 million records relating to existing account holders and 1.19 million applicant records; duplicates are possible. Identifier-only data covers about 11.98 million accounts.
  - date: Dec 4, 2026
    title: Third report identifies SQL injection, WAF gaps and unmasked staging data
    body: The company reports missing controls to block direct WAF-bypassing access, malicious-program insertion via an API flaw, and an omitted exception approval for using production data. Investigation and monitoring expansion continue; compensation is conditional consideration.
checklist:
  - title: Verify the notice through Rakuten Securities directly
    hint: Open the official customer notice from a trusted bookmark or the company's website. It says its notification emails contain no URLs and it does not request personal or login information by telephone. Do not follow links or supply details in suspicious emails, SMS, calls or mail. Support is 0120-862-274, weekdays 08:30–17:00 and weekends 09:00–17:00; the notice does not specify a timezone for these hours.
  - title: Set up the vendor's passkey login
    hint: Open the passkey guide linked from the official notice at https://www.rakuten-sec.co.jp/web/security/passkey/guide/ and complete setup through the genuine service if it is not already configured. This protects future login attempts; it does not recover copied data.
  - title: Consider temporary transaction and withdrawal restrictions
    hint: Sign in through the official website, open security settings and review the vendor's temporary trading/service suspension controls at https://www.rakuten-sec.co.jp/web/security/account_lock/ . Choose restrictions appropriate to your account; the notice offers this option rather than announcing that all accounts have been frozen.
  - title: Check your individual notice and report suspected secondary harm
    hint: Open the December 4 report and the notice shown after signing in through the genuine service. Keep suspicious messages and contact the dedicated 0120-862-274 support line about calls, visits or suspected loss. The company will consider compensation case by case if this incident harms entrusted assets; it has not announced completed payments or a blanket refund. Staging shutdown and increased monitoring do not retrieve copied data.
sources:
  - name: Rakuten Securities original customer notice
    url: https://www.rakuten-sec.co.jp/smartphone/info/info20261117-02.html
    primary: true
    says: Gives two maximum account counts, fields, uncertain exfiltration, containment, planned notifications, passkey and restriction guidance, and the customer support number.
  - name: Rakuten Securities original November 17 press release
    url: https://www.rakuten-sec.co.jp/web/company/newsrelease/pdf/press2026111702.pdf
    primary: true
    says: Confirms the November 11/16/17 chronology, test-environment scope, both information groups and the lack of confirmed password/PIN exposure or resulting unauthorized transactions.
  - name: Rakuten Securities November 24 second report
    url: https://www.rakuten-sec.co.jp/web/company/newsrelease/pdf/press2026112402.pdf
    primary: true
    says: Confirms theft, revises both populations, distinguishes applicants and duplicate records, lists seven additional fields and financial-data limits; no confirmed password/PIN exposure or resulting account abuse.
  - name: Rakuten Securities December 4 third report
    url: https://www.rakuten-sec.co.jp/web/info/info20261204-02.html
    primary: true
    says: Retrospective attack/exfiltration chronology, staging SQL injection and WAF bypass, unmasked-data approval failure, containment and ongoing forensics, individual notices, passkey/restriction guidance and conditional compensation consideration.
  - name: Rakuten Securities original Japanese third-report PDF
    url: https://www.rakuten-sec.co.jp/web/company/newsrelease/pdf/press2026120401.pdf
    primary: true
    says: Same company report as the December 4 HTML; not independent corroboration. No confirmed production-core intrusion, password/PIN leak or resulting account abuse.
---

Rakuten Securities initially reported possible theft from a test environment on November 17. Its November 24 report confirms theft and revises the populations; the December 4 report identifies staging SQL injection and control failures. Confirmed mass exposure of personal and financial records supports L4. Investigation continues; the provider has not identified the API supplier, a CVE or a software fix version.

The initial November 17 notice listed two maximum account populations. It described up to 4.47 million accounts potentially involving branch/customer codes, securities login IDs, names and kana names, birth dates, addresses, phone numbers, email, employer, withdrawal-bank details (institution, account number and holder), self-reported income and financial assets, assets by product and last login date. It also described up to 11.25 million accounts potentially involving branch/customer codes and securities login IDs. These login IDs differ from Rakuten IDs. Those initial upper bounds are superseded by the November 24 findings below; do not add the two populations into a unique-customer total.

The company has not confirmed exposure of login passwords, PINs or other information needed for transactions, or related unauthorized access or trading resulting from this incident. That does not remove phishing risks from exposed identifiers or personal information. The December 4 report says individual notifications through signed-in notices and expanded support have been underway since November 17; it does not declare notification complete. Access blocking and corrections are containment steps, not independent verification that copied information has been recovered.

The November 24 second report confirms about **4.41 million personal-data records**, comprising about 3.22 million records relating to existing account holders and 1.19 million applicant records. Repeat applications can create duplicates. It separately identifies about **11.98 million accounts with branch/customer codes and login IDs only**. Seven additional fields are gender, nationality, fax number, deposit-destination account information belonging to Rakuten Securities, account opening/application/closure status, registration questionnaire information and registration status. Product-level assets cover about 1.68 million records, declared income about 14,000 and declared assets about 2.71 million. Declared income/assets are selected-option numbers, not detailed amounts; product-level assets exclude held securities, transactions and Money Bridge balances.

The December 4 report dates API attacks to October 27, inward intrusion from staging to November 8, and extraction to November 11 and November 15–16. Missing controls allowed access that bypassed the WAF; SQL injection against a third-party API inserted a malicious program. Unmasked production data had been copied into staging for database-update testing without the required exception approval. Staging monitoring and firewall controls were weaker than production. This does not establish that production's core database was breached.

Rakuten Securities says it stopped all staging servers and blocked attack-source IPs after discovery, with no new leakage, and rechecked production/test systems November 20–25. Forensics and expansion of real-time monitoring remain in progress. No IP indicators or technical patch are published in these reports. Compensation will be considered individually if this incident damages entrusted assets; that is not an announced payment or proof of financial loss.
