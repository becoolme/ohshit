---
title: Zammad fixes unauthenticated session-data access, email DoS and authorization flaws
level: 3
date: '2026-12-02'
updated: '2026-12-04'
tags:
- Zammad
- helpdesk
- data exposure
- DoS
ecosystems:
- zammad
summary: Zammad 7.2.4 and 7.3.1 fix unauthenticated access to pushed agent data, email-processing denial of service and permission flaws. Legacy chat XSS is an additional 7.2.4 fix. Self-hosted users must upgrade; the vendor says SaaS instances are already updated.
splash: Standard Zammad through 7.2.3 and 7.3.0; live agent sessions and monitored email channels expose unauthenticated paths.
wipe: Upgrade to Zammad 7.2.4 or 7.3.1; inspect stalled mailboxes and follow the linked Ruby guidance for bundled/source installations.
inTheWild: unknown
inTheWildNote: The vendor describes these flaws without confirming exploitation of this release batch.
cves:
- id: GHSA-hwmj-jrcp-hw9q
  score: 8.8
  name: Unauthenticated realtime data access
  description: An unauthenticated caller can read pushed agent-session data while an agent has Zammad open. With chat enabled, visitor conversations can also be read and messages sent as the visitor.
- id: GHSA-c35r-vv88-685j
  score: 8.7
  name: Incoming email processing denial of service
  description: Sending a structurally complex message to a monitored email channel can stall later processing without authentication. The default retry behavior keeps the message in the mailbox; no data read or modification is disclosed.
- id: GHSA-825g-fp4p-9rf5
  score: 6.9
  name: OAuth app secret exposed to channel administrators
  description: A channel administrator can read the configured Google, Microsoft 365, Microsoft Graph or Facebook OAuth client secret through app verification. A configured OAuth app is required; ticket data and user accounts are not directly exposed.
- id: GHSA-58gc-x37j-xv3x
  score: 5.3
  name: Customers can alter agent-only ticket fields
  description: An authenticated customer with access to a ticket can alter system/agent fields and distort SLA reporting or work order. Ownership, group and owner remain protected. Default self-registration makes customer accounts obtainable.
- id: GHSA-ccjp-rj44-j9v2
  score: 5.3
  name: Combined roles bypass shared-organization ticket boundaries
  description: An authenticated member of a shared organization with both agent and customer roles can move another member’s ticket into an accessible agent group and then read internal notes and change owner/customer.
- id: GHSA-rrhp-x4qc-9hwx
  score: 8.4
  name: Legacy chat topic stored XSS
  description: A user delegated chat-channel administration without full administrator rights can store HTML in a topic name shown to legacy chat agents. CSP blocks inline script, but additional conditions can permit script in the agent session. New desktop/mobile interfaces are unaffected.
fixed:
- product: Zammad 7.2
  branch: '7.2'
  version: 7.2.4
  status: Five cross-branch flaws and legacy chat XSS fixed
- product: Zammad 7.3
  branch: '7.3'
  version: 7.3.1
  status: Five cross-branch flaws fixed; legacy chat advisory does not list this branch
timeline:
- date: Dec 2, 2026
  title: Vendor publishes security releases and detailed advisories
  body: 7.2.4 and 7.3.1 address five shared flaws; 7.2.4 also fixes legacy chat XSS. The bundled Ruby advisory is tracked with the existing Ruby incident.
checklist:
- title: Upgrade the self-hosted deployment
  hint: Use 7.2.4 or 7.3.1. Check dependencies and release notes; stop and back up package installations, update packages or pull/redeploy official container images using the vendor guide, inspect maintenance output and verify login. Do not skip major versions on older deployments. SaaS customers are already updated according to the vendor.
- title: Inspect any mailbox whose later messages stopped processing
  hint: The email advisory says the bad message remains in the default mailbox and is retried on each fetch without marking the channel failed. If this condition is present, remove that message manually from the mailbox and confirm later mail is processed after upgrading; size limits alone do not address structural complexity.
- title: Check configured OAuth apps and channel permissions
  hint: Identify Google, Microsoft 365, Microsoft Graph and Facebook apps and the users allowed to administer their channels. If exposure is suspected, rotate the affected provider client secret and review app activity; the software fix does not retract a secret already copied.
- title: Review ticket and chat access where the stated roles apply
  hint: Check customer changes to SLA/time/statistics fields and shared-organization accounts holding both customer and agent roles. Review unauthorized group/owner/customer changes and internal-note exposure. For legacy chat, review topic names and chat-management permissions delegated to non-full-administrators; chat being disabled by default is insufficient because that role can enable it.
- title: Handle the Ruby runtime separately
  hint: The release also addresses a previously disclosed Ruby batch. Follow the linked Ruby incident for the Zammad package/image and source-installation distinctions; do not treat a development dependency update as proof that production Ruby changed.
sources:
- name: Zammad December 2 security release
  url: https://zammad.com/en/product/releases/7-3-1
  primary: true
- name: Unauthenticated realtime data access
  url: https://github.com/zammad/zammad/security/advisories/GHSA-hwmj-jrcp-hw9q
  primary: true
- name: Incoming email processing denial of service
  url: https://github.com/zammad/zammad/security/advisories/GHSA-c35r-vv88-685j
  primary: true
- name: OAuth app secret exposed to channel administrators
  url: https://github.com/zammad/zammad/security/advisories/GHSA-825g-fp4p-9rf5
  primary: true
- name: Customers can alter agent-only ticket fields
  url: https://github.com/zammad/zammad/security/advisories/GHSA-58gc-x37j-xv3x
  primary: true
- name: Combined roles bypass shared-organization ticket boundaries
  url: https://github.com/zammad/zammad/security/advisories/GHSA-ccjp-rj44-j9v2
  primary: true
- name: Legacy chat topic stored XSS
  url: https://github.com/zammad/zammad/security/advisories/GHSA-rrhp-x4qc-9hwx
  primary: true
- name: Zammad official upgrade guide
  url: https://docs.zammad.org/en/latest/install/update.html
  primary: true
---

The most broadly exposed path is realtime session handling in a standard installation: an agent only needs to have Zammad open for an unauthenticated caller to read data pushed to that session, including ticket overview fields, contact records and article content in the activity stream. The exposure is limited to pushed data. Chat adds visitor/agent conversation access and messages sent as the visitor. A separate unauthenticated path accepts maliciously complex mail through a monitored email address and can block later email processing. These standard helpdesk exposures justify L3; the advisories do not establish an exploited campaign or victim count.

The other paths depend on privileges. OAuth-secret exposure requires administration of a configured provider channel. Customer ticket-field changes require a customer account and ticket access; self-registration is enabled by default, while an installation with both self-registration disabled and no customer accounts is unaffected by that specific flaw. Reading internal notes through group reassignment additionally requires both customer and agent roles and shared-organization membership. Legacy chat XSS affects deployments that delegate chat-management permission to a user without full administrator rights, and requires additional conditions beyond the stored HTML: CSP blocks inline scripts. A chat manager can enable the normally disabled chat feature. The new desktop and mobile interfaces are outside that legacy-chat advisory.

The six identifiers here are Zammad-specific advisories; the listed scores use CVSS 4.0. Five affect versions through 7.2.3 and version 7.3.0, fixed in 7.2.4 and 7.3.1. The legacy chat advisory lists only versions through 7.2.3, fixed in 7.2.4. The release's separate bundled-Ruby advisory concerns the already recorded [seven Ruby memory flaws](/incidents/ruby-string-regexp-memory/), where the distribution-specific update is maintained rather than counting those underlying flaws again here.
