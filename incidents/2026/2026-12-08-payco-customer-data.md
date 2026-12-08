---
title: PAYCO confirms personal-data leak affecting millions of individual and merchant members
level: 4
date: '2026-12-08'
tags:
- PAYCO
- NHN
- data breach
- identity data
summary: PAYCO confirms leaked data for about 5.7M individual members and 360,000 merchant members. Some identity and financial fields were encrypted; the company says decryption keys were not leaked. Login credentials, payment passwords and card data are excluded by current findings. Notices begin December 8; verify exposure through the official site.
splash: PAYCO individual and merchant members whose records were exposed; fields differ by person, including extra sensitive data for some.
wipe: Check your record through PAYCO’s known site, reject incident SMS links and credential requests, and report suspicious activity to its dedicated centre.
inTheWild: 'yes'
inTheWildNote: PAYCO confirms unauthorised infrastructure access and customer-data exfiltration.
cves: []
fixed: []
timeline:
- date: Nov 29, 2026
  title: Attack on infrastructure service reportedly begins
  body: PAYCO later says attackers exploited a software vulnerability, obtained administrative privileges and installed malware in a server-management area. The notice’s clock times lack a stated timezone, so this timeline uses dates only.
- date: Dec 5, 2026
  title: Customer information is exfiltrated
  body: PAYCO dates the external leakage of information stored on its servers to December 5; it does not publish a CVE, affected software version or campaign indicators.
- date: Dec 6, 2026
  title: PAYCO discovers the breach
  body: The company says it began investigation and emergency response after discovering the incident. Provider containment and PAYCO authentication hardening are reported without individual completion timestamps.
- date: Dec 8, 2026
  title: Company publishes scope and begins individual notices
  body: The notice identifies about 5.7M individual and 360,000 merchant members, per-field encryption and exclusions, an exposure-query service and dedicated support. Sequential SMS notices start that day; notification and compensation are not reported complete.
checklist:
- title: Check your own record through a known PAYCO route
  hint: Open www.payco.com yourself and follow its breach notice or use the known app; the official detail page links to a login-protected personal exposure query. Do not send credentials to an unsolicited contact. Fields differ by customer, so the general table does not prove that all fields were exposed for you. Notices are being sent sequentially from December 8, not confirmed complete.
- title: Reject links and credential requests in incident messages
  hint: PAYCO says its incident notification SMS contains no internet address, and it does not ask for passwords, verification codes or account information by phone or SMS. Do not follow an unexpected URL or install an app at a caller’s request. Stop the interaction and independently contact 1599-6361 or privacy@payco.com, using the original notice to verify those details.
- title: Keep encryption and excluded fields separate from safety assumptions
  hint: The table lists unencrypted birth date, sex, nationality and CI (linkage information); encrypted name, address, mobile number and bank account number. For applicable customers, extra unencrypted fields include workplace/company, department, position, workplace address/phone, source of funds and transaction purpose; extra encrypted fields include resident-registration number and ID-copy image. PAYCO says the corresponding decryption keys were not leaked, and login ID/password, payment password and card data were not exposed according to current findings. These are company findings, not proof that every leaked field was encrypted or cannot be misused.
- title: Report suspected misuse and preserve the evidence
  hint: If you see payments, top-ups or transfers you did not make, promptly tell the dedicated centre at 1599-6361 / privacy@payco.com and preserve transaction/message records. The centre receives exposure inquiries, impersonation reports and suspected-damage/support claims. Korea’s privacy reporting line 118 is also listed. PAYCO says it will verify submitted cases and provide individual guidance; detailed support/compensation plans remain in preparation, not guaranteed completed payments.
sources:
- name: PAYCO original December 8 detailed breach notice
  url: https://oc.payco.com/payco/hc/notice/5631/
  primary: true
  says: Company notice confirms member categories, intrusion/exfiltration/discovery dates, exclusions, containment and notification steps, phishing safeguards and support. The linked image table, read visually, distinguishes encrypted and unencrypted fields.
- name: PAYCO public breach popup
  url: https://www.payco.com/noti/personal-info-leakage.nhn
  primary: true
  says: Public first-party popup confirms December 6 discovery, customer-specific fields, impersonation warning, dedicated phone/email and link to the complete notice. Same company origin.
- name: PAYCO original personal-data field table
  url: https://payco-private.oc.nhncloud.com/api/v2/attachments/editor/k2xrf5c5d125bfe14f4e8becbd243d3dfe05842f
  primary: true
  says: Publicly linked table labels common and applicable-customer fields separately, and distinguishes encrypted identity/contact/account fields from unencrypted demographic/employment/transaction-profile fields.
---

PAYCO’s December 8 notice confirms that customer data was exfiltrated following unauthorised access to infrastructure it uses. The company identifies **about 5.7 million individual members and 360,000 merchant members**. Keep those categories separate: the notice does not establish a deduplicated total of unique people. The confirmed scale supports L4; it does not establish theft of payment balances.

PAYCO says the infrastructure attack began on November 29: a software vulnerability enabled administrative access and malware installation in a server-management area. It dates exfiltration from its servers to December 5 and discovery to December 6. The notice’s clock times have no stated timezone, so this timeline uses dates only. No CVE, affected software release or attack indicators are disclosed.

The original field table separates unencrypted demographic/CI data from encrypted name, address, mobile and bank-account data. Applicable-customer extras include employment and transaction-profile data, with resident-registration numbers and ID-copy images in the encrypted category. **Fields differ by person.** PAYCO says decryption keys were not leaked and current findings exclude login credentials, payment passwords and card data. Encryption is not a reason to disregard the unencrypted fields or impersonation risk.

The company reports provider-side blocking, isolation, malware removal, revocation of affected privileges, credential replacement and vulnerability remediation, plus its own access hardening and regulator reports. Those response claims do not establish final forensic closure. Individual SMS notifications start December 8; PAYCO says those messages contain **no URL**. Use the known site’s exposure query and dedicated support to check your own record. Assistance and compensation procedures are still being prepared; neither final eligibility nor completed payments is established.
