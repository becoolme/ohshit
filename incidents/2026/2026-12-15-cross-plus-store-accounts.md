---
title: Cross Plus confirms unauthorized store logins and possible exposure of customer data
summary: Cross Plus confirmed unauthorized logins to some store accounts and reported potential exposure affecting 89,040 people. For 86,952 of them the stated scope was email address only.
splash: Cross Plus Online Store customers and some Cross Plus and affiliate employees.
wipe: Open the store directly to verify notices and orders, restore account access if needed, and report unauthorized activity to support.
inTheWildNote: Cross Plus confirmed unauthorized access and logins to some customer accounts.
level: 4
date: '2026-12-15'
tags:
- retail
- data leak
- Japan
inTheWild: 'yes'
timeline:
- date: Dec 8–9, 2026
  title: Cross Plus detects unauthorized access
  body: The investigation dates the access from around 01:04 on December 8 to around 10:00 on December 9 Japan time. The company blocks the affected page and attack IPs and invalidates unauthorized password changes.
- date: Dec 15, 2026
  title: Cross Plus publishes scope and mitigation
  body: The company reports the store has reopened after mitigation, it has notified the privacy regulator and it plans to report to police and notify affected people individually.
checklist:
- title: Check access and order details from the official store
  hint: Open the store directly and check your delivery address, orders and account activity. Use the official account recovery flow if you cannot sign in. Use a unique password and change it on other services if you reused it.
- title: Verify incident notices and report suspicious activity
  hint: Avoid links and attachments in unexpected messages. Use the inquiry form in the filing or call 03-6629-0397 from 10:00 to 18:00 JST on weekdays, excluding public holidays and the closure from December 26 until 10:00 on January 4. If you see an unauthorized charge, save the record and contact your card issuer.
sources:
- name: Cross Plus corporate announcement
  says: Dates the disclosure December 15 and links the full filing.
  url: https://www.crossplus.co.jp/ir/2026/12/15/4972/
  primary: true
- name: Cross Plus incident filing (PDF, Japanese)
  says: Describes confirmed logins, the four exposure tiers and actions taken before reopening.
  url: https://www.crossplus.co.jp/wp/wp-content/uploads/2026/12/%E5%BD%93%E7%A4%BEEC%E3%82%B5%E3%82%A4%E3%83%88%E3%81%B8%E3%81%AE%E4%B8%8D%E6%AD%A3%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%AB%E3%82%88%E3%82%8B%E5%80%8B%E4%BA%BA%E6%83%85%E5%A0%B1%E6%BC%8F%E3%81%88%E3%81%84%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E3%81%8A%E8%A9%AB%E3%81%B3%E3%81%A8%E3%81%8A%E7%9F%A5%E3%82%89%E3%81%9B.pdf
  primary: true
---

Cross Plus says a vulnerability in its store exposed some messages sent to customers and led to unauthorized password resets and logins. It reported the following possible exposure tiers:

- 94 people: addresses, names, phone numbers, emails, birth dates, order histories and related details.
- 673 people: addresses, names, phone numbers and emails.
- 1,321 people: names and emails.
- 86,952 people: emails.

In accounts that were accessed, personal, delivery and order information was viewed. A payment display that shows the cardholder name, expiry and last four digits was also viewed. The company says the other digits, security code and passwords were unavailable in that view. There is no published CVE or fixed version.

Cross Plus temporarily suspended the store, removed the affected screen, enforced access through its protective service and removed historical outbound email data. It says it preserved the records needed for the investigation. It says the vulnerability was remediated and it is inspecting other screens and strengthening monitoring. L4 reflects active abuse and the potential exposure count.
