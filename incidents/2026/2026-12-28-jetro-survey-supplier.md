---
title: JETRO survey supplier breach exposes 29,122 people's data and 6,358 companies' answers
level: 4
date: '2026-12-28'
tags: [JETRO, data breach, supplier, credentials]
ecosystems: []
summary: JETRO confirms its overseas-company survey contractor's server leaked 29,122 people's data and 6,358 companies' answers. Survey login passwords are among the exposed fields. The server was stopped December 21; individual notifications and investigation continue, with no confirmed secondary misuse.
splash: Contacts and companies participating in JETRO's fiscal-2026 survey of Japanese companies operating overseas.
wipe: Verify your JETRO notice, replace reused survey passwords through trusted services, and reject requests for passwords or payment details.
inTheWild: 'yes'
inTheWildNote: JETRO confirms unauthorized supplier-server access and information leakage.
oneLiner: A survey contractor's breached server exposed business responses alongside contact details and survey credentials.
cves: []
fixed: []
timeline:
- date: Dec 20–21, 2026
  title: Survey contractor's server accessed without authorization
  body: JETRO later confirms leakage of 29,122 people's personal information and survey answers from 6,358 companies. It does not identify the contractor or attack mechanism.
- date: Dec 21, 2026
  title: Contractor stops the server
  body: The contractor shuts down the server to prevent further leakage and alteration. Vulnerability response and safety verification continue; this is not a completed-remediation finding.
- date: Dec 28, 2026
  title: JETRO publishes the breach notice
  body: JETRO says it is individually contacting affected customers, has reported to the Personal Information Protection Commission and police, and has not confirmed secondary misuse.
checklist:
- title: Verify your individual survey exposure
  hint: Independently open the original JETRO notice or contact its Research Planning Division at ORA@jetro.go.jp or +81-3-3582-5544. Ask which contact, survey and login information your notice covers. The published field list does not mean every field leaked for every person; individual notification is underway, not confirmed complete.
- title: Replace any reused survey password
  hint: As a precaution for disclosed survey-login passwords, change any matching password at other services through their known websites or apps, starting with work and email accounts. Use unique replacements and available multifactor authentication. Ask JETRO how to handle the affected survey account safely; do not follow an unsolicited reset link or assume a stopped server invalidates copied credentials. Password storage format and a completed reset are not disclosed.
- title: Reject survey and JETRO impersonation
  hint: Be cautious of unexpected calls, emails, messages and postal mail referring to the survey or JETRO. Do not open suspicious message links or enter personal information through them. JETRO says its individual notices never ask recipients to enter passwords, bank-account details or credit-card numbers. Verify requests through the published contact, even if the sender knows genuine business information.
- title: Preserve notices and track the investigation
  hint: Keep your notification and any suspicious communications for your organization's security team and JETRO. Review the original notice for final scope, account handling, verified remediation and service restoration. JETRO reports no confirmed secondary misuse so far; that is not proof that copied data cannot be abused. No CVE, fixed software version, compensation program or completed recovery is announced.
sources:
- name: JETRO original December 28 survey-contractor breach notice
  url: https://www.jetro.go.jp/news/announcement/2026/91f00e0185a5b19a.html
  primary: true
  says: Confirms December 20–21 access, 29,122 people and 6,358 companies' answers, exposed field categories including survey passwords, December 21 shutdown, ongoing notices and safety work, authority reports, no confirmed secondary misuse and impersonation guidance.
- name: JETRO December 10 customer-registration-page notice
  url: https://www.jetro.go.jp/news/announcement/2026/3e7313960ca231e7.html
  primary: true
  says: Earlier notice concerns November 15 unauthorized viewing of 16,215 people's records on JETRO's customer-registration page, rather than the December survey-contractor server; used only to distinguish the events.
---

JETRO's December 28 disclosure concerns the contractor hosting its **fiscal-2026 survey of Japanese companies operating overseas**. Unauthorized access occurred between December 20 and 21. JETRO confirms leakage of **29,122 people's personal information** and **6,358 companies' survey answers**. These are different populations, not numbers to add into a victim total. Confirmed leakage at this scale supports L4.

The exposed categories include company and contact names, job titles, email addresses, telephone numbers, **survey-site login passwords**, sales scale, country, company/factory addresses, industry, employee counts, establishment year, parent-company names, business type and product names. Both multiple-choice and free-text answers are included. Participants supplied different information, so this is not proof that every field leaked for everyone. JETRO does not disclose password encoding, the contractor's identity, the vulnerable component or a technical intrusion path.

The contractor stopped the server on December 21 to prevent further leakage and alteration. JETRO says individual email and other notices are underway and reports have been made to Japan's Personal Information Protection Commission and police. Vulnerability measures, safety checks, recurrence prevention and consultation/reporting work continue. The notice does not establish completed remediation, restored service or a finished notification campaign.

JETRO has not confirmed secondary misuse at publication time. Its warning covers impersonation through calls, email, messages and postal mail; genuine individual notices do not request passwords or bank/card details. The compromised survey server and December access interval are separate from the previously reported JETRO customer-registration-page incident. This notice does not establish a common intrusion or overlapping victims.
