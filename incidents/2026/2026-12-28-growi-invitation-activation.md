---
title: GROWI invitation API lets restricted users reactivate their own accounts
level: 3
date: 2026-12-28
tags: [GROWI, authorization, wiki]
summary: GROWI 1.0.0–8.0.11 lets users with a live login session remove account restrictions through its invitation API. Upgrade to a current release (8.0.12 first fixes this flaw), then inspect and repair changed accounts. Suspected exploitation is reported, but unconfirmed; a successful API call leaves no audit-log entry.
splash: GROWI 1.0.0–8.0.11 accounts with live sessions, including pending, suspended, read-only and some deleted accounts.
wipe: Upgrade to a current release, review active/read-only accounts, and repair unauthorized account changes; 8.0.12 first fixes this flaw.
inTheWild: disputed
inTheWildNote: JVN relays suspected exploitation; the developer has not confirmed it.
cves:
  - id: CVE-2026-158844
    score: 8.6
    name: Missing authorization in invitation activation
    description: An account with a login session can activate itself without being invited, bypassing administrator restrictions. JVN rates this 8.6 in CVSS 4.0; the vendor's CVSS 3.1 score is 8.1.
fixed:
  - product: GROWI
    version: 8.0.12
    status: Upgrade; previously changed accounts still need review and repair
timeline:
  - date: Dec 28, 2026
    title: Vendor and JVN disclose the account restriction bypass
    body: GROWI publishes GHSA-fv4h-6phg-fmv2 and identifies 8.0.12 as fixed. JVN reports suspected, unconfirmed exploitation and warns that blocking the API does not reverse prior changes.
checklist:
  - title: Upgrade and verify the running instance
    hint: Check the deployed GROWI version and use the vendor-linked GitHub or Docker Hub release to move from 1.0.0–8.0.11 to a current release. Version 8.0.12 is the first fix, while 8.0.15 is already available in the official release list. Do not treat 8.0.12 as the latest release. The fix requires the account to be invited before activation. Updating the application does not undo earlier account changes; complete the account review below.
  - title: Block invitation activation while an upgrade is pending
    hint: At the reverse proxy, block /_api/v3/invited, or /login/activateInvited before 6.0.0. Match case-insensitively, allow the optional trailing slash and account for any deployment prefix; put the rule before other regex locations. The vendor's nginx example returns 403 for the path. Its older-path example is untested. Blocking interrupts genuine invited-user registration and does not repair already altered accounts.
  - title: Reconcile active users and read-only settings with approval records
    hint: In user management, verify every active account was approved and each read-only flag is intended. Compare email address and registration date; the activation keeps both, but the email can be changed afterwards. An active account ending in @deleted is a reactivated deleted account. Compare old /user/ home pages with current usernames using the vendor's MongoDB query; renamed pages can be legitimate, and disabled/deleted home pages defeat that check. Pending users have no old home page, so compare approval records or registration-request emails where available. A match needs investigation; finding none does not clear the instance.
  - title: Correlate access logs and repair unauthorized changes
    hint: Review reverse-proxy requests to the activation paths and preserve records. Both genuine invitations and calls without a login session can return HTTP 200, so requests or status codes alone do not prove abuse. Successful activation is absent from GROWI's audit log. Suspend/delete an unauthorized active account or restore its read-only setting, then review subsequent activity, edited pages and issued API tokens.
sources:
  - name: GROWI original security notice
    url: https://growi.co.jp/news/54/
    primary: true
    says: December 28 notice defines affected versions, session/account prerequisites, 8.0.12 remediation, the temporary API block and the need to repair already changed accounts.
  - name: GROWI GHSA-fv4h-6phg-fmv2
    url: https://github.com/growilabs/growi/security/advisories/GHSA-fv4h-6phg-fmv2
    primary: true
    says: Gives exact paths and account-state conditions, absent audit logging, complete reconciliation checks and workaround limitations; CVSS 3.1 is 8.1.
  - name: JVN coordinated vulnerability notice
    url: https://jvn.jp/en/vu/JVNVU91629745/
    primary: true
    says: Associates CVE-2026-158844, CVSS 4.0 8.6, the fixed version and suspected but unconfirmed exploitation. Ordinary public HTTP was readable when the web reader failed.
  - name: GROWI official release list
    url: https://github.com/growilabs/growi/releases
    primary: true
    says: The official API lists v8.0.15, published December 22, as the latest application release checked; 8.0.12 is the first fix, not a newly released latest version.
  - name: GROWI separate December 23 telemetry notice
    url: https://growi.co.jp/news/52/
    primary: true
    says: A different OpenTelemetry anonymization flaw affects through 8.0.12 and is fixed in 8.0.13, reinforcing the advice to choose a current release.
---

GROWI's invitation activation API failed to check that the caller was actually invited. A user with a live login session could activate their own account and replace its username, name and password without administrator approval. This is a logged-in account authorization failure, not an unauthenticated entry route. It affects 1.0.0 through 8.0.11 and is fixed in **8.0.12**.

Approval-pending and suspended users can become active. Read-only users can clear that flag from 7.4.0 under the default setting. Deleted users need a surviving login session; that case was tested on 8.0.11. The vendor tested the current release and checked representative older source releases. The result can restore access to restricted wiki pages, including editing. This merits L3 for a self-hosted knowledge platform's account-control bypass; JVN says suspected exploitation has been reported, but the developer has not confirmed it. No victim count is established.

The fixed version prevents the activation misuse but **does not roll back account changes**. Administrators must reconcile accounts with approvals and review later page edits and issued API tokens. The activation itself leaves no audit-log entry. Proxy requests, HTTP 200 responses, old usernames or an absence of matches each have limitations described in the vendor advisory; use them together with approval records. The temporary proxy block also prevents legitimate invitation completion.

Version **8.0.12 is the first fix for this account flaw**, not the latest release: the official release list already includes 8.0.15. A separate December 23 telemetry-anonymization notice requires 8.0.13 or later. Choose a current release rather than stopping at the minimum account-flaw threshold. Neither issue establishes a confirmed victim population.
