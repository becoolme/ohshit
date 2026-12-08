---
title: Australia Post discloses customer and employee data access affecting millions
level: 4
date: '2026-12-08'
tags:
- Australia Post
- data breach
- employee data
ecosystems: []
summary: Australia Post reports data access involving about 5M customers and 335,000 current/former employees. Customer fields are name/address/email; employee data may include salary and super fund names. Banking, card and identity-document data are excluded. Notices began Dec 8; operations continue. Verify contacts and watch for impersonation.
splash: Customers and current/former Australia Post employees whose records were involved; data categories differ between the groups.
wipe: Verify your scope through the dedicated official lines; reject unsolicited links and data requests, enable MFA and report suspected scams.
inTheWild: 'yes'
inTheWildNote: Australia Post confirms unauthorised access to customer and employee data.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Australia Post identifies unauthorised data access
  body: The later official notice dates detection to Friday, December 4. The intrusion start, entry method and containment timestamp are not disclosed.
- date: Dec 8, 2026
  title: Company discloses scope and starts individual notifications
  body: Australia Post reports data relating to approximately five million customers and 335,000 current/former team members. It says the incident is contained, operations/products/services are unaffected and individual notices have begun. The investigation continues with cybersecurity experts; OAIC and other relevant authorities/regulators have been notified.
checklist:
- title: Confirm your own notice and affected fields through the correct support line
  hint: Independently open Australia Post’s official cyber-incident page. Customers can call 1800 867 025; current/former team members can call 1800 867 019, Monday–Friday 9am–5pm AEDT. Ask whether your information was accessed and which fields apply. Notices started December 8 and are being sent by email or mail where possible; this is not confirmation everyone has been notified. The company also links to IDCARE for personalised risk and recovery guidance.
- title: Verify unexpected parcel, employment and refund messages independently
  hint: Do not click suspicious links or share passwords, verification codes, personal or banking information. Verify purported Australia Post, bank or other messages using an official number or established channel. A sender knowing your real name, address, email or employment information does not prove authenticity. Australia Post says it will never contact you seeking personal banking details. Report suspected scams through the Australian Government’s Scamwatch.
- title: Protect important accounts and change a password if compromise is suspected
  hint: Use strong unique passwords, especially for email and banking, and enable multifactor authentication where available. If you suspect an account has been compromised, change its password through the independently opened official website or app. These are the vendor’s precautionary steps; its notice does not establish that account passwords were stolen or require a blanket reset of every account.
- title: Track the investigation and distinguish the two affected populations
  hint: Customer fields are limited to name, address and email. Employee information may include name, email, phone, address, date of birth and, in some instances, salary and Superannuation Fund name. Do not assume each employee had every field accessed or add the groups into a deduplicated unique-person total. The company excludes banking/credit-card data and identification documents/details such as TFNs, passports and driver’s licences. Follow the original notice for revised scope, final findings and any new actions. Containment and normal operations are company reports; the investigation is ongoing, with no public entry mechanism, CVE, patch threshold or attack IoCs supplied.
sources:
- name: Australia Post December 8 original incident statement
  url: https://newsroom.auspost.com.au/australia-post-statement-regarding-cyber-security-incident
  primary: true
  says: Reports approximately five million customers and 335,000 current/former team members, group-specific fields and exclusions, notices starting December 8, containment and unaffected operations. Employee categories are conditional, not every field for every person.
- name: Australia Post customer/team-member support notice and complete FAQ
  url: https://auspost.com.au/disruptions-and-updates/domestic-service-updates/cyber-security-incident
  primary: true
  says: Dates detection to December 4; gives dedicated lines and AEDT hours, IDCARE, phased direct contact, ongoing expert-supported investigation/OAIC notification, excluded data and concrete phishing/account-protection guidance. Same company origin as the newsroom statement.
---

Australia Post disclosed unauthorised access to customer and employee data on December 8, after identifying the incident on **December 4**. The company says the data relates to **approximately five million customers** and **335,000 current and former team members**. These are separate reported populations, not a verified sum of unique people. Confirmed access to personal records at this scale supports L4.

The customer data is limited to **names, addresses and email addresses**. Based on the employee information held, employee data may include names, email addresses, phone numbers, addresses and dates of birth, plus employment information such as **salary information and Superannuation Fund name in some instances**. This does not establish that each field was involved for every employee. The company excludes banking and credit-card information and identity documents/details such as tax file numbers, passports and driver’s licences. It does not report stolen account passwords.

Australia Post says the incident is contained and its operations, products and services are unaffected. It has secured affected systems, notified relevant authorities and regulators including OAIC, and is investigating with cybersecurity experts. Those are the company’s response statements, not a completed independent forensic report. The entry mechanism, intrusion start, affected technical component, CVE, public attack indicators and final technical findings have not been supplied.

Individual notification **began December 8**, with email or mail where possible and dedicated support for customers and employees. This is not completed notification. Use the relevant published line to verify personal scope, and follow the official IDCARE link if personalised assistance is needed. Accurate personal details can make a scam convincing: reject unexpected links and requests for passwords, codes or financial information. Strong unique passwords and MFA are precautions; a suspected compromised account should be reset only through its independently opened official site or app.
