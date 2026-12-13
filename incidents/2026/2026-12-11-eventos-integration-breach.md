---
title: eventos intrusion exposes client integration keys and puts 1.98 million records at risk
level: 4
date: '2026-12-11'
tags: [eventos, bravesoft, SaaS, data breach]
summary: bravesoft confirms an eventos administrator login and misuse of integration keys to retrieve registrations at 74 client organizations. About 1.98 million personal-data records may have leaked. Passwords and card numbers are excluded. The vendor operates normally, while Tokyo Disney Resort halted its eventos-backed services.
splash: Client staff and event registrants stored in eventos; fields and final individual scope vary by client and event.
wipe: Verify your organizer’s notice and integration-key replacement, then check affected registrations through official support.
inTheWild: 'yes'
inTheWildNote: bravesoft confirms an administrator intrusion, data access and integration-key misuse.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026
  title: Administrator login probing recorded
  body: bravesoft suspects probing sought to bypass login-attempt limits. Password guessing began late on December 7, according to its Japan-time chronology.
- date: Dec 8–9, 2026
  title: Administrator account and integration keys abused
  body: One administrator login led to viewing staff details and keys, exporting some client data and retrieving event registrations at 74 organizations. Some data-changing operations were also found.
- date: Dec 10, 2026
  title: Vendor confirms intrusion and takes containment steps
  body: bravesoft deletes unauthorized accounts/settings, restricts administration to internal access, changes the compromised password, replaces per-client integration keys and preserves logs. Oriental Land receives notice that afternoon.
- date: Dec 11, 2026
  title: Public disclosure and downstream service shutdowns
  body: bravesoft reports about 1.98 million potentially leaked records and normal service operation. Tokyo Disney Resort’s three companies stop their eventos-backed services from December 11 onward; this is not a shutdown of all resort services.
checklist:
- title: Confirm exposure with your event organizer
  hint: Use your established organizer contact or https://eventos.tokyo/inquiry/ (the resort notice gives replies 10:00–19:00, weekdays excluding holidays). Ask which registration fields and events apply. Reject unexpected email/SMS/call links and requests for personal information, even if they contain real booking details.
- title: Verify the vendor’s key replacement and check records
  hint: Client administrators should confirm their per-client integration key replacement with bravesoft and review registration, application/payment lists and settings for unexplained changes, preserving discrepancies for support. The vendor reports key replacement; it does not publish a universal customer-side rotation command or full final scope. Do not infer all planned hardening is complete.
- title: Check the resort’s specific service list
  hint: Open https://www.tokyodisneyresort.jp/attention/20261212/ for the full list, including selected fan-club events/sales, campaigns, gala, wedding/MiraCosta events, a Resort Line lottery and Halloween changing space. Regular park tickets, Premier Access, shopping, Priority Seating, mobile orders, hotel/vacation-package reservations and entry requests are excluded. Check your specific booking with the organizer rather than assuming a resort-wide breach or closure.
sources:
- name: bravesoft December 11 original incident notice
  url: https://bravesoft.co.jp/news/20261211/
  primary: true
  says: Provides the administrator/key-access chronology, 74-client retrieval, provisional record count, field categories/exclusions, containment, normal vendor operations, customer guidance and planned hardening.
- name: Tokyo Disney Resort original downstream notice
  url: https://www.tokyodisneyresort.jp/attention/20261212/
  primary: true
  says: The three resort companies identify their eventos-backed service scope, shutdown from December 11, exclusions, ongoing investigation and published support route.
- name: OLC group dated December 12 original report
  url: https://www.olc.co.jp/ja/news/news_olc/20261212_1/main/0/link/20261212.pdf
  primary: true
  says: Dated report supports the same downstream scope, December 11 shutdown, exclusions and support instructions. Public PDF fetch timed out; the original was readable through the web reader.
---

bravesoft confirms password-guessing access to one eventos administrator account, followed by viewing integration keys and using them to obtain registration data at **74 client organizations**. About **1.98 million personal-information records may have leaked**; that is a provisional record count, not a unique-person total. Confirmed unauthorized access and large potential data exposure support L4. No CVE, software patch version or technical IoCs are published.

Staff information includes names, emails and phone numbers. Registrant fields vary: contact/address/birth/gender details, employer/department/title, member/login IDs, ticket purchases and payment histories, survey answers and custom fields. The vendor excludes passwords and credit-card numbers, reports some data-changing operations and has not identified misuse of leaked information so far. Payment history is distinct from card-number exposure.

Containment includes account/settings removal, internal-only administration, password changes, per-client key replacement and log preservation. Two-step authentication, stricter WAF/login controls and failure detection, hiding plaintext integration keys and stronger monitoring remain planned measures; do not present them as completed. Police consultation is reported, while prompt privacy-regulator reporting and coordinated member notices are commitments, not confirmed completion.

Tokyo Disney Resort’s Oriental Land, Milial Resort Hotels and Maihama Resort Line separately report possible exposure and suspension of their eventos-backed offerings. Their own systems show no identified unauthorized access or secondary misuse at publication. Their specific shutdown can coexist with the vendor’s normal-operation statement; neither establishes final recovery or compensation.
