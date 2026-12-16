---
title: Bazaarvoice confirms customer-data theft after dm discloses order-data exposure
level: 4
date: 2026-11-29
updated: 2026-12-16
tags: [dm, Bazaarvoice, data breach, third party]
ecosystems: [saas]
summary: Bazaarvoice confirmed data was copied from one AWS environment using a compromised third-party integration. It says an attacker posted data claimed to come from the breach. The affected fields vary by retailer. dm reported contact and order details. Designer Appliances also lists products purchased.
splash: Shoppers whose data was held in the affected Bazaarvoice environment, including some dm and Designer Appliances customers.
wipe: Verify notices with your retailer and watch for order-based phishing. Merchant teams can obtain their own exposure details from Bazaarvoice.
inTheWild: 'yes'
inTheWildNote: Bazaarvoice confirms that an unauthorized party copied data from its environment.
cves: []
fixed: []
timeline:
  - date: Oct 15–22, 2026
    title: Reported unauthorized-access period at the supplier
    body: dm's later German and Austrian disclosures identify this period for access to data held at Bazaarvoice. It is not the disclosure date or evidence of continuing access today.
  - date: Nov 24, 2026
    title: Bazaarvoice closes the compromised integration access
    body: The provider says it discovered the activity on November 24 and immediately closed the access path. It alerted all active clients November 25 and sent notices to clients identified as affected November 27.
  - date: Nov 29, 2026
    title: dm Germany and Austria disclose exposure and customer notifications
    body: Both say the relevant privacy regulator was informed and affected customers across countries are being contacted directly by email. dm attributes prompt access blocking and ongoing specialist investigation to Bazaarvoice; complete notification or a final forensic report is not announced.
  - date: Dec 12, 2026
    title: Bazaarvoice confirms data copying and reports an alleged data release
    body: The supplier confirms data was copied from one AWS environment. Its notice says the attacker posted data claimed to be from the incident late December 9 US Central Time. Bazaarvoice says it alerted previously identified affected clients within 15 minutes of the posting.
  - date: Dec 15, 2026
    title: Designer Appliances publishes its customer data scope
    body: The retailer lists first names, emails, city and state, IP addresses and purchased-product details. It says it emailed affected customers.
checklist:
  - title: Verify whether a notice relates to your own dm orders
    hint: Open your country's dm site independently or use established contact details from past orders. Do not authenticate a message just because it contains your name, email, order number or order value. The notices do not publish an affected-user count or say every dm shopper was exposed.
  - title: Treat unexpected password or payment requests as suspicious
    hint: dm says it never asks by email for passwords or payment data. Do not submit those details through an unexpected link; verify order or refund questions using a freshly opened official channel. The reported exclusions for passwords and payment data do not make a convincing follow-up message trustworthy.
  - title: Contact the correct national customer-service channel
    hint: The German notice lists ServiceCenter@dm.de and 0800 / 3 65 86 33. The Austrian notice lists kundenservice@dm.at. Preserve suspicious messages, sender details and relevant order references for an enquiry. No universal password reset, card replacement or software patch is prescribed in these notices.
  - title: Confirm the scope for your store or customer account
    hint: Active affected merchants can retrieve their own incident material in the Bazaarvoice Portal. Former clients can contact Bazaarvoice Support and reference the November 24 incident. Shoppers should ask the retailer they ordered from. Designer Appliances lists BSR Group on 1300 423 882 or privacy@bsrgroup.com.au. Designer Appliances also directs shoppers who need identity support to IDCARE at 1800 595 160. Keep retailer-specific field lists separate when assessing who needs notice.
sources:
  - name: dm Germany official November 29 disclosure
    url: https://newsroom.dm.de/pressreleases/cyberangriff-auf-grossen-internationalen-dienstleister-dm-informiert-kundinnen-und-kunden-3484428
    primary: true
    says: Full public notice read; first names, email addresses, order numbers and values for German online customers, exclusions, other-country scope, regulator and customer notifications, supplier-reported containment and German support contacts.
  - name: dm Austria official November 29 disclosure
    url: https://pr.dm.at/news-cyberangriff-auf-grossen-internationalen-dienstleister-dm-informiert-kundinnen-und-kunden?id=253112&l=deutsch&menueid=5306
    primary: true
    says: Full relevant notice read; Austrian list explicitly includes surnames as well as first names, email addresses, order numbers and values. Gives the same access period and exclusions, ongoing investigation and Austrian support contact.
  - name: Bazaarvoice December 12 security notice
    url: https://www.bazaarvoice.com/press/cybersecurity-incident-nov-2026
    primary: true
    says: Confirms data copying from one AWS environment, timing, the third-party integration and containment, and reports the attacker’s claim about material posted online.
  - name: Designer Appliances December 15 customer notice
    url: https://www.designerappliances.com.au/pages/data-breach-information
    primary: true
    says: Gives the retailer’s affected fields, including purchased-product details, and its notification and support guidance.
---

On November 29, dm's German and Austrian operations disclosed customer-data exposure at **Bazaarvoice**, the outside provider used for product reviews. They report unauthorized access from October 15 to 22 and say dm's own systems were not attacked. L4 reflects a confirmed supplier intrusion involving customer information; no affected-person total is supplied, and the notices do not prove that every Bazaarvoice client or every dm customer was affected.

The German notice lists **first names, email addresses, order numbers and order values**. The Austrian notice additionally lists **surnames**. Both exclude passwords and payment data and say the affected records do not reveal which products were bought. Keep these country-specific lists separate rather than adding surnames to the German scope by inference. Other dm country operations are also affected, but the two notices do not provide a complete country list or their individual data categories.

dm says it has informed the relevant privacy regulator and is emailing affected customers across countries. It attributes access blocking and ongoing specialist investigation to Bazaarvoice, has demanded a full explanation and is considering a criminal complaint. These are reported response steps, not evidence of notification completion or an independent final investigation. dm reports no concrete indications of misuse at the time of its notices. The original dm notices did not identify the entry route or publish a customer count. Order details can support credible impersonation even when payment credentials are excluded.

Bazaarvoice’s December 12 notice confirms the same October 15–22 access window and says an unauthorized party copied data from one AWS environment using a compromised third-party integration. Bazaarvoice says it closed that access on November 24 and found no evidence of access continuing or spreading to another environment. It says most of its clients were unaffected and excludes passwords, government IDs and payment data. The notice says an attacker published material claimed to come from this environment late December 9 US Central Time. The notice does not establish the authenticity or retailer coverage of the posted data.

Designer Appliances’ December 15 notice identifies **first names, email addresses, city and state, IP addresses and purchased-product details** in its affected records. Its list includes product information that dm’s notices exclude for dm customers. The retailer says it notified affected customers by email. The retailer excludes home addresses, passwords and banking or card information from its affected data. It provides a customer contact and lists IDCARE for identity-support enquiries. No overall affected-person count or compensation programme is stated.
