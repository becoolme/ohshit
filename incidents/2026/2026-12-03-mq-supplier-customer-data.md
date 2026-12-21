---
title: MQ confirms customer-data retrieval through a breached supplier integration
level: 4
date: '2026-12-03'
tags:
- MQ Marqet
- data breach
- supplier
- identity data
ecosystems: []
summary: MQ says an outside actor retrieved parts of its customer register through a connection between two suppliers from November 16 to December 1. Possible fields include contact details, birth dates and some personal identity numbers. Access was stopped and the key replaced; the customer count and exact scope remain unknown.
splash: MQ customers and members whose records were held in the affected supplier connection; some records contain personal identity numbers.
wipe: Verify MQ messages independently; never activate BankID for an unsolicited caller. Report suspected fraud to your bank and police.
inTheWild: 'yes'
inTheWildNote: MQ confirms unauthorised customer-data retrieval through a supplier connection.
oneLiner: A connection between two suppliers exposed customer records, while MQ says member accounts and purchases use separate systems.
cves: []
fixed: []
timeline:
- date: Nov 16, 2026
  title: Reported customer-data access window begins
  body: MQ later says an outside actor could retrieve customer data through a connection between two suppliers from November 16 to December 1.
- date: Nov 30, 2026
  title: Supplier alerts MQ to unauthorised activity
  body: MQ receives information from one supplier; the notice does not identify either supplier or the entry method.
- date: Dec 1, 2026
  title: Unauthorised access stopped
  body: MQ says access was stopped that day. It separately reports replacement of the key used, without giving a rotation timestamp.
- date: Dec 2, 2026
  title: Incident reported to the Swedish privacy authority
  body: MQ says it notified Integritetsskyddsmyndigheten (IMY).
- date: Dec 3, 2026
  title: MQ publishes customer notice and fraud-prevention guidance
  body: The company says it has emailed members and is still establishing the exact data retrieved. It reports no observed fraudulent use or other resulting customer harm.
checklist:
- title: Verify whether your information was involved
  hint: Independently open https://www.mq.se/dataintrang/. Ask kundtjanst@mq.se about the notice or dataskyddsombud@mq.se about personal data. The company has emailed members, but the notice gives neither an affected-customer total nor each person’s exact fields.
- title: Reject unexpected delivery, offer or refund messages
  hint: MQ warns about unsolicited email, SMS and phone calls using names/contact details. Do not click suspicious links or provide passwords, card details or codes. Confirm messages through MQ’s known customer-service channel, even if the sender knows real personal details.
- title: Do not activate BankID at an unsolicited contact’s request
  hint: MQ says it never asks for BankID, passwords or card details by email, SMS or phone. Do not authenticate just because a caller requests it. If you suspect fraud, contact your bank and the police.
- title: Keep separate credentials and watch for scope updates
  hint: MQ recommends different passwords for different services. It says no passwords, payment or card details were affected, and member accounts/purchases use different systems; this is not a notice of stolen account passwords. Follow its page for the ongoing cause/data investigation and any further individual contact. Key replacement and stopped access do not establish the final scope.
sources:
- name: MQ original supplier-breach customer notice
  url: https://www.mq.se/dataintrang/
  primary: true
  says: 'Published and updated December 3: November 16–December 1 retrieval through two suppliers, November 30 alert, access stopped, key replaced, IMY notified December 2, possible fields and exclusions, member email, contacts and BankID/fraud guidance. No customer total, supplier names or technical cause.'
---

MQ Marqet confirms that an outside actor retrieved parts of its customer register through a connection between two suppliers. The company was alerted on November 30 and says the access window ran from **November 16 to December 1**, when access was stopped. It has replaced the key used, but does not identify the suppliers, key type, exploited flaw or entry mechanism. Confirmed unauthorised retrieval of customer records supports L4; the scale is not quantified.

Potential fields are names, addresses, email addresses, phone numbers and dates of birth. Some customers also had personal identity numbers registered. MQ is still determining exactly what was retrieved; the list is not proof that every field was taken for every customer. It says **passwords, payment and card details were not affected**, and member accounts and purchases are handled in different systems.

MQ reports no observed fraudulent use of the retrieved data or other resulting customer harm. That does not undo the confirmed retrieval or establish that future misuse is impossible. It says it has emailed members, reported to IMY on December 2 and is investigating the cause and reviewing the security of its e-commerce platform. No customer count, completed forensic report or compensation is announced.

The immediate customer advice is to independently verify unexpected offers, deliveries and refunds, protect passwords/card details/codes, and **never use BankID at the request of someone who contacted you**. Suspected fraud should be reported to the bank and police. Use the company’s published support or data-protection contact for individual questions.
