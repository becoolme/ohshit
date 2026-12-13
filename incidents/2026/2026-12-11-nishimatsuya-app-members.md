---
title: Nishimatsuya confirms theft of up to about 2.14 million member records, including family-profile fields
level: 4
date: '2026-12-11'
tags: [Nishimatsuya, data breach, retail, family data]
summary: Nishimatsuya confirms an app-system intrusion leaked up to about 2.14 million member records, potentially including expected delivery month and children's birth months. Login passwords were not leaked. The online store resumed normal service December 10; app restoration and the investigation remain pending.
splash: Some current and former Nishimatsuya app and official online-store members whose records were held in the app system.
wipe: Verify individual notices through Nishimatsuya; reject unexpected links and requests for passwords or card details, and track app recovery.
inTheWild: 'yes'
inTheWildNote: Nishimatsuya confirms unauthorized access and member information flowing outside its system.
cves: []
fixed: []
timeline:
  - date: Dec 7, 2026
    title: Intruder accesses the app system and member information leaks
    body: The company later dates the access to December 7–8; the technical entry method and individual data scope remain under investigation.
  - date: Dec 8, 2026
    title: Nishimatsuya detects unauthorized access and stops the app
    body: Investigation begins with the external vendor that built the app system and other parties.
  - date: Dec 9, 2026
    title: Online store stops, then partially resumes
    body: The store uses the affected app system. Nishimatsuya reports partial recovery after safety checks that day.
  - date: Dec 10, 2026
    title: Online store resumes normal service
    body: This restoration does not establish recovery of the separate app service.
  - date: Dec 11, 2026
    title: Company discloses the breach and provisional record ceiling
    body: Up to about 2.14 million records are reported. App restart has no date; individual emails are planned and reporting or consultation with authorities is in progress.
checklist:
  - title: Verify your individual notice through the company
    hint: Independently open https://www.24028-net.jp/topics_detail.html?info_id=5830 or use https://www.24028.jp/inquiry/form and the published customer line 0120-7-24028. Include former memberships when asking about exposure. Individual emails are planned sequentially; the maximum record figure and field list do not identify what was taken for each person.
  - title: Treat unexpected messages using family details as unverified
    hint: Nishimatsuya asks members not to open unfamiliar links or attachments and says it will not ask for passwords or credit-card information. Confirm unexpected email through its known support channel even if it includes an accurate member number, expected delivery month or child's birth month. Do not send credentials or card details in response.
  - title: Distinguish online-store recovery from app recovery
    hint: The December 11 notice says the online store returned to normal service December 10, while the app restart date remains undecided. Check the official website for a specific app-restoration notice and use established support for account questions. A working store does not establish app restoration or a completed investigation.
sources:
  - name: Nishimatsuya official online-store incident notice
    url: https://www.24028-net.jp/topics_detail.html?info_id=5830
    primary: true
    says: December 11 disclosure, December 7–8 access, up to about 2.14 million member records, complete field list and exclusions, service-specific recovery, planned emails and ongoing authority reporting or consultation.
  - name: Nishimatsuya original two-page December 11 statement
    url: https://www.24028.jp/sys/wp-content/uploads/sites/5/20261211jouhouryusyutu.pdf
    primary: true
    says: The company's full signed-date statement supplies the same facts and customer support route; it is the same evidentiary origin as the online-store notice.
---

Nishimatsuya disclosed on December 11 that an outsider accessed its app system on **December 7–8** and member information leaked outside the system. The affected population is a subset of current and former members of the **Nishimatsuya app and official online store**. The company reports **up to about 2.14 million member records**, not a confirmed unique-person or child count. Confirmed theft on this scale supports L4.

The maximum field list includes app member number, email, nickname, postal code, expected delivery month, **sex and birth year/month for up to five children**, membership rank, Clover points and the app-system identifier. This does not mean every field was present or taken for every member. The affected app system does not hold members' names, street addresses, phone numbers or credit-card information. Nishimatsuya separately confirms that login passwords for both services were not leaked. These findings do not negate the exposure of family-profile information and postal codes.

The app stopped on December 8 after detection; the online store stopped on December 9, partially resumed that day and returned to normal service on December 10 after safety checks. **The app's restart date remains undecided in the December 11 notice.** Investigation with the external system vendor continues into cause, scope and possible secondary harm. No CVE, affected software version, entry mechanism or technical indicators are provided; the notice does not identify a connection to another vendor's breach.

Nishimatsuya says it has identified no related misuse of member information at publication. It plans sequential individual emails and is progressing reporting or consultation with Japan's Personal Information Protection Commission, police and other relevant bodies; this is not confirmation that every notification or filing is complete. Final findings and recurrence-prevention measures remain pending. Members should use the published support route and verify suspicious messages without opening unfamiliar links or sharing passwords or card details.
