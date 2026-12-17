---
title: USEN-ALMEX confirms unauthorized access to five Wincal reservation servers
summary: USEN-ALMEX confirmed unauthorized access to five Wincal hotel reservation servers and applied emergency patches. It is investigating whether guest information was exposed. The provider says the affected servers do not store credit card information.
splash: Hotels and reservation holders whose data was stored on the five affected Wincal servers.
wipe: Confirm affected reservations with USEN-ALMEX, preserve relevant records, and verify unexpected booking messages.
inTheWildNote: USEN-ALMEX confirmed unauthorized access to five Wincal servers.
level: 4
date: '2026-12-16'
tags:
- hospitality
- saas
- data-leak
inTheWild: 'yes'
timeline:
- date: Dec 10, 2026
  title: Provider detects suspicious server activity
  body: USEN-ALMEX investigated, confirmed unauthorized access to five servers and began applying emergency patches.
- date: Dec 15, 2026
  title: Provider contacts affected properties
  body: The company sent its first notice to the affected facilities.
- date: Dec 16, 2026
  title: Public disclosure
  body: USEN-ALMEX disclosed the affected server count and planned third-party forensic investigation.
checklist:
- title: Confirm whether specific reservations are in scope
  hint: Hotel operators should request their server and reservation scope through the established Wincal contact. Guests can confirm any notice with the hotel using a separately verified number.
- title: Preserve records and verify integration activity
  hint: Retain available integration and reservation logs, review unexpected booking changes, and coordinate exposure assessment with the provider. Replace any connected credentials that investigation identifies as exposed.
- title: Verify requests involving bookings and payments
  hint: Treat unexpected booking, refund and payment requests as suspicious. Use the provider’s privacy contact, kojinjoho-customer@usen-almex.jp, or contact the hotel independently.
sources:
- name: USEN-ALMEX first public disclosure
  says: Confirms access to five servers, emergency patching, customer notification and the investigation planned for reservations.
  url: https://www.usen-almex.jp/news/release/20261216.html
  primary: true
- name: USEN-ALMEX incident notice PDF
  says: Confirms the privacy contact address and the published scope.
  url: https://www.usen-almex.jp/uploads/2026/12/20261216_wincal_notice.pdf
  primary: true
---

USEN-ALMEX detected suspicious activity in its server fleet on December 10 and confirmed unauthorized access to five servers running Wincal, a reservation system for business hotels. The provider applied emergency security patches. It reported no confirmed impact to its other servers or services at disclosure.

The company is commissioning an external forensic investigation to determine the entry route, the full scope and whether guests’ personal information stored on those servers was disclosed. It says credit card information was not held on the affected servers. The notice does not identify a CVE, patch version, affected hotel list or guest count. Server count describes infrastructure, and does not establish a number of affected facilities or people.
