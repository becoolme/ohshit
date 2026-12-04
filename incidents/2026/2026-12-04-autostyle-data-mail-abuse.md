---
title: Autostyle confirms flaw exploitation and email abuse, with possible customer-data exposure
level: 4
date: '2026-12-04'
tags:
- Autostyle
- Autobacs
- data breach
- email abuse
summary: Autobacs confirms exploitation of an Autostyle system flaw and unauthorized notification emails. Up to 38,510 members and 117,170 delivery records may be exposed. The site is offline; the FAQ excludes password, card and bank-account leakage and requires no password change.
splash: Autostyle members and recipients in historical delivery records; possible data acquisition, confirmed system and email-function abuse.
wipe: Avoid unexpected Autostyle email links, verify through official support and await a safety-cleared restart.
inTheWildNote: Autobacs confirms exploitation of a system vulnerability and misuse of its mail function.
timeline:
- date: Nov 28, 2026
  title: Unauthorized access and notification-email abuse begin
  body: The company later identifies activity from November 28 through November 30, without disclosing a CVE or authentication prerequisites.
- date: Nov 30, 2026
  title: Server isolated after detection
  body: Autobacs cuts the server’s external connection, stopping unauthorized access. Autostyle service is suspended.
- date: Dec 4, 2026
  title: Disclosure and customer notification plan
  body: The notice lists 38,510 member records, 117,170 historical delivery records and notifications sent to about 32,700 customer recipients through the legitimate mail function. Investigation and site repairs continue.
checklist:
- title: Treat unexpected legitimate-sender emails as untrusted
  hint: Between November 28 and 30, the abused function sent notifications to about 32,700 customer recipients from info@auto-style.jp with subjects 「パスワードの再設定のご案内」, 「退会完了のご連絡」, 「メール受信のご確認」 and 「お問い合わせありがとうございます」. Do not follow their URLs or reply; the company asks recipients to delete unexpected messages. A genuine sender address does not prove the action was yours.
- title: Verify account state through independent support
  hint: Open the December 4 notice or FAQ independently, or call 0120-989-257 (09:00–17:30; weekend/holiday support through December 28). The company has not confirmed unauthorized password changes or account takeovers; an unexpected cancellation-completed email does not itself establish actual cancellation. The FAQ says no password change or other customer procedure is currently required.
- title: Check the notification against member and delivery data separately
  hint: Member fields include names, email, addresses, telephone/mobile numbers and fax numbers; delivery records include recipient names, addresses and phone numbers, including past orders. Do not add 117,170 delivery records to 38,510 members as unique victims. The FAQ says passwords were not leaked and card/bank-account data were not held.
- title: Wait for a verified restart and use support for deletion requests
  hint: The site is stopped for safety checks and system repairs, with no restart date announced. Users cannot perform normal website operations; contact the published support channel if you want membership/data deletion. Watch official notices for final scope and fixes, and reject unsolicited requests for passwords or card numbers.
sources:
- name: Autobacs December 4 Autostyle original disclosure
  url: https://www.autobacs.co.jp/ja/news/news-202612041000.html
  primary: true
  says: Confirmed system-vulnerability exploitation, November 28–30 access/mail abuse, November 30 isolation, possible member/delivery data acquisition, four email subjects and pending restart.
- name: Autobacs original incident FAQ
  url: https://www.autobacs.co.jp/ja/faq2026.html
  primary: true
  says: 'Full relevant FAQ read from public HTML: adds mobile/fax fields, excludes passwords and bank/card details, requires no current password change, and explains notification and deletion support.'
inTheWild: 'yes'
cves: []
fixed: []
---

Autobacs Seven disclosed on December 4 that attackers exploited a vulnerability in part of Autostyle, its e-commerce site. Unauthorized access ran November 28–30; external connectivity was cut on detection November 30. Service remains stopped for investigation and repairs. L4 reflects confirmed exploitation and mail-function abuse, while data acquisition is described as possible, not conclusively established for every record.

The scope is up to 38,510 members, with 38,510 member records and 117,170 historical delivery records. These are different counting units, not an additive unique-person total. The FAQ adds mobile and fax numbers to the main notice’s member contact fields. Delivery recipients may differ from members. The FAQ excludes password leakage and says cards and bank-account information were not held. The main notice separately says no unauthorized password changes or account takeovers have been confirmed.

Notifications to about 32,700 customer recipients were sent through the legitimate info@auto-style.jp function without recipients’ actions. They concern password resets, account cancellation, email confirmation and inquiries. A cancellation message alone does not prove actual cancellation. The company asks users to avoid links/replies and delete unexpected messages, and says no password change is currently required. Phased individual notices are planned from December 4; a restart follows safety confirmation, with no date provided. No CVE, authentication prerequisites, published patch version or public IoCs are supplied.
