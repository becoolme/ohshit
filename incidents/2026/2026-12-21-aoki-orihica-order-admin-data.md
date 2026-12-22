---
title: AOKI confirms store order and administrative data exposure in AOKI and ORIHICA systems
level: 4
date: '2026-12-21'
tags: [AOKI, ORIHICA, retail, data breach]
summary: AOKI confirmed two incidents in the system supporting AOKI and ORIHICA shops. One exposed in-store delivery order data. The other exposed administrative records for some employees and business partners. The retailer has begun notifying those affected.
splash: Customers and recipients on certain store-assisted delivery orders, plus some AOKI and partner employees.
wipe: Verify notifications through AOKI’s dedicated support. Treat unexpected order or account messages as possible impersonation.
inTheWild: 'yes'
inTheWildNote: AOKI confirms unauthorized access and retrieval in both newly disclosed incidents.
timeline:
- date: 'Dec 5–7, 2026'
  title: Store accounts used to obtain order data
  body: The parent company dates the logins to December 5–7. The customer notice gives December 5–6.
- date: 'Dec 6–7, 2026'
  title: Administrative data accessed separately
  body: AOKI confirms unauthorized access to administrative account and activity data in the same shop system.
- date: 'Dec 9, 2026'
  title: AOKI receives both reports from its service provider
- date: 'Dec 21, 2026'
  title: AOKI discloses the two incidents with individual notification under way
  body: The retailer says it reported both to Japan’s Personal Information Protection Commission and was contacting people individually.
checklist:
- title: Check whether your order or role is affected
  hint: If you used either brand’s in-store delivery ordering service, use the published order incident line in Japan at 0800-123-5620 on weekdays 10:00–17:00, excluding holidays and the year-end period. Employees and partners can verify the administrative incident through their organization or the official AOKI (https://support.aoki-style.com/contact?company=aoki) and ORIHICA (https://support.aoki-style.com/contact?company=orihica) contact forms.
- title: Verify unexpected delivery and account messages independently
  hint: Use the store or support address you already know. Avoid opening unexpected links and attachments or sharing login details, even when a message contains a real delivery address or order amount. AOKI excludes customer login passwords from the order exposure and offers optional password changes via My Page.
- title: Verify containment within the affected organizations
  hint: Confirm store-account resets and review relevant login and administrative activity with the operator. Verify removal of unauthorized accounts and rotation of administrative and internal credentials through your established incident contact. Treat MFA and stronger login monitoring as planned measures until you verify completion.
sources:
- name: AOKI Holdings December 21 original disclosure
  url: https://ir.aoki-hd.co.jp/ja/news/news/auto_20261217598739/pdfFile.pdf
  primary: true
  says: Identifies the two additional incidents, affected populations, containment, reporting and notifications. The earlier December 2 incident had no newly disclosed findings.
- name: AOKI December 21 customer order notice
  url: https://aoki-co-kffp.movabletype.biz/news/assets/AOKI20261221_2.pdf
  primary: true
  says: Gives order fields, customer password and card exclusions, dedicated support and a shorter login window than the parent’s notice.
- name: AOKI December 21 administrative incident notice
  url: https://aoki-co-kffp.movabletype.biz/news/assets/AOKI20261221_3.pdf
  primary: true
  says: Describes staff and partner data, account-password exclusion, response and official support forms.
---

AOKI’s December 21 disclosure covers two newly identified incidents in the system used by its AOKI and ORIHICA shops. A separate December 2 subcontractor incident remains under investigation and the parent company gave no new findings about it.

The **store-account incident** exposed order and delivery records submitted through the brands’ physical stores, including names, contact and delivery details, product names, quantities and amounts. The same system supports the online shops, but this incident’s scope excludes information customers supplied when registering online or ordering directly online. The retailer excludes customer login passwords and card data. AOKI attributes the incident to weaknesses in login controls and compromised store account credentials. It blocked communications, changed all store-account passwords and plans MFA and stronger login monitoring.

The **administrative incident** involved a weakness in access isolation that exposed internal administrative data. AOKI lists names, emails and account management details such as account or login identifiers, roles, last login times and activity records for some employees and business partners. It excludes customer data and account passwords from this incident. The retailer restricted access, took the websites offline temporarily, preserved relevant logs and resumed operation after emergency steps. Removal of unauthorized accounts and rotation of administrative and internal credentials were described as follow-up measures.

The notices provide no aggregate affected-person count and report no detected secondary misuse at publication. Confirmed retrieval of personal data across two incidents supports L4. Individual notification was under way.
