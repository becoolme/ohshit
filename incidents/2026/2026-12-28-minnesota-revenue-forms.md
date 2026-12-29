---
title: Minnesota Revenue warns website form submissions may have been accessed
level: 3
date: '2026-12-28'
tags:
- Minnesota Revenue
- website forms
- personal data
ecosystems: []
summary: Minnesota Revenue warns of possible access to public-website form data, including submissions containing tax IDs or Social Security numbers. Individual notices and the completed investigation report are still pending.
splash: People who submitted public-website forms, including Contact Us and educational registrations.
wipe: Identify submitted fields, verify notices through official contacts and follow the agency’s credit-report resources.
inTheWild: unknown
inTheWildNote: Agency reports possible unauthorized access; confirmed exfiltration is not established.
cves: []
fixed: []
timeline:
- date: Dec 15, 2026
  title: Potential administrative access identified
  body: Discovery date, not an established attack start. The agency notified its hosting vendor and worked with MNIT on response and security enhancements.
- date: Dec 28, 2026
  title: Agency discloses potential form-data access
  body: Initial submission counts are approximate; individual notification is planned in the coming weeks.
- date: '~'
  title: Individual notices and final investigation report pending
  body: Notices will explain how to request the completed report and provide credit-report protection resources.
checklist:
- title: Identify what you submitted through public forms
  hint: Check your saved Contact Us messages or educational-registration confirmations. Record which fields you supplied; avoid resending SSNs or tax IDs merely to ask whether a submission is affected.
- title: Verify incident notices through known agency contacts
  hint: The agency plans individual notices in the coming weeks. Its general fraud guidance lists 651-296-3781 and 1-800-652-9094 to verify suspicious contacts. Reach the official website yourself; do not reply to unsolicited requests for personal information or follow suspicious message links.
- title: Follow individual notices and retain investigation records
  hint: Keep notices and suspicious messages. Use the credit-report resources supplied in your notice and its instructions to request the full investigation report once complete. The announcement does not promise a specific monitoring package or say notification is finished.
sources:
- name: Minnesota Revenue original incident announcement
  url: https://www.revenue.state.mn.us/press-release/2026-12-28/minnesota-department-revenue-discovers-unauthorized-access-public-website
  primary: true
  says: December 28 announcement describes possible public-form access, approximate submission counts, an isolated system, response with MNIT and forthcoming individual notices.
- name: Minnesota Revenue general fraud and scam guidance
  url: https://www.revenue.state.mn.us/fraud-and-scam-alerts
  primary: true
  says: Standing guidance last updated September 29, 2025 provides contact-verification numbers and phishing precautions; it is not a new incident-scope finding.
---

Minnesota Revenue disclosed possible access to data from its public website’s submission forms on **December 28**. It detected potential administrative access on **December 15**, which does not establish when an attack began. Contact Us and educational registrations are examples of affected form types.

Initial analysis found approximately **1,200 submissions containing state or federal tax IDs**, **300 containing Social Security numbers**, and **20,000 containing a name and email address without other identifiable information**. These are submissions, not unique people; overlap is unspecified. Confirmed copying, the precise access window and the root cause remain unestablished.

The agency says the incident concerned an isolated system. MNIT’s review found no other state systems compromised. This does not establish a breach of tax-filing systems. The hosting vendor was notified and security enhancements undertaken; individual notices and the completed report remain pending. L3 reflects the potential exposure of sensitive submissions through a public state service, while the investigation has not established a mass confirmed leak. No CVE or fixed software version is identified.
