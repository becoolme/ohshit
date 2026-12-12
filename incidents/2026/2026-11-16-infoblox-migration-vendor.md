---
title: Infoblox confirms company data accessed through a compromised migration vendor
level: 3
date: 2026-11-16
tags:
- Infoblox
- SharePoint
- third party
- data breach
summary: Infoblox’s December 4 notices confirm copied employee/dependent identity data and removal of the compromised vendor connection. Eligible recipients get two years of identity protection; enroll by February 26, 2027. Customer NIOS-snapshot scope and total affected population remain unconfirmed.
splash: Notified Infoblox employees and eligible dependents; customer NIOS-snapshot exposure remains separately source-reported.
wipe: Verify your notice, enroll by February 26, 2027, monitor for identity misuse and assess any confirmed network-snapshot exposure.
inTheWild: 'yes'
inTheWildNote: Infoblox’s own notices confirm information was copied through a compromised vendor.
timeline:
- date: Oct 28, 2026
  title: Earliest activity identified in later notices
  body: Infoblox says unauthorized activity appears to have begun on this date; it does not give a time.
- date: Nov 6, 2026
  title: Investigation begins
  body: Infoblox investigates unusual activity, activates response procedures and engages outside experts; the notice also reports law-enforcement notification without a separate date.
- date: Nov 10, 2026
  title: Personal-information involvement identified
  body: The company identifies personal information among the copied data. Employee and dependent notices later distinguish their fields.
- date: Nov 16, 21:53 UTC
  title: The Register publishes Infoblox's confirmation
  body: The company says it activated response procedures, engaged outside experts and sent notifications. The reporter reviewed a staff notification; victim totals and technical details remain undisclosed.
- date: Dec 4, 2026
  title: Formal notices confirm scope and identity-protection deadline
  body: Employee and dependent letters confirm vendor-connection removal and two years of identity protection, with enrollment by February 26, 2027. Law enforcement reportedly says the unauthorized party no longer has data access; this is not a guarantee that all copies were erased.
checklist:
- title: Confirm whether your organization or household was notified
  hint: Verify through established Infoblox HR/support or employeeinquiry@infoblox.com. The December 4 letters offer eligible recipients two years of identity protection and set February 26, 2027 as the enrollment deadline. Use the November 16 email for the activation code; ask HR if missing and share the notice with dependents whom Infoblox cannot contact directly. The published assistance line is 1-833-931-4244, weekdays 08:00–20:00 Central Time, excluding US holidays. Do not trust unsolicited enrollment messages.
- title: Assess network configuration exposure with Infoblox
  hint: Ask whether your NIOS snapshots, Grid databases or logs were involved and what fields they contained. As general response guidance, preserve evidence, review exposed topology and access details, and rotate secrets only if confirmed exposed. The report does not establish a vulnerability in deployed NIOS or justify a blanket product upgrade or reset.
- title: Review your specific fields and identity-protection options
  hint: Employee notices include identity and direct-deposit bank/routing details, and visa/passport copies where supplied; the dependent letter has a narrower identity/contact scope. Use your individual notice rather than assuming every field applied to everyone. Follow its credit-report, fraud-alert and security-freeze instructions through the named bureaus’ trusted sites; review financial statements and credit reports for the advised 12–24 months and report suspected identity theft to the FTC at identitytheft.gov. No misuse is known to Infoblox, but that does not remove future risk.
sources:
- name: Infoblox spokesperson and staff notification reported by The Register
  url: https://www.theregister.com/security/2026/11/16/infoblox-customer-and-staff-data-exposed-in-sharepoint-breach/5310280
  primary: true
  says: Carries a direct company confirmation and describes a CEO email the reporter reviewed. SharePoint access and customer snapshot categories are separately attributed to sources; the company did not confirm detailed categories or totals publicly.
- name: Infoblox December 4 dependent notice filed with California AG
  url: https://oag.ca.gov/system/files/EXPERIAN_Job62411d02_INFOBLOX_L03_DBM-6284_SAS_1.pdf
  primary: true
  says: Confirms dependent identity/contact data copied, October 28 earliest activity, November 6 investigation, November 10 scope finding, vendor connection removed, law-enforcement report about data access, two-year identity protection with enrollment by February 26, 2027 and support/credit-protection steps. No global victim total.
- name: Infoblox December 4 employee notice filed with Massachusetts AG
  url: https://www.mass.gov/doc/2026-2166-infoblox-inc-infoblox-federal-inc/download
  primary: true
  says: Confirms employee bank/routing data and visa/passport copies where supplied, separate dependent fields, direct family notification or sharing instructions, and the same identity-protection deadline. Read through the public web reader; ordinary HTTP download returned 403.
updated: '2026-12-12'
---

Infoblox’s **December 4 employee and dependent notices** add direct company evidence to the November 16 report of a compromise through an unnamed migration vendor. Unauthorized activity appears to date to **October 28**; investigation began **November 6**, and personal-information involvement was identified **November 10**. The original public disclosure date remains November 16.

The employee notice confirms names, addresses, birth dates, Social Security numbers and direct-deposit bank/routing details; personal email/telephone and visa/passport copies were included where provided. Dependent records have a separate identity/contact scope. These categories do not establish identical exposure for every recipient. The company offers **two years of identity protection**, with enrollment by **February 26, 2027**, using the November 16 email or verified HR assistance.

Infoblox says it removed the compromised vendor connection and notified law enforcement. Its letters relay law enforcement’s information that the unauthorized party no longer has access to the data, and say no misuse is known. That is an attributed risk-reduction statement, not independent proof that every copy was erased or that future fraud is impossible. Follow the notice’s identity-protection instructions and review statements/credit reports for 12–24 months.

The Register separately attributes theft of customer **NIOS recovery snapshots, DNS/DHCP configurations, Grid databases and reporting logs** to sources. That customer scope remains source-reported; the new employee/dependent letters do not confirm it. Preserve evidence and ask Infoblox which customer records and secrets were involved before deciding on rotation. The company’s earlier statement found no indication of product, cloud-service, software-update or build/release involvement. No SharePoint vulnerability or poisoned software release is established.

The overall affected-person/customer total, vendor identity and final investigation remain unknown. The confirmed supplier-related information theft still supports L3; the notices do not establish mass customer impact. They add primary scope and recovery evidence without turning regional notification figures into a global total.
