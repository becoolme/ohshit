---
title: webgo confirms customer and contract-system intrusion and resets service PINs
level: 4
date: '2026-12-04'
updated: '2026-12-06'
tags: [webgo, data breach, hosting, credentials]
ecosystems: []
summary: >-
  webgo confirms unauthorized access to customer and contract records, potentially including bank details, service PINs and domain transfer codes. It blocked access, closed the flaw, reset PINs and disabled affected transfer codes. Customers should reset portal passwords, enable 2FA and rotate any passwords stored in contract comments.
splash: webgo customers whose details were stored in its customer and contract-management system; individual exposure varies.
wipe: Reset the portal password, enable 2FA, rotate passwords stored in contract comments and verify invoices and domain changes through the portal.
inTheWild: 'yes'
inTheWildNote: webgo confirms attackers accessed personal data through an exploited vulnerability.
cves: []
fixed: []
timeline:
- date: Dec 3, 2026
  title: Attackers access customer and contract-management system
  body: webgo later dates the unauthorized access to December 3; this is not the disclosure date.
- date: Dec 4, 2026
  title: webgo discovers and publicly discloses personal-data access
  body: The company reports blocking access, closing the exploited flaw, resetting service PINs and disabling affected domain transfer codes. Some portal passwords were disabled as a precaution. Exact data outflow remains under investigation.
- date: Dec 5, 2026, 15:12 UTC
  title: Company clarifies hosting scope and contract-comment password action
  body: The update is explicitly dated 16:12 MEZ. webgo reports no further related attempts or unusual activity by its stated December 5 observation cutoff, and no evidence of hosting-infrastructure, website, CMS or hosting-backup access. It urges immediate rotation of passwords stored in contract comments and publishes portal-message and 2FA instructions.
checklist:
- title: Rotate every password you stored in contract comments
  hint: Check contract comments for your hosting packages in the customer portal. Change any password entered there at the actual service it protects, and change it at every other service where it was reused. Resetting only the webgo portal password does not rotate those separate credentials.
- title: Reset your portal password through the known login address
  hint: Type login.webgo.de into the browser. If already signed in, sign out first, then choose “Passwort vergessen” and follow the reset instructions. Use a unique password. webgo disabled passwords for some accounts and recommends a precautionary change for the others; check your individual notice for the additional restriction.
- title: Enable and verify portal 2FA
  hint: In “Mein Profil” → “Sicherheit”, enable two-factor authentication, accept the sign-out prompt and sign in again. Scan the displayed QR code with an authenticator app, or enter the displayed setup key manually, then submit its current six-digit code and a recognizable device name. Confirm the switch is active and expect a code prompt on the next login. If already enabled, retain it; contact support if the device is lost or replaced. Never send passwords or one-time codes by email.
- title: Check invoices, bank debits and domain changes independently
  hint: Open invoices and unusual payment demands directly in the portal, even if an email contains your real name or order data. Contact your bank about an unrecognized debit. Report an unsolicited domain transfer code or unknown account change to webgo support; affected transfer codes were disabled and service PINs reset, but this is not proof that every customer record was unaffected.
- title: Compare messages with the portal copy and request your scope
  hint: Use the portal's notification/mail icon and “An Sie gesendete E-Mails” to compare important invoice, contract, password and security messages. Do not open unexpected links or attachments or enter credentials through email links. Forward suspicious messages to support@webgo.de. Ask the privacy team about your individual data through an official webgo contact; one request is sufficient and existing requests need not be resent to another mailbox. Track the pending data-outflow investigation rather than treating an operational website as final clearance.
sources:
- name: webgo original incident statement, December 5 update and full FAQ
  url: https://webgo.de/blog/cyberangriff-auf-webgo
  primary: true
  says: December 4 disclosure; December 3 access, possible personal/bank/order/domain fields, service-PIN reset, transfer-code invalidation, selected portal-password disabling, closed flaw, authorities notified, hosting exclusions, ongoing scope work and urgent contract-comment password rotation.
- name: webgo original portal-message verification and complete 2FA guide
  url: https://webgo.de/blog/wie-ihr-echte-webgo-mails-erkennt-und-2fa-aktiviert
  primary: true
  says: December 5 guidance recommends password changes for other accounts as well, verifies important email through portal copies, documents all authenticator-enrollment steps and directs lost-device users to support. Same company origin as the incident notice.
---

webgo publicly disclosed on December 4 that attackers accessed its customer and contract-management system on December 3. The company confirms access to personal records through a vulnerability it says it has since closed. Confirmed exploitation of the provider's customer-management system supports L4; the notice does not quantify the affected population or name a CVE, component or fixed software version.

Depending on the records stored, possible fields include names, addresses, email addresses, phone numbers, some birth dates, company information, VAT IDs, bank details, usernames, service PINs, order/invoice/payment-reminder data, ordering IP addresses, domain information and individual transfer codes. This is a potential-field list, not proof that every field was taken for every customer. webgo says much of its investigation is complete, while the exact extent of data outflow remains under investigation.

webgo reports securing the affected systems, blocking access, closing the flaw, resetting service PINs, disabling affected domain transfer codes and precautionarily disabling some portal passwords. It reported to Hamburg's privacy authority and police and is working with authorities including BSI. Its December 5 update reports no further related attempts or unusual activity by the stated observation cutoff and external specialists helping validate safeguards. Those statements do not establish a completed forensic investigation or compensation.

The company currently reports **no evidence of unauthorized access to hosting infrastructure, hosted website content, CMS installations or hosting backups**, and says website and mailbox availability was not affected. These are current investigation findings, separate from the confirmed customer/contract-record access.

The urgent additional instruction is to change **passwords stored in contract comments at the services they protect**, including reused copies elsewhere. Portal password recovery and 2FA are separate steps. The company's dedicated guide recommends a precautionary password change for accounts whose passwords were not disabled, too. Follow the complete authenticator setup and verify messages through the portal; do not assume that a personalized invoice or an existing 2FA setting makes a suspicious message trustworthy.
