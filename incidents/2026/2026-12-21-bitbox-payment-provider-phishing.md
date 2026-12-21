---
title: "BitBox warns of targeted phishing and investigates a fiat payment provider"
level: 3
date: 2026-12-21
tags: [BitBox, phishing, payment provider, hardware wallet]
ecosystems: [bitcoin]
summary: "BitBox customers reported phishing targeting addresses used exclusively for BitBox orders. BitBox observed senders using email addresses and payment dates and is investigating a common fiat payment provider. The provider has yet to confirm a breach."
splash: "BitBox shop customers who paid through the unnamed fiat processor, especially those receiving unexpected order or wallet messages."
wipe: "Verify messages through BitBox support. If you shared recovery words or a wallet backup, secure remaining funds from a trusted device."
inTheWild: 'yes'
inTheWildNote: "BitBox confirms targeted phishing. The suspected data breach is still under review."
timeline:
  - date: Late Nov 2026
    title: "Customers start reporting a new phishing wave"
    body: "Some reports involve addresses used only for BitBox orders and never subscribed to its newsletter."
  - date: Dec 21, 2026
    title: "BitBox publishes its findings and customer guidance"
    body: "The reports point to a common fiat payment provider. BitBox is awaiting that provider's findings."
checklist:
  - title: "Verify requests independently"
    hint: "Leave unexpected messages unanswered and avoid links and attachments. Type contact.bitbox.swiss yourself to reach support. If you only received the email, delete or report it. A wallet reset or funds transfer is unnecessary in that case."
  - title: "Act urgently if you shared recovery words or a backup"
    hint: "Treat all accounts in that wallet as compromised. If you can access remaining funds, use a trusted device and follow BitBox's official guide to move them into a new wallet with fresh recovery words. If you cannot access the wallet, contact BitBox support. Verify access and backups before resetting any device, and never share recovery words with support."
  - title: "Close suspicious pages and disconnect the wallet"
    hint: "If you only opened a link, close the page and leave any download unopened. If you connected your BitBox to a suspicious site or app, unplug it. Follow the relevant guidance if you also shared information, ran software or approved a request."
  - title: "Respond according to what you did"
    hint: "If you ran software or allowed remote access, disconnect the affected computer from the network and unplug your wallet. Use another trusted device and have the affected computer checked before reconnecting it. If you shared login details, use the provider’s official settings to change the password if exposed, revoke sessions and enable two-step verification. If you approved a transaction or sent funds, stop approvals and contact the relevant provider promptly."
sources:
  - name: "BitBox notification about the phishing campaign"
    url: https://blog.bitbox.swiss/en/investigating-a-potential-data-breach-with-our-payment-provider/
    says: "Details observed targeting, the data used in the campaign, the suspected provider and limits of the investigation."
    primary: true
  - name: "BitBox guide for responding to phishing"
    url: https://support.bitbox.swiss/en_US/phishing-scams/respond-to-phishing
    says: "Explains the response for wallet backup exposure, transaction approvals, suspicious software and credential disclosure."
    primary: true
  - name: "BitBox disclosure of the September Brevo incident"
    url: https://blog.bitbox.swiss/en/email-address-exposure-at-newsletter-provider-brevo/
    says: "Documents a separate newsletter-provider breach that exposed subscriber emails and excluded order data."
    primary: true
---

BitBox says the new phishing reports point to one unnamed fiat payment processor. The evidence shows senders used email addresses and payment dates. If there was a leak at the processor, BitBox says the potentially involved fields include order dates and payment methods, as well as phone numbers or billing addresses submitted to the processor directly or via the payment method. The possible payment-method field identifies the type of payment, such as card, and excludes card details. BitBox says the processor has yet to confirm any exposure. BitBox says it directly provides only email addresses as personal information, and that other fields depend on the payment method. BitBox found no evidence of unauthorized access to its shop, credentials or internal systems, or of exposure of shipping addresses entered in its shop. The reports suggest unpaid orders and orders paid in cryptocurrency were likely unaffected.

BitBox has not published a victim count or confirmed any wallet losses in this disclosure. It previously reported a separate September breach at newsletter provider Brevo that exposed subscribed email addresses and excluded shop orders. The December disclosure concerns a distinct phishing wave involving addresses reserved for orders.
