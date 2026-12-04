---
title: Foxconn confirms compromised group servers; claimed data theft remains unverified
level: 4
date: '2026-12-02'
tags: [Foxconn, Hon Hai, intrusion, data extortion]
summary: Hon Hai confirms an attack on some group information systems and says compromised servers were secured and vulnerabilities patched. White Armor's claimed 55 GB theft is unverified; affected systems, data scope and initial access remain undisclosed. The company reports normal operations.
splash: Some Hon Hai group information systems; affected facilities, people, partners and data categories are not confirmed.
wipe: Verify any exposure notice with established Foxconn contacts; scope access and rotate credentials only where exposure is established.
inTheWild: 'yes'
inTheWildNote: Hon Hai confirms an attack and compromised servers in its December 2 filing.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026
  title: Hon Hai publicly confirms the intrusion
  body: The regulatory filing says the response team secured compromised servers and patched relevant vulnerabilities, with further inspection and stronger protections planned. It repeats White Armor's 55 GB claim without confirming the alleged theft. The filing gives no attack-start or containment time.
checklist:
- title: Establish whether your information or integration is affected
  hint: Ask your previously established Foxconn or Hon Hai business, HR or security contact for a system-specific notice. The filing does not identify affected facilities, accounts or record types. Treat claims naming an employer, supplier or customer as unverified until that scope is confirmed.
- title: Investigate and contain any confirmed exposure
  hint: If your organization receives a credible exposure notice, preserve relevant access and integration logs and identify the affected accounts, secrets and data. Revoke exposed credentials and sessions, issue replacements, update dependent services and verify old access fails. These are conditional response recommendations, not a company-wide reset instruction or a published Foxconn remediation recipe.
- title: Verify sensitive requests through existing channels
  hint: Independently confirm unexpected recruitment, payment, credential-reset or file-sharing requests with a known contact. Keep suspicious messages for your security team. The filing provides no CVE, fixed release, hunting indicators, completed investigation or individual notification schedule; monitor later company notices rather than assuming the reported server patching closes every exposure.
sources:
- name: Hon Hai original RNS announcement metadata
  url: https://www.londonstockexchange.com/en/news/article/HHPD/statement-on-cyberattack-on-certain-group-systems/0fd2-46-22-0b-29-4516a5
  says: December 2 announcement, RNS 6418F. The public page exposes metadata but gates the body behind an investor declaration; the full filing was read in the public syndicated copy below.
- name: Hon Hai RNS 6418F — public syndicated filing
  url: https://www.lse.co.uk/rns/statement-on-cyberattack-on-certain-group-systems-zcts2jpfhep6t7c.html?mobile_view=desktop
  primary: true
  says: Complete company filing read on London South East, a syndication site distinct from the London Stock Exchange. Confirms compromised servers, patching, continuing inspection and normal operations; the 55 GB figure is explicitly an attacker claim.
- name: Hon Hai MOPS filing — public Chinese copy
  url: https://chbfund.moneydj.com/z/zf/zfz/zfzNStkCHB1_B4ADE5ED-AE20-4057-9580-ACB5BABB9201.djhtm
  primary: true
  says: Complete December 2 company filing with the same seven numbered sections. Says IT services are normal with no financial or business impact. Same company origin as the RNS text, not independent corroboration.
- name: SecurityWeek reporting on the earlier extortion claim
  url: https://www.securityweek.com/foxconn-confirms-server-hack-amid-15-million-extortion-attempt/
  says: Reports an unverified November 29 leak-site listing and December 2 company confirmation; could not independently establish that offered sample data came from Foxconn.
---

Hon Hai, also known as Foxconn, confirms that some group systems were attacked and servers compromised. This is rated **L4 for a confirmed intrusion**, not for a proven mass leak. The company says its response team secured the servers and patched vulnerabilities, while inspections continue. It reports normal operations and no financial or business impact; that does not establish the final data scope.

The **55 GB** figure belongs to White Armor's allegation, repeated in the filing. It is not a confirmed stolen-data total or victim count. Neither the affected locations nor the access method, software versions, data categories or notification progress is disclosed. There is no basis here to infer compromise of customers' systems or a poisoned manufacturing supply chain.

December 2 is the company's public confirmation date. SecurityWeek reports an earlier, unverified November 29 leak-site claim; that allegation is separate from the verified intrusion disclosure. Do not confuse this incident with Foxconn's separately reported May attack or treat every extortion claim as independently validated.
