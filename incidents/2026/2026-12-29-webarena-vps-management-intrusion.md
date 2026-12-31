---
title: WebARENA VPS Cloud shuts down after management-system intrusion; 731 contracts in scope
level: 4
date: 2026-12-29
tags: [NTTPC, WebARENA, hosting, credentials]
summary: NTTPC confirms a WebARENA VPS Cloud management-system intrusion and suspension from December 28. Information for 731 contracts may have been accessed, including service credentials. Servers and paid backups are inaccessible; backup delivery, cause and reopening remain undecided ahead of a January 31 service-end plan.
splash: WebARENA VPS Cloud customers; 731 contracts are in the possible information-exposure scope, not a count of people.
wipe: Change passwords reused elsewhere, verify your individual notice and ask NTTPC about backup delivery and migration before the planned service end.
inTheWild: 'yes'
inTheWildNote: NTTPC confirms unauthorized access to the VPS Cloud management system.
cves: []
fixed: []
timeline:
  - date: Dec 28, 2026
    title: Management system accessed and VPS service suspended
    body: NTTPC reports unauthorized access followed by emergency suspension that day. The notice gives clock times without an explicit timezone, so no UTC times are inferred here.
  - date: Dec 29, 2026
    title: Notice identifies 731 contracts and unavailable backups
    body: Possible exposure includes alert-recipient emails, service authentication information and server details. Paid backup retrieval is stopped and delivery feasibility is under investigation; reopening has not been decided.
  - date: Dec 30, 2026
    title: Support FAQ distinguishes management access from VPS data impact
    body: NTTPC says the confirmed intrusion concerns its management system. Impact on data inside customers’ virtual servers remains under investigation; urgent server/backup data delivery is still unconfirmed.
  - date: Jan 31, 2027 (scheduled)
    title: Previously planned service termination
    body: NTTPC warns the incident may affect customers preparing their migration. This future date does not promise that service or backup access will resume first.
checklist:
  - title: Change passwords reused on other services
    hint: NTTPC recommends changing other services' passwords if they match the affected VPS service credentials. Use each service's trusted settings and unique replacements; ask NTTPC which authentication information is involved in your individual notice.
  - title: Verify your contract's notice and report suspicious contact
    hint: Open the original NTTPC notice independently and use its linked incident form at https://help.arena.ne.jp/hc/ja/requests/new?ticket_form_id=46133918273047. The support page’s listed response hours exclude weekends, public holidays and January 1–3. Avoid links and attachments in unsolicited incident emails. The notice says individual emails are being sent, not that all notices are complete.
  - title: Confirm backup availability and migration arrangements
    hint: Ask the incident desk whether and how your data can be supplied. Both VPS access/operations and the paid backup option are stopped; backup retrieval is unavailable and delivery is unconfirmed. Account for the planned January 31, 2027 service termination without assuming either recovery or permanent data loss.
  - title: Follow a verified restart decision before resuming workloads
    hint: NTTPC says it will decide on reopening after investigating the entry route and confirming safety. Preserve your contract identifiers, notices and existing independent backups for support. No public patch, restart date or completed root-cause investigation is announced.
sources:
  - name: NTTPC December 29 VPS Cloud incident notice
    url: https://www.nttpc.co.jp/press/important/2026/12/202612291001.html
    primary: true
    says: Confirms management-system intrusion, possible information exposure for 731 contracts, credential-risk guidance, suspension and backup uncertainty, planned service termination and dedicated customer form; credit-card information is excluded.
  - name: WebARENA support notice and FAQ, updated December 30
    url: https://help.arena.ne.jp/hc/ja/articles/46162166825879
    primary: true
    says: Clarifies that confirmed access is to the operator management system; data inside customer VPS instances remains under investigation. Urgent server/backup data delivery is not yet confirmed. Same vendor origin; response hours also exclude weekends and public holidays.
---

NTTPC confirms an intrusion into the **WebARENA VPS Cloud management system**, with customer-information access and external disclosure still described as possible. The 731 figure counts contracts, not unique customers or people. Potential fields are monitoring-alert recipient emails, service authentication information, IP addresses and server names. Credit-card information is excluded. Confirmed intrusion with possible credential exposure at a hosting provider supports L4.

The December 30 support FAQ distinguishes the confirmed management-system access from the still-unresolved impact on data inside customers’ VPS instances. The service and its paid backup option are suspended. NTTPC is preserving logs and investigating the cause, exact exposure and whether backup data can be delivered. The outage may obstruct migration before the already planned January 31, 2027 termination. Unavailable retrieval does not establish that backups were destroyed.

This management-system notice is separate from the [SuiteX/SuiteS content-access and outage notice](/incidents/webarena-suitex-content-intrusion/). The vendor has not established a shared entry route or attacker. Do not apply this notice's contract count or credential scope to that other service.
