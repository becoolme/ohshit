---
title: Zoho confirms customer-interaction records copied through compromised employee accounts
level: 3
date: 2026-12-30
updated: 2026-12-31
tags: [Zoho, social engineering, customer records, payment fraud]
ecosystems: []
summary: Zoho confirms that social engineering compromised two employee accounts and enabled copying of its customer-interaction records. Contact, subscription and billing details may be involved. Zoho excludes customer application data, login credentials and card or bank account numbers; affected counts remain unpublished.
splash: Zoho customers whose contact, subscription, billing or sales/support interaction records were held in the affected internal system.
wipe: Warn finance and account administrators; reject alternate-payment requests and verify suspicious messages through Zoho’s published incident contacts.
inTheWild: 'yes'
inTheWildNote: Zoho confirms stolen employee credentials were used to copy its customer records.
cves: []
fixed: []
timeline:
  - date: Dec 30, 2026
    title: Zoho publishes the security notice
    body: The initial notice confirms two employee accounts were compromised through social engineering and one was used to copy internal customer records. Zoho says that access was shut off and direct notification is underway.
  - date: Dec 31, 2026
    title: Updated notice clarifies scope and incident contacts
    body: Zoho identifies two US-based customer-facing employees, excludes customer-owned application data and credentials, and says US law enforcement has been notified. Investigation and individual notification continue; no affected-customer total or attack date is supplied.
checklist:
  - title: Alert finance and Zoho account administrators
    hint: Share the official security notice with both teams. Treat invoice amounts, renewal dates, subscription details and previous sales/support interactions as insufficient proof of a sender’s identity. Zoho warns that these details can support impersonation of Zoho, suppliers or colleagues.
  - title: Reject unexpected changes to payment instructions
    hint: Ignore messages or calls asking for a different bank account or alternate payment method. Independently contact Zoho through the incident channel before acting on an unusual request; do not use contact details supplied by the suspicious sender. Zoho says it will not request payment to personal accounts, by gift card or in cryptocurrency.
  - title: Protect login approvals and recovery codes
    hint: Do not disclose passwords, one-time codes or backup codes by phone or email, or approve a sign-in you did not initiate. Zoho says customer passwords and tokens were not exposed in this incident; that exclusion does not authenticate a message using genuine customer details.
  - title: Verify your notice through the published incident contacts
    hint: Independently open https://www.zoho.com/blog/general/security-notice.html. Use breach-notification@zohocorp.com or call the US incident line +1 833 388 2005; it only receives calls, so an incoming call displaying that number is not from Zoho. Other regions should use the regional numbers linked at https://www.zoho.com/contactus.html. Ask about your individual scope and follow later investigation updates; notification is ongoing, not confirmed complete.
sources:
  - name: Zoho security notice, updated December 31
    url: https://www.zoho.com/blog/general/security-notice.html
    primary: true
    says: Confirms copying through socially engineered employee accounts, lists possible fields and exclusions, identifies US employee roles, law-enforcement notification, ongoing investigation and anti-impersonation/contact guidance. ManageEngine and other Zoho Corp. brands are excluded because they use separate systems.
  - name: Zoho-hosted December 30 notice copy
    url: https://cdn.zoho.com/blog/general/security-notice.html
    primary: true
    says: Earlier vendor copy dates publication to December 30 and says one of two compromised accounts copied internal customer records before access was shut off. Same company origin, not independent corroboration.
---

Zoho disclosed the incident on **December 30**, before December 31 news coverage. Two employees were tricked into surrendering work credentials; the updated notice identifies US-based customer-facing roles. The attacker copied Zoho’s own customer-interaction records. This is a confirmed intrusion at a mainstream SaaS provider, rated L3 while the affected-customer count and copied-record volume remain unknown.

Possible fields include names, job titles, email addresses, phone numbers, company names and addresses; subscription, renewal, invoice, payment and contract details; and sales/support interactions. The list does not establish identical exposure for every customer. The employees’ location does not establish a US-only affected-customer population.

Zoho explicitly excludes **customer-owned data stored in its applications, customer password hashes and tokens, card numbers and bank account numbers**. Billing and payment records remain in the possible exposure list despite the account-number exclusions. It also excludes ManageEngine and other Zoho Corp. brands because they use separate systems.

Zoho says it secured the employee accounts, shut off the access and notified US law enforcement. A December 31 reply on its notice also reports revoking employee sessions, without giving a revocation time or session count. It continues investigating and notifying customers directly; no attack window, affected total or final investigation outcome is published. The immediate customer guidance focuses on impersonation and payment diversion, especially requests that cite real invoices or renewal dates.
