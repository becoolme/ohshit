---
title: TREFAC confirms repeated checkout tampering; 1,951 transactions may have exposed customer information
level: 3
date: '2026-12-29'
tags: [TREFAC, Treasure Factory, checkout, payment cards]
summary: Treasure Factory confirms repeated checkout tampering at TREFAC ONLINE and PC-version TREFAC FASHION. Information from 1,951 transactions, including 1,261 card payments, may have leaked; one customer's database record was read, while card payments remain paused.
splash: Customers paying in six published December windows; FASHION PC version only. Potential card exposure includes security codes.
wipe: Check the official notice and card statements; report unknown charges to your card issuer immediately and reject requests for passwords or card data.
inTheWild: 'yes'
inTheWildNote: The company confirms server intrusion, database access and three checkout-tampering waves.
cves: []
fixed: []
timeline:
  - date: Dec 7, 2026
    title: Intrusion and first checkout tampering
    body: The company confirms one customer's database record was read; routine site updates replaced the altered programs on December 9–10.
  - date: Dec 10, 2026
    title: Second tampering wave starts
    body: The altered programs were replaced by a December 14 site update.
  - date: Dec 16, 2026
    title: Third tampering wave starts
    body: Site updates replaced the altered programs later that day.
  - date: Dec 25, 2026
    title: Security inspection discovers suspicious files
  - date: Dec 26, 2026
    title: Company reports fixing the entry flaw and stopping suspicious programs
    body: Completed by early December 26 in Japan; external investigation and scope assessment remain unfinished.
  - date: Dec 28, 2026
    title: Card payments paused and privacy regulator notified
  - date: Dec 29, 2026
    title: Public notice separates possible checkout leakage from confirmed database access
    body: Individual contact was planned for this day; card-payment resumption remains undetermined.
checklist:
  - title: Match your purchases to the precise windows below
    hint: Count transactions, not people. Potential exposure covers 1,261 card payments (cardholder name, card number, expiry, security code, customer name, delivery address, email and phone) and 690 other payments (name, delivery address, email and phone). One customer's database name, address, email and phone were separately read; do not add that person to a unique-victim total. FASHION smartphone-version and physical-store use are outside the company's current scope.
  - title: Check card statements and contact the issuer promptly
    hint: Report unfamiliar charges through the number on the back of your card without waiting for the retailer. Ask the issuer about reissuance if desired; the company has not finalized the handling of replacement fees. Enhanced issuer monitoring was requested, not proof that misuse is impossible or compensation is complete.
  - title: Verify your notice through the retailer's known channel
    hint: The company planned December 29 individual emails, with another contact method if delivery failed. If you paid in a listed window and received no email by December 30, check spam then contact ec-customer-support@treasure-f.com. A dedicated phone line is still being prepared. Incident inquiries received December 31–January 2 are scheduled for replies from January 3; do not delay issuer contact for suspicious charges.
  - title: Reject incident-themed phishing and track the investigation
    hint: Do not open unexpected links or attachments. The company says it will never request card numbers, security codes, PINs or login passwords. Follow official notices for revised scope, external findings, fee handling and card-payment restart; the websites remain open but card payments are paused pending the investigation. This does not establish completed forensics.
sources:
  - name: Treasure Factory December 29 original company disclosure, English
    url: https://finance.stockweather.co.jp/contents/dispPDF.aspx?disclosure=20261229504945
    primary: true
  - name: TREFAC FASHION December 29 customer notice and December 28 payment notice
    url: https://www.trefac.jp/?style_visited=true
    primary: true
---

The company attributes the intrusion to a web-server function vulnerability, without naming a CVE or software patch version. Altered programs from all three waves and transmission logs no longer remain, so actual checkout exfiltration cannot be determined. L3 reflects confirmed repeated payment-page compromise, not confirmed theft of every listed card or a mass-victim count.

All windows below are **Japan Standard Time (UTC+9), December 2026**:

| Wave | TREFAC ONLINE | TREFAC FASHION, PC version only |
| --- | --- | --- |
| First | Dec 7 16:50 – Dec 10 10:11 | Dec 7 16:59 – Dec 9 13:02 |
| Second | Dec 10 19:39 – Dec 14 09:45 | Dec 10 19:39 – Dec 14 10:03 |
| Third | Dec 16 11:30–16:12 | Dec 16 11:30–16:15 |

The company says it did not retain card details on its servers; that does not prevent capture at a tampered input page. Its current assessment excludes other usage periods except the separately accessed database customer. No resulting customer damage is confirmed. The incident differs in system and cause from the company's October/November home-visit purchase and moving-request-system incident, and is separate from its subsidiary's August event.
