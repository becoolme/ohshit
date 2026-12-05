---
title: i Cubed Systems confirms a leak of customer-registered data from CLOMO MDM
level: 3
date: '2026-11-16'
updated: '2026-12-05'
tags: [CLOMO MDM, SaaS, Data breach]
summary: CLOMO MDM customer data leaked after an intrusion. Japan's fire agency now confirms theft of client-certificate information held through a reseller service. Certificates were invalidated and some tablet connections suspended; the agency reports no intrusion into its own system. Wider scope remains undisclosed.
splash: Affected CLOMO MDM customers, including a Nishinomiya fire-service deployment holding certificates for a national response system.
wipe: Verify your CLOMO/reseller notice; if certificates were affected, confirm invalidation and required reconnection checks with the operator.
inTheWild: 'yes'
inTheWildNote: The vendor confirmed unauthorized access and a data leak.
timeline:
- date: Nov 2, 2026
  title: i Cubed Systems detects suspicious access
  body: The vendor blocked the observed access route and began investigating the cause and scope.
- date: Nov 16, 2026
  title: The vendor publicly confirms the leak
  body: The vendor had begun contacting affected customers. CLOMO MDM stayed online under increased monitoring, and the vendor reported no further unauthorized access through the same route.
- date: Dec 4, 2026
  title: Fire agency identifies exposed client certificates and containment
  body: Japan's Fire and Disaster Management Agency links the Nishinomiya fire-service certificate theft to CLOMO MDM used by an NTT Docomo service sold through NTT Docomo Business. It reports certificate invalidation and suspended connections from independently provisioned tablets pending security checks, but no unauthorized access or resulting leak in the agency's response-information system.
checklist:
- title: Check the registered administrator inbox
  hint: Ask your CLOMO system administrator to check the registered address. Verify any notice through the contact form linked from the vendor FAQ. Ask for the affected data and actions specific to your organization. The vendor currently requests no action from customers it has not contacted.
- title: Act on your verified notice and watch for impersonation
  hint: Share the verified scope with your security and privacy teams and follow the instructions in the notice. Report suspicious messages or calls through your usual security channel. The vendor says it never asks for passwords or credentials by email or phone.
- title: Verify certificate containment through your service operator
  hint: If your notice concerns certificates, ask your reseller and receiving-system administrator which credentials were affected, whether they have been revoked or invalidated, and what replacement and reconnection checks apply. FDMA reports its affected certificates invalidated and tablet connections suspended pending checks, not a completed restoration. Do not infer that public certificate material alone enables impersonation or that every CLOMO customer must disconnect. The notice does not identify private-key contents or a customer-wide procedure.
sources:
- name: i Cubed Systems incident notice
  url: https://www.icubedsystems.com/news/post_20261116/
  primary: true
  says: Confirms the intrusion, the leak, containment and continued service.
- name: i Cubed Systems customer FAQ
  url: https://www.icubedsystems.com/news/incident-faq/
  primary: true
  says: Explains private notifications, recommended customer actions and the details withheld from public disclosure.
- name: Japan FDMA December 4 client-certificate incident statement
  url: https://www.fdma.go.jp/pressrelease/houdou/items/20261204_kouiki_cyousei_fuseisyutoku_01.pdf
  primary: true
  says: Identifies CLOMO MDM in the reseller chain, Nishinomiya's certificate exposure, invalidation and precautionary tablet-connection suspension. Excludes intrusion and resulting leakage in FDMA's system; restart follows security checks.
---

i Cubed Systems detected suspicious access on November 2 in systems that operate services including CLOMO MDM, its enterprise mobile device management service. The company later confirmed that some information customers had registered in CLOMO MDM leaked. Its November 16 disclosure left the cause and scope under investigation and withheld the entry method, data fields and number of affected customers. At that point, the vendor had seen no confirmed misuse or impact on its other products or services.

The vendor says affected organizations get details and instructions at their registered system administrator address. It blocked the access route it identified and kept the service running under increased monitoring.

**December 4 update:** FDMA identifies client-certificate information used for its emergency fire-response team tracking system among data taken through the affected MDM service. NTT Docomo provides that service, with NTT Docomo Business selling it to Nishinomiya's fire service. This adds a confirmed customer and data category to the existing incident; the broader customer count and technical entry remain unknown.

The operator reports individual contact and certificate-revocation measures; FDMA invalidated its affected certificates. Connections from independently provisioned tablets are suspended while security checks precede normal operation. FDMA reports no unauthorized access or resulting data leak in its own tracking system. MDM service continuity and this downstream connection suspension concern different systems; neither establishes completed recovery or theft of private keys.
