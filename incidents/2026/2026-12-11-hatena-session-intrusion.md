---
title: Hatena confirms session theft and 128 account impersonations through a Blog flaw
level: 4
date: '2026-12-11'
tags: [Hatena, session theft, data breach, SaaS]
summary: Hatena confirms 128 account impersonations after attackers abused Blog’s external-URL fetching feature. Up to 18,835 users may have had communications information read; 79,574 precautionary logouts are not a victim count. Passwords and card numbers were not read. Sessions and affected posting secrets were invalidated.
splash: Notified Hatena users, including some with private posts or other service data accessed; affected groups overlap.
wipe: Log in again through Hatena, check account changes and your notice, and verify invalidated posting integrations with official support.
inTheWild: 'yes'
inTheWildNote: Hatena confirms exploitation and 128 impersonated accounts; potential exposure is broader.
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
checklist:
- title: Sign in again and verify your individual notice
  hint: Open Hatena directly; the invalidated sessions no longer work. Password changes are not mandatory because passwords were not read; if needed, use https://accounts.hatena.ne.jp/password/forget. A logout alone does not prove exposure. Ask cs@hatena.ne.jp or the official support desk whether you are affected.
- title: Review changes and restore legitimate integrations carefully
  hint: Check article lists, profiles, external-service connections and email-notification settings. Report unfamiliar changes and ask support about posting API keys/email addresses invalidated December 8–9 and private Fotolife URLs revoked/reissued December 9. Preserve your notice and discrepancies; do not keep using invalidated secrets.
- title: Verify messages through the published support channels
  hint: Incident notices use cs@hatena.ne.jp; support replies use support@hatena.zendesk.com. Independently open https://hatena.zendesk.com/ rather than trusting a sender name alone. Hatena will not request your password or card information for this incident. Detailed contact for confirmed unauthorized operations follows further investigation.
sources:
- name: Hatena complete December 11 incident disclosure
  url: https://hatena-announce.hatenastaff.com/entry/2026/12/11/163000
  primary: true
  says: Describes the URL-fetch flaw, session abuse, overlapping exposure categories, confirmed changes, completed containment and remaining work, and customer response instructions.
---

An external-URL fetching flaw in Hatena Blog let an intruder reach internal systems. A status page exposed in-flight request details without internal authentication; some URLs contained session information. The intruder impersonated **128 users**, including one employee, and accessed employee administration and search data. Hatena attributes the cause to its systems, not the employee’s device or actions. Confirmed exploitation and account misuse support L4; no CVE or customer-installable patch is supplied.

The December 11 categories overlap: up to **18,835** users’ communications information may have been read, including **4,102** whose inclusion cannot be determined; **92** users’ registration information was viewed through employee administration, with payment history for two; and up to **2,170** users’ draft-post information was read from search data. Do not add these groups or treat **79,574 preventive logouts** as confirmed victims.

Read data included IPs/URLs and some account settings or login history. Search access retrieved **381 draft bodies from 200 blogs**, about **2,900 draft identifiers**, **80 published posts**, and public anonymous-diary content without author-identifying Hatena IDs in that database. Some retained deleted posts were included. Other accessed material included private bookmarks/images and posting secrets. Up to **52 users’ complete blog data, including drafts, was exported**; three users’ posts were rewritten, with other posting/deletion/settings operations in six accounts. Passwords and card numbers were not read; Hatena reports no unauthorized paid-plan transactions.

Hatena repaired the fetch control, removed/restricted the internal status page, ended session-bearing URLs and strengthened database access. Additional employee-admin authentication/source restrictions, monitoring/audit improvements and removal of retained deleted-post data remain followup work; containment is not completion of every measure or individual notice.
