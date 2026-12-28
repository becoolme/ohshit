---
title: University of Tokyo reports mdx I intrusion affecting credentials and research data
level: 4
date: '2026-12-25'
tags:
- mdx I
- University of Tokyo
- research cloud
- credentials
summary: The University of Tokyo reports exploitation of mdx I and leaked or possibly leaked user, personal, credential and research data. Scope includes 888 users, personal data for 454 people,53 authentication records and 15 of 224 projects. Credentials were invalidated; affected users are asked to reissue them.
splash: Users and projects on mdx I; exploit details are undisclosed. Counts describe different overlapping data categories, not a victim total.
wipe: Use the mdx help desk to confirm your notice and reissue invalidated credentials; verify service access and reject impersonation.
inTheWild: 'yes'
inTheWildNote: The university confirms a December 8 intrusion caused by a system vulnerability.
timeline:
- date: Dec 8, 2026
  title: Vulnerability-based intrusion occurs
  body: The university reports unauthorized external access to mdx I; no CVE or vulnerable software version is named.
- date: Dec 9, 2026
  title: Credentials invalidated and some services stopped
  body: The university announces partial suspension and invalidates authentication information.
- date: Dec 10–16, 2026
  title: Remediation and official reporting proceed
  body: From December 10 it addresses exploited weaknesses, reviews permissions and analyzes logs. It reports to the privacy regulator on December 11 and consults police on December 16.
- date: Dec 17, 2026
  title: Portal resumes with source-IP approval
  body: Portal access is limited to approved IP addresses; project representatives must submit additional requests.
- date: Dec 24, 2026
  title: Operations resume with remaining restrictions
  body: Emergency maintenance ends and mdx I operations resume. Portal IP restrictions remain and object storage stays unavailable; this is not full restoration.
- date: Dec 25, 2026
  title: University publishes the December 22 scope
  body: Affected categories include 888 users,454 people,53 credential records and research data for 15 of 224 projects. Individual notices and credential reissue requests continue.
checklist:
- title: Confirm your own scope and reissue invalidated credentials
  hint: Use mdx-help@mdx.jp through the known mdx site and your individual notice. The university requests reissue of invalidated authentication information; follow the official process and update legitimate systems using replacements.53 is a credential-record count, not a claim that53 passwords or private keys were stolen.
- title: Check affected research projects and access permissions
  hint: Ask the service team which of your project data and account fields are involved. The university reports leaked or possibly leaked data, not that all224 projects were exposed. It has not found research-data alteration or leakage of highly confidential information; those are current findings, not proof every dataset is safe.
- title: Verify restoration and reject false recovery requests
  hint: The December24 operational notice says service has resumed, but portal access is still limited to approved IPs and object storage is unavailable. Through your project representative, send the minimum necessary global source IPs to mdx-help@mdx.jp; individual member applications are not accepted. Already approved IPs need no reapplication. Ask your network administrator if needed. Requests may take days; check the source’s December28 holiday cutoff before applying. During December29–January3 requests are accepted, but processing resumes from January4. After portal login, select only needed VMs under Virtual Machines, then ACTION > Power > Start and confirm. Reject unexpected URLs or personal-data requests; no public data circulation or concrete secondary harm has been found.
sources:
- name: University of Tokyo original December 25 disclosure
  url: https://www.u-tokyo.ac.jp/focus/ja/articles/z0310_00005.html
  primary: true
  says: Original scope as of December 22, system-vulnerability intrusion, invalidation/partial suspension, remediation/reporting chronology and user reissue request.
- name: mdx official reproduction and help contact
  url: https://mdx.jp/mdx1/news/11086
  primary: true
  says: Reproduces the university notice and supplies mdx-help@mdx.jp. Same institutional disclosure, not independent corroboration.
- name: mdx December17 limited portal access instructions
  url: https://mdx.jp/mdx1/news/10990
  primary: true
  says: Representative-only minimum-source-IP approval process, no repeat application for approved IPs and processing delay. Earlier December9 text is maintenance-only, not the security disclosure.
- name: mdx December24 operational resumption and holiday conditions
  url: https://mdx.jp/mdx1/news/10777
  primary: true
  says: Operations resumed, portal restrictions/object-storage outage remain, VM start steps and December28 request cutoff with December29–January3 holiday processing delay.
---

The university confirms a December 8 intrusion through a vulnerability in **mdx I**, the shared academic cloud research platform. Its December 25 disclosure describes both leakage and possible leakage, without assigning certainty separately to each listed category. Confirmed exploitation involving credentials and research data supports L4.

As of December 22, the listed scope is user information for **888 people** (project administrator usernames and project names), personal details for **454 people** (some or all of six contact/affiliation fields), **53 authentication records**, and data for **15 of 224 research projects**. These categories can overlap and are not additive. The university has not confirmed highly confidential leakage, research-data alteration, public circulation or concrete downstream harm. It is notifying affected users individually and asks them to reissue invalidated credentials. No global patch version or completed-recovery claim is available in this notice.

The operational history is more specific than the later security notice: portal access resumed under IP restrictions on December17 and operations resumed after December24 maintenance, while object storage remained stopped. The earlier December9 portal notice described emergency maintenance without disclosing intrusion or data leakage; the security disclosure date remains December25.
