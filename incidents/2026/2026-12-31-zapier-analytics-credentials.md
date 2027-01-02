---
title: Zapier analytics intrusion exposes Zap configurations and potentially embedded credentials
level: 3
date: 2026-12-31
updated: 2027-01-02
tags: [Zapier, SaaS, credential exposure]
summary: "Zapier confirms unauthorized queries of customer records and Zap configurations through a staff account in Looker. Treat credentials pasted into Zap steps as exposed, including paused and deleted Zaps; rotate and revoke them at the issuing service. Standard App Connections have no identified exposure unless the same secrets were also pasted into steps."
splash: Zapier customers with credentials entered directly in Zap steps; queried records also included account and support information.
wipe: Rotate and revoke secrets pasted into Zap steps, audit downstream access and migrate replacements to App Connections; review deleted Zaps too.
inTheWild: yes
inTheWildNote: Zapier confirms unauthorized access and queries through a compromised staff account.
timeline:
  - date: Mar 30, 2026
    title: Vendor-reported unauthorized query window begins
    body: A third party used a Zapier staff account and its existing Looker permissions to query customer records and Zap configuration data.
  - date: Jul 27, 2026
    title: Vendor-reported query window ends
    body: This is the end of the disclosed activity window, not a stated discovery or containment date.
  - date: Dec 28, 2026
    title: Zapier finds suspicious analytics queries
    body: While investigating a report of misused API tokens, Zapier finds suspicious queries. It says the March–July abuse was not detected at the time; the report does not establish which exposed secrets were misused.
  - date: Dec 30, 2026
    title: Zapier concludes customer data was accessed without authorization
    body: This determination follows the December 28 discovery. The vendor does not give separate account-suspension or session-revocation timestamps.
  - date: Dec 31, 22:15 UTC
    title: Zapier publishes its security bulletin and cleanup tool
    body: The initial bulletin is explicitly dated 14:15 PT on December 31. Zapier says customer notification began that day. Investigation and customer remediation remain ongoing; it disabled access, revoked sessions and hardened internal authentication without giving separate completion dates.
  - date: Jan 2, 00:44 UTC
    title: Bulletin adds discovery and notification chronology
    body: The update table explicitly dates this amendment to January 1 at 16:44 PT. It adds the December 28 discovery, December 30 unauthorized-access determination and December 31 notification start; it does not establish completed notification or a final affected population.
checklist:
  - title: Rotate and revoke directly embedded credentials at their issuers
    hint: Inventory API keys, bearer tokens, authorization headers and passwords pasted into Webhooks, Code by Zapier including StoreClient, URLs and other step fields. Include paused/deleted Zaps and older configurations. At each issuing service, create replacements, update dependent workflows and revoke the old values. Pausing or deleting a Zap does not invalidate copied secrets. Treat these values as exposed even though Zapier cannot confirm which individual values were retained or used.
  - title: Use the cleanup tool and manually check its blind spots
    hint: Independently open https://zapier.com/app/assets/connections/credential-cleanup while signed in. Follow its flagged-step guidance, then manually check URLs, unusual headers, deleted Zaps and older versions. A clean scan can miss these cases and is not proof that no credentials were exposed. Use your own retained configuration records for deleted or historical workflows; contact official Zapier Support if scope remains unclear, without sending secret values.
  - title: Move replacements into secure App Connections
    hint: Use standard App Connections for supported integrations, and API by Zapier or a private app for custom API requests. Do not paste replacement secrets back into ordinary Webhooks or Code fields. Zapier reports no evidence that credentials held only in standard App Connections were affected; it does not ask customers to rotate them unless the same secrets were also entered directly into steps.
  - title: Audit downstream services and protect account access
    hint: Review the issuing services' activity logs for unexpected API requests or unauthorized access associated with the exposed credentials. Preserve relevant records and investigate suspicious use; a key's presence or a log match alone does not prove downstream compromise. Enable Zapier two-factor authentication using its official account settings and change reused passwords to unique ones. Account hardening does not replace revoking third-party secrets.
  - title: Verify notices and assess the additional queried records
    hint: Check official Zapier Support and your account team for organizational notification and record-specific guidance. Queries also involved names, email addresses, password hashes rather than readable passwords, and some support-ticket content; final scope remains under investigation. Zapier says it will never request passwords or API keys by email, phone or chat. Integration partners should contact Zapier Support or their Partnerships contact with relevant details excluding credentials.
sources:
  - name: Zapier December 31 security bulletin
    url: https://help.zapier.com/hc/en-us/articles/51564498263181-Security-Bulletin-December-31-2026-Unauthorized-access-to-internal-analytics-tool
    primary: true
    says: Confirms the staff-account/Looker intrusion, query window, data categories, step-credential risks, cleanup-tool limitations and App Connections distinction. Initial publication is December 31 at 14:15 PT. The January 1 at 16:44 PT amendment adds December 28 discovery, December 30 determination and December 31 notification start.
---

Zapier says an unauthorized party used a team member's account to access its internal Looker analytics tool and query data using that account's existing permissions. This is a breach of Zapier's internal analytics access, not evidence of a Looker platform vulnerability or direct sign-in to individual customer accounts. The bulletin gives no CVE, affected software version, final customer count or public attacker indicators. This is L3 for a mainstream automation service exposing configurations and potentially reusable downstream credentials; a quantified mass-victim population has not been established.

Exposure depends on how a secret was stored. Credentials entered directly into Zap steps were part of configuration data, outside Zapier's encrypted credential store. The queried dataset included paused and deleted Zaps. Zapier cannot establish which individual secrets were kept or used, but instructs customers to treat directly entered credentials as exposed. The cleanup tool is available, but can miss secrets in URLs or unusual headers and does not inspect deleted Zaps or older versions. It supplements manual review rather than clearing an account by itself.

For standard App Connections, including official integrations, API by Zapier and private apps, Zapier reports no evidence of credential exposure. The exception is a secret that was also pasted directly into a step. It also reports no evidence that execution payloads were accessed or that the actor logged directly into individual customer accounts. These are current investigation findings, not proof that every customer record or third-party system was unaffected: unauthorized queries also involved names, emails, password hashes and some support-ticket content.

The January 1, 16:44 PT amendment supplies the previously missing discovery chronology: Zapier found suspicious queries on **December 28** while investigating a report of misused API tokens, concluded on **December 30** that customer data had been accessed without authorization, and began notifying customers on **December 31**. It says it did not detect the March–July abuse at the time. The API-token report is the discovery trigger, not confirmation of which queried credentials were used or a quantified downstream breach.

Zapier says it suspended the compromised access, revoked related sessions and enforced SSO and MFA without exceptions for internal analytics. It is working with external advisers and integration partners, directly notifying organizations with identified potentially exposed step credentials, and preparing further scope findings. Stronger in-product secret guardrails and additional internal safeguards are being rolled out; the notice does not establish completion of all customer rotation or all planned changes. Exact containment timestamps, final scope, downstream misuse and completion of notifications remain open follow-up questions.
