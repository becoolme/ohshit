---
title: Wantedly confirms data theft after stolen system credentials reach cloud services and GitHub
level: 4
date: '2026-12-13'
updated: '2026-12-14'
tags:
- Wantedly
- SaaS
- data breach
- credentials
summary: Wantedly confirms stolen user and recruiting-contact data after an application flaw exposed system credentials and enabled cloud and GitHub access. All services were suspended. Its third notice separates affected records by service; the final scope remains under investigation. Password resets and staged recovery are planned.
splash: Wantedly, Wantedly People and Hire users with affected records; all services were suspended, but data exposure differs by service.
wipe: Change reused passwords elsewhere now; set a new Wantedly password after reopening and verify notices through official channels.
inTheWild: 'yes'
inTheWildNote: Wantedly confirms unauthorized access and acquisition of customer information.
cves: []
fixed: []
timeline:
- date: Dec 13, 2026
  title: Intrusion leads to full service suspension and first public notice
  body: Wantedly later describes a service-function flaw, stolen system credentials, cloud/data access and separate GitHub access. It stopped all services; later notices also describe containment, including stopping production databases, without dating every action separately.
- date: Dec 14, 2026
  title: Second notice confirms data acquisition and individual notifications
  body: The company publishes aggregate field counts, starts notifying affected customers and continues external investigation. These counts are superseded by the third notice’s service breakdown.
- date: Dec 14, 2026
  title: Third notice revises scope by service and gives provisional recovery windows
  body: Wantedly adds 157 corporate-contact user records and identifies People and Hire data separately. It reports deleting suspected attacker-created accounts and invalidating their login sessions. Recovery dates remain plans; no resulting secondary harm has been confirmed.
checklist:
- title: Verify which service and fields your notice covers
  hint: Independently open https://wantedlyinc.com/ and the third notice. Customer emails began December 14. Ask customer-relations@wantedly.com or the official help form about your own records; field counts are not a unique-person total, and suspension of every service does not establish that every service lost data.
- title: Change reused passwords now and follow the reopening reset
  hint: If your Wantedly password is reused elsewhere, change it through those services’ trusted controls now. Wantedly’s FAQ says it will reset passwords across all services; after reopening, log in again and set a new password. It says only password hashes are stored; that does not establish whether hashes were stolen. Do not claim a completed reset or universal plaintext-password theft.
- title: Check recruitment messages through a known channel
  hint: Do not open unexpected links or attachments, disclose passwords or follow unfamiliar external login requests. Wantedly says it never asks for passwords by email, SMS or phone. A familiar sender domain alone is not authentication. Verify purported recruiters through their company’s official website; preserve suspicious messages and report them via official support.
- title: Maintain alternate contact while services remain unavailable
  hint: Job seekers can use the employer’s official contact form to confirm interviews and applications. Employers should establish a verified alternate channel and avoid telling candidates that no data leaked. Wantedly Web is provisionally planned for December 20–22 and Hire for December 18–21, initially with limited functionality; mobile, People and Engagement Suite dates remain undecided. Follow official updates rather than assuming recovery on a target date.
- title: Recheck integration and contract guidance at recovery
  hint: The FAQ says external-service integrations may need reconfiguration; follow the instructions issued at reopening. No public credential list or universal customer integration-key rotation order is supplied. Billing reductions, refunds, contract extensions, recruitment credits and loss-handling arrangements remain undecided; retain notices and ask official support rather than treating compensation as promised.
sources:
- name: Wantedly December 13 first notice
  url: https://wantedlyinc.com/notice/1.html
  primary: true
  says: First public disclosure, full suspension including Mendy, authority reporting and initially undetermined scope.
- name: Wantedly December 14 second notice
  url: https://wantedlyinc.com/notice/2.html
  primary: true
  says: Confirms stolen system credentials, cloud and GitHub access, acquired data, notices, containment and phishing guidance; aggregate counts later revised.
- name: Wantedly December 14 third notice
  url: https://wantedlyinc.com/notice/3.html
  primary: true
  says: Latest service-specific record counts, attacker-account/session invalidation and provisional recovery windows; includes an internally inconsistent early containment time.
- name: Wantedly official incident FAQ
  url: https://help.wantedly.com/hc/ja/articles/65350076545177
  primary: true
  says: Planned all-service password reset, reused-password changes, alternate recruitment contacts, possible integration reconfiguration and unresolved billing/support. Some scope and recovery answers predate the third notice.
---

Wantedly first disclosed unauthorized access on December 13. Its latest notice says a flaw in part of the service let an intruder obtain system credentials and use them to access its cloud environment and data; it also identified access to its GitHub through another route using those credentials. The technical entry path and full operations remain under investigation. Confirmed acquisition of personal and recruiting-contact information supports L4. This is a compromise of the provider, not evidence that GitHub itself was breached.

The December 14 third notice replaces the second notice’s aggregate presentation with these **company-reported field counts**, not a total of distinct victims:

| Service | Confirmed acquired information |
| --- | --- |
| Wantedly users | Names: 3; emails: 22; birth dates: 876; job type/location/graduation year: 876; employer/role: 25; education/work history: 28; application-target companies: 3 |
| Wantedly People | Names: 5,469; emails: 5,469; employer/role: 6,128; social-account links: 79 |
| Wantedly corporate-contact users | Name/birth date/job type/location/graduation-year information: 157 records |
| Wantedly Hire corporate contacts | Usernames: 3,540, including 2,395 with email addresses and 129 with phone numbers |

Do not add field counts or assume every field was taken for each person. The company currently excludes credit-card numbers from the acquired information. It has not published a final distinct-person count, full GitHub contents accessed, CVE, software fix version or technical hunting indicators. The FAQ’s older “still investigating whether data leaked” wording must be read alongside the later confirmed acquisition; its password-hash storage statement is not a finding that hashes were exposed.

All services, including Engagement Suite and Mendy, were suspended as a containment measure. The company reports stopping production databases, invalidating system credentials, removing attack accounts, blocking attack connections and continuing monitoring and external investigation. The third notice additionally reports removing suspected attacker-created accounts and invalidating their sessions on December 14. No secondary harm has been confirmed so far; this does not rule out future misuse. Individual notifications began that day.

**The source chronology has an unresolved inconsistency:** the second and third notices place one account-removal/network-blocking entry at 01:40 on December 13, before the intrusion interval they give as 10:06–10:42. The first notice gives initial detection as 10:32; later notices describe confirmation of traces around 10:40. The notices do not explicitly label a timezone. This entry therefore keeps date-only chronology and does not silently repair the anomalous time or infer a separate earlier intrusion.

Recovery is provisional, with some functionality restricted initially. The third notice gives Wantedly Web December 20–22 and Hire December 18–21; mobile, People and Engagement Suite remain undecided. It does not give a separate Mendy reopening date. Password resets, renewed logins and possible integration setup are part of the FAQ’s planned return process. The company has not announced final forensic closure, completed restoration or compensation terms.
