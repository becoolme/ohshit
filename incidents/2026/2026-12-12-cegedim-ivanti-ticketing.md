---
title: Cegedim confirms data exfiltration from an Ivanti ticketing application
level: 3
date: '2026-12-12'
tags: [Cegedim, Ivanti, data breach]
summary: Cegedim confirms a cyberattack with data exfiltration from an Ivanti ITSM application used for ticketing by some Cegedim Outsourcing clients. The company says the incident is contained and medical, payroll and insurance business software is unaffected. Its notice does not identify the stolen data, victim count or exploited flaw.
splash: Some Cegedim Outsourcing clients using the affected Ivanti ITSM ticketing application; customer-level scope is not published.
wipe: Confirm exposure through established Cegedim support, review submitted tickets and attachments, and replace any credentials confirmed exposed.
inTheWild: yes
inTheWildNote: Cegedim confirms a cyberattack involving data exfiltration.
cves: []
fixed: []
timeline:
  - date: Dec 12, 2026
    title: Cegedim confirms ticketing-application data exfiltration
    body: The company identifies an Ivanti ITSM application used by some Outsourcing clients, describes the incident as contained and says medical, payroll and insurance business software is unaffected. The post gives no attack time or victim count.
checklist:
  - title: Establish whether your organization used the affected application
    hint: Ask your existing Cegedim Outsourcing contact through a previously verified channel for the affected tenant, ticket date range and customer-specific scope. The public notice covers some clients, not every Cegedim product or customer.
  - title: Review your own ticket submissions and attachments
    hint: Inventory sensitive information your team placed in the affected ticketing system. Request a confirmed list of accessed or extracted records from the provider; do not retrieve alleged stolen data to check whether you appear in it. Publicly circulating volumes and data categories are not confirmed by this notice.
  - title: Replace credentials if exposure is established
    hint: If a ticket or attachment contained an exposed password, API token or remote-support credential, revoke or reset it at its issuer from a trusted device, update dependent systems and verify the old credential is unusable. This is conditional defensive guidance, not confirmation that credentials were stolen.
  - title: Preserve evidence and verify follow-up requests
    hint: Retain relevant ticket identifiers, notices and access logs. Verify support, payment or credential-reset requests using your established contact channel; do not send secrets in response to unsolicited messages. Ask for the final scope and remediation report before treating containment as a completed investigation.
sources:
  - name: Cegedim Group original December 12 statement
    url: https://x.com/CegedimGroup/status/2131806357020152026
    primary: true
    says: Confirms cyberattack and exfiltration in an Ivanti ITSM ticketing application used by some Cegedim Outsourcing clients; says the incident is contained and medical, payroll and insurance business software is unaffected. No quantities, attack method or patch threshold are stated.
---

Cegedim's December 12 statement confirms **data exfiltration from an Ivanti ITSM ticketing application used by some Cegedim Outsourcing clients**. It describes the application as supplied by an external provider. This is a confirmed customer-support-system incident; it does not establish that Ivanti's own corporate infrastructure was breached.

The company says the incident is contained and that medical, payroll and insurance business software is unaffected. Those are the company's scope and containment statements, not a published independent forensic conclusion. The short notice does not identify which clients or records were affected, the intrusion dates, the attack method, a CVE, a fixed version or a completed notification and recovery plan. No specific Ivanti vulnerability is assigned to this incident here.

External reports circulate attacker-attributed volumes and sensitive-data claims. The original statement does not substantiate those quantities or categories, so they are not presented as confirmed losses or victim totals. The confirmed breach of a support service used by multiple organizations warrants attention, while the undisclosed scale does not justify assuming a mass medical-data leak.

For customers, the immediate task is to establish their own exposure with the provider and review what their teams put into support tickets. The conditional credential and phishing precautions above are defensive recommendations; the notice does not say every client needs a password reset or that all ticket attachments were stolen.
