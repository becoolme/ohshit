---
title: Taiyo audit firm confirms client files stolen from an external cloud after identity-platform intrusion
level: 4
date: '2026-12-25'
tags:
- Taiyo
- Grant Thornton Japan
- cloud
- data breach
summary: Taiyo confirms files related to six audit clients were downloaded from an external cloud on December 12–13. Credentials were stolen through an external identity-federation platform and then used for access. Personal data includes names, addresses and salaries. Credentials were invalidated; investigation continues.
splash: Files supplied by six audited companies and people whose personal data was stored in Taiyo’s affected external cloud.
wipe: Verify scope through your audited company or Taiyo’s incident contact, review affected access and follow individual notification guidance.
inTheWild: 'yes'
inTheWildNote: Taiyo confirms stolen authentication information was used to download client files.
timeline:
- date: Dec 12–13, 2026
  title: External cloud accessed and client files downloaded
  body: Taiyo says an external organization’s identity-federation platform was intruded on, authentication information stolen, then used for cloud access. The identity-platform intrusion date is not separately stated.
- date: Dec 25, 2026
  title: Audit firm confirms six affected clients and containment
  body: Taiyo reports credential invalidation, blocked access, external forensics, reports to clients and authorities, and ongoing scope/notification work.
checklist:
- title: Confirm your organization’s affected files and personal scope
  hint: Contact your established audit liaison or information-security@jp.gt.com. Taiyo confirms data concerning six clients, not six people; it has not identified leakage for other audit clients so far. Ask which personal fields and files concern you. Salary data is among confirmed personal categories; financial/accounting and other business information may also be included.
- title: Verify credential invalidation and review linked access
  hint: Taiyo reports invalidating the authentication information used and blocking access. If your organization uses the affected federation or shared access route, coordinate authorized log and permission review with the service owner; do not assume that invalidating one credential establishes final recovery of every connected service. The provider and protocol are unnamed.
- title: Track individual notices and independently verify sensitive requests
  hint: Taiyo has informed affected audit clients and reported to the privacy regulator and relevant authorities. Personal notifications are to be handled with those clients under legal requirements, not announced complete. Use established channels to verify unexpected requests involving salaries, identity or audit files. No public posting of stolen files has been found, but absence of publication does not undo confirmed downloads.
sources:
- name: Taiyo original December 25 incident notice
  url: https://www.grantthornton.jp/news-topics/assurance/20261225/
  primary: true
  says: Confirms downloads concerning six audit clients, identity-federation credential theft, personal/business scope, containment and reports; individual notifications and final investigation remain in progress.
---

Taiyo Limited Liability Audit Corporation, a Grant Thornton Japan member firm, confirms that an intruder downloaded files it had received during audits of **six client companies**. The affected external cloud was accessed on December 12–13 using authentication information stolen after intrusion into an external organization’s identity-federation platform. Neither supplier nor exploited mechanism is named; this is not evidence that all Grant Thornton firms or a particular cloud provider were breached.

Confirmed personal categories include **names, addresses and salary information**. Financial/accounting and other business information may also be present. Six is a client-company count, not a victim total. Confirmed credential misuse and file theft support L4. Taiyo has invalidated the relevant authentication information, blocked access, commissioned external investigation and informed clients, the privacy regulator and relevant authorities. It is still establishing detailed scope and coordinating individual notifications. No internet publication has been found; final remediation and compensation are not established.
