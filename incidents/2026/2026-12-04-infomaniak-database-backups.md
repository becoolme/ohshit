---
title: Infomaniak confirms unauthorised downloads of customer website database backups
level: 4
date: '2026-12-04'
tags:
- Infomaniak
- data breach
- backups
- web hosting
ecosystems: []
summary: Infomaniak detected unauthorised downloads of some customer website database backups on December 4. It says fewer than 0.2% of its customers are potentially affected, access was blocked, keys replaced and the flaw fixed. Affected customers were emailed that evening; exact data fields and the customer count remain undisclosed.
splash: Customers whose website database backups were involved; Infomaniak says it emailed affected customers on December 4.
wipe: Verify your notice with Infomaniak, identify the data in affected backups and assess any exposed credentials and personal records.
inTheWild: 'yes'
inTheWildNote: Infomaniak confirms unauthorised downloading of customer database backups.
oneLiner: Backup copies of website databases were downloaded without authorisation, even though the hosting services stayed available.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Unauthorised backup download detected and affected customers notified
  body: Infomaniak says its security systems detected the download and it emailed affected customers that evening. It reports immediate access blocking, replacement of affected security keys and stronger backup protection, without separate timestamps for those actions.
- date: Dec 5, 2026
  title: Provider publishes its security notice
  body: Infomaniak says fewer than 0.2% of its total customers are potentially affected, the vulnerability has been identified and rectified, and external specialists are involved. Services were not interrupted. The page gives 10:00 without a timezone, so no UTC time is assigned.
checklist:
- title: Verify the December 4 notice through a known support route
  hint: Open https://infomaniakstatus.com/en/l1jPWM4PEW/ independently and contact Infomaniak through your usual account or support channel. The provider says customers without this email do not have affected backups. If uncertain about delivery or your account scope, ask support rather than trusting an unexpected link.
- title: Identify the affected databases and backup contents
  hint: Use the individual notice and your own database inventory to establish which sites, backup dates and tables were involved; ask support for missing scope. The public notice does not enumerate fields. A database copy may contain different records from the live site today, so inspect your own retained backups without accessing alleged leaked material.
- title: Assess credentials and personal records according to actual contents
  hint: As a precaution, determine whether the affected copy contained application secrets, password hashes or session records. If so, rotate the corresponding secrets at their issuing services and assess password resets or session invalidation for the affected application. These are conditional operator precautions, not a vendor finding that those categories were stolen or an instruction to reset every Infomaniak account.
- title: Track the investigation and your response obligations
  hint: Follow the original incident page for the final scope and technical report, and ask support about your specific data. If your database held personal records, assess the applicable notification and support obligations with your incident and privacy teams. Provider containment and normal uptime do not determine each customer’s downstream exposure.
sources:
- name: Infomaniak original security incident notice
  url: https://infomaniakstatus.com/en/l1jPWM4PEW/
  primary: true
  says: 'December 5 notice: December 4 detection and customer emails, fewer than 0.2% of all customers potentially affected, access blocked, affected keys replaced, flaw rectified, uninterrupted services and external investigation.'
- name: Infomaniak French original notice
  url: https://infomaniakstatus.com/l1jPWM4PEW/
  primary: true
  says: Same provider statement in French; not independent corroboration. No affected-customer total, database fields, CVE, exploited prerequisites or completed forensic report.
- name: FrenchBreaches December 4 report reproducing the customer notice
  url: https://frenchbreaches.com/alertes/infomaniak-mx9jj4pp8u8nknjb2oj
  primary: false
  says: Establishes public reporting on December 4. Its possible data categories are explicitly hypothetical and are not adopted as confirmed scope.
---

Infomaniak says its security systems detected an unauthorised download of some backup copies of customer website databases on **December 4, 2026**, when affected customers were directly notified by email. FrenchBreaches publicly reported the customer notice on December 4; Infomaniak’s public status notice is dated December 5. The incident concerns website database backups; the notice does not establish that every Infomaniak product or every customer database was exposed.

The provider puts the potentially affected population at **fewer than 0.2% of its total customers**. This is a customer proportion, not a percentage of database rows or a count of people whose personal data was taken. No absolute customer total, affected website count, database contents or data volume is disclosed. Confirmed unauthorised access to backups from multiple customer sites supports L4, while the downstream impact remains unquantified.

Infomaniak says it immediately blocked access, replaced the affected security keys, strengthened backup protection and identified and fixed the vulnerability. It does not identify the key type, vulnerability, entry prerequisites, attacker or CVE. These are provider containment claims; they do not establish that downloaded copies have been recovered or deleted.

The provider says services operated normally throughout and external specialists are involved in the investigation. Normal uptime does not exclude a confidentiality breach. Its statement that customers without the December 4 email have unaffected backups is the provider’s current scope assessment. Customers with uncertain notice delivery should confirm their status through an established support route. Final forensics, any revised scope and compensation are not announced in this notice.
