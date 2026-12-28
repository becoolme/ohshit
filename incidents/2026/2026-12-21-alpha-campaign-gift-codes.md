---
title: Alpha confirms 30,340 people affected and 31,759 gift codes leaked in campaign-system breach
level: 4
date: 2026-12-21
tags:
- Alpha
- LINE
- data breach
- gift cards
summary: Alpha now identifies 30,340 people across 249 campaigns and 31,759 leaked gift codes. LINE and other integration credentials also leaked. Some codes were misused; affected winners can contact its relief desk. The server remains isolated and will be rebuilt; further scope confirmation is planned for January.
splash: Entrants in affected Alpha-run campaigns, gift-code winners and operators using exposed LINE or other integration credentials.
wipe: Use Alpha’s official relief forms, verify campaign exposure and invalidate leaked credentials; preserve evidence before rebuilding.
inTheWild: 'yes'
inTheWildNote: Alpha confirmed intrusion, code theft and unauthorized redemptions.
timeline:
- date: Dec 16, 2026
  title: Alpha detects unauthorized access and shuts down the affected server
  body: Alpha blocked the electronic-gift integration key. It shut down the server after the attack continued despite initial containment.
- date: Dec 17, 2026
  title: Alpha puts campaigns into maintenance and contacts clients
- date: Dec 18, 2026
  title: Unauthorized redemptions reveal theft of previously issued codes
  body: Alpha also identifies potential exposure of LINE channel credentials and applicant information.
- date: Dec 19–20, 2026
  title: Alpha starts invalidating and reissuing LINE integration credentials
- date: Dec 21, 2026
  title: Alpha publishes its first notice
  body: The company says it will contact affected organizers once scope is determined and discuss replacement or compensation.
- date: Dec 24, 2026
  title: Second report confirms personal-data and configuration exposure
  body: Alpha judges form logs for 23,548 people in 247 campaigns were read, alongside an overlapping 10,000-record campaign dataset. Receipt images, gift codes, API keys and database/LINE-login secrets are also implicated; these figures are not additive.
- date: Dec 27, 2026
  title: Alpha receives the external investigation report
  body: The third report later confirms receipt on this date; some logs and scope questions remain under review.
- date: Dec 28, 2026
  title: Third report revises scope and publishes relief channels
  body: After deduplication and further investigation, Alpha identifies 30,340 people across 249 campaigns and 31,759 leaked value codes, with some misuse. It confirms broader credential exposure and will rebuild rather than reopen the old server.
- date: Jan 2027 (planned)
  title: Further scope confirmation expected
  body: Alpha plans a further report after internal and specialist checks; counts may change. Receipt of the investigation report is not completed remediation or compensation.
checklist:
- title: Verify gift balances and use the official relief route
  hint: Open Alpha’s company notice yourself, then https://ma.popalpha.co.jp/quocardpay for QUO Card Pay misuse; ask the general incident desk about other gift products. Prepare the campaign/desk name, winning date and amount, and inquiry number or original receipt URL. The form asks consent to check usage history and warns replies may take time. Provide details only through that verified form; never publish codes or send them to unsolicited contacts. Preserve the winning notice and misuse evidence; intake does not establish reimbursement.
- title: Check your campaign and personal-data scope
  hint: Use https://ma.popalpha.co.jp/consumer_inquiry or alpha-support@popalpha.co.jp with the organizer. Fields vary by person; ask about your campaign and any receipt-image or questionnaire exposure. Reject unexpected email, SMS or LINE links. Alpha and campaign desks say they will not request IDs, passwords, card/bank details or verification codes to handle this incident.
- title: Reconcile stolen codes and invalidate integration credentials
  hint: Organizers should coordinate with Alpha and the gift issuer on affected campaigns, outstanding codes and unauthorized use, including whether remaining codes can be invalidated. Confirm leaked or potentially exposed LINE login/Messaging API secrets and access tokens, shared campaign settings, database/admin/OS passwords, external API keys and private keys are invalidated or replaced at their issuing systems. Update legitimate consumers and verify old credentials fail; rotation remains in progress.
- title: Preserve evidence and rebuild before reopening
  hint: System owners should preserve affected data and logs, keep the old server disconnected and coordinate Alpha’s rebuild in a new environment with vulnerability remediation and system-wide testing. The vendor will not republish the existing server as-is. Follow individual restart/cancellation decisions; no universal restored-service date or completed compensation total is established.
