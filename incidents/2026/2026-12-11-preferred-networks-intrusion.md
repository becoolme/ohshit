---
title: Preferred Networks traces breach to a developer account; two AI services remain suspended
level: 3
date: '2026-12-11'
tags:
- Preferred Networks
- AI
- cloud
- data breach
summary: PFN traces its breach to a developer-system account. Source code and files, some containing customer information, leaked or may have leaked. PFCP and PreferredAI Localization remain suspended. Scope is under investigation; credentials are being revoked/reissued. Matlantis inquiries now go through PFN.
splash: PFN customers and partners under individual review; users of its suspended localization and AI computing services.
wipe: Contact PFN to verify exposed records and credential actions; use its centralized incident address and confirm service-specific recovery.
inTheWild: 'yes'
inTheWildNote: PFN confirms unauthorized access and leakage, traced to a developer-system account.
cves: []
fixed: []
timeline:
- date: Dec 8, 11:09 UTC
  title: Developer-system account improperly obtained
  body: The second report identifies this account as the entry point; it does not explain how the account was obtained.
- date: Dec 9, 10:07 UTC
  title: Unauthorized system access begins
  body: PFN reconstructs the start of access separately from the earlier account compromise.
- date: Dec 10, 2026
  title: Unauthorized information acquisition begins
  body: PFN dates the start to around 14:00 UTC. The English second report explicitly labels its original timeline JST; times here are converted from JST.
- date: Dec 10, 22:24 UTC
  title: Staff recognizes an anomaly alert
  body: The security team begins responding. The later report does not establish that this alert was generated at the same moment.
- date: Dec 11, 00:37 UTC
  title: Incident headquarters established; emergency shutdown follows
  body: PFN starts investigating scope and begins emergency suspension of the affected and potentially compromised systems at 03:00 UTC.
- date: Dec 11, 2026
  title: PFN confirms intrusion, leakage and service suspension
  body: The first public notice is published around 11:00 UTC. PFN reports isolation and individual outreach, with cause and scope under investigation.
- date: Dec 11, 2026
  title: Matlantis publishes its own bounded assessment
  body: The subsidiary says no unauthorized access to its service environment has been identified at this stage.
- date: Dec 14, 2026
  title: Second report narrows commercial scope and describes response
  body: PFCP and PreferredAI Localization are the only commercial operating environments confirmed breached; both remain suspended. Source code/files, some with customer information, leaked or may have leaked. Credential revocation/reissuance, access restrictions and external-communication blocks continue; final scope remains pending.
- date: Dec 14, 2026
  title: Matlantis centralizes incident inquiries with PFN
  body: Its notice replaces incident-question-202612@preferred.jp with security-inquiry@preferred.jp, while retaining its bounded no-identified-access finding.
checklist:
- title: Confirm your notice and service status through PFN
  hint: Independently open PFN’s notices or contact security-inquiry@preferred.jp, now also the centralized Matlantis incident contact. Ask which records and services affect your organization and retain the reply. PFCP and PreferredAI Localization (プリロカ) remain suspended; no restoration date or universal workaround is published. Matlantis has not identified access to its own environment; that finding does not clear other PFN systems.
- title: Base any credential response on your individual scope
  hint: PFN reports revocation/reissuance of authentication credentials, access restrictions and blocking intrusion routes and external communications. These are provider response measures, not proof that every customer secret was exposed or rotated. Ask which of your credentials need action; for a credential identified as exposed, use its issuing service’s trusted controls to revoke/reissue it, update authorized consumers and confirm the old secret no longer works. Preserve relevant activity logs and investigate unexplained use with PFN. The public notice supplies no customer-wide reset procedure or technical IoCs.
sources:
- name: PFN December 11 first incident notice
  url: https://www.preferred.jp/ja/news/pr20261211
  primary: true
  says: Confirms unauthorized access and some leakage, isolation, two suspended services, ongoing investigation, individual outreach and the PFN incident contact.
- name: Matlantis December 11 first-party notice
  url: https://matlantis.com/en/news/news-20261211/
  primary: true
  says: 'December 11 notice, amended December 14: no identified access to its own service environment; incident inquiries centralized at PFN’s security-inquiry@preferred.jp, replacing the earlier address. Its finding is not clearance of every PFN system.'
- name: PFN December 14 second incident report
  url: https://www.preferred.jp/ja/news/pr20261214
  primary: true
  says: Developer-account entry, reconstructed chronology, source-code/file leakage or possible leakage, limited confirmed commercial scope, continued suspensions, credential/access/egress measures and ongoing individual/regulatory response. No affected-record total or final report.
- name: PFN English second report with explicit JST timeline
  url: https://www.preferred.jp/en/news/pr20261214
  primary: true
  says: Same company report explicitly labels all incident times JST and names PreferredAI Localization; used for UTC conversion, not an independent evidentiary origin.
updated: '2026-12-14'
---

PFN’s December 11 disclosure confirms intrusion and information leakage at an AI/cloud provider, supporting L3. Its December 14 report traces entry to an improperly obtained developer-system account. It does not explain how the account was obtained or identify an exploited software flaw, prerequisites, CVE, patch release or technical IoCs. Victim and record totals remain undisclosed; a mass personal-data breach is not established.

The second report says some source code and files, some containing customer information, **leaked or may have leaked**. It does not establish that all code, every customer record or every file was copied. Unauthorized acquisition began around December 10, 14:00 UTC, after the earlier account compromise and system access; the staff member’s recognition of an alert was later, at December 10, 22:24 UTC. The English notice explicitly supplies JST, enabling these UTC conversions.

PFN says the only commercial operating environments confirmed breached are **Preferred Computing Platform (PFCP)** and **PreferredAI Localization (プリロカ)**; both remain suspended. Other commercial services continue with enhanced monitoring. The company has not confirmed misuse-related harm from leaked customer information or an impact on services that accept credit card payments. These are bounded current findings, not proof that all payment data is safe or every other system is cleared.

The response includes suspending related or possibly compromised systems, revoking and reissuing authentication credentials, restricting access privileges, blocking identified intrusion routes and cutting affected systems’ external communications. Individual explanations and authority-reporting steps continue. This does not establish completed customer notification, final remediation, a customer-wide password-reset requirement, a restoration deadline or compensation.

Matlantis’s own notice still reports no identified unauthorized access to its service environment. On December 14 it changed incident inquiries from incident-question-202612@preferred.jp to **security-inquiry@preferred.jp**, centralized through PFN. Its assessment applies to its own environment and is not final clearance for all PFN products.
