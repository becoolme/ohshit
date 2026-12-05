---
title: DoorDash confirms user-data access after an attack using automated AI tools
level: 4
date: '2026-12-03'
tags:
- DoorDash
- data breach
- AI
- phishing
ecosystems: []
summary: DoorDash confirms unauthorized access to user contact and delivery information, plus limited work/referral details for some Dashers. It says access was stopped and systems patched; passwords and full payment details were not accessed.
splash: Notified DoorDash users, including consumers and Dashers; affected fields vary by person.
wipe: Verify notices through the app, reject requests for login codes, and use DoorDash’s incident support for your individual scope.
inTheWild: 'yes'
inTheWildNote: DoorDash confirms unauthorized user-data access; the affected population is undisclosed.
cves: []
fixed: []
timeline:
- date: Dec 3, 2026
  title: Public disclosure and official response guidance
  body: DoorDash describes November discovery, containment, patching, external experts, law-enforcement contact and direct notifications. The help pages do not date each response action.
checklist:
- title: Verify your notice and individual scope
  hint: 'Use the app or call +1-833-918-5951 (US/Canada), +1-214-393-3323 (international), reference B177701. Support: weekdays 6am–8pm PST; weekends 8am–5pm PST, excluding major holidays; English/French/Spanish.'
- title: Reject unexpected credential and payment requests
  hint: Do not share passwords or login codes. Open the app independently to verify suspicious messages; accurate names, phone numbers and addresses can be copied into phishing.
- title: Keep account protections without assuming password theft
  hint: DoorDash says this incident does not require a password change. Keep a strong unique password. For passkeys, update the iOS Consumer app, then Profile → Settings → Manage Account → Set up passkey. Other sign-in methods remain; the linked guide limits passkeys to iOS consumers.
sources:
- name: DoorDash complete consumer incident FAQ
  url: https://help.doordash.com/en-us/consumers/article/november-2026-security-incident
  primary: true
  says: Confirms data access, exclusions, response, notifications and support; no exact discovery day, victim total or technical cause.
- name: DoorDash complete Dasher incident FAQ
  url: https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident
  primary: true
  says: Adds possible delivery counts, first-delivery date and certain referral bonus amounts for a small subset of Dashers.
- name: BleepingComputer December 3 disclosure report
  url: https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/
  primary: false
  says: Dated reporting anchors public disclosure; undated live FAQs provide the substantive evidence.
- name: DoorDash account and iOS passkey guide
  url: https://help.doordash.com/en-us/consumers/article/received-a-password-reset-required-email-from-doordash
  primary: true
  says: Linked by the consumer incident FAQ; passkeys currently iOS Consumer only, with exact setup path and retained alternative sign-in methods.
---

DoorDash’s consumer and Dasher notices confirm access mainly to names, email/phone details and delivery addresses or drop-off locations. For a small Dasher subset, possible additional fields are completed/assigned delivery counts, first-delivery date and certain referral bonus amounts. The company excludes government IDs, driver’s licence information, passwords, full bank accounts and payment cards for both groups. Confirmed access across user groups supports L4; no headcount is published.

DoorDash attributes the attack to automated AI tools, without identifying the actor, motive or vulnerability. That does not establish an autonomous AI agent. It reports no evidence of harm from the accessed information; individual scope and final technical findings remain unresolved.
