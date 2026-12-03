---
title: tripla Link breach exposes hotel booking data through abused staff sessions
level: 4
date: '2026-12-03'
tags: [tripla Link, SaaS, data breach, sessions]
summary: tripla confirms booking-data theft affecting about 2,000 hotels, including 38 in Japan. Attackers reused overseas hotel staff sessions and exploited a system flaw to reach other hotels' reservations. Misused accounts and sessions were disabled and the flaw fixed on November 26; individual notifications continue.
splash: Hotels using the affected BookandLink/tripla Singapore channel manager, sold in Japan as tripla Link, and their guests.
wipe: Confirm affected bookings with tripla, verify session revocation and patch coverage, and warn guests about booking-themed phishing.
inTheWild: 'yes'
inTheWildNote: tripla confirms unauthorized reservation-data acquisition starting November 21.
oneLiner: An attacker reused a logged-in hotel staff session and crossed hotel boundaries through a separate system flaw.
cves: []
fixed: []
timeline:
- date: Nov 21, 2026
  title: Unauthorized access begins, according to the investigation
  body: A third party uses overseas hotel staff login sessions from its own servers and obtains reservation data, including other hotels' data through a system flaw.
- date: Nov 26, 2026
  title: Intrusion detected and containment applied
  body: tripla disables misused accounts, invalidates their sessions and fixes the flaw used to obtain other hotels' reservation information.
- date: Dec 3, 2026
  title: Public disclosure identifies about 2,000 affected hotels
  body: The company confirms personal-data leakage, including 38 affected hotels in Japan. Individual hotel notifications and investigation continue; further session protections and abnormal-access detection are planned.
checklist:
- title: Establish which hotel accounts and reservations are affected
  hint: Contact your existing tripla or subsidiary support channel and obtain the individual hotel notification. Match the notified scope against your booking inventory; the public filing gives about 2,000 hotels, not a guest count, reservation count or complete date range.
- title: Verify account containment and session revocation
  hint: Ask the provider to confirm whether your accounts were misused, that their sessions were invalidated and that the November 26 cross-hotel data-access fix covers your service. Login-time MFA did not stop the session reuse in this incident. Do not assume a password change proves existing sessions were revoked; get confirmation and review staff endpoints and sessions if your account was involved.
- title: Preserve evidence of unexpected reservation access
  hint: Retain available login, session, booking-access and export records and ask the provider to check access from unfamiliar servers or to other hotels' records. The disclosure publishes no IPs, domains, hashes, detection rule or software version; an anomalous log entry alone does not prove compromise.
- title: Warn affected guests through established channels
  hint: Explain the notified data categories and tell guests to verify new payment or reservation requests directly with the hotel through a known contact. Names, contact details, booking numbers, hotel names and stay dates can make fraudulent messages convincing. Some overseas records include card-number last four digits; Japanese hotel records contain no card information, according to tripla.
- title: Track investigation and promised preventive measures
  hint: Follow tripla's official disclosures and your individual notification for revised scope and legal reporting duties. Session/source binding and stronger abnormal-access detection are future measures, not confirmed completed controls. No payment-system access or reservation tampering has been confirmed as of December 3.
sources:
- name: tripla December 3 company disclosure, complete two-page filing
  url: https://www.release.tdnet.info/inbs/140120261203591509.pdf
  primary: true
  says: The company confirms the affected subsidiaries, session abuse, cross-hotel system flaw, approximately 2,000 hotels including 38 in Japan, data categories and November 26 containment. Notifications and investigation continue; further protections are planned.
---

tripla disclosed on December 3 that a channel-manager system operated by PT. tripla BookandLink Indonesia and tripla Singapore Pte. Ltd. had leaked some hotel guests' personal information. In Japan, tripla provides this service as **tripla Link**. The company puts the affected scope at about **2,000 hotels, including 38 in Japan**. Those are facilities, not confirmed numbers of people or leaked reservations. This is rated L4 because the provider confirms real unauthorized data acquisition across hotel boundaries.

The investigation traces unauthorized access to November 21 onward. The company believes a third party abused session information issued after overseas hotel staff logged in, then used it from the attacker's own servers. The attacker did not perform a password login, so login-time MFA did not stop this method. A flaw in some system functions additionally allowed access to other hotels' reservation information. The filing does not explain how the sessions were obtained, identify a CVE or name a customer-installable fixed version.

Potentially exposed fields include guest names, email addresses, phone numbers, booking numbers, hotel names and stay dates. Japanese hotel reservation records contain no credit-card information. Some overseas records include card-number last four digits and similar information, but neither full card numbers nor security codes. The company has not confirmed access to other functions, including payment systems, or alteration of reservation data. That is the investigation's current finding, not a guarantee that every guest is unaffected.

On November 26, tripla disabled the misused accounts, invalidated their sessions and fixed the flaw used to obtain other hotels' bookings. It is contacting affected hotels individually, investigating with external specialists, reporting to Japan's Personal Information Protection Commission and addressing applicable national legal requirements. Additional protections against session misuse, including binding sessions to their connection source, and stronger detection/blocking of abnormal access remain planned. The filing leaves the guest and reservation totals, affected booking/stay-date range and financial impact unresolved.
