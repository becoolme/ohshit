---
title: Mizuno confirms BIZ MANAGER leak involving 21,217 customers at two sports facilities
date: 2026-11-27
level: 4
tags: [Mizuno, Data breach, Facility management]
summary: Mizuno reports unauthorized BIZ MANAGER administrator-screen access and member-data CSV downloads involving 21,217 customers at Nikkan Arena Tochigi and Koryo Arena. Exposed fields vary by registration and can include guardian and school information. Payment card numbers and security codes are excluded; investigation continues.
splash: Registered customers at Nikkan Arena Tochigi (13,015) and Koryo Arena, Numazu City General Gymnasium (8,202)
wipe: Verify individual notices through Mizuno or the facility, and reject unsolicited links, attachments and payment or refund instructions.
inTheWild: yes
inTheWildNote: Mizuno confirms unauthorized administrative login, member-data viewing and CSV downloads.
timeline:
  - date: Nov 25, 2026
    title: Unauthorized administrative access and data downloads confirmed
    body: Mizuno says a third party logged into BIZ MANAGER’s administration screen, viewed member information and downloaded CSV files. It subsequently blocked access, strengthened security settings, deleted the account used for the intrusion and increased monitoring.
  - date: Nov 27, 2026
    title: Mizuno discloses the two-facility scope
    body: The company identifies 21,217 affected customers and plans individual notifications. It reports no detected evidence of member-record alteration as of this date, has reported the incident to Japan’s Personal Information Protection Commission and continues investigating the cause and scope.
checklist:
  - title: Check the relevant facility and individual notification
    hint: Mizuno lists 13,015 registered customers at Nikkan Arena Tochigi in Utsunomiya and 8,202 at Koryo Arena in Numazu. Individual contact is planned in sequence, not reported complete. Read Mizuno’s original notice; Tochigi customers can also use their facility’s November 27 notice and contact the arena directly.
  - title: Reject messages that ask you to act on leaked information
    hint: Mizuno warns of impersonation of the company, facilities, system operator or public authorities. For unexpected emails, SMS or calls, do not open supplied links or attachments, enter personal information, IDs, passwords or payment details, or carry out transfers or refund procedures. Verify through the official notice instead.
  - title: Use the enquiry route published by Mizuno
    hint: Open the enquiry-form link from the original company notice, which points to https://mqhb.f.msgs.jp/webapp/form/22736_mqhb_7/index.do?_fsi=OLuLQP3B . Use it for questions or suspicious contacts; do not trust a replacement form sent by an unsolicited message. The Tochigi notice separately directs enquiries to Nikkan Arena Tochigi.
  - title: Track the investigation without assuming a technical fix
    hint: The company reports access blocking, stronger settings, deletion of the intrusion account and more monitoring. It has not published the login method, a CVE, a patched version or a customer-wide password-reset requirement. Follow later official notices for revised scope and instructions; no detected record alteration is not proof that data was not copied.
sources:
  - name: Mizuno official BIZ MANAGER breach notice
    url: https://corp.mizuno.com/jp/news/20261127
    primary: true
    says: Confirms the two-facility total and breakdown, registration-dependent fields, payment-data exclusions, November 25 administrative access and CSV downloads, containment, regulator reporting and planned individual contact.
  - name: Nikkan Arena Tochigi November 27 notice
    url: https://www.gsz-eastarea.com/news/574
    primary: true
    says: Confirms the same BIZ MANAGER event for its 13,015 registered customers and directs enquiries to the arena; this facility-only number does not replace Mizuno’s broader total.
---

Mizuno and Mizuno Sports Service confirm that a third party accessed the BIZ MANAGER facility-management system and that registered customers’ personal information was leaked. The company lists **21,217 affected customers** across Nikkan Arena Tochigi in Utsunomiya, Tochigi Prefecture (**13,015**) and Koryo Arena, the Numazu City General Gymnasium in Shizuoka Prefecture (**8,202**). These are the company’s stated figures; the facility-specific Tochigi notice covers only its own subset. The investigation continues, and individual notifications are planned rather than confirmed complete. L4 reflects the confirmed data leak and its reported scope.

Depending on registration, exposed information includes names, dates of birth, telephone numbers, addresses, email addresses, guardian names, school names, facility-use history and fee or contract information. Do not assume every record contained every field or that all affected customers are children. Mizuno says BIZ MANAGER does not hold payment information such as card numbers or security codes, so these are not included in this leak; fee and contract records are a separate category.

On November 25, the company confirmed unauthorized login to the administration screen, viewing of member information and CSV downloads. It reports access blocking, security-setting hardening, deletion of the account used for the intrusion and enhanced monitoring. As of November 27 it had detected no evidence of member-data alteration; that does not retract the confirmed viewing and copying. The public notices do not establish how the login was obtained, a specific software flaw or a system-wide vulnerability affecting every BIZ MANAGER deployment.

Mizuno reports notifying Japan’s Personal Information Protection Commission and continuing to investigate the cause and impact. Its customer guidance focuses on impersonation and phishing using the leaked information. No financial-loss total, completed forensic clearance or blanket customer credential-reset instruction is announced.
