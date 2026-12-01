---
title: Aioi Nissay Dowa confirms 1,788 agent-management records leaked after unauthorized access
level: 4
date: 2026-11-30
tags: [Aioi Nissay Dowa, data breach, insurance]
summary: Aioi Nissay Dowa confirms 1,788 records leaked from its agent information management system, including names, birth dates and agent IDs; two also contain email addresses. It detected access and isolated the system October 28. Individual notices are planned; misuse and additional access have not been confirmed.
splash: Former IPA employees and current or former agency sales agents whose records were held in the affected management system.
wipe: Verify affected-record details through official support; reject impersonation messages and follow individual notices.
inTheWild: 'yes'
inTheWildNote: The insurer confirms unauthorized access and forensic evidence of personal-data leakage.
cves: []
fixed: []
timeline:
  - date: Oct 28, 2026
    title: Insurer detects access and isolates the agent-management system
    body: Aioi Nissay Dowa says it disconnected and stopped the system that day to protect information and investigate. The notice does not establish when the intrusion began.
  - date: Nov 30, 2026
    title: Agent-record disclosure confirms leakage and notification plans
    body: The insurer reports 1,788 records containing names, birth dates and agent IDs, including two email-address records. It plans individual guidance as preparations are completed; this publication substitutes for notification where individual contact is difficult. Displayed assessment and support clocks lack an explicit timezone, so no UTC time is inferred.
checklist:
  - title: Check whether the agent-record notice applies to you
    hint: The November 30 notice covers former IPA (Insurance Pro Agent) employees and agents currently or formerly working at the insurer's agencies. It reports 1,788 records, not a verified unique-person count or all policyholders. The two email-address records are included in that total. Confirm your own affected fields through established company or agency channels.
  - title: Verify contact independently before responding
    hint: The insurer warns of impersonation by email, SMS or phone. Do not open links or attachments or enter personal information in response to suspicious contact. Reach the official incident enquiry line independently at 0120-876-067. Published hours are 09:00–17:00 excluding weekends, holidays and the year-end/New Year period; no timezone conversion is supplied by the notice.
  - title: Follow individual guidance and preserve suspicious messages
    hint: Individual notices will be sent progressively once ready; the company uses the public announcement where individual contact is difficult. No notice received is not proof your record was unaffected. Retain suspicious messages and relevant account activity for official support. The source does not publish passwords, payment-card fields, a customer software patch, attack indicators or a blanket reset instruction for this agent system; do not invent those exposures or remedies.
  - title: Track the investigation without treating containment as a final audit
    hint: The company says forensic investigation confirmed leakage and log checks, including related systems, have not confirmed additional unauthorized access or leakage. It reports no confirmed misuse at publication and promises further announcements if new facts emerge. These are dated findings, not proof that copied information was recovered, that misuse cannot occur later or that all services have safely reopened.
sources:
  - name: Aioi Nissay Dowa November 30 agent-management disclosure
    url: https://www.aioinissaydowa.co.jp/corporate/about/news/pdf/2026/news_2026113001536.pdf
    primary: true
    says: One-page original confirms October 28 detection and isolation, forensic leakage finding, affected groups and fields, 1,788 records with two included email records, provisional investigation findings, notification arrangements and incident-specific support.
  - name: Aioi Nissay Dowa earlier policyholder-page disclosure
    url: https://www.aioinissaydowa.co.jp/corporate/about/news/pdf/2026/news_2026112701535.pdf
    primary: true
    says: The two-page PDF itself is dated November 6 despite its URL. It describes November 2 detection at the policyholder page and a different affected population; it does not establish a shared attacker or root cause with the agent-management disclosure.
---

Aioi Nissay Dowa's November 30 announcement confirms personal-information leakage from its agent information management system. It detected unauthorized access on October 28, disconnected and stopped that system the same day, and subsequently confirmed leakage through forensics. The affected groups are former IPA employees and current or former agency sales agents. The insurer reports 1,788 records with names, birth dates and agent IDs; two also include email addresses. The source does not equate records with a deduplicated number of people. Confirmed disclosure of this agent dataset supports L4.

The company says checks of logs, including related systems, have not confirmed additional access or leakage, and no misuse has been confirmed at publication. Neither statement reverses the confirmed leak or guarantees that information cannot be used later. Individual guidance is planned as preparations finish, with this announcement serving as notice where individual contact is difficult. No final notification-completion date or service-restoration confirmation is provided.

This notice identifies a different system, detection date and population from the insurer's earlier policyholder-page disclosure: that PDF is dated November 6 and describes detection on November 2. The November 30 agent notice does not establish whether the incidents share an attacker or technical cause. Do not combine their counts or apply the older policyholder field list and support number to this agent dataset. November 30 is the disclosure date of the agent-record notice; October 28 is detection, not publication. No entry vulnerability, CVE, attack prerequisites, named actor or financial loss is identified.
