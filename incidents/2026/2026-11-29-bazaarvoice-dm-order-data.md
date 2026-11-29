---
title: dm discloses customer order-data exposure at review supplier Bazaarvoice
level: 4
date: 2026-11-29
tags: [dm, Bazaarvoice, data breach, third party]
ecosystems: [saas]
summary: dm's German and Austrian notices say attackers accessed customer data at Bazaarvoice from October 15–22. Names, emails, order numbers and values are involved; the Austrian notice also lists surnames. dm says its own systems were not attacked. Affected-customer counts and final investigation results remain unknown.
splash: dm online customers whose data was held by Bazaarvoice; Germany, Austria and unspecified other country operations
wipe: Verify direct notices independently, watch for order-based phishing and contact your country's established dm customer service.
inTheWild: 'yes'
inTheWildNote: Affected retailer dm confirms unauthorized access at its review-service supplier.
cves: []
fixed: []
timeline:
  - date: Oct 15–22, 2026
    title: Reported unauthorized-access period at the supplier
    body: dm's later German and Austrian disclosures identify this period for access to data held at Bazaarvoice. It is not the disclosure date or evidence of continuing access today.
  - date: Nov 29, 2026
    title: dm Germany and Austria disclose exposure and customer notifications
    body: Both say the relevant privacy regulator was informed and affected customers across countries are being contacted directly by email. dm attributes prompt access blocking and ongoing specialist investigation to Bazaarvoice; complete notification or a final forensic report is not announced.
checklist:
  - title: Verify whether a notice relates to your own dm orders
    hint: Open your country's dm site independently or use established contact details from past orders. Do not authenticate a message just because it contains your name, email, order number or order value. The notices do not publish an affected-user count or say every dm shopper was exposed.
  - title: Treat unexpected password or payment requests as suspicious
    hint: dm says it never asks by email for passwords or payment data. Do not submit those details through an unexpected link; verify order or refund questions using a freshly opened official channel. The reported exclusions for passwords and payment data do not make a convincing follow-up message trustworthy.
  - title: Contact the correct national customer-service channel
    hint: The German notice lists ServiceCenter@dm.de and 0800 / 3 65 86 33. The Austrian notice lists kundenservice@dm.at. Preserve suspicious messages, sender details and relevant order references for an enquiry. No universal password reset, card replacement or software patch is prescribed in these notices.
  - title: Follow the investigation without treating containment as closure
    hint: Revisit the German and Austrian press notices and verify direct customer emails independently. dm says Bazaarvoice blocked attacker access and is investigating with cybersecurity specialists; it is requesting a full explanation and considering a criminal complaint. No current concrete misuse evidence is reported by dm, but no final all-clear, reimbursement programme or completed global notification is established.
sources:
  - name: dm Germany official November 29 disclosure
    url: https://newsroom.dm.de/pressreleases/cyberangriff-auf-grossen-internationalen-dienstleister-dm-informiert-kundinnen-und-kunden-3484428
    primary: true
    says: Full public notice read; first names, email addresses, order numbers and values for German online customers, exclusions, other-country scope, regulator and customer notifications, supplier-reported containment and German support contacts.
  - name: dm Austria official November 29 disclosure
    url: https://pr.dm.at/news-cyberangriff-auf-grossen-internationalen-dienstleister-dm-informiert-kundinnen-und-kunden?id=253112&l=deutsch&menueid=5306
    primary: true
    says: Full relevant notice read; Austrian list explicitly includes surnames as well as first names, email addresses, order numbers and values. Gives the same access period and exclusions, ongoing investigation and Austrian support contact.
---

On November 29, dm's German and Austrian operations disclosed customer-data exposure at **Bazaarvoice**, the outside provider used for product reviews. They report unauthorized access from October 15 to 22 and say dm's own systems were not attacked. L4 reflects a confirmed supplier intrusion involving customer information; no affected-person total is supplied, and the notices do not prove that every Bazaarvoice client or every dm customer was affected.

The German notice lists **first names, email addresses, order numbers and order values**. The Austrian notice additionally lists **surnames**. Both exclude passwords and payment data and say the affected records do not reveal which products were bought. Keep these country-specific lists separate rather than adding surnames to the German scope by inference. Other dm country operations are also affected, but the two notices do not provide a complete country list or their individual data categories.

dm says it has informed the relevant privacy regulator and is emailing affected customers across countries. It attributes access blocking and ongoing specialist investigation to Bazaarvoice, has demanded a full explanation and is considering a criminal complaint. These are reported response steps, not evidence of notification completion or an independent final investigation. dm reports no concrete indications of misuse at the time of its notices. Entry point, authentication prerequisites, exact affected customer count, detailed containment, attack indicators and compensation are not published in the statements read. Order details can support credible impersonation even when payment credentials are excluded.
