---
title: Osaka Gas suspends nine online services after unauthorized system access
level: 3
date: '2026-12-04'
tags:
- Osaka Gas
- service disruption
- unauthorized access
summary: Osaka Gas confirms unauthorized access and suspends nine household and business online services. It has blocked external access and is investigating whether information leaked. Gas and electricity supply are unaffected; the My Osaka Gas page gives no restart time.
splash: Users of the suspended Osaka Gas household and business online services; physical gas/electricity supply is unaffected.
wipe: Check Osaka Gas’s incident notice for availability; use its published inquiry line and independently verify restart messages.
inTheWild: 'yes'
inTheWildNote: Osaka Gas confirms third-party unauthorized access to its systems.
cves: []
fixed: []
timeline:
- date: Dec 3, 2026
  title: Unauthorized access occurs
  body: The subsequent company notice identifies December 3 access, without giving an initial-entry time or mechanism.
- date: Dec 4, 2026
  title: Company discloses access and service suspension
  body: Osaka Gas lists nine suspended services, says it blocked external access and is investigating information leakage. Gas and electricity supply are unaffected; no restart date is announced.
checklist:
- title: Check which service is suspended
  hint: Use the original notice at https://www.osakagas.co.jp/company/press/pr2026/1828579_60967.html. Household services are My Osaka Gas, Sumai LINK, Sumapiko’s settings screen and Daigas Online Store. Business/industrial services are Hello OG! / Hello OG! Portal, Echo Line+, ekul, Sky Remote and Eneflex Premium. These service suspensions do not mean gas or electricity delivery has stopped.
- title: Use the incident inquiry line for service-specific questions
  hint: The notice lists 0120-181-537, Monday–Saturday 09:00–18:00 and Sundays/public holidays 09:00–17:00, excluding December 30–January 3. Ask how the affected online function changes your own procedure; the notice does not announce blanket payment, meter-reading or physical-device changes.
- title: Verify reopening and individual data instructions independently
  hint: Independently open https://www.osakagas.co.jp/ssl/my-page/index.html and the incident notice rather than following an unsolicited restoration link. My Osaka Gas says the restart time is undecided. The company is still determining whether information leaked; no affected-person count, stolen-field list, mandatory password reset or customer-installable fix is supplied.
sources:
- name: Osaka Gas original December 4 incident notice
  url: https://www.osakagas.co.jp/company/press/pr2026/1828579_60967.html
  primary: true
  says: Confirms December 3 unauthorized access, external-access blocking, nine suspended services, unresolved leakage investigation, unaffected gas/electricity supply and incident hotline.
- name: My Osaka Gas original service page
  url: https://www.osakagas.co.jp/ssl/my-page/index.html
  primary: true
  says: Emergency-maintenance banner says service is temporarily suspended and restart time is undecided; it does not establish data theft or completed remediation.
---

Osaka Gas disclosed unauthorized access on December 4, referring to third-party access on December 3. It suspended nine household and business online services to prevent further damage and investigate impact, and blocked outside access to the affected systems. Confirmed intrusion disrupting a major utility’s online services supports L3; the notice does not establish a mass data theft.

The suspension includes My Osaka Gas and online-store, home-service and business-service functions listed in the notice. It is not a finding that every operational-control component was compromised. Osaka Gas explicitly says city-gas and electricity supply are unaffected.

Whether information leaked remains under investigation. The original gives no entry mechanism, vulnerability identifier, affected-person count, data-field list, compensation or final forensic findings. The My Osaka Gas banner still gives no restart time; maintenance status alone is not proof of completed remediation. Follow official availability and individual instructions without assuming a blanket credential-reset requirement.
