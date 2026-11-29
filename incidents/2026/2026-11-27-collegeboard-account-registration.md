---
title: College Board confirms account-data access and password resets; CSS Profile is offline
level: 4
date: '2026-11-27'
tags: [College Board, data breach, account security, financial aid]
summary: College Board confirms unauthorized access to account-registration and CSS Profile systems. Attackers accessed basic account data for some users and initiated password resets. New registrations and CSS Profile are unavailable; the affected-user count and financial-aid data scope remain under investigation.
splash: College Board student and professional accounts; CSS Profile applicants affected by the service suspension.
wipe: Verify account changes through official channels, follow targeted reset notices and confirm aid deadlines with each institution.
inTheWild: 'yes'
inTheWildNote: College Board confirms system and account-data access and unauthorized password resets.
cves: []
fixed: []
timeline:
- date: Nov 26, 2026
  title: Students report unexpected password changes
  body: BleepingComputer describes Thanksgiving reports from students and a parent. These reports do not establish when the intrusion began or the number of affected accounts.
- date: Nov 27, 2026
  title: College Board publishes its incident notice
  body: The dated announcement confirms access to account-creation and CSS Profile systems, basic account information and password resets for some users. New accounts and CSS Profile are disabled; existing accounts retain reduced functionality.
- date: Nov 28, 01:30 UTC
  title: Official notice carries an explicit update timestamp
  body: The page labels its update November 27 at 8:30 PM EST. That converts to this UTC time; it does not identify the first publication time or the start of the attack.
- date: Nov 28, 2026
  title: Vendor describes the signup flaw and a separate supplier investigation
  body: College Board tells BleepingComputer the professional-account signup page was exploited, with names and email addresses among the basic account data. It is investigating a possibly linked incident at an unnamed financial-aid storage vendor and plans targeted password resets; the full scope and restoration date remain unknown.
checklist:
- title: Verify unexpected account changes using the official site
  hint: Open collegeboard.org yourself and use its sign-in and account-recovery options. Check unrequested password-change notices and preserve their dates and screenshots. If access or recovery fails, use the official support link instead of an unsolicited message. Change a reused password on other services as a precaution if your College Board password may have been exposed; the notice does not establish password theft for every user.
- title: Prepare for targeted password-reset notifications
  hint: College Board told BleepingComputer it plans resets for affected students, proctors and other professionals, with further resets possible as investigation continues. Verify instructions through the official incident page and your account or support channel. Test administrators should coordinate through their established College Board contacts. Do not treat this plan as proof every account has already been reset or every user notified.
- title: Confirm CSS Profile arrangements before an institutional deadline
  hint: The official CSS Profile home page says the system is temporarily disabled. Keep submission receipts and contact each institution’s financial-aid office through its established website to confirm your application status and any alternate process or extension. College Board told BleepingComputer it is working on solutions; no universal deadline extension or restoration time is announced.
- title: Preserve evidence and assess the actual data involved
  hint: Save suspicious emails, account-change records and support correspondence, and report unexplained activity through College Board’s official support channel. Watch for messages using your name, email or aid application to request credentials or documents; verify them independently. Ask for an account-specific exposure notice before assuming tax documents, Social Security numbers, scores or all submitted aid information were accessed.
sources:
- name: College Board official security incident updates
  url: https://newsroom.collegeboard.org/securityupdate
  primary: true
  says: Dated November 27, updated November 27 at 8:30 PM EST; confirms system and basic account-data access, some password resets, service restrictions and no evidence to date of improper access to the test-score/content repository.
- name: College Board CSS Profile home page
  url: https://cssprofile.collegeboard.org/
  primary: true
  says: Confirms temporary disablement in response to unauthorized activity and links to the official incident notice.
- name: BleepingComputer report and College Board clarifications
  url: https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/
  primary: false
  says: November 28 firsthand reporting and vendor responses describe the professional-signup vulnerability, names/emails, targeted reset plans, deadline assistance and a separate possibly linked vendor incident. Student accounts and vendor statements are attributed, not independent forensic proof.
---

College Board confirms unauthorized access to the systems used by students and education professionals to create accounts and submit CSS Profile financial-aid applications. Basic account information for a subset of users was accessed, and attackers initiated password resets in some cases. Its November 27 notice is the dated public disclosure; the explicit later update clock converts to November 28 at 01:30 UTC. No exact intrusion start or affected-account count is published. Confirmed malicious access and account disruption support L4 without treating the organization’s entire student population as exposed.

In its November 28 response to BleepingComputer, College Board identifies an exploited vulnerability in the professional-account signup page and includes names and email addresses in the affected account data. The public notice does not supply a CVE, patch version, exploit recipe or further prerequisites. Its assessment that sophisticated AI tools were involved remains preliminary; it does not name a tool, attacker or campaign. An email’s reported device location does not establish the attacker’s location.

College Board says it has found no evidence to date of improper access to its repository of test scores and test content. That statement has a defined scope while forensics continue. BleepingComputer separately reports College Board’s account of an incident at an unnamed vendor storing submitted financial-aid information, believed to be connected. Whether the two incidents are connected and what information was accessed remain under investigation. Reports that aid services collect tax and other sensitive documents do not establish that those documents were stolen in this incident.

New account creation and CSS Profile remain unavailable; existing accounts have reduced functionality. College Board reports additional security measures and promises further user guidance, without a public restoration date. Its planned password resets and work on application-deadline solutions, described to BleepingComputer, are ongoing response steps. Families should verify their own institutions’ arrangements rather than assume an extension applies automatically. No general customer-side patch or completed notification campaign is announced.
