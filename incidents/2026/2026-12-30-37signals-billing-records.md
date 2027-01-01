---
title: 37signals exposed 75,868 billing accounts through a key published in Fizzy code
level: 4
date: 2026-12-30
updated: 2027-01-01
tags: [37signals, data breach, leaked key]
summary: "37signals confirms that a publicly exposed internal key was used to read 75,868 accounts belonging to 73,201 people across Basecamp, HEY, Fizzy and older products. Billing details were included; two notes held bank account numbers. The key was revoked, but about 10,700 owners remain unreachable and older access cannot be excluded."
splash: Owners of affected Basecamp, HEY, Fizzy and legacy-product accounts, including closed accounts and some invoice recipients.
wipe: Check the official account-specific notice or contact privacy@37signals.com; verify invoices and payment requests independently.
inTheWild: yes
inTheWildNote: 37signals confirms unauthorized billing-record reads using its exposed internal key.
timeline:
  - date: Jun 19, 2025
    title: Development and production share Fizzy's billing key
    body: The postmortem says the key could access real billing accounts across products and could be used from anywhere on the internet.
  - date: Nov 26, 2025
    title: The key is added as a development default in Fizzy code
    body: Staff believed the key worked only in development and did not test that assumption.
  - date: Dec 2, 2025
    title: Fizzy's source is made public with the key included
    body: On December 3, a scanner exception labeled it development-only; that change was merged without review instead of replacing the key.
  - date: Dec 30, 11:02 UTC
    title: Unauthorized account reads begin
    body: The last account was read at 13:14 UTC. Monitoring alerted one person at 12:51; the on-call team received the warning at 13:30.
  - date: Dec 30, 13:45 UTC
    title: The key is replaced and the old value stops working
    body: At 16:02, billing product keys were restricted to company networks; at 16:28 the exact affected-account list and outside-network alerts were ready. Request evidence was preserved at 16:42, the revoked key removed from source at 17:04, and unusual-use alerts added at 19:10.
  - date: Dec 30, 22:06 UTC
    title: Public notice and account-owner emails begin
    body: The final enumerated scope is 75,868 accounts belonging to 73,201 people. Reports to Danish and German authorities followed that evening.
  - date: Dec 31, 2026
    title: Reachable-owner emails and product-key restrictions are completed
    body: 62,129 reachable owners were emailed by 01:10 UTC; 363 closed-HEY owners at alternative addresses and 252 invoice recipients were emailed by 11:26. About 10,700 owners remained unreachable. Key capabilities were reduced at 14:38; product scoping completed for other keys at 14:41 and Basecamp 2 at 20:10. Peru's authority was notified at 20:35.
  - date: Jan 1, 12:52 UTC
    title: Technical postmortem is published
    body: It identifies two notes containing bank account numbers, says both people were emailed, and distinguishes changed attacker-created accounts from unchanged customer accounts. Detailed logs cover only about a month; longer traffic counts do not exclude earlier access.
  - date: Jan 1, 22:20 UTC
    title: Revised postmortem reports completed FBI, regulator and Fizzy-scanner work
    body: The company reports filing with the FBI through IC3 at 19:38, hardening Fizzy's scanner at 20:29 and reporting to Romania at 22:04 as its last EU/EEA authority. Other final regulator reports, follow-up updates to those authorities, repository-wide scanning and environment-specific replacement keys remain pending.
  - date: Jan 2, 2027 (planned)
    title: Remaining authority notifications are targeted
    body: This remains a target for the last reports, including Canada's federal privacy commissioner, whose online form was down on January 1. It is not a claim that every authority has already been notified.
  - date: Jan 8, 2027 (planned)
    title: Follow-up reports to regulator recipients are targeted
    body: The revised postmortem plans an update to each authority receiving its incident reports by this date; this is separate from customer-owner emails.
  - date: Jan 15, 2027 (planned)
    title: Closed-account data cleanup is targeted
    body: Deletion has billing, investigation and legal-claim exceptions; retained records are to lose personal details. Database backups keep copies for about three further weeks, and the test copy is also to be replaced.
