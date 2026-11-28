---
title: Korea Post confirms mobile delivery-service breach; one analysed day involves 113,855 customers
date: 2026-11-27
level: 4
tags: [Korea Post, Data breach, Postal services]
summary: Korea Post confirms a breach of its mobile delivery-location-change service involving names, addresses and phone numbers. One analysed day of records involves 113,855 customers, including corporations; the full scope remains under investigation. The affected service and guest login were suspended.
splash: Customers of registered mail in delivery November 17–24; 113,855 customers including corporations in one analysed day, not a total
wipe: Verify unexpected address-change or extra delivery-fee requests through Korea Post; contact 1588-1300 about exposure or abuse.
inTheWild: yes
inTheWildNote: Korea Post’s November 27 release confirms hacking and a leak of customer information.
timeline:
  - date: Nov 25, 2026
    title: Korea Post detects signs of a hacking-related leak
    body: The agency later reports detecting the signs on this date. The release gives about 10:30 in the morning without a timezone, so no UTC detection time is inferred.
  - date: Nov 27, 2026
    title: Official release confirms the breach and containment measures
    body: Korea Post says emergency security measures are complete, the affected delivery-change and guest-login services were temporarily suspended, and all overseas IP access to its mobile web was blocked. It has reported the leak to the privacy regulator and requested a police investigation; full scope and cause remain under investigation.
checklist:
  - title: Verify delivery changes and fee demands independently
    hint: Korea Post specifically warns about suspicious texts and calls impersonating the post office to request address changes or extra delivery-fee payments. Before responding or paying, contact the postal customer centre at 1588-1300 through the number in the original notice, rather than contact details supplied in the suspicious message.
  - title: Ask about exposure or report suspected misuse
    hint: Contact 1588-1300 if information has been misused or you have questions. The notice gives customer-centre hours of 09:00–18:00 on weekdays and weekends; weekend handling is limited to this personal-data leak. It states no timezone for those hours. Retain suspicious messages and relevant delivery details for the enquiry.
  - title: Use the additional privacy-reporting channels if needed
    hint: The notice also lists the personal-information infringement reporting centre at 118 without an area code, and the privacy dispute committee at 1833-6972, for consultation or reporting. Korea Post promises to cooperate with relevant agencies and follow applicable remedy procedures if harm occurs; no fixed compensation amount or payment date is announced.
  - title: Follow the investigation and service notices
    hint: Read later Korea Post releases for the final affected scope, notification and restoration. The November 27 release plans prompt customer guidance when harm is confirmed; it does not say notification is complete. Temporary suspension of the named services is not a shutdown of all postal services, and emergency containment is not a final forensic report.
sources:
  - name: Korea Post November 27 official breach release
    url: https://www.koreapost.go.kr/user/extra/kpost/99/1205/bbs/pressRelease/pressReleaseView/jsp/ExtraUser.do?bbsDataIdx=100102754
    primary: true
    says: Confirms the leak, one-day customer count including corporations, delivery-record period, containment and regulator/police reporting. Gives customer warnings and contact channels while leaving full scope and root cause open.
---

Korea Post’s November 27 release confirms that a hacking attack using overseas IP addresses exposed mail-acceptance information containing customer personal data. It assesses that attackers accessed the recipient delivery-location-change service in the mobile Internet Post Office and looked up names, addresses and phone numbers of customers of registered mail in delivery between November 17 and 24. That is the mail-record period, not a disclosed start and end date for attacker access. The service normally sends delivery-notice texts so recipients can choose where to receive mail.

Analysis of **one day’s records** identified **113,855 affected customers, including corporations**. This is neither an all-period total nor a count solely of individual people. The notice does not identify which day was analysed, deduplicate customers across days or give a total for the other days. Do not multiply the figure across the eight-day record window. L4 reflects the agency-confirmed breach and its already substantial identified scope; financial loss is not quantified.

Korea Post says it detected signs of the leak on November 25. It reports completing emergency security measures, temporarily suspending the affected service and guest login, and blocking all overseas IP addresses accessing its mobile web. These are agency-reported containment actions, not proof of complete eradication or a finding about an attacker’s nationality. The release does not identify a software vulnerability, attack prerequisites, affected version, patch or public attack indicators.

The agency says it has notified the Personal Information Protection Commission and requested a police investigation. Customer guidance is planned as affected circumstances are confirmed, rather than reported complete. It plans stronger real-time anomaly monitoring and less personal information exposed through individual services, and promises to establish the cause and prevent recurrence. No restoration date, final forensic conclusion or fixed compensation programme is supplied.
