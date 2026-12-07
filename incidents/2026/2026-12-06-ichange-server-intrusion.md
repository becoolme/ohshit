---
title: iChange confirms unauthorised database access; card services remain disrupted
level: 4
date: '2026-12-06'
tags: [iChange, Intraco, digital wallet, data breach]
summary: Intraco confirms unauthorised access to iChange servers and database environments. The app, wallet access and remittances have resumed after a precautionary shutdown; card restoration and investigation continue. Customer-data access, final financial impact and root cause remain undetermined.
splash: iChange payment-card, remittance and wallet customers; intrusion into supporting servers/database environments is confirmed.
wipe: Check the iChange app for service updates and verify support contacts; confirm card availability before relying on it and report unexpected transactions.
inTheWild: 'yes'
inTheWildNote: Intraco confirms unauthorised activity on iChange servers and database environments.
oneLiner: A server/database intrusion prompted a shutdown of wallet, remittance and card services; customer-data exposure is still being assessed.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Provider alerts iChange; services shut down for containment
  body: Intraco says its infrastructure provider alerted iChange to unauthorised server activity. iChange temporarily stopped card usage, remittances and wallet access, isolated affected systems, tightened access controls and changed database master passwords.
- date: Dec 6, 2026
  title: Intraco discloses database access and partial service restoration
  body: The filing confirms unauthorised access to certain database environments. App/wallet access and remittances are restored; iChange is working with its payment processor on card restoration and arranging an external forensic appointment. Customer-data impact and financial reconciliation remain open.
checklist:
- title: Confirm service availability in the existing iChange app
  hint: Intraco directs customers to the app for updates. Check the relevant wallet, remittance or card function before relying on it; the filing reports app/wallet and remittance restoration but not restored card services. Avoid unofficial recovery links or agents.
- title: Verify questions through the published support channels
  hint: Independently contact support@ichange.sg or the announced WhatsApp number +65 9468 7877. Ask about your specific affected service or notice. The company will contact customers directly if personal data is found affected; an outage notice alone does not establish which fields were accessed.
- title: Check your own records and report unexpected transactions
  hint: As defensive follow-up, compare your existing app and payment records with transactions you authorised, retain references and contact official iChange support about discrepancies. The filing does not confirm theft of customer funds or a final loss total; it says financial impact awaits restored services, completed investigation and payment-partner reconciliation. Do not send wallet secrets or passwords to anyone offering a refund.
- title: Track the forensic findings and individual data notices
  hint: Follow iChange app notices and Intraco’s SGXNET announcements below. The filing says full card numbers, security codes and PINs are not held in its databases, but customer-data access has not yet been determined; do not extend that storage statement to every data category. It reports informing MAS and plans to notify PDPC if investigation warrants it, not completed PDPC notification or final containment assurance.
sources:
- name: Intraco December 6 original SGX announcement PDF
  url: https://links.sgx.com/1.0.0/corporate-announcements/ZT7QSN9Q5QCWMRWT/914568_Intraco%20Cyber%20Incident%20SGX%20Announcement%2006122026%20.pdf
  primary: true
  says: Confirms December 4 server intrusion, unauthorised database-environment access, system isolation/access hardening/password changes, planned external forensics, partial restoration and customer-data uncertainty. Includes support contacts, card-data storage exclusions, safeguarded customer-money arrangements and pending financial reconciliation.
- name: Original SGX filing record
  url: https://links.sgx.com/1.0.0/corporate-announcements/ZT7QSN9Q5QCWMRWT/919afed3ac5966fcce0446993b012544c65ea11557b86d602582aa2769f9306a
  primary: true
  says: Intraco filing SG261206OTHRK2NQ, dated December 6, links the original announcement attachment. Same issuer origin, not independent corroboration; displayed broadcast time has no timezone, so only the date is used.
---

Intraco disclosed a cybersecurity incident at its 64.6%-owned subsidiary iChange on December 6. The filing confirms unauthorised activity on supporting servers and access to certain database environments. Confirmed intrusion into a live payment and digital-wallet service warrants L4; this is not a finding that customer money was stolen or that customer records were exfiltrated.

The infrastructure provider alerted iChange on **December 4**. On the provider’s recommendation, iChange temporarily shut down card payments, remittances and wallet access to prevent further unauthorised access. It reports isolating and securing affected systems, tightening access controls and changing database master passwords. No exploited component, CVE, affected-version range, entry prerequisite or public hunting indicator is identified.

By the December 6 filing, the app, wallet access and remittances were restored. Card services were still being restored with the payment-processing partner. Partial operational restoration does not establish final remediation or complete financial reconciliation. The company says it is arranging to appoint an independent external forensic specialist to establish the root cause and full scope alongside its team and infrastructure vendor; it does not say that investigation is complete.

**Whether customer information was accessed remains under investigation**, despite confirmed access to database environments. The company says its databases do not hold full customer card numbers, security codes or PINs. This is a statement about storage, not proof that every other category was unaffected. It promises direct customer contact if personal data is found affected. No victim count, exposed-field list, confirmed data-copy volume or final loss amount is provided.

Intraco says customer monies are held separately from iChange funds in safeguarded designated accounts at a licensed Singapore bank. This arrangement does not itself prove that no transaction or customer was affected. Financial impact will be assessed after full service restoration, completed investigation and reconciliation with the payment partner. iChange has informed MAS and is keeping it updated; PDPC notification is conditional on further findings. Customers have been notified of the temporary disruption, with updates directed to the app. No completed reimbursement or claim programme is announced.