checklist:
  - title: Confirm which account details were exposed
    hint: Independently open https://37signals.com/notice/2026-12-30 and compare it with the account owner's notice, whose subject resembles Your Basecamp account details were exposed. The individual email lists the data accessed for that account. Ask the account owner if you administer a shared organization. If uncertain, contact privacy@37signals.com; no email does not establish safety, especially for a closed HEY address.
  - title: Verify billing messages and payment destinations independently
    hint: Names, plans, invoice amounts, billing addresses, partial card details and notes may support convincing phishing. Check unexpected invoices or payment-change requests through a known product or contact channel, not links in the message. 37signals says it never requests a password or card number by email. Two notes contained bank account numbers and both affected people were contacted; that does not mean every account exposed a bank number.
  - title: Apply account-specific guidance without assuming content or password theft
    hint: The company says passwords, full card numbers and product content were not read, and its notice requires no general account change. Preserve suspicious messages and relevant billing records; use official privacy support for individual concerns. Do not infer a need for universal password resets or card replacement from partial card metadata alone, or assume that the inability to charge a card eliminates phishing risk.
  - title: Track final scope, remaining notifications and deletion completion
    hint: Revisit the linked postmortem. About 10,700 owners could not be reached. The company now reports its EU/EEA authority notices and FBI filing complete; the last other regulator reports are targeted by January 2 and updates to all authorities by January 8. Canada's federal privacy commissioner remains among the pending reports because its form was down. January 15 cleanup retains billing/investigation/legal-claim exceptions and a roughly three-week backup tail. Fizzy's per-change billing-key scanner now rejects ignore notes; scanning every public repository and replacing all product keys with production/nonproduction-specific keys remain planned.
sources:
  - name: 37signals original customer notice
    url: https://37signals.com/notice/2026-12-30
    primary: true
    says: Describes approximately 76,000 affected accounts across products, complete data categories, the revoked key, account-specific notices and privacy contact, phishing advice and the limits of one month of logs.
  - name: 37signals technical postmortem, January 1 revision
    url: https://37signals.com/notice/2026-12-30/post-mortem
    primary: true
    says: Updated January 1 at 22:20 UTC; provides exact account/owner counts, two bank-number notes, a UTC timeline, completed access restrictions, FBI filing, EU/EEA notices and Fizzy scanner changes. Distinguishes these from remaining regulator reports, January 8 authority updates, January 15 cleanup, all-repository scanning and replacement keys that identify their environment.
---

37signals attributes the breach to its own credential-handling failures. Fizzy's development and production environments shared a billing key, that key was committed as a local-development default, and the code became public on December 2, 2025. A staff member noticed the suspicious key, but the team trusted an untested development-only assumption and allowed the secret scanner to ignore it. The production key was reachable from the public internet and authorized records for all products, making a Fizzy credential failure affect Basecamp, HEY and legacy products too. This is not a new software CVE or an incident confined to Fizzy users.

The original notice rounded the population to 76,000 accounts. The January 1 postmortem specifies **75,868 accounts belonging to 73,201 people**, not 75,868 separate victims. Of those accounts, 43,668 were already closed, including 37,707 that had never paid. Every affected record included the owner's name/email and the account's name, plan and opening date. Some also included renewal dates, invoice dates and amounts, last-use time, storage consumption, billing addresses, card brand/last four digits/expiry, invoice-recipient email, custom invoice notes and internal account notes. Two notes contained bank account numbers; the company says it emailed both people. L4 reflects the confirmed scale of account and billing-data access.

37signals says passwords, full card numbers and customer content in its products were not read. The postmortem reports changes only to two accounts created by the actor using the key. One was placed under an old Basecamp account canceled since 2021; the actor also tried to cancel that old account, without changing anything in it. The company found no changes to customers' accounts and no sign of access to billing administration pages. Those statements do not establish that no earlier reads occurred: detailed logs cover about a month. Traffic counts back to November 2025 showed no comparable spike but cannot reconstruct older individual requests.

The old key is now invalid, billing keys are restricted to company networks, each product's key is limited to its own accounts (with the legacy Suite covering its included products), and key capabilities have been reduced. Keys can no longer attach another customer's card or invoices, or remove an account's invoices, card or renewal. Fizzy now requires a separate production key at startup and its source default opens no real data. Alerts for outside-network, unusual and high-volume key use go to on-call teams. The January 1 revision says Fizzy's scanner now recognizes billing-system keys, checks every code change and rejects code notes that suppress a key warning. That does not establish completion of scanning every public repository. These are vendor-reported controls, not proof that copied information has been deleted by its recipient.

The company finished mailing the 62,129 owners it could initially reach, then contacted another 363 closed-HEY owners through backup/forwarding addresses and 252 invoice recipients. About 10,700 owners still have no reachable address. The 22:20 UTC revision adds reports to many more regulators and says Romania's 22:04 report completed its EU/EEA notices. It also reports filing with the FBI through the Internet Crime Complaint Center at 19:38. The last other authority reports remain targeted by January 2, including Canada's federal privacy commissioner because its online form was down on January 1; updates to all authorities are targeted by January 8. These regulator milestones do not establish contact with every affected owner.

Closed-account cleanup remains targeted by January 15 with stated retention exceptions and a roughly three-week backup tail. A cleaned test copy and repository-wide billing-key scanning remain pending. The earlier plan to check development/production key reuse is now a plan to replace every product key with a kind that identifies its production or nonproduction environment; the billing system is to reject keys made for other environments. This is a planned control, distinct from Fizzy's completed scanner changes. Notification, key replacement and cleanup plans must not be presented as completed delivery.
