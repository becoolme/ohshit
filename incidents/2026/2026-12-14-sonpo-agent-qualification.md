---
title: Japan’s general insurance association confirms a breach of its agent qualification system
summary: The General Insurance Association of Japan confirmed unauthorized acquisition of insurer user information. Its maximum estimate is 20,868 registered records across 18 insurers. Information about 11 agents may also have been viewed.
splash: Insurance company users and agents in Japan’s agent and qualification information system
wipe: Follow insurer notifications and the exam site’s restart guidance. Review unauthorized access with your security team.
inTheWildNote: The association confirmed unauthorized logins and acquisition of insurer user data.
level: 4
date: '2026-12-14'
tags:
- data-leak
- insurance
- japan
inTheWild: 'yes'
timeline:
- date: '2026-12-09'
  title: Unauthorized logins detected
  body: The association detected unauthorized logins involving several agent accounts. It paused the system at about 18:30 JST.
- date: '2026-12-14'
  title: Data breach disclosed
  body: The association confirmed that insurer user information had been obtained and reported that information about 11 agents may have been viewed.
- date: '2026-12-16'
  title: Restart scheduled
  body: The exam site scheduled service resumption for December 17 at 17:00 JST (08:00 UTC).
checklist:
- title: Handle suspected account misuse
  hint: Coordinate with your insurer’s security team to preserve sign-in and administrative logs. Reset confirmed compromised credentials, revoke sessions where supported and replace reused passwords elsewhere.
- title: Check notices with your insurer
  hint: Affected agents are being contacted through their current insurer. The public notice serves as notification for former agents who cannot be reached individually. Confirm unexpected requests with the insurer through a known number.
- title: Change your qualification system password after reopening
  hint: The association asks users to change their password via the official system. Use the individual sign-in page’s reset option if needed. Replace reused or similar passwords on other services now.
- title: Confirm exam arrangements
  hint: Use the exam site’s restart notice. For an imminent exam without an admission slip, consult your insurer or the exam contact center for venue, time or IBT key code. Reapply after reopening if a pending application was cancelled. The general exam qualification deadline extends one month automatically for users due to expire in December 2026 who have not passed by month-end.
sources:
- name: General Insurance Association of Japan incident disclosure
  says: Describes unauthorized account use and the separate scopes for insurer users and agents.
  url: https://www.sonpo.or.jp/news/release/2026/cbqhip0000000lfp-att/261214_01.pdf
  primary: true
- name: Association exam service status
  says: Gives the scheduled restart, individual contact and exam arrangements.
  url: https://www.sonpo-dairiten.jp/oshirase/maintenance_20261209.html
  primary: true
- name: Association notice to affected agents
  says: Specifies 11 agents and explains whom the public notification covers.
  url: https://www.sonpo-dairiten.jp/oshirase/incident20261214.html
  primary: true
- name: Association service restart instructions
  says: Requests password changes and confirms the automatic qualification extension.
  url: https://www.sonpo-dairiten.jp/oshirase/bosyuninnsikaku20261216.html
  primary: true
---

The association and 41 insurers operate the system. The association suspects the account credentials used to sign in had already been obtained outside the system. It confirmed a system flaw allowed unauthorized access to insurer-user administration and acquisition of insurer-user data. The disclosure gives no public vulnerability identifier, patch version or final root cause.

Up to 20,868 registered insurer-user records across 18 companies were in scope, including user IDs, names and email addresses. This is a record count. Information about 11 agents, including agent IDs, names, dates of birth, sex and email addresses, may have been viewed. The system holds no policyholder information. The association says group lookup of agent information will stay disabled after reopening.
