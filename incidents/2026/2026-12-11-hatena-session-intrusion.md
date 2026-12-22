---
title: Hatena revises Blog incident scope to 129 confirmed account impersonations
level: 4
date: '2026-12-11'
updated: '2026-12-22'
tags: [Hatena, session theft, data breach, SaaS]
summary: Hatena confirms 129 account impersonations and up to 18,893 users with possible communications exposure. It identified 217 people whose draft bodies were read from the search database. Passwords and card numbers were not read. Sessions and affected posting secrets were invalidated.
splash: Notified Hatena users, including some with private posts or other service data accessed; affected groups overlap.
wipe: Log in again through Hatena, check account changes and your notice, and verify invalidated posting integrations with official support.
inTheWild: 'yes'
inTheWildNote: Hatena confirms exploitation and 129 impersonated accounts.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026
  title: Earliest recorded access through the URL-fetching feature
  body: The flaw allowed access to internal servers and search data. Session information in some request URLs enabled impersonation, including one employee account.
- date: Dec 7, 2026
  title: Monitoring detects suspicious operations
  body: Hatena begins responding and invalidates potentially exposed user sessions and all employee sessions over December 7–8.
- date: Dec 8, 2026
  title: Feature repaired and sessions disabled
  body: Hatena suspends the feature, repairs it and resumes it that day. By then 79,574 users were logged out preventively; this is not the exposed-user total. Affected posting API keys and email addresses are invalidated December 8–9.
- date: Dec 9, 2026
  title: Private-image URLs revoked and reissued
  body: Hatena also consults police. Internal search-database access restrictions are strengthened December 8–10; further administrative-authentication and logging work remains planned.
- date: Dec 11, 2026
  title: Security disclosure and regulatory reporting
  body: Hatena publishes its findings and contacts affected users. The December 8 feature-outage notice did not disclose the security cause; detailed individual findings remain subject to investigation.
- date: Dec 22, 2026, 08:30 UTC
  title: Hatena revises the scope and explains the notification changes
  body: It raises confirmed account impersonations to 129 and possible communications exposure to 18,893 users, and identifies 217 people whose draft bodies were read from the search database.
checklist:
- title: Sign in again and verify your individual notice
  hint: Open Hatena directly; the invalidated sessions no longer work. Password changes are not mandatory because passwords were not read; if needed, use https://accounts.hatena.ne.jp/password/forget. A logout alone does not prove exposure. Ask cs@hatena.ne.jp or the official support desk whether you are affected.
- title: Review changes and restore legitimate integrations carefully
  hint: Check article lists, profiles, external-service connections and email-notification settings. Report unfamiliar changes and ask support about posting API keys/email addresses invalidated December 8–9 and private Fotolife URLs revoked/reissued December 9. Preserve your notice and discrepancies; do not keep using invalidated secrets.
- title: Verify messages through the published support channels
  hint: Incident notices use cs@hatena.ne.jp; support replies use support@hatena.zendesk.com. Independently open https://hatena.zendesk.com/ rather than trusting a sender name alone. Hatena will not request your password or card information for this incident. Newly affected users should check for corrections or a new notice and review their account settings. Blog subscribers and commenters need no procedure solely because they did not receive email. Use official support to ask about your own scope.
sources:
- name: Hatena complete December 11 incident disclosure
  url: https://hatena-announce.hatenastaff.com/entry/2026/12/11/163000
  primary: true
  says: Describes the URL-fetch flaw, session abuse, overlapping exposure categories, confirmed changes, completed containment and remaining work, and customer response instructions.
- name: Hatena December 22 investigation update
  url: https://hatena-announce.hatenastaff.com/entry/2026/12/22/173000
  primary: true
  says: Revises affected counts and fields, limits confirmed draft-body reads, and sets out corrected notifications and customer actions.
---

An external-URL fetching flaw in Hatena Blog let an intruder reach internal systems. A status page exposed in-flight request details without internal authentication; some URLs contained session information. Hatena initially identified **128 impersonated users**, including one employee. It confirmed one more in its December 22 update. The intruder also accessed employee administration and search data. Hatena attributes the cause to its systems, not the employee’s device or actions. Confirmed exploitation and account misuse support L4; no CVE or customer-installable patch is supplied.

The December 11 categories overlap: up to **18,835** users’ communications information may have been read, including **4,102** whose inclusion cannot be determined; **92** users’ registration information was viewed through employee administration, with payment history for two; and up to **2,170** users’ draft-post information was read from search data. Do not add these groups or treat **79,574 preventive logouts** as confirmed victims.

Hatena’s December 11 notice also listed IPs and URLs, some account settings and login history. It reported that search access retrieved **381 draft bodies from 200 blogs**, about **2,900 draft identifiers**, **80 published posts**, and public anonymous-diary content without author-identifying Hatena IDs in that database. Some retained deleted posts were included. Other accessed material included private bookmarks/images and posting secrets. Up to **52 users’ complete blog data, including drafts, was exported**; three users’ posts were rewritten, with other posting/deletion/settings operations in six accounts. Passwords and card numbers were not read; Hatena reports no unauthorized paid-plan transactions.

Hatena repaired the fetch control, removed/restricted the internal status page, ended session-bearing URLs and strengthened database access. Additional employee-admin authentication/source restrictions, monitoring/audit improvements and removal of retained deleted-post data remain followup work; containment is not completion of every measure or individual notice.

**December 22 update.** Hatena revised the possible communications-information exposure from 18,835 to **18,893** users and confirmed **129** impersonated users. A new-registration list contained data for **119** people, up from 100, including Hatena and internal account identifiers, main blog names and internal blog identifiers, and account status. About **6,700** users’ blog subscription details were viewed, including Hatena IDs, the names of subscribed blogs (including private blogs) and subscription start times. Hatena identified **24** registered commenters and up to **13** commenters without a Hatena ID whose comments appeared in exported blog articles. Registered commenters’ data included comment text, Hatena IDs and timestamps. For commenters without an ID, the fields included comment text, name, email address, URL and timestamp. For two of the latter, posting IP addresses were also viewed.

The revised search-database cohort is **2,175** people, including authors omitted from the earlier estimate. Hatena confirmed draft bodies were read for **217**. For the roughly 2,000 others, it found at most draft and blog identifiers, or could not confirm a read. It did not confirm draft titles or bodies were read for that group. The revised categories overlap and are not a unique-victim total.

Hatena notified newly identified users in the communications cohort on December 21 and plans further individual and corrected notices. It reports no further intrusion after the December 8 fix and may invalidate sessions or reissue affected URLs or keys without advance notice to prevent further misuse. It had not confirmed additional public disclosure, misuse or unauthorized paid-plan transactions as of the update.
