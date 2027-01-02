---
title: knotPLACE intrusion exposes coworking member and contract records
level: 4
date: 2026-12-30
tags: [knotPLACE, ATOMica, SaaS, breach]
ecosystems: [cloud]
summary: ATOMica confirms exploitation and data removal from knotPLACE. Its provisional scope is 8,802 users with confirmed or possible exposure; password-string theft is unconfirmed. Blooming Camp separately confirms stolen billing records and profile images, with image access dating to December 17.
splash: Coworking facilities using knotPLACE and members registered by December 29; the affected-user count is still being deduplicated.
wipe: Change reused passwords now, reset knotPLACE credentials when service resumes, and verify facility-specific access and billing arrangements.
inTheWild: yes
inTheWildNote: ATOMica confirms exploitation of an application vulnerability and traces of data removal.
timeline:
  - date: Dec 17, 2026
    title: Blooming Camp profile images are obtained
    body: Sakura's December 31 notice reports this earlier access date for 117 images; it does not date all database or billing-record theft to December 17.
  - date: Dec 29, 2026
    title: ATOMica detects abnormal access and blocks identified routes
    body: Monitoring detects suspicious activity, followed by confirmation of unauthorized access and traces of database information being taken. ATOMica reports stopping some functions; affected facilities describe stopping their use of knotPLACE. The notices show approximate clock times without an explicit timezone, so no UTC time is inferred.
  - date: Dec 30, 2026
    title: Ehime publicly warns E:N BASE members
    body: Its provisional estimate covers 29 people, principally names, affiliations and email addresses, with additional fields possibly viewed for some. ATOMica engages outside forensic specialists and consults police. This public notice predates the vendor's December 31 announcement.
  - date: Dec 31, 2026
    title: Vendor and Blooming Camp publish wider scope
    body: ATOMica lists 8,802 users pending deduplication and confirms application exploitation. Sakura reports 137 billing records and 117 profile images obtained; these record categories and the E:N BASE estimate must not be added to the vendor's user count.
checklist:
  - title: Check whether your facility uses knotPLACE
    hint: Ask the facility through its established website or contact channel, check membership and contract records, and retain notices and relevant account identifiers. Different facilities report different affected fields; a facility-specific count is not the platform total. No email yet does not establish that a member is unaffected while investigation and notification continue.
  - title: Change reused passwords and follow the official reset
    hint: Change the same password wherever else it is used, directly through those services. ATOMica requests a knotPLACE password reset when service resumes. Password-string theft is not confirmed; do not describe all passwords as stolen or plaintext. Navigate through an established service address rather than an unsolicited reset link.
  - title: Confirm facility access and pending billing separately
    hint: Facility operators should reconcile bookings, invoices and entry arrangements using their retained records before restoring workflows. Blooming Camp still suspends knotPLACE use in its notice. E:N BASE plans to announce the system's restart arrangements by its January 4 opening after safety checks; that is not a confirmed restart date. Follow your own facility's instructions.
  - title: Verify unexpected contact through known channels
    hint: Treat unusual email, SMS, phone, LINE or Slack contact using membership or billing details cautiously. Do not open unexpected links or attachments. ATOMica and Ehime say they will not ask for passwords or card numbers; ATOMica also excludes PIN requests. Save suspicious messages and verify them with the facility or the inquiry address on the original notice.
sources:
  - name: ATOMica knotPLACE incident notice
    url: https://atomica.co.jp/news/wxwrii5d16a
    primary: true
    says: December 31 vendor disclosure confirms exploitation, database-removal traces, a separate image-storage access-setting issue, provisional 8,802-user scope, identified-route fixes and reset guidance; password-string theft remains unconfirmed.
  - name: Ehime Prefecture E:N BASE notice
    url: https://www.pref.ehime.jp/page/167987.html
    primary: true
    says: December 30 public notice estimates 29 members with likely exposure, describes field-specific uncertainty and requests reused-password changes; a future restart announcement is not restoration.
  - name: Sakura Internet Blooming Camp notice
    url: https://www.sakura.ad.jp/corporate/information/announcements/2026/12/31/1968226720/
    primary: true
    says: December 31 affected-facility disclosure confirms 137 billing records and 117 profile images obtained, the images on December 17; Sakura does not confirm intrusion into its own systems and continues suspending knotPLACE use.
---

ATOMica's coworking membership and contract platform **knotPLACE** suffered a confirmed intrusion. The vendor says an application vulnerability was exploited and separately identifies improper access settings for stored profile images. It reports blocking the identified routes, fixing the vulnerability and correcting image-storage permissions. Detailed forensic investigation continues; no CVE, deployable patch version or public forensic indicators are supplied. L4 reflects confirmed exploitation and theft across a shared service, rather than proof that every listed field was stolen from all 8,802 users.

The vendor's provisional population concerns information registered as of **December 29** and remains subject to deduplication. The confirmed-or-possible field list includes names, gender, birth dates, telephone numbers, email addresses, login IDs, profile images and contract details such as plans, facilities, contract periods, usage history and billing addresses. Passwords appear in that list because account misuse is possible; **exfiltration of password strings is not confirmed**, and their storage format is not disclosed. Card information is handled by a payment provider and is not held in knotPLACE; the vendor has not confirmed card-data leakage.

**Customer notices have narrower denominators.** Ehime's December 30 E:N BASE notice estimates 29 people with likely exposure; some additional profile fields may have been viewed. Sakura's December 31 Blooming Camp notice confirms **137 billing records**, mainly for June–September 2025 plus five records for October 2024 and April 2025, containing names, emails, contract numbers/plans, billing items, amounts and payment methods, and company names for some. It also confirms **117 profile images** obtained on December 17, including eight employees and five contractor personnel; identification of others continues. These are records and images, not 254 distinct people. They overlap the platform incident and cannot be summed with 29 or 8,802.

Sakura has not confirmed theft of other profile fields such as addresses, telephone numbers, birth dates or gender in its facility's case, and reports no confirmed unauthorized access to Sakura's own systems. That does not contradict the vendor's wider confirmed-or-possible scope. ATOMica reports no confirmed subsequent misuse or impersonation-based unauthorized entry at disclosure; this is an investigation finding, not a guarantee. Additional security assessment, audits, stricter privileges/MFA and monitoring are planned measures, not all completed controls. No final recovery date or compensation is announced in these notices.
