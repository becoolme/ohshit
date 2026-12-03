---
title: T'order breach exposes merchant passwords and some diners' phone and visit details
level: 4
date: '2026-12-02'
tags: [T'order, data breach, credentials, tablets]
summary: T'order confirms attackers accessed and exported data on November 29. Merchant account IDs, passwords and contract information were exposed, alongside phone numbers and visit details entered by diners using tablet events or call services. The company shut down the affected system and asks merchants to change passwords through TorderAI.
splash: T'order merchants and diners who entered phone numbers through the affected tablets' event or call-service functions.
wipe: Change ordering/master-tablet account passwords in TorderAI and anywhere reused; check your individual notice and report suspicious contact or transactions.
inTheWild: 'yes'
inTheWildNote: T'order confirms unlawful system access and data viewing/export on November 29.
oneLiner: An intruder accessed a T'order system and exported merchant credentials plus some customer phone numbers linked to restaurant visits.
cves: []
fixed: []
timeline:
- date: Nov 29, 2026
  title: Unauthorized access and data export detected
  body: T'order says an unidentified external attacker accessed some systems and viewed/exported information. The company detected the activity that day and immediately blocked the intrusion path.
- date: Dec 2, 2026
  title: Company discloses affected data and password-change instructions
  body: T'order reports merchant credentials and contract data plus phone/visit information from tablet event and call services. It has replaced administrator credentials, shut down the affected system and reported to KISA and the Personal Information Protection Commission; individual notifications and investigation continue.
checklist:
- title: Change merchant tablet passwords through TorderAI
  hint: Follow the company's notice to change the account passwords used by ordering tablets and master tablets in TorderAI. Change the same password on any other service where it was reused. The notice names merchant passwords among the exposed fields without specifying whether they were plaintext, encrypted or hashed; administrator credential rotation does not replace this merchant action.
- title: Match your individual notice to the affected data
  hint: Merchants should inspect T'order's individual notification for the exact registered fields, including whether bank-account numbers, contact details or addresses were present. Diners' disclosed scope concerns phone numbers entered for tablet events or call services and their store/table/time details; do not assume every diner or every transaction was included. Public victim and record counts are not supplied.
- title: Verify messages and report unusual financial activity
  hint: Be alert to calls, texts and emails impersonating T'order, banks or card companies, and avoid unknown links. The company says it does not request personal or financial information by text message. Verify contact through a known channel; if an account or card shows an unusual transaction, notify the relevant financial institution promptly. The breach alone does not prove that a particular transaction was fraudulent.
- title: Use the dedicated incident and dispute channels
  hint: T'order lists its Risk Management Office at 02-6956-4429 and care@torder.com for actual or suspected harm and individual handling. Retain your notice and supporting evidence; the company notice also describes civil/statutory damages claims and dispute mediation through Kopico.go.kr (1833-6972). It does not announce automatic compensation, a completed settlement or a claim portal.
sources:
- name: T'order December 2 personal-information leak notice and apology
  url: https://www.torder.com/ceoGuide/post/notice2
  primary: true
  says: CEO-signed company notice confirms November 29 intrusion and export, merchant/customer data categories, containment and shutdown, regulator reports, individual notifications, mandatory merchant password changes and dedicated harm-reporting channels. Located through the public notice page's embedded notice-list data and read in full.
---

T'order, the Korean restaurant tablet-ordering provider, published a CEO-signed breach notice on December 2. It confirms that an unidentified external attacker unlawfully accessed some company systems and viewed/exported information on November 29. T'order says it detected the activity the same day and immediately blocked the intrusion path. This is rated L4 because the provider confirms actual data theft involving merchant credentials and customer information; the public notice does not give an affected merchant, diner or record count.

Merchant data includes store and representative names, business registration numbers, store account IDs and passwords, and contract details: contract status, duration, committed months, contract amount and monthly payment. Some stores also had email addresses, store addresses, bank-account numbers, manager names/contact details and mobile phone numbers exposed. The exact fields vary with what each merchant registered and are specified in individual notices. The notice does not explain how the exposed passwords were stored.

For diners, the disclosed categories are **phone numbers entered on T'order tablets for events or call services**, plus usage information consisting of store name, table number and date/time of use. This is not a statement that every restaurant visitor or payment-card record was exposed. The company says leakage of unique identification information such as resident registration numbers has not been confirmed.

The company has replaced administrator passwords and authentication information and terminated operation of the affected system. It reports enhanced abnormal-access detection/blocking and ongoing monitoring, plus reports to KISA and South Korea's Personal Information Protection Commission. A wider vulnerability review, investigation and recurrence-prevention work continue. The entry vulnerability, any CVE and a customer-installable fixed version are not identified.

Merchants still need to change their **ordering-tablet and master-tablet account passwords in TorderAI**, and replace reused passwords on other services. The company's administrator rotation is a separate action. Individual notifications and a dedicated incident channel are available; the notice describes ways to report harm and seek redress, without confirming a compensation payment or completed recovery for affected people.
