---
title: Cocos Japan reports a takeout-data breach involving 1,149,405 records
level: 4
date: '2026-12-22'
tags: [Cocos, data breach, customer records, payments]
summary: Cocos Japan says an intruder likely viewed 1,149,405 takeout-related records. Most held hashed contact fields; 285,278 held names and phone numbers, including 65,869 with email and partial card numbers. It has not confirmed public disclosure or misuse.
splash: Customers whose information was in Cocos Japan’s temporary takeout-system transfer file; the count is records, not unique people.
wipe: Verify notices through Cocos, reject suspicious payment or identity requests, and check the separate prepayment suspension notice.
inTheWild: 'yes'
inTheWildNote: Cocos confirms unauthorized access and treats likely viewing as a personal-data breach.
timeline:
- date: Dec 17, 2026
  title: Cocos detects and blocks unauthorized access
  body: Emergency measures included stopping the server. The notice gives clock times without a timezone, so no UTC conversion is made here.
- date: Dec 18, 2026
  title: Website restored; a separate notice describes paused prepayment
  body: Cocos reports safety checks before restoration. Card and PayPay prepayment remain paused from December 17; the separate notice cites system reasons without explicitly linking the pause to the intrusion.
- date: Dec 22, 2026
  title: Company discloses the breach and record categories
  body: Cocos begins sequential contact with the name-and-phone group; investigation continues.
checklist:
- title: Verify your individual notice
  hint: Independently open the Cocos incident page below or call its published customer desk, 0120-222-214. Ask which category applies to you. SMS and email notifications are being sent sequentially; the notice does not establish completed notification.
- title: Reject impersonation requests
  hint: Do not follow unexpected links, open attachments, enter credentials, disclose personal information by phone or transfer money at an unsolicited contact’s request. Verify through the published desk. Cocos advises victims of fraud to contact police.
- title: Check payment availability separately
  hint: The official prepayment notice says to pay at pickup while card and PayPay advance payment is paused; accepted methods vary by store. Orders already prepaid before the suspension can still be collected. Follow the official site for a restart announcement; website restoration does not establish prepayment restoration.
sources:
- name: Cocos Japan original incident notice
  url: https://www.cocos-jpn.co.jp/news/2026/notice/1222-126271.html
  primary: true
  says: December 22 disclosure, record categories, partial-card scope, response, sequential notification and fraud guidance.
- name: Zensho parent-company original exchange disclosure, readable copy
  url: https://tdnet-pdf.kabutan.jp/20261222/140120261218599592.pdf
  primary: true
  says: Same company-origin incident facts and record counts; not independent corroboration.
- name: Cocos official prepayment suspension notice
  url: https://www.cocos-jpn.co.jp/news/2026/notice/1218-125949.html
  primary: true
  says: Card and PayPay prepayment paused from December 17, no restart date, pay-at-pickup and existing-prepaid-order instructions.
- name: Five Star licensee customer notice
  url: https://www.f-star.co.jp/?key=1195&mode=news_view
  primary: true
  says: Repeats Cocos Japan’s disclosure and customer guidance for its customers; the same evidentiary origin.
---

Cocos Japan disclosed unauthorized access to a temporary file used to transfer takeout-customer information between systems. It considers the likely viewing a personal-data breach. **1,149,405 records** comprise **864,127** with hashed email/phone fields and **285,278** with kana names and phone numbers. **65,869** within the latter group also included email and partial card numbers; do not add that subset again or convert records into a person count.

Only the card number’s **first six and last two digits** were viewable. Expiry dates and security codes were absent. This is not a claim of full-card theft. Cocos reports no confirmed public release or misuse. The entry method, final investigation and compensation remain undisclosed. L4 reflects the company-confirmed intrusion and large personal-data scope, with the uncertainty about viewing retained.
