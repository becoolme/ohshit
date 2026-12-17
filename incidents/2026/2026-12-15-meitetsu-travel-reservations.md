---
title: Meitetsu World Travel takes booking services offline after unauthorized access
summary: Meitetsu World Travel confirmed unauthorized access to a web server and is investigating whether travel records left its network. Up to about 4 million records are in scope for investigation, including data that may contain passport numbers.
splash: Customers who submitted personal information when booking travel with Meitetsu World Travel.
wipe: Verify booking changes by phone, ignore unsolicited payment requests, and replace any password reused on other services.
inTheWildNote: Meitetsu confirmed unauthorized access. Data exfiltration remains under investigation.
level: 4
date: '2026-12-15'
tags:
- travel
- data leak
- Japan
inTheWild: 'yes'
timeline:
- date: Dec 10, 2026
  title: Unauthorized access reaches a booking web server
  body: Meitetsu stops online booking and changes, isolates the network and starts an investigation with outside specialists.
- date: Dec 15, 2026
  title: Meitetsu discloses possible data leakage
  body: The company reports the investigation ceiling, possible passport data exposure and an undetermined restart date.
checklist:
- title: Handle changes and cancellations through the booking center
  hint: Call the Nagoya Media Reservation Center at 052-582-8686 for flights, JR packages or accommodation plans. Hours are weekdays 09:30–17:30 and Saturdays 09:30–16:30 Japan time. The notice gives Saturday hours for December 20.
- title: Verify personal-data inquiries independently
  hint: Use the privacy desk at 052-307-0750 on weekdays 09:30–17:30 Japan time. Avoid links in unsolicited messages and do not provide payment details, PINs or passwords. Change passwords shared with other services through those services directly.
sources:
- name: Meitetsu World Travel disclosure (PDF, Japanese)
  says: Dates the intrusion and disclosure and describes the investigation scope, response and customer contacts.
  url: https://www.mwt.co.jp/press/2026/press_20261215.pdf
  primary: true
---

The December 15 notice says the web system supports bookings for travel products, transportation and accommodation. Potentially affected registration data includes names, dates of birth, sex, addresses, contact details and passport numbers. The figure of about 4 million is the maximum number of records under investigation. Meitetsu has not established a count of records or people affected by exfiltration and reported no known secondary harm or misuse at disclosure.

The company notified Japan’s Personal Information Protection Commission, police and its supervising authorities. It says reopening depends on further investigation and safeguards. L4 reflects the confirmed intrusion, suspension of booking services and possible exposure of passport data at scale.
