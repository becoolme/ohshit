---
title: "Checkin.com confirms unauthorized access to a GetID development environment"
level: 3
date: 2026-12-20
tags: [Checkin.com, GetID, identity verification, data breach]
summary: "Checkin.com contained unauthorized access to a development environment on December 17. A notice shared by Rollbit describes possible exposure of names paired with personal identification or identity document numbers and identifies one potential match to Rollbit records."
splash: "People whose identity verification details were included in affected Checkin.com or GetID development records."
wipe: "Verify any notice through the organization that requested the identity check, and ask which records and fields may have been exposed."
inTheWild: 'yes'
inTheWildNote: "Checkin.com confirms unauthorized access to a development environment."
timeline:
  - date: Dec 17, 2026
    title: "Checkin.com detects and contains unauthorized access"
    body: "The provider says it blocked the access and preserved logs that day."
  - date: Dec 20, 2026
    title: "Rollbit shares its notice and Checkin.com publishes a statement"
    body: "Checkin.com says it contacted the customers potentially affected. The Rollbit notice identifies one potential match to its records."
checklist:
  - title: "Confirm the scope through a known channel"
    hint: "Customer organizations should contact their usual Checkin.com representative for the affected fields and records, then assess applicable notification obligations. End users should contact the organization that requested the identity check through its official app or website."
  - title: "Respond to possible exposure of identity numbers"
    hint: "If notified, ask the issuer what monitoring, reporting or replacement options apply to the specific identifier. Check for unauthorized activity and verify follow-up messages independently before sharing any documents or credentials."
sources:
  - name: "Checkin.com Group security update"
    url: https://group.checkin.com/newsroom/security-update-resolved-event-in-isolated-development-environment
    says: "Confirms the access date, containment, affected environment, excluded data categories and customer notifications."
    primary: true
  - name: "Checkin.com notice to Rollbit (archived excerpts)"
    url: https://breachidents.com/incidents/rollbit-dec-2026-getid-checkin-kyc-dev-breach
    says: "Reproduces the provider's quoted notice identifying fields and one possible match to Rollbit records."
    primary: true
---

Checkin.com says unauthorized access was confined to one GetID development environment and a small number of customer organizations were notified. According to the notice [shared by Rollbit’s co-founder](https://x.com/Razer_Rollbit/status/2134698435647341048), someone accessed collections uploaded for support or development and reached records linked to a small number of other customer organizations. The provider lists names paired with personal identification numbers or valid, unexpired identity document numbers as potentially exposed in its Rollbit notice. The single possible match is specific to Rollbit and the provider could not confirm the record originated there. A provider-wide total has not been disclosed.

Checkin.com says production and sandbox were unaffected and excludes production data, email addresses, phone numbers, identity document images, other biometric data, financial data and authentication credentials. The provider reports rotating development and sandbox credentials and keys, briefly taking the sandbox offline as a precaution, reviewing production logs, and adding access restrictions and security patches, expanding monitoring and tightening development data retention controls. It says it notified supervisory authorities where required. The disclosure gives no evidence of unauthorized access to Rollbit’s systems or of lost funds.
