---
title: Monash IVF confirms sensitive patient-data copying through social engineering and a website flaw
level: 4
date: '2026-12-03'
updated: '2026-12-04'
tags:
- Monash IVF
- health data
- data breach
summary: Monash IVF confirms unauthorized access through social engineering and a separate website flaw. Preliminary analysis shows some health and treatment data was copied; other possible fields include Medicare numbers and bank details. Individual scope is unknown. Treatment and stored embryos, eggs and sperm are unaffected.
splash: People with data held by Monash IVF, including some sensitive health/treatment data; identities and numbers remain under review.
wipe: Use Monash IVF support at 1800 628 533, verify individual notices and reject unsolicited links or requests for personal/payment data.
inTheWildNote: Monash IVF confirms two access routes and preliminary evidence of sensitive-data copying.
timeline:
- date: Dec 2, 2026
  title: Unauthorized access identified by this date
  body: The company later says it identified the issue between December 1 and 2. This is a discovery interval, not a confirmed intrusion window.
- date: Dec 3, 2026
  title: Initial public disclosure accompanies a trading-halt request
  body: The company’s ASX filing says it has recently become aware of material unauthorized data access and requests a halt while preparing further disclosure.
- date: Dec 4, 2026
  title: Company describes two access routes and preliminary copied data
  body: The board-authorized announcement identifies social engineering and separate website-vulnerability access, health/treatment data copying for some individuals, other possible fields, an early investigation and a dedicated support line. Additional access restrictions have been implemented; final individual scope remains unknown.
checklist:
- title: Use the dedicated support line to establish your own scope
  hint: Call 1800 628 533 or independently open monashivf.com for company updates. The investigation is still determining the number and identity of affected individuals, including the sensitive-data subset. The company says it will contact impacted people once more details are confirmed; do not assume notification is complete or that every patient has all listed fields exposed.
- title: Reject unsolicited patient or payment requests
  hint: The company warns about unexpected emails, calls and texts claiming to be Monash IVF. Do not click links, open attachments or share personal information, passwords or payment details in response. If contacted, independently call the published support line or your established clinic contact; real treatment details do not authenticate the sender.
- title: Confirm care arrangements through your existing clinic
  hint: Monash IVF says clinics, laboratories and day hospitals operate normally, treatment continues as scheduled and stored embryos, eggs and sperm are unaffected. Patients need no action concerning upcoming appointments or treatment. Verify any contradictory cancellation, transfer or urgent-payment message through your known clinic contact.
- title: Track personal safeguards and the final remediation report
  hint: Ask the dedicated support team what actions apply to the fields in your verified individual notice. Preliminary copying includes health/treatment data for some people; possible additional fields include names, contacts, birth dates, government identifiers including Medicare numbers, and bank/other financial details. Additional controls restrict website-flaw access, but the company gives no CVE, fixed version, final containment assessment or compensation scheme. It has not found evidence of publication as of December 4; that does not negate copying.
sources:
- name: Monash IVF December 3 original trading-halt request and ASX notice
  url: https://announcements.asx.com.au/asxpdf/20261203/pdf/077f3wx00gyxlj.pdf
  primary: true
  says: First public company filing explicitly describes material unauthorized data access; establishes disclosure day without importing the later detailed scope into the earlier notice.
- name: Monash IVF December 4 board-authorized incident announcement, complete two-page PDF
  url: https://announcements.asx.com.au/asxpdf/20261204/pdf/077g9l9j6v30cd.pdf
  primary: true
  says: December 1–2 discovery, social-engineering and website-flaw pathways, preliminary sensitive-data copying and other possible fields, unknown individual scope, implemented restrictions, continuing treatment, notifications and support line.
inTheWild: 'yes'
cves: []
fixed: []
---

Monash IVF first publicly disclosed material unauthorized data access in its December 3 ASX trading-halt request. Its detailed December 4 announcement says the issue was identified between December 1 and 2. Those are discovery dates, not proof that the intrusion started or ended during that interval.

The company identifies two access pathways into its IT environment: successful social engineering and separate access through a website vulnerability. It does not identify the website flaw, authentication prerequisites, a CVE or an attacker. Preliminary analysis indicates health and treatment information was accessed and copied for some individuals. For some people, other information may include names, contact details, birth dates, government identifiers including Medicare numbers, and bank-account or other financial details. The affected identities, total and sensitive-data subset are still being determined. Confirmed unauthorized access with preliminary sensitive-data copying supports L4 without inventing a victim count.

Monash IVF has engaged external cyber/forensic experts, is monitoring systems and has implemented additional security measures to restrict access through the website vulnerability. This is not an announcement of a final forensic result or a customer-installable fix. At the time of the December 4 notice, it had found no evidence of the copied data being published. It has notified OAIC and ACSC and is engaging other regulators, including assisted-reproductive-technology regulators.

Clinics, laboratories and day hospitals continue normally, treatment proceeds as scheduled, and stored embryos, eggs and sperm are unaffected. Patients need no action regarding upcoming treatment or appointments. Individual notification will follow confirmation of more details; support is available at 1800 628 533. Be alert to impersonation using sensitive context, and verify through a known channel.
