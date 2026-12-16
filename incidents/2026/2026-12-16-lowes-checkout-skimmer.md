---
title: Researchers observe a payment-card skimmer on Lowe’s online checkout
level: 4
date: '2026-12-16'
tags: [Lowe's, payment cards, browser scripts, Magecart]
summary: Report URI found a tampered script on Lowe’s own CDN and observed its skimmer sending data from a test checkout. Some CDN edges served the modified file into December 16 UTC. The researcher did not establish a customer count or how the script was changed.
splash: Shoppers who entered card details on Lowe’s US online checkout on December 15 or early December 16 UTC may have been exposed.
wipe: Contact your card issuer about replacement if you entered payment details during the affected period. Watch for unfamiliar charges.
inTheWild: 'yes'
inTheWildNote: Report URI observed the live skimmer sending data from a test checkout.
timeline:
- date: Dec 15, 2026, 17:55 UTC
  title: Researchers observe a tampered script at Lowe’s
  body: Report URI captures a cart page loading malicious code from a modified file on Lowe’s own CDN.
- date: Dec 15, 2026, 18:46 UTC
  title: Report URI notifies Lowe’s and Akamai
  body: A test checkout at 19:14 UTC confirms the live skimmer sends test data.
- date: Dec 15, 2026, 19:29 UTC
  title: The original CDN file is restored
  body: The researchers observe a byte-for-byte match with their clean December 7 copy. Certain CDN edge locations continue to serve the compromised copy.
- date: Dec 16, 2026, 01:48 UTC
  title: Sampled CDN requests start returning only the clean file
  body: Some sampled edges still returned the malicious file at 01:25 UTC. Report URI says attacker infrastructure stopped serving the Lowe’s-specific payload by 10:29 UTC.
- date: Dec 16, 2026
  title: Report URI publishes its findings
  body: The report establishes observed live behavior with test data. It does not identify affected shoppers or confirmed financial losses.
checklist:
- title: Contact your payment card issuer
  hint: If you entered card details at lowes.com on December 15 or early December 16 UTC, call the number on your card or open your bank’s official app. Ask whether to replace the card, enable alerts and review transactions. Report unfamiliar charges promptly.
- title: Verify order or delivery messages independently
  hint: The skimmer targeted contact and address information as well as payment fields. Verify unexpected delivery, refund or fraud messages via your existing retailer or bank account. Avoid supplying verification codes or card details to unsolicited contacts.
- title: Investigate checkout integrity and cached assets
  hint: Preserve browser and CDN evidence. Search for topadi[.]com, bigbullmarketing[.]com including the lowes subdomain, liveghotbfg[.]top and libgyjka[.]top. Compare the React file served by www.lowescdn[.]com with trusted copies and the malicious SHA-256 71f3f0c3e7648675194fefa1f02818e4568cbdca6d7542138a7c8174b1a0bbbf. Use the Report URI indicator table for the additional loader, file and browser artifacts. A match alone does not prove payment data theft. The report identifies turn.cloudflare[.]com as a legitimate shared service. Verified owners should purge affected CDN edges and move checkout to a new checked asset URL so browsers re-fetch it.
sources:
- name: Report URI original investigation
  url: https://blog.report-uri.com/magecart-hits-the-fortune-100-lowes-infected-with-a-payment-card-skimmer/
  primary: true
  says: Documents modified first-party CDN content, live checkout testing, disclosure to Lowe’s and Akamai, observations of restored and cached files, and defensive indicators.
---

Report URI says a JavaScript file on Lowe’s own CDN was altered on December 15 to load a payment-card skimmer. Its checkout test showed that the malicious script could send the test card information. The targeted fields include card number, expiry and security code, plus name, address, phone number and email. The researchers did not determine how the first-party file was modified or how broadly the attacker could reach other systems. L4 reflects active malicious checkout code verified on a live retailer site.

The file’s reported modification timestamp was 09:53:27 UTC and Report URI observed a clean copy again at 19:29:34 UTC on December 15. That is an approximate observation window. Some CDN edges still returned the compromised file into December 16, and cached browser copies could persist longer. The researchers no longer received the Lowe’s-specific payload from the attacker infrastructure by 10:29 UTC on December 16. These observations do not establish a confirmed number of victims or financial losses.
