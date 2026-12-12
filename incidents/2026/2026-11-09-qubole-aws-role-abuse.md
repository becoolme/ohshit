---
title: Stolen Qubole-linked AWS credentials were used to enter customer accounts
summary: Wiz and Sentra traced stolen Qubole-linked credentials into customer AWS roles. Avant’s December 7 filing confirms data theft, disabled keys, removed trusts and revoked sessions. The filing lists about 38,790 Iowa residents, not a global total, and offers two years of credit monitoring; individual enrollment is due within 90 days.
splash: AWS accounts with IAM roles trusting the Qubole-linked account, including unused integrations.
wipe: Remove unused trusts, investigate CloudTrail and S3 logs, revoke affected role sessions and rotate reachable secrets.
inTheWildNote: Wiz and Sentra observed unauthorized role assumption and access to customer AWS resources.
level: 4
date: '2026-11-09'
tags:
- AWS
- IAM
- supply chain
inTheWild: 'yes'
timeline:
- date: Apr 8, 2026
  title: Avant later identifies its earliest unauthorized access
  body: Avant’s December filing identifies this as its earliest access date. Do not extend this customer-specific finding to Wiz’s October campaign or infer uninterrupted access or a common actor.
- date: Oct 8–11, 2026
  title: Wiz observes separate customer-key activity
  body: An actor used customer-owned keys believed to have been created for Qubole. Wiz has not linked this activity to the later role assumptions.
- date: Oct 14–26, 2026
  title: Attacker assumes customer integration roles
  body: Wiz observes secret harvesting, checks of stolen credentials and S3 exfiltration.
- date: Oct 27, 2026
  title: Avant identifies an alert
  body: Avant later learns it signaled access using Qubole credentials; on November 7 it identifies personal information in obtained documents.
- date: Nov 9, 2026
  title: Wiz and Sentra disclose their findings
  body: They publish role-assumption and data-access hunting guidance.
- date: Dec 7, 2026
  title: Avant discloses customer impact and containment
  body: Its Iowa AG filing identifies Qubole, about 38,790 Iowa residents, and removal of keys, roles, trusts and sessions. Notifications are to begin on/about this date, not confirmed complete. Two years of monitoring is offered; enroll within 90 days of the individual letter.
checklist:
- title: Find and restrict Qubole integration roles
  hint: Search IAM trust policies for account 805246085872, including stale integrations. Remove unused roles or the vendor principal. For active roles, coordinate with the vendor to narrow the principal, approved source network and permissions, and rotate the External ID.
- title: Hunt across observed and individually notified access windows
  hint: 'Check CloudTrail AssumeRole from 805246085872 outside AWS, AIDA3W7DIFLYOLTK63SFS, AIDAJYRRH5Y3A7AAJM2HW outside AWS, quiam-* sessions and TruffleHog validation. Wiz lists 15 indicator rows, including 57.129.54[.]120, 2001:41d0:70d[:]7800::, 45.83.220[.]211, 185.209.199[.]73 and 89.37.63[.]175. See its Indicators of Compromise tables for exact user agents and sso_agent.iso hashes. A match alone is not proof. Wiz’s campaign guidance starts October 1. For Avant or another notified customer, also investigate its own reported window: Avant identifies April 8 as its earliest access. Preserve older retained logs and document retention gaps; missing historical logs do not establish no access. Do not extend Wiz’s attribution or October observations to the earlier customer-specific activity.'
- title: Contain sessions and scope accessed data
  hint: Preserve CloudTrail, S3 data events or server access logs, and Entra ID/Okta sign-in logs. Trace the assumed sessions to Lambda, Secrets Manager, SSM and S3 reads. Revoke active role sessions, rotate all secrets the compromised role could read and investigate downstream use.
- title: 'Avant recipients: verify individual scope and support'
  hint: Use your own verified notice or 1-844-601-9587 / avantnotice@transunion.com, daily 08:00–20:00 Eastern Time. The sample letter offers 24 months of TransUnion monitoring, with enrollment within 90 days of your letter; do not calculate it from the regulator filing. Fields vary and can include identity, bank/routing and some Avant-branded card details. Affected cards had no CVVs and were reissued as a precaution. Follow trusted bureau fraud-alert/freeze guidance, monitor statements/reports for 24 months and report suspected identity theft via identitytheft.gov. Never use sample placeholders as activation links/codes.
sources:
- name: Wiz incident-response research
  says: Documents successful role assumption, secret validation, S3 exfiltration, detection and the November 11 unverified claim of responsibility.
  url: https://www.wiz.io/blog/qubole-cross-account-access-abused-in-the-wild
  primary: true
- name: Sentra incident-response research
  says: Explains detection and the scope observed in Sentra customer environments.
  url: https://sentra.io/blog/breaches/inside-the-qubole-supply-chain-attack
  primary: true
- name: Avant December 7 Iowa AG filing and individual-notice template
  url: https://www.iowaattorneygeneral.gov/media/cms/1272026_Avant_LLC_BF3BF5C5AAC99.pdf
  primary: true
  says: Company counsel identifies Qubole, customer-specific April 8 access, October 27 alert, November 7 PII finding, about 38,790 Iowa residents, field categories and precautionary card reissue, comprehensive credential/trust/session containment and 24-month support with a 90-day individual enrollment window. Read ordinary public PDF after web-reader failure; no global total established.
updated: '2026-12-12'
---

The attacker presented the expected External ID to obtain temporary credentials for roles that still trusted the Qubole-linked account. The role policies determined what was reachable. Management events can show role assumptions and bucket enumeration. S3 object reads require data events or server access logs. The research does not explain how the vendor credentials were acquired. Wiz noted a third-party report of a claim of responsibility on November 11 and has not established attribution.


**Avant is a confirmed affected customer.** Its December 7 filing with the Iowa attorney general identifies Qubole credentials as the access path and reports about **38,790 Iowa residents** being notified. This is a regional count, not the total across Avant or Qubole customers. Avant identifies April 8 as its earliest unauthorized access, an October 27 alert and a November 7 finding of personal data in obtained documents. These customer-specific dates do not establish that Wiz’s October activity lasted from April or that all observed activity has the same actor.

Avant says fields vary: names with one or more of Social Security number, birth date, telephone/address/email, internal customer ID, government ID or bank/routing details; a limited subset includes Avant-branded card information. The affected card numbers had no CVVs, and cards were reissued as a precaution. The company reports disabling compromised keys, deleting the main Qubole role, removing Qubole trusts and revoking existing sessions, alongside privileged-credential resets and additional controls. Credential rotation alone does not terminate already-issued sessions.

Customer-facing operations continued. Notifications were to begin on or about December 7; this is not proof all were delivered. The notice offers **two years of credit monitoring and identity-theft services**, with enrollment **within 90 days of the individual letter**, not the filing date. It does not supply a final campaign-wide scope, root cause for the vendor credential theft, compensation payment or confirmed remediation across every Qubole customer.
