---
title: NHK Culture Center confirms customer-data leak and website suspension
level: 4
date: 2026-11-29
tags:
- NHK Culture Center
- data breach
- Japan
summary: NHK Culture Center now estimates 1,214,586 leaked records, about 1.18 million after invalid/duplicate removal. The December 21 report includes protected password data and asks users to change reused passwords elsewhere. Email notices are planned through January 8; postal notices from mid-January 2027; the website remains suspended.
splash: Website registrants, plus course applicants from the January 2020 term onward, including former participants; fields vary by person.
wipe: Change reused passwords elsewhere; verify individual notices through the dedicated contact. Use established classroom channels while the site is suspended.
inTheWild: 'yes'
inTheWildNote: The official account confirms unauthorized website access and a personal-data leak.
cves: []
fixed: []
timeline:
- date: Nov 28, 2026
  title: Operator announces emergency website maintenance
  body: The official account says the homepage is suspended and classroom counters or telephone channels accept applications and enquiries. Kyodo later reports that the maintenance provider notified the company of an attack that night; this does not establish the intrusion's start time.
- date: Nov 29, 2026
  title: Official account confirms the leak and warns of impersonation
  body: The operator confirms unauthorized site access exposed course participants' personal information and warns about suspicious calls, emails and postal messages. Kyodo reports an estimated 1.21 million people and attributes data-scope and financial-data exclusions to the company; the official post text gives no count.
- date: Dec 21, 2026
  title: Third report revises scope and announces individual notification
  body: The operator estimates 1,214,586 records, about 1.18 million after excluding invalid/duplicate data, and includes protected password data. Email notices are planned for December 22–January 8; postal contact from mid-January 2027 for others. These are plans, not completed delivery.
checklist:
- title: Verify suspicious NHK Culture Center contact independently
  hint: The operator warns against giving personal information or opening email links after unexpected calls, email or postal messages claiming to be NHK Culture Center. Use contact details you already have from course enrolment or past receipts; do not rely on a number or link supplied in the suspicious message.
- title: Use the published interim service arrangement
  hint: The official maintenance post directs applications and enquiries to each classroom's counter or telephone channel while the homepage is suspended. Confirm the classroom details from your established records. The notice does not say every class is cancelled or every classroom has closed, and no website restoration date is announced.
- title: Verify the updated scope and individual notice
  hint: The December 21 report covers website registrants, plus course applicants from the January 2020 term onward, including former participants. Possible fields include customer number, names, gender, birth date, address, phone/daytime phone, email and passwords in a processed form not easily restored to the original string; fields differ by person. Bank-account and credit-card information are excluded. The 1,214,586 estimate counts records, not verified unique people; about 1.18 million remain after invalid/duplicate removal. Retain suspicious messages and enrolment records.
- title: Change reused passwords and verify notification details
  hint: Change passwords at other services where you reused the NHK Culture Center password. The company plans email from info.service@nhkcul.co.jp during December 22, 2026–January 8, 2027, including people notified December 2, and postal notices from mid-January for those unreachable by email. A sender address alone is not authentication; check spam folders and independently contact privacy@nhkcul.co.jp or 0120-415154, open 10:00–17:00 daily through February 21, 2027 (Japan local time). Notices will not ask you to enter passwords, bank-account or credit-card numbers. No completed notification, website restoration or compensation is announced.
sources:
- name: NHK Culture Center official leak confirmation
  url: https://x.com/nhkcul/status/2126995705348956495
  primary: true
  says: Original November 29 post text read; confirms website intrusion and leaked course-participant information, and warns about suspicious calls, email and postal messages. Attached image files returned HTTP 403 and are not used as evidence here.
- name: NHK Culture Center official emergency-maintenance notice
  url: https://x.com/nhkcul/status/2126827246317109365
  primary: true
  says: Original November 28 post text read; homepage suspended, classroom counters and telephone channels available for applications and enquiries. No restoration date or blanket class cancellation.
- name: Kyodo original agency report carried by Livedoor
  url: https://news.livedoor.com/article/detail/32933091/
  primary: false
  says: November 29 agency story read by ordinary public request. Attributes approximately 1.21 million affected people, website/phone/counter scope, names/addresses/phones, financial-data exclusions and November 28 detection to the company. Reprints of this dispatch are one reporting origin.
- name: NHK Culture Center full notices, including December 21 third report
  url: https://www.nhk-cul-online.jp/ondemandseminar/index.php?t=2b200a2127dc025982a137e3a27684c3eb9052b909a6f71e0aa3241c45e88acc
  primary: true
  says: Replaces the initial media-attributed estimate with record-level estimates and scope; confirms password-field exposure, website-vulnerability exploitation, no observed lateral spread or secondary misuse, planned notices and reused-password guidance.
updated: '2026-12-26'
---

NHK Culture Center confirmed website intrusion and a customer-data leak on November 29. The December 21 third report now supplies the original detailed scope: **1,214,586 estimated records**, or about **1.18 million after invalid and duplicate records are removed**. This supersedes the earlier agency-attributed estimate of 1.21 million people; neither record figure is a verified unique-person total.

The operator confirms exploitation of an unspecified website vulnerability and database export. It reports no evidence of spread to other systems or resulting misuse so far. Passwords were included in a processed form; the notice does not identify the algorithm or establish plaintext-password disclosure. It excludes bank-account and credit-card data. This is separate from NHK ONE and does not establish intrusion into broadcasting systems.

The website remains suspended pending safeguards and safety checks. The company plans individual email and postal notices and asks users to change reused passwords elsewhere. Those plans do not establish completed delivery, final remediation or compensation. The original classroom phone/counter arrangement remains available; no blanket class cancellation is established.
