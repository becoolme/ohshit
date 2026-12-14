---
title: JBCC confirms Qanat Universe breach exposed partner and customer API connection secrets
level: 4
date: '2026-12-14'
tags:
- JBCC
- Qanat Universe
- cloud
- credentials
summary: JBCC confirms leaked API keys and connection URLs for 16 API-Connect partners and 42 Group customers. One partner also had email addresses exposed. Attackers entered through an API path and created an admin account. JBCC blocked access and asks affected organizations to reissue connection tokens; downstream misuse is not established.
splash: 16 Qanat Universe API-Connect partners and 42 JBCC Group customers whose systems embed the service.
wipe: Verify your JBCC notice; reissue affected API tokens through their issuers, retire old secrets and review connected-service activity.
inTheWild: 'yes'
inTheWildNote: JBCC confirms unauthorized database access and leakage of API connection information.
cves: []
fixed: []
timeline:
- date: Dec 9, 2026
  title: Unauthorized cloud access occurs
  body: JBCC later traces entry to an API connection path, followed by creation of an unauthorized administrator account and database access. The announcement gives clock times without a timezone; dates are retained here.
- date: Dec 10, 2026
  title: Usage alert triggers investigation and containment
  body: JBCC investigates abnormal cloud use, establishes a response headquarters, disables the unauthorized account/access keys and deploys a cloud-configuration audit service. It contacts customers and partners on December 10–11 with two notices and secondary-harm precautions.
- date: Dec 14, 2026
  title: Public notice confirms connection-data exposure
  body: JBCC reports API-key/URL leakage for 16 API-Connect partners and 42 Group customers; one partner also had email addresses leaked. The entry path is blocked, WAF rules strengthened and affected parties asked to reissue API tokens. Personal-data reporting and further security improvements continue.
checklist:
- title: Confirm the affected integrations and your individual notice
  hint: Independently open JBCC’s December 14 notice and contact your established JBCC or partner representative. Inventory Qanat Universe API-Connect connections and JBCC-developed systems that embed the service. Ask which API keys, connection URLs and, where applicable, email records are in your scope; the two organization counts are not counts of leaked keys or people.
- title: Reissue affected API tokens and retire their old values
  hint: JBCC asks affected partners and customers to reissue tokens used for Qanat Universe connections. Use each issuing service’s trusted administration route to revoke or replace the identified secret, update authorized integrations and verify the old value no longer authenticates. Coordinate any sequence needed for service continuity with JBCC. Its disabling of the attacker-created account/access keys does not establish that every copied customer connection token is invalid.
- title: Preserve and review connected-service access records
  hint: As defensive follow-up for exposed integration credentials, retain available API, sign-in and administrative logs from the December 9 access onward. Check unexpected calls, new privileged accounts or keys and permission changes with the service owner; expand the review window if the individual notice warrants it. Investigate suspicious activity with JBCC. The notice supplies no technical IoC set and does not confirm downstream compromise; an anomaly alone is not proof of attack.
- title: Track final scope and verify unexpected contact
  hint: Follow the original notice and your known JBCC representative for email exposure, final findings and any further required action. One of the 16 partners had email addresses leaked; no email-record total or affected-company names are published. Independently verify unexpected credential or recovery requests and never send API secrets in reply. Ongoing reporting and planned design/security improvements are not a completed investigation or reimbursement program.
sources:
- name: JBCC original Qanat Universe incident notice
  url: https://www.jbcc.co.jp/news/2026/12/14/8674.html
  primary: true
  says: December 14 public disclosure reconstructs December 9–11 access/response, confirms API-key/URL exposure in two organization categories and email exposure at one partner, identifies unauthorized administrator creation, and lists containment and token reissuance requests. No timezone, CVE, email-record count or downstream-misuse finding is supplied.
---

JBCC’s December 14 public disclosure confirms unauthorized access to the cloud environment of **Qanat Universe**, its data-integration solution. The attacker entered through an API connection path, created an administrator-privileged account and used it to retrieve database information. Actual theft of integration secrets supports L4. The notice does not identify the precise flaw, authentication prerequisite, attacker, CVE, affected release range or installable fix.

As of the disclosure, leaked API keys and connection URLs affect **16 partners using API-Connect** and **42 JBCC Group customers whose systems embed Qanat Universe**. These are organization categories, not numbers of keys, records or unique people. One of those 16 partners also had email addresses exposed; the email-record count and affected-company names are not given. Although the service generally avoids retaining personal or business data, that design does not negate the confirmed email leak.

JBCC dates the unauthorized access to December 9, investigation and account/key invalidation to December 10, and direct customer/partner notices to December 10–11. Its website disclosure is dated December 14; the earlier private notices are not assigned a public-disclosure date. The announcement’s clock times have no explicit timezone, so this entry uses dates only.

The provider says it blocked the entry route, disabled the unauthorized administrator account and access keys, strengthened WAF settings and added cloud-configuration auditing with enhanced 24-hour monitoring. It asks affected parties to **reissue API tokens used for Qanat Universe connections**. Those provider actions do not prove all copied customer secrets are already invalid or that connected external services were compromised.

JBCC is continuing affected-party support, required personal-information reporting and further design/security improvements. The notice does not establish a final forensic conclusion, downstream misuse, completed notification to every affected person, financial loss or a compensation program.
