---
title: Toho Gas confirms TOHOBIZNEX customer-data leak and suspends online services
level: 3
date: '2026-12-03'
tags:
- Toho Gas
- TOHOBIZNEX
- data breach
- customer portal
ecosystems: []
summary: Toho Gas confirms 218 customer-information records leaked through improperly created TOHOBIZNEX accounts. It blocked external access and suspended several online services for maintenance; gas and electricity supply is unaffected. Individual contact and investigation remain pending.
splash: Business and sole-proprietor TOHOBIZNEX customers whose records were accessed; other Toho Gas portals also face maintenance disruption.
wipe: Verify individual exposure through Toho Gas, use known support during portal downtime, and independently check payment or contract requests.
inTheWild: 'yes'
inTheWildNote: Toho Gas confirms unauthorized access and customer-information leakage.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026
  title: Suspicious access and account creation detected
  body: Toho Gas says multiple websites received heavy access and suspicious account registrations. Its investigation found customer-data access through improperly created TOHOBIZNEX accounts. It blocked external access to that system and began maintenance, including other systems with suspicious access. The attack start and technical defect were not disclosed.
- date: Dec 3, 2026
  title: Company confirms the leak and publishes service restrictions
  body: The incident statement reports 218 records as of its afternoon assessment, divided into 194 and 24 records with different fields. It says gas/electricity supply is unaffected and affected customers will be contacted once preparations are ready. A separate notice describes website and member-service maintenance restrictions.
- date: Dec 4, 2026
  title: Dedicated inquiry line scheduled to open
  body: The statement schedules the inquiry line to open this day at 09:00, with weekday 09:00–17:00 service excluding weekends, holidays and the year-end/New Year period. The statement does not confirm that customer notification or investigation is complete.
checklist:
- title: Ask Toho Gas for your specific record scope
  hint: Use the incident statement's dedicated toll-free number 0120-411-321 during its published weekday hours, or your previously established company contact. The 218 figure is records, not a confirmed count of distinct people or companies. The company plans direct contact; do not assume it is complete or that every record contains every field.
- title: Verify payment and contract messages independently
  hint: The company reports names and payment methods among 194 records, and customer numbers, usage-location names/addresses, contract details and electricity charges among another 24. Match any notice with your own account records and verify unexpected payment or contract-change instructions through a known Toho Gas contact. The statement excludes credit-card and official-identification-document information; it does not establish a password-theft or compulsory password-reset finding.
- title: Use established support while online services are suspended
  hint: Check the official maintenance notice before retrying transactions or using an alternate portal. It lists Club TOHOGAS, Club TOHOGAS MALL, TOHOBIZNEX and the moving-service navigator as suspended all day, with the main website stopped on weekday nights and weekends/holidays. The published weekday window is 19:00–08:00; these are the notice's displayed hours, not a verified UTC incident interval. The notice also describes continuous weekend/holiday closure from 19:00 before the break until 08:00 on the next business day. Other online services may also stop. Use existing offline support for urgent account procedures and do not infer restoration or a safe replacement site from an unsolicited link.
- title: Preserve records and follow the ongoing investigation
  hint: Retain your notice and any unexpected account or billing correspondence, and ask Toho Gas about later findings and support. No public CVE, fixed software release, attack indicators, root-cause report or completed recovery is provided in the two notices read. Blocking access and maintenance are containment measures; they do not prove that every other system was breached or that final remediation is complete.
sources:
- name: Toho Gas original December 3 incident statement
  url: https://www.tohogas.co.jp/corporate-n/press/__icsFiles/afieldfile/2026/12/03/press_20261203_2.pdf#page=1
  primary: true
  says: Full original read through the public web reader after an ordinary request returned 404. Confirms December 2 detection, improper account-based access, 218 records with a 194/24 field split, exclusions, external-access blocking, planned individual contact and inquiry line. Says gas/electricity supply is unaffected; no technical cause or attack-start time.
- name: Toho Gas original emergency-maintenance notice
  url: https://www.tohogas.co.jp/announcement/1263127_1369.html
  primary: true
  says: December 3 company notice lists all-day suspension of four member/online services and main-website weekday-night/weekend/holiday restrictions. Other online services may stop; the notice gives no restoration date. Same company origin as the incident statement.
---

Toho Gas confirms that improperly created accounts accessed customer information in **TOHOBIZNEX**, its business and sole-proprietor member site. **218 records** were reported leaked: 194 include names/payment methods, while 24 include customer numbers, usage-location names and addresses, contract details and electricity charges. Credit-card and official-ID-document information are excluded. The company has not identified a CVE or the technical cause that enabled access.

This is rated **L3** for confirmed customer-data access and disruption across a utility's online services; the disclosed record count does not establish a mass leak. Other portals' suspension is not proof their data leaked. **Gas and electricity supply is unaffected**, according to the company; this is not evidence of intrusion into energy-control systems.

External access was blocked and maintenance began after December 2 detection. The December 3 notices provide contact arrangements and service restrictions, with individual notification and investigation still to follow. They do not establish a completed fix, restoration date, compensation or misuse of the leaked information. Verify your own notice and account procedures through established contacts.
