---
title: Golf Do confirms a leak affecting 29,750 people who contacted its online shop
summary: Golf Do found that an online-shop inquiry feature was exploited. The company confirmed leakage affecting 29,750 people after deduplicating two sets of inquiries. It also reported unrequested password reset emails.
splash: Members and nonmembers who submitted inquiries through a Golf Do account page or product detail page.
wipe: Open the shop directly to check notices. Ignore unexpected reset links and report unrecognized account activity through official support.
inTheWildNote: Golf Do confirmed exploitation of the inquiry feature and customer data leakage.
level: 4
date: '2026-12-15'
tags:
- retail
- data leak
- Japan
inTheWild: 'yes'
timeline:
- date: Dec 14, 2026
  title: Customer report leads to detection and repair
  body: A customer reported an unrequested reset email. Golf Do investigated, confirmed unauthorized access and repaired the affected program that day.
- date: Dec 15, 2026
  title: Company confirms the scope
  body: Golf Do publishes the deduplicated count, plans individual emails and says it is checking other programs for similar weaknesses.
checklist:
- title: Check unexpected reset messages outside email
  hint: Do not open attachments or follow links in an unexpected message, or reply to it. Open the shop separately and check your account or start your own reset from the official site.
- title: Verify whether inquiry text was involved
  hint: Check your individual notice, especially if you entered an address or phone number in the message. Contact privacy@golfdo.com or 048-851-3001, 10:00–18:00 Japan time on weekdays excluding public holidays.
sources:
- name: Golf Do company disclosure filed with TDnet (PDF, Japanese)
  says: Confirms the two inquiry sets, deduplicated count, repair and customer guidance.
  url: https://monex-open-disclose.ifis.co.jp/711/140120261215597326.pdf
  primary: true
---

Golf Do says unauthorized access exploiting its online shop’s inquiry feature exposed data from two overlapping groups. Account-page inquiries include names for 29,740 people. Product-page inquiries include names, phonetic readings and email addresses for 14,230 people. In either group, an inquiry’s free text could contain an address, phone number or other details the sender supplied. Golf Do confirms 29,750 people after removing overlap.

The company says passwords and payment information were outside the leak. It had seen unrequested reset emails and reported no third-party password changes or account misuse at disclosure. It plans to notify people individually and to report to Japan’s Personal Information Protection Commission and JIPDEC. L4 reflects confirmed exploitation and the known exposure scope.
