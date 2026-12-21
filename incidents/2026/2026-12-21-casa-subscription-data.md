---
title: "Casa discloses unauthorized access to subscription records"
level: 3
date: 2026-12-21
tags: [Casa, data breach, subscriptions, phishing]
ecosystems: [bitcoin]
summary: "Casa says an unauthorized party accessed email addresses and subscription metadata for some customers on December 13. Casa says vault data and keys were outside the exposed dataset and affected customers received email notices. The customer count remains undisclosed."
splash: "Casa customers whose subscription records were accessed, especially those who receive targeted account or recovery messages."
wipe: "Open Casa through its app, verify outreach independently, and enable two-factor authentication on Casa and the associated email account."
inTheWild: 'yes'
inTheWildNote: "Casa confirms unauthorized access to a subset of subscription records."
timeline:
  - date: Dec 13, 2026
    title: "Unauthorized access to Casa subscription data"
    body: "Casa later reports that the access exposed some customers' email and subscription details."
  - date: Dec 21, 2026
    title: "Casa publishes the affected fields and customer guidance"
    body: "The company says it emailed affected customers and provides independent verification and email-change steps."
checklist:
  - title: "Verify any warning in the Casa app"
    hint: "Open the app independently and contact support there. End unsolicited calls. During a call you arranged with a Casa advisor, use the app’s Verification Codes feature and follow the official support guide. Casa says it does not ask for passwords, seed phrases or transfers to new addresses."
  - title: "Protect Casa and the associated email account"
    hint: "Enable two-factor authentication on both accounts and other financial services. If you suspect email-account takeover, use your provider’s known security settings to review recent sign-ins and check for forwarding rules or deleted security messages."
  - title: "Change your Casa email through support if needed"
    hint: "Submit a ticket from the Casa app and complete the account ownership check. Review your notice for details without following links in unexpected messages."
sources:
  - name: "Casa original incident disclosure and customer guidance"
    url: https://blog.casa.io/december-2026-data-incident/
    says: "Dates the access, lists exposed and excluded fields, and describes email changes and phishing prevention."
    primary: true
  - name: "Casa announcement, with notification status (public copy)"
    url: https://www.nitter.cf/CasaHODL/status/2135063335741882447
    says: "Casa says all affected customers were notified by email."
    primary: true
  - name: "Casa official verification-code guide"
    url: https://support.casa.io/knowledge/what-is-a-verification-code
    says: "Explains how to use the in-app feature to verify an advisor."
    primary: true
---

Casa says an unauthorized third party accessed its subscription management system on December 13. The exposed fields for a subset of accounts were email address, subscription tier, account creation date and subscription expiry. Some records also held a free-form display name from an old optional field. Casa says the data did not include legal names, physical or billing addresses, phone numbers, government IDs, keys, vault balances or transaction history.

Casa’s [announcement](https://x.com/CasaHODL/status/2135063335741882447) says it notified all affected customers by email. It has not published the affected count or the entry route. The verified exposure of subscription metadata can enable targeted phishing against a widely used self-custody service, which supports L3. The disclosure gives no evidence that this access exposed wallets or caused loss of funds.