- title: Use the published holiday support channels
  hint: Alpha’s notice lists 0120-276-033 during December 29–January 4, then the same number on weekdays from January 5; use the notice for hours because no timezone is stated. The ordinary desk is 086-277-4535 and closes December 29–January 4. Alpha prefers the inquiry form when lines are busy.
sources:
- name: Alpha first campaign-system incident report
  url: https://www.popalpha.co.jp/news/post-5324/
  says: Confirms the intrusion, theft and abuse of unused codes, response, and possible LINE exposure.
  primary: true
- name: Alpha second campaign-system report
  url: https://www.popalpha.co.jp/news/post-5335/
  primary: true
  says: December 24 confirms form-log, overlapping campaign data, receipt-image, code and configuration exposure; distinguishes internal LINE identifiers from searchable LINE IDs, gives containment and relief plans.
- name: Alpha third campaign-system report
  url: https://www.popalpha.co.jp/news/post-5366/
  primary: true
  says: December 28 gives deduplicated 30,340 people/249 campaigns, 31,759 leaked codes, broader credential exposure, report receipt December 27, rebuilding, relief contacts and remaining scope review planned for January.
- name: Alpha official incident contact directory
  url: https://www.popalpha.co.jp/news/post-5354/
  primary: true
  says: December 28 lists general and gift-code forms, ordinary and holiday phone support and January 5 onward availability. Same company origin, not independent corroboration.
- name: Alpha official QUO Card Pay inquiry form
  url: https://ma.popalpha.co.jp/quocardpay
  primary: true
  says: 'Read-only verification of the form: QUO Card Pay scope, campaign/date/amount and inquiry number or receipt URL, usage-history consent and possible reply delay; nothing submitted.'
updated: '2026-12-28'
---

Alpha’s December 28 third report replaces its earlier uncertainty about personal data with **30,340 affected people across 249 campaigns**, after deduplication and additional checks. The company also reports **31,759 leaked gift value codes**, some saved into apps by unauthorized third parties. These are different measures: leaked codes are not redeemed-code counts or a monetary loss total. Confirmed personal-data exposure at this scale now supports L4, alongside the previously confirmed intrusion and code misuse.

The December 24 report identified 23,548 people in form logs submitted January 1–December 16, 2026 plus an overlapping 10,000-record campaign dataset. Do not add those older figures to the revised total. Possible fields now include names/readings, postal codes, addresses, telephone numbers, emails, sex, age, LINE integration identifiers, questionnaire answers (sometimes membership numbers or birth dates), and receipt or other images. Fields differ by person. Separately from that personal-data count, Alpha confirms exposure of system-assigned LINE user identifiers without a total. These differ from user-chosen searchable LINE IDs. The server did not collect or retain payment data such as card or bank-account details. Additional unreviewed logs mean scope and counts may still change.

The 10,000-record dataset contained email, questionnaire answers and receipt-image filenames, not the image files, names, addresses or gift codes; actual receipt images were read in some other campaign records.

The vendor says multiple vulnerabilities were exploited together. Its second report specifically describes abuse of an image-display function to read logs and receipt images. It confirms exposure of LINE integration credentials across multiple campaigns and related campaigns sharing settings, plus database/admin credentials and external-service API/private keys. Credential invalidation and replacement remain underway. No CVE, patched release or complete technical indicator set is supplied.

The original December 16 gift API-key block and server shutdown remain relevant: stolen codes could be abused after the key was blocked. Its initial check found no unauthorized issuance; that historic finding does not negate theft or misuse of existing codes. The first report’s three-year unused-code description is superseded by the later finding of codes in integration logs and databases across multiple campaigns. The old server stays completely disconnected; Alpha will preserve data, rebuild in a new environment and conduct vulnerability testing rather than reopen it unchanged.

Alpha received the external investigation report on December 27, but final internal/specialist reconciliation is planned for January. Other electronic-gift/coupon impacts remain under review. Individual notices and regulator/police reporting continue; none should be assumed complete. Its QUO Card Pay relief form now accepts affected winners’ inquiries; other gift-product cases should be checked with the general incident desk. This does not establish completed reimbursement, final loss or universal service restoration.
