---
title: Preferred Networks confirms an information leak and suspends two AI services
level: 3
date: '2026-12-11'
tags: [Preferred Networks, AI, cloud, data breach]
summary: Preferred Networks confirms unauthorized system access and some information leakage. Its AI localization platform and Preferred Computing Platform are suspended for emergency maintenance. Scope and cause remain under investigation; Matlantis says it has not identified unauthorized access to its own service environment.
splash: PFN customers and partners under individual review; users of its suspended localization and AI computing services.
wipe: Verify your individual notice with PFN; confirm service availability and the specific data or credentials involved before taking action.
inTheWild: 'yes'
inTheWildNote: PFN confirms unauthorized access and some information leakage, without naming an exploited flaw.
cves: []
fixed: []
timeline:
- date: Dec 11, 2026
  title: PFN confirms intrusion, leakage and service suspension
  body: PFN says it confirmed the incident that day, isolated affected systems and began individual explanations. Cause and scope are still under investigation; containment actions have no separate timestamps.
- date: Dec 11, 2026
  title: Matlantis publishes its own bounded assessment
  body: The subsidiary says no unauthorized access to its service environment has been identified at this stage.
checklist:
- title: Confirm your notice and service status through PFN
  hint: Independently open PFN’s notice or contact security-inquiry@preferred.jp. Ask which records and services affect your organization and retain the reply. The notice lists プリロカ and Preferred Computing Platform as suspended, with no restoration date or universal workaround.
- title: Base any credential response on your individual scope
  hint: The public notice does not identify leaked fields, credentials or a customer reset procedure. Ask PFN which data and actions apply before treating all accounts as compromised. Matlantis users can verify that service’s assessment via incident-question-202612@preferred.jp; its current no-access finding does not clear other PFN systems.
sources:
- name: PFN December 11 first incident notice
  url: https://www.preferred.jp/ja/news/pr20261211
  primary: true
  says: Confirms unauthorized access and some leakage, isolation, two suspended services, ongoing investigation, individual outreach and the PFN incident contact.
- name: Matlantis December 11 first-party notice
  url: https://matlantis.com/en/news/news-20261211/
  primary: true
  says: Refers to its parent’s incident, reports no identified access to the Matlantis service environment so far and supplies its incident inquiry address.
---

PFN’s December 11 disclosure confirms an intrusion and information leakage affecting an AI/cloud provider, supporting L3. It does not quantify victims or establish a mass personal-data breach. The entry mechanism, prerequisites, affected information and any exploited software remain undisclosed; no CVE, patch version or IoCs are supplied.

PFN lists its AI localization platform **プリロカ** and deep-learning/AI cloud service **Preferred Computing Platform** as suspended for emergency maintenance. Isolation and ongoing customer outreach do not establish final remediation, completed notification or recovery. The company has not announced a restoration deadline or compensation.

Matlantis’s same-day assessment applies to its own service environment. It is a current finding, not a final clearance for all PFN products.
