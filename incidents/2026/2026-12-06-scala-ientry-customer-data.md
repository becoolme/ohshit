---
title: Scala i-entry breach affects eight clients, with new Sompo Japan exposure estimates
level: 4
date: '2026-12-06'
updated: '2026-12-21'
tags:
- Scala
- SIGMA
- data breach
- passwords
summary: Scala confirms theft from the shared i-entry database serving eight clients. SIGMA reports up to 79,798 email-deduplicated records with possible passwords. Its shop is separate and affected services hold no payment data. Sompo Japan estimates up to 11.62 million records in one category and is still identifying affected people.
splash: Users of affected i-entry forms, including SIGMA registrations and Sompo Japan policy, claim and other surveys.
wipe: Replace reused SIGMA passwords. Verify Sompo Japan messages and individual exposure through its dedicated hotline.
inTheWild: 'yes'
inTheWildNote: SIGMA reports supplier-confirmed unauthorised access and traces of data retrieval.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Provider reports access to the i-entry environment
  body: SIGMA says Scala Communications notified it that night of unauthorised access across i-entry and traces of retrieval from SIGMA’s database. The reported access window is 03:28–18:11, without a stated timezone; those clock times are not converted to UTC.
- date: Dec 6, 2026
  title: SIGMA publishes its customer notice
  body: The notice identifies 79,798 potentially exposed records after email-address deduplication, including site passwords, and asks users to change reused passwords elsewhere.
- date: Dec 7, 2026
  title: Dedicated support contact opens
  body: A second notice supplies customer-support phone numbers and an email address, while repeating the scope and ongoing investigation.
- date: Dec 8, 2026
  title: Scala confirms theft from the shared database
  body: The provider identifies eight client environments and stolen administrative account information. It shut down public and administrative pages and changed database passwords.
- date: Dec 21, 2026
  title: Sompo Japan reports possible data fields and record ceilings
  body: One category has up to 11.62 million records. The insurer is still reconciling records and identifying people for individual notice.
checklist:
- title: Change reused passwords on other services now
  hint: Open each other service through its known site or app and replace any password reused with the affected SIGMA service. Use unique passwords. SIGMA has not disclosed the password-storage format; do not assume the potentially exposed passwords are protected by a particular hashing scheme. Follow a verified SIGMA reset instruction when available rather than a link in an unsolicited message.
- title: Check the affected service and your individual notice
  hint: The affected services are Japanese online product registration, SIGMA Professional Service member pages and trial-campaign application forms. The Sigma online shop runs separately and is excluded; the affected services do not hold payment data. Contact info@sigma-photo.co.jp or the dedicated numbers 0120-9977-88 / 044-989-7436, obtained from the official second notice, to ask about your record.
- title: Verify messages using an independent channel
  hint: SIGMA warns about impersonating email, phone calls and SMS. Do not follow unexpected links or reply with passwords or verification codes. Reopen the official notice yourself and use its published support contact, especially when a message already knows your name or address.
- title: For organisations using i-entry, confirm your own scope
  hint: Inventory data entrusted to Scala Communications and ask the provider for your tenant’s access/retrieval evidence, containment and notification requirements. SIGMA’s 79,798 records are its own scope, not the total across i-entry clients or a confirmed count of unique people. The cause, full provider-wide impact and completed remediation are not established by these customer notices.
- title: Check Sompo Japan forms and verify contact through the insurer
  hint: Review any policy, claim or other forms you used. Independently open the official December 21 notice and call 0120-565-855, weekdays 09:00–17:00 Japan time excluding holidays and December 31–January 3. Use that desk for this incident. Avoid links and files in unexpected insurer messages. Individual notices will follow as the insurer identifies affected people. The public announcement serves as notice where the insurer cannot reach someone individually.
sources:
- name: SIGMA original December 6 customer notice
  url: https://www.sigma-global.com/jp/news/2026/12/06/012483/
  says: First-party affected-customer notice reports the provider’s access/retrieval findings, possible fields, 79,798 email-deduplicated records, exclusions and reused-password advice. It is not a provider forensic report.
  primary: true
- name: SIGMA December 7 dedicated-contact notice
  url: https://www.sigma-global.com/jp/news/2026/12/07/012484/
  says: Repeats the original scope and supplies dedicated contact details; investigation and coordination with the provider continue. Same company origin, not independent corroboration.
  primary: true
- name: Scala Communications December 8 provider disclosure
  url: https://scala-com.jp/news/2026/12-1/
  says: Confirms data theft affecting eight client environments and administrative account data, with hashed administrative passwords, containment and forensics pending.
  primary: true
- name: Sompo Japan December 21 second notice
  url: https://www.sompo-japan.co.jp/-/media/SJNK/files/news/2026/20261221_1.pdf
  says: Gives client-specific data categories, record ceilings, continued identification, individual notification plans and the dedicated contact desk.
  primary: true
---

SIGMA disclosed on December 6 that Scala Communications’ **i-entry** environment had suffered unauthorised access. The provider told SIGMA on December 4 that it had found traces of customer information being retrieved from SIGMA’s database. SIGMA describes **79,798 potentially exposed records after deduplicating email addresses**, not confirmed theft of every listed field or a count of unique victims. Possible password exposure at this scale supports L4.

The possible fields are names, addresses, telephone numbers, email addresses and the affected sites’ passwords. The scope covers Japanese product registration, SIGMA Professional Service member pages and trial-campaign forms. SIGMA’s online shop uses another system and is excluded; the affected services do not hold credit-card or other payment information. Password storage, the entry technique and any CVE are undisclosed.

SIGMA’s access-window clock times have no stated timezone, so this timeline uses dates only. It is investigating with the provider and proceeding with regulatory reports; that does not establish completed reporting or final remediation. The December 7 update adds support contacts, not a final forensic result or compensation.

Use a unique password elsewhere immediately if you reused the affected password. Other i-entry customers should establish their own scope with the provider; do not extrapolate SIGMA’s count to the whole service.

On December 8, Scala confirmed data theft from the shared i-entry database serving eight client environments. Scala also found stolen i-entry administrative account information. It says those administrative passwords were hashed. This does not establish the storage format of SIGMA’s customer passwords. Scala disabled unauthorised access, shut down i-entry’s public and administrative pages, removed unauthorised credentials and changed database passwords. Scala says the method differed from October’s separate i-ask incident and the two products use separate authentication and databases. The exact entry route and any relationship between the incidents remained under investigation.

Sompo Japan received notice on December 4 and published its first notice on December 7. Scala said it would keep i-entry suspended until it corrected the exploited weakness and strengthened monitoring, and would agree on reopening with clients. The December 21 follow-up covers policy and claim surveys, other customer and agent forms, and staff forms including former employees. The largest named category has up to **11.62 million records** with policyholder name, contact details, date of birth and policy number. The insurer gives separate ceilings of **2.39 million** for policyholder name, contact details and policy number, **2.28 million** for insured person name, contact details and policy number, **960,000** with free-text responses, and **3,000** in other combinations. It separately reports up to **620,000** with unknown policy numbers and **9.7 million** with policy number alone or with date of birth, requiring an insurer database match to identify someone. These are record ceilings while matching and deduplication continue. The notice gives no unique-person total.

Some free-text responses may contain health information. Sompo Japan had identified no bank-account, credit-card or My Number data in the material reviewed. It says the affected servers belonged to the supplier and reports no confirmed access to its own systems, public dissemination or misuse as of the notice. Use the insurer’s dedicated desk to verify your own exposure and treat unsolicited calls and messages with caution.
