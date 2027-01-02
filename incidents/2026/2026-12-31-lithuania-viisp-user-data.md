---
title: Lithuania confirms theft of 2.9 million government-portal users' records
level: 4
date: 2026-12-31
tags: [Lithuania, VIISP, government, identity data]
summary: VSSA confirms data theft affecting 2.9 million VIISP users, including people and legal entities, through the Lithuanian Geological Survey's network. Identity details were taken; optional bank-account and contact details may also have been reached. The data alone cannot log users into banking or the portal, but enables targeted impersonation.
splash: People and legal entities registered with Lithuania's VIISP Electronic Government Gateway; individual fields depend on stored details.
wipe: Verify unexpected government or bank contacts independently; protect login/PIN codes, reject unrequested approvals and report fraud to police.
inTheWild: yes
inTheWildNote: VSSA confirms unauthorized access and theft affecting 2.9 million platform users.
timeline:
  - date: Dec 31, 2026
    title: VSSA discloses unauthorized access and blocks it
    body: The agency initially reports potentially accessed personal and business-user records, begins investigation and informs NKSC, VSD, VDAI and police.
  - date: Jan 1, 2027
    title: Investigation confirms theft and identifies the access route
    body: VSSA reports 2.9 million affected platform users, both people and legal entities. Access came through the Geological Survey's network and normal interagency connection; the preliminary attack-duration estimate is up to 30 minutes.
checklist:
  - title: Verify unexpected government and banking messages independently
    hint: Use the institution's or bank's officially published contact details, not links or numbers in an unexpected call, email or SMS. Accurate identity details do not authenticate the sender. Avoid suspicious links and unknown downloads.
  - title: Keep authentication information private
    hint: Do not disclose passwords, login information, PINs or other identity-confirmation data. Reject sign-ins or financial transactions you did not initiate. VSSA says the stolen data alone is insufficient to access banking or portal accounts; it does not rule out impersonation attempts.
  - title: Report suspected misuse and follow the agency's investigation
    hint: Contact the relevant institution or bank independently if suspicious activity occurs, and promptly report unlawful acts or an intrusion to Lithuanian police. Follow VSSA's official incident updates for revised scope; the investigation and security work continue.
sources:
  - name: VSSA December 31 initial disclosure
    url: https://vssa.lrv.lt/lt/naujienos/del-kibernetinio-incidento-valstybes-informaciniu-istekliu-saveikumo-platformoje-viisp-3OR/
    primary: true
    says: Initial public disclosure of unauthorized access, possible fields, containment, authority notifications and impersonation risk.
  - name: VSSA January 1 investigation update
    url: https://vssa.lrv.lt/lt/naujienos/naujausia-informacija-apie-kibernetini-incidenta-valstybes-informaciniu-istekliu-saveikos-platformoje-4yR/
    primary: true
    says: Confirms theft affecting 2.9 million personal and legal-entity users, distinguishes stolen and possibly accessed fields, describes the Geological Survey connection and ongoing safeguards, and gives public guidance. Both originals were readable through public web retrieval despite direct HTTP403.
---

Lithuania's State Digital Solutions Agency (VSSA) first disclosed the VIISP intrusion on December 31. Its January 1 update confirms theft affecting **2.9 million platform users, including people and legal entities**. This is a user population, not 2.9 million individual residents or a stolen-record total. The confirmed large-scale identity-data theft warrants L4.

The agency identifies stolen names, birth dates, personal identification codes, and legal-entity names/codes. Where users supplied additional details, bank-account numbers, phone numbers and email addresses **may also have been accessed**; these are not confirmed stolen for every user.

Investigators trace access through the compromised Lithuanian Geological Survey network and its legitimate connection to VIISP. The entry flaw is not disclosed, and the actors remain unidentified. VSSA suspects automated AI tools based on speed; that is a preliminary assessment, not independent attribution.

VSSA reports blocked access, software updates, additional firewall rules and continuous monitoring, with investigation and hardening ongoing. Its initial no-extra-action advice does not remove the later warning about targeted fraud. No public CVE, fixed-version threshold, attacker indicators, final report or compensation outcome is provided.
