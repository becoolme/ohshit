---
title: ITreview admin-system intrusion puts up to 379,510 personal-data records at risk
level: 4
date: '2026-12-25'
tags:
- ITreview
- ITcrowd
- data breach
- SaaS
summary: ITcrowd confirms exploitation of an internal management system despite source restrictions. Up to 379,510 personal-data records may have been viewed or taken, including duplicates. Related services remain unavailable while investigation and maintenance continue; no resulting misuse is confirmed.
splash: ITreview and SaaS Secure Check users/vendors, business contacts and workers whose data was in the breached admin system.
wipe: Verify your individual notice through ITcrowd, reject unexpected links and data requests, and wait for a verified restart notice.
inTheWild: 'yes'
inTheWildNote: ITcrowd attributes the management-system intrusion to exploitation of a vulnerability.
timeline:
- date: Dec 11, 2026
  title: Reported unauthorized access begins
  body: ITcrowd later places the beginning at around 16:00; the source gives no timezone, so no UTC conversion is made.
- date: Dec 12–14, 2026
  title: Malicious programs detected and access blocked
  body: Programs were detected on December 12 and 14. All sites for services connected to the management system were blocked on December 14 at16:11, with no timezone stated.
- date: Dec 15, 2026
  title: Regulator and police informed
  body: ITcrowd reports to the Personal Information Protection Commission and police.
- date: Dec 25, 2026
  title: Company discloses potential record exposure
  body: Up to 379,510 records may have been viewed or obtained. Individual email notices were sent where possible; this public notice covers people who could not be reached. No restart date is given.
checklist:
- title: Verify your own affected categories
  hint: Independently open https://itcrowd.co.jp/news/2242/ and its incident form https://itcrowd.co.jp/incident_contact/. Ask which data in your notice was registered and affected. The maximum379,510 counts records and may include one person more than once; it is not a confirmed unique-person or copied-record total.
- title: Reject incident-themed phishing and information requests
  hint: ITcrowd warns against opening unexpected links or attachments or entering personal information. Names, workplace, department, role and account identifiers can make an impersonation convincing; verify through your established contact rather than the message.
- title: Track investigation and service restoration
  hint: The operator is working with external investigators and maintaining the website and related systems. Wait for a new official restart announcement based on safety checks. Source-IP restrictions did not prevent this intrusion. No CVE, patch version, password exposure or completed forensic scope is established by this notice.
sources:
- name: ITcrowd original December 25 notice
  url: https://itcrowd.co.jp/news/2242/
  primary: true
  says: Confirms intrusion and probable exploitation, distinguishes possible viewing/taking from confirmed misuse, lists affected categories and duplicate-inclusive maximum, notifications, response and pending restart.
---

ITcrowd says an internal-only management system with restricted connection sources was nevertheless accessed through a vulnerability. Its December 25 notice covers up to **379,510 records**, with possible duplicates, that may have been viewed or obtained. Confirmed intrusion at this potential scale supports L4; the notice does not say every record was exfiltrated.

Affected categories vary: review users may have contact, workplace and membership information; vendors and SaaS Secure Check users/vendors have names, emails, company/department and management identifiers. Business contacts and workers, including contractors, are also listed. Unregistered fields are outside scope, and the scope can change. The company reports no resulting misuse or secondary harm, has sent emails where possible and uses its public notice and dedicated form for others. Investigation, maintenance and restoration checks continue.
