---
title: Bitcoin.Tax backup breach exposes account and exchange-import credentials
level: 4
date: 2026-12-29
tags: [Bitcoin.Tax, data breach, API keys, 2FA]
ecosystems: [crypto]
summary: Attackers used stolen cloud access keys to reach Bitcoin.Tax database backups. The vendor cannot identify every copied file and treats the full database as stolen, including password hashes, 2FA details and saved exchange credentials. It requires account resets and exchange disconnection; its exchange imports are read-only.
splash: Bitcoin.Tax customers whose account, transaction and saved exchange-import data were in the accessed database backups.
wipe: Change passwords, reset Bitcoin.Tax 2FA, delete connected exchange API keys and disconnect Coinbase; review accounts and payment statements.
inTheWild: yes
inTheWildNote: Vendor confirms unauthorized backup access; exactly which files were copied is unknown.
timeline:
  - date: Dec 14, 2026
    title: Cloud backup access window begins
    body: The vendor dates unauthorized access using stolen cloud keys to December 14–25, 2026; it cannot establish which backup files were copied.
  - date: Dec 29, 2026
    title: Bitcoin.Tax discloses the incident and requires credential response
    body: The Defiant dates the disclosure to December 29. The vendor notice gives six customer actions and says its investigation continues.
checklist:
  - title: Change your Bitcoin.Tax password and reused passwords
    hint: Open Bitcoin.Tax through its known website and replace the password. Change the same password anywhere you reused it, starting with email and exchange accounts. Password hashes are among the potentially exposed data; a forced sign-out does not replace these changes.
  - title: Replace the Bitcoin.Tax two-factor authentication secret
    hint: In Bitcoin.Tax, turn two-factor authentication off and set it up again to obtain a new secret. The vendor includes 2FA details in the exposed-data scope; retaining the old enrollment is not the reset it requests.
  - title: Delete the exchange API keys connected to Bitcoin.Tax
    hint: Revoke those specific keys at each issuing exchange, rather than only removing a connection in Bitcoin.Tax. Review exchange accounts for unfamiliar activity. The vendor says these import keys are read-only and can query account data; the notice does not establish that they can transfer funds.
  - title: Disconnect the Coinbase integration
    hint: Disconnect Coinbase until you need the integration again. Bitcoin.Tax says it invalidated all Coinbase access tokens, but still asks customers to disconnect. It says the connectors are read-only and have no access to funds; token invalidation is not a substitute for the other account-reset steps.
  - title: Expect scams tailored to your identity and crypto activity
    hint: Names, email addresses, any postal address and transaction records may be exposed. Treat unexpected crypto, tax or breach messages cautiously; do not give callers or senders your password or wallet private keys, and do not move funds at their request. Use the known service website for support.
  - title: Check bank and card statements
    hint: Review statements for unfamiliar charges and raise suspicious entries with the relevant provider through its known channel. The notice lists invoices and payment records, card type, last four digits and expiry date; Bitcoin.Tax says it does not store full card numbers.
sources:
  - name: Bitcoin.Tax customer security incident
    url: https://bitcoin.tax/security-incident
    primary: true
    says: Confirms December 14–25 cloud backup access, precautionary full-database scope, read-only exchange connectors, vendor containment and six customer response steps.
  - name: The Defiant
    url: https://thedefiant.io/news/hacks/bitcoin-tax-discloses-breach-of-customer-data-backups
    says: Dates the disclosure to December 29 and links the vendor notice; used for publication date, not independent verification of copied files or victim totals.
---

Bitcoin.Tax says stolen access keys let attackers reach database backups at its third-party cloud storage provider during **December 14–25, 2026**. Unauthorized backup access is confirmed by the vendor; the exact copied files are not. Treating the whole database as stolen is its precautionary response, not a reconciled exfiltration total. No customer count or confirmed financial loss is provided. L4 reflects the confirmed intrusion involving customer authentication and financial-activity records.

The notice covers email addresses, password hashes, names, 2FA details, any stored postal address, past sign-in IPs, invoice/payment records, transactions and exchange-import information. Connected Coinbase access tokens are included. Card information is limited to the card type, last four digits and expiry date; the vendor says it does not hold full card numbers. It describes exchange API keys and Coinbase connectors as **read-only**, so this report does not infer withdrawal authority or theft of customers’ funds from exposed credentials.

Bitcoin.Tax says it forced account sign-outs, introduced browser verification by email and disabled the stolen cloud keys it had identified. It is still reviewing potential flaws and investigating. These vendor actions do not complete the six customer steps above. The Defiant reports a **December 29** disclosure; no exact disclosure time or investigation-completion date is established here. Neither source supplies a CVE, a software patch version or forensic indicators for customers to hunt.
