---
title: Paper Boat Apps confirms credential-based cloud intrusion; customer-data scope remains under investigation
level: 3
date: '2026-12-11'
tags: [Paper Boat Apps, Nazara, cloud, credential exposure]
summary: Nazara says an outsider used exposed credentials to access Paper Boat Apps cloud systems. Contact, account, transaction and limited card information may have been accessed; a small number of cases may involve bank and identity-document information. The company reports containment and no service disruption; forensics continue.
splash: Certain Paper Boat Apps customers and business contacts; affected systems, individual fields and population are not identified.
wipe: Verify your scope through established Paper Boat contacts; ask which credentials or records need action and independently check suspicious activity.
inTheWild: 'yes'
inTheWildNote: Nazara confirms unauthorized cloud access using exposed credentials.
cves: []
fixed: []
timeline:
  - date: Dec 11, 2026
    title: Nazara discloses intrusion and provisional information impact
    body: The filing says the incident is contained, services were not disrupted and CERT-In, the UK ICO and Ireland's DPC were notified. EY supports ongoing forensics. The intrusion, discovery and containment dates are not separately supplied.
checklist:
  - title: Establish whether your records or environment are involved
    hint: Use your existing Paper Boat Apps service or business contact and compare any individual message with Nazara's original exchange filing. Ask which customer, cloud system and fields are involved. The public filing identifies neither a population nor a specific app; it does not establish that every customer, contact or child was affected.
  - title: Base credential changes on your actual exposure
    hint: Administrators should ask which exposed credentials enabled access and whether any credentials belonging to their organization require revocation or replacement. For your own credentials identified as exposed, use the issuing service's trusted controls to invalidate old access, replace it and check relevant sign-in or API activity. These are defensive follow-up steps; the filing gives no customer-wide reset procedure, credential type, software fix or technical indicators. Reported containment does not document every credential's revocation.
  - title: Independently verify financial or identity-related messages
    hint: As a precaution for potentially affected contact, account or transaction records, review relevant account activity and verify unexpected messages through the organization's usual channel. Do not follow unsolicited refund or identity-verification links or disclose passwords, one-time codes or card details. If you see an unfamiliar financial transaction, contact the account provider through its established channel. The filing does not confirm fraud, a loss total or identical bank/card exposure for all customers.
sources:
  - name: Nazara December 11 original exchange disclosure
    url: https://nsearchives.nseindia.com/corporate/NAZARA_11122026235021_Reg30SEIntimation.pdf
    primary: true
    says: Confirms exposed-credential access to subsidiary cloud systems, potential customer/contact information access, limited card information without full card numbers, bank/identity information in a small number of cases, containment without service disruption, three authority notifications and EY-supported ongoing forensics.
---

Nazara Technologies disclosed on December 11 that a third party used **exposed credentials to access certain cloud systems of its subsidiary, Paper Boat Apps Private Limited**. The intrusion is confirmed; access to particular customer information remains provisional. This merits L3 for a confirmed cloud compromise with potentially sensitive financial and identity records, while the available evidence does not establish a mass leak or broad service compromise.

The information potentially accessed mainly comprises contact, account and transaction information, including **limited payment-card information without full card numbers**. In a small number of cases it may also include bank-account and identity-document information. Nazara says these findings remain subject to ongoing forensic confirmation. It gives no affected-person count, field-by-field individual scope or confirmed loss total. The filing does not identify a particular application or say that children's records, passwords or security codes were accessed or excluded; do not infer those details from the company's product portfolio.

Nazara reports that the incident has been contained and services were not disrupted. Paper Boat Apps has notified **CERT-In, the UK Information Commissioner's Office and Ireland's Data Protection Commission**, and Ernst & Young supports the forensic investigation. These are company-reported response steps, not a completed investigation or independent clearance. The filing supplies no incident/discovery dates, entry vulnerability, public IoCs, fixed software version or universal customer reset instructions.

Affected customers and business contacts should obtain their specific scope through established contacts. Credential review and independent verification of suspicious messages are defensive precautions; the disclosure does not confirm that every customer's credentials were stolen, that every potentially involved field was copied or that financial fraud occurred. Final scope and any further remediation remain under investigation.
