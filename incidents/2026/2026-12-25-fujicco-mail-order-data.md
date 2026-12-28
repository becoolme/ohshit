---
title: Fujicco reports 2.43 million leaked records and separately investigated card-data reads
level: 4
date: 2026-12-25
tags: [Fujicco, data breach, ecommerce]
summary: Fujicco judges 2,434,597 customer records leaked after its shared mail-order database was accessed. That is records, not people. It separately found reads of 150 card-information records without evidence of external transfer; actual viewing and unique people remain under investigation. The site is closed.
splash: Online and telephone mail-order customers and possible gift recipients in Fujicco's shared customer database.
wipe: Review card statements, change reused passwords on other services, and verify individual notices through Fujicco's published contact.
inTheWild: 'yes'
inTheWildNote: Fujicco confirms access and judges records leaked; card exfiltration is unconfirmed.
timeline:
  - date: Dec 20, 2026
    title: A malicious file is used to operate the customer database
    body: The database is shared by the mail-order site and core business, including telephone orders. The file's original placement date and route remain unknown.
  - date: Dec 21, 2026
    title: Company identifies and removes the file
    body: Fujicco blocks connections to the server's data-receiving function and removes the malicious file.
  - date: Dec 22, 2026
    title: Mail-order website is closed
    body: Fujicco shuts the site and blocks external access.
  - date: Dec 24, 2026
    title: Privacy regulator is notified
    body: Fujicco reports to Japan's Personal Information Protection Commission. As of this date it has no customer reports of related harm or suspicious contact.
  - date: Dec 25, 2026
    title: Company separates judged leakage from unauthorized reads
    body: Its December 23 snapshot counts 2,434,597 records judged leaked and 150 card-information records read. Individual notifications are planned; the police victim report is also a plan.
checklist:
  - title: Review card activity and escalate unfamiliar charges
    hint: Check credit-card statements as Fujicco requests. The 150 figure counts card-information records, not confirmed people or exported cards. The company says card numbers were masked except the first four/last two digits and encrypted; whether cardholder names and expiry dates were directly visible remains under review. Use Fujicco Wellness at 0120-05-2425, 10:00–17:00 daily, for individual questions.
  - title: Replace passwords reused on other services
    hint: Fujicco asks customers who reused the mail-order password elsewhere to change those other passwords. Use each service directly. The company says stored passwords were transformed rather than plaintext but warns that short or predictable passwords may be recoverable. No specific protection scheme is disclosed; do not assume all passwords were plaintext or safely protected.
  - title: Verify notices and follow the investigation
    hint: Fujicco plans email or postal contact after preparation. Independently use its published website/contact and beware unexpected calls, mail or email claiming to be the company. Ask which fields apply to you; the database includes telephone orders and may include duplicate customers and gift recipients. Follow official updates for final scope, remediation and reopening; none is completed in the notice.
sources:
  - name: Fujicco original December 25 disclosure
    url: https://www.fujicco.co.jp/corp/upload/pr_261225_3.pdf
    primary: true
    says: Gives the sequence, two different evidence categories, record-versus-person caveat, card/password storage qualifications, planned notification and concrete customer advice.
---

Fujicco's December 25 disclosure judges **2,434,597 records**, counted in a December 23 snapshot, to have leaked from a customer database manipulated through a malicious file. This is not 2.43 million unique people: duplicates and gift recipients may be included. The shared database covers online and telephone mail orders. Confirmed outside access and this scale of judged leakage support L4.

The judged-leaked fields include names, addresses, birth dates, sex, age, telephone/fax numbers, email addresses, shipping notes and order dates. A separate category has unauthorized database reads but no discovered external-transfer record: card numbers, login IDs, transformed passwords, caution/customer notes, telephone numbers, marketing/customer classifications and cumulative purchase counts/amounts. The **150 card-information records** belong to this second category. The attacker could have viewed read data, but actual viewing, acquired fields and counts remain under investigation.

Fujicco says card numbers were masked except the first four and last two digits and encrypted; other card-field visibility is not finalized. It does not disclose the password protection scheme. The company removed the file, blocked connections and closed the site, reported to the privacy regulator and plans a police victim report. Individual notification, final root cause, unique-person scope and recovery remain pending. No related customer harm was reported as of December 24.
