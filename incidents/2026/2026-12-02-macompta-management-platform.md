---
title: Macompta.fr restores management software after cyberattack; separate e-invoicing platform excluded
level: 3
date: '2026-12-02'
tags: [Macompta.fr, SaaS, accounting, service disruption]
summary: Macompta.fr suspended its management-software service after detecting a cyberattack on November 30 and restored access on December 3. Its December 4 statement excludes the separately hosted approved e-invoicing platform. Investigation continues; data theft, customer scope and entry method are not confirmed.
splash: Users of Macompta.fr's management-software suite; the company excludes its separate approved e-invoicing platform.
wipe: Use the usual service address, verify interrupted work before retrying it, and obtain any account-specific instructions through known support.
inTheWild: 'yes'
inTheWildNote: Macompta.fr confirms an actual cyberattack and precautionary service suspension.
cves: []
fixed: []
timeline:
- date: Nov 30, 2026
  title: Company detects attack and suspends access
  body: The later disclosure says technical staff investigated and secured systems while platform access was suspended as a precaution. The displayed detection hour has no stated timezone, so it is not converted to UTC.
- date: Dec 2, 2026
  title: Company publicly discloses the incident
  body: Macompta.fr says security checks are progressing and predicts access will return the following morning. Investigation remains ongoing.
- date: Dec 3, 2026
  title: Management-software access restored
  body: The December 4 company update confirms restoration this morning; it does not announce a completed investigation or a customer-data finding.
- date: Dec 4, 2026
  title: Company clarifies the separate e-invoicing boundary
  body: It says its approved platform shares neither servers nor databases with the management suite and was never compromised or shut down. Only exchanges with the management software were interrupted; PPF, Chorus Pro and Peppol exchanges continued normally.
checklist:
- title: Verify restored access through your usual route
  hint: Open your existing Macompta.fr bookmark or contact your established support channel. The company reports restoration on December 3; ask about any remaining functionality or account-specific restrictions. Do not enter credentials at an unsolicited recovery link.
- title: Reconcile interrupted work before submitting it again
  hint: As a recovery check, compare pending accounting, payroll and invoice operations with your retained records and service acknowledgements before retrying them. Ask support about missing or uncertain operations to avoid duplicates. This is a customer validation recommendation, not a company report of corrupted records or a guarantee that every integration has resumed.
- title: Follow the management-suite investigation separately
  hint: Track later company announcements for data exposure and any required credential actions. The published statements give no CVE, patch version, hunting indicators, confirmed stolen-data count or blanket password-reset instruction. The approved e-invoicing platform's exclusion does not resolve the management suite's data scope; use known support to verify unexpected payment or recovery requests.
sources:
- name: Macompta.fr December 2 original company disclosure
  url: https://www.actusnews.com/fr/macomptafr/cp/2026/12/02/macompta_fr-informe-le-marche-d_une-cyberattaque-ayant-entraine-une-interruption-temporaire-de-ses-services
  primary: true
  says: Full company release read by ordinary public HTTP after the web reader failed. Confirms November 30 detection, precautionary access suspension, security work, planned December 3 return and ongoing investigation.
- name: Macompta.fr December 4 original recovery and scope statement
  url: https://www.actusnews.com/fr/macomptafr/cp/2026/12/04/macompta_fr-restores-its-services-its-approved-e-invoicing-platform-was-not-affected-by-the-cyberattack
  primary: true
  says: Full company release read by ordinary public HTTP. Confirms December 3 restoration, separate infrastructure and exclusions for the approved e-invoicing platform, continued PPF/Chorus Pro/Peppol flows and ongoing management-suite investigation. Same company origin as the initial release.
---

Macompta.fr confirms a cyberattack detected on November 30, publicly disclosed on December 2. Access to its accounting, invoicing, payroll and management suite was suspended as a precaution and restored on December 3, according to its December 4 update. This is rated **L3 for a confirmed attack disrupting business software**; the two statements do not establish a mass data leak, ransomware encryption, the entry method or an affected-customer count.

The company distinguishes that suite from its **approved e-invoicing platform**, hosted on different servers in different data centres with separate databases. It says attackers never accessed that platform, its administration or e-invoicing, e-reporting and directory flows, and no fraudulent PPF directory changes were detected. That platform stayed online; only its exchanges with the management software were interrupted. Connections to PPF, Chorus Pro and Peppol continued normally.

Those are company findings about a specific service boundary. They do not establish the management suite's final data scope. Restoration and ongoing investigation are separate milestones; unverified data-sale claims should not be treated as confirmed stolen records or evidence that the approved platform was breached.
