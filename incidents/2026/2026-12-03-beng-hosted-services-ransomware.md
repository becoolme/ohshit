---
title: B-EN-G ransomware encrypts hosted-service data and halts service for four companies
level: 4
date: '2026-12-03'
tags:
- B-EN-G
- ransomware
- cloud
- hosted services
summary: 'B-EN-G confirms ransomware encrypted data in hosted services used by four companies: three accounting/sales-management cloud customers and one supply-chain-management housing customer. Those services are unavailable; rebuilding and the data-leak investigation continue.'
splash: Four companies using the affected B-EN-G hosted environments; product names and entry conditions are undisclosed.
wipe: Affected customers should coordinate recovery with B-EN-G; services are being rebuilt in a separate environment.
inTheWild: 'yes'
inTheWildNote: B-EN-G confirms unauthorized access, encryption and customer-service outages.
cves: []
fixed: []
timeline:
- date: Nov 30, 2026
  title: B-EN-G confirms ransomware damage
  body: Unauthorized access and encryption leave the affected customer services unavailable. The initial entry date and mechanism are not disclosed.
- date: Dec 3, 2026
  title: First public notice identifies four affected companies
  body: B-EN-G describes three cloud-service customers and one housing-service customer, individual notifications, migration to a separate environment and rebuilding. Whether information leaked remains under investigation.
checklist:
- title: Confirm whether your hosted environment is affected
  hint: Use your established B-EN-G service contact and the December 3 first notice. The company says it has contacted affected customers individually. Ask about your tenant and service; the notice does not name products or identify all B-EN-G services as compromised.
- title: Agree a controlled restoration plan with the provider
  hint: B-EN-G says it is moving customer data to a separate, more secure environment and rebuilding the affected services. Ask your service contact which data, integrations and service endpoints will be restored, how to validate them and when reconnecting is approved. These customer coordination steps are precautionary guidance; the notice provides no recovery deadline or completed-restoration claim.
- title: Track the leak investigation and further response instructions
  hint: Follow the dated notices on b-en-g.co.jp and direct customer updates for confirmed data scope, credential actions and recurrence prevention. Leakage remains under investigation; encryption alone does not establish exfiltration. No CVE, customer-installable patch or public indicators are provided in the first notice.
sources:
- name: B-EN-G first ransomware incident notice
  url: https://www.b-en-g.co.jp/jp/news/2026-12-03-news2.html
  primary: true
  says: 'December 3 original disclosure: November 30 confirmation, unauthorized access and encryption, affected services for three cloud customers and one housing customer, ongoing rebuilding and leak investigation.'
---

Business Engineering Corporation (B-EN-G) disclosed the incident on December 3, after confirming ransomware damage on November 30. An external party accessed the affected services without authorization and encrypted data, preventing service delivery. Confirmed active compromise and an ongoing provider-side outage support L4; the published scope is four customer companies, not a company-wide or industry-wide incident.

The affected portions serve three customers of its accounting and sales-management cloud services and one customer of its supply-chain-management housing services. The notice does not identify product brands, customer names, the initial access mechanism, authentication prerequisites, vulnerable versions or an attacker group. B-EN-G says its other services operate normally. Do not infer that all mcframe or GLASIAOUS deployments are affected.

The company is notifying affected customers individually, working with external specialists and relevant authorities, moving customer data to a separate, more secure environment and rebuilding services. It has not announced a restoration deadline or established whether information leaked. Customers should coordinate through existing service contacts and await confirmed scope and recovery instructions.
