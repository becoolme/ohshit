---
title: Pipedream confirms end-user API-key compromise; Perplexity disables affected connectors
level: 4
date: '2026-12-04'
updated: '2026-12-18'
tags: [Pipedream, Perplexity, API keys, supply chain]
summary: Pipedream reported development-environment access and later theft of some static API keys through a workspace invitation flaw. Connect is back. Pipedream restored the export tool and retired Workflows ahead of schedule. Rotate affected static keys.
splash: End users whose API keys were stored through affected Pipedream customer integrations, including Perplexity Computer connectors.
wipe: Rotate static API keys supplied through affected connectors at their issuing services; verify notices and review credential activity.
inTheWild: 'yes'
inTheWildNote: Perplexity detected malicious activity using static keys stored on Pipedream.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026
  title: Attacker accesses development environment and a code copy
  body: The December 5 preliminary report dates detection, containment and mitigation of the first vulnerability to the same day.
- date: Dec 3, 2026
  title: A separate invitation flaw exposes workspace keys
  body: Pipedream says the attacker joined a limited number of workspaces, extracted some static API keys and made calls to third-party systems for some end users. It reports same-day mitigation, removal of known attacker access, request blocking, broad credential rotations and external forensics.
- date: Dec 4, 2026
  title: Service disabled and API-key compromise disclosed
  body: Pipedream publicly reports the incident at 17:27 UTC and confirms end-user key compromise at 21:37 UTC. Perplexity reports malicious static-key use and immediate rotation advice at 18:40 UTC, with Pipedream connectors disabled.
- date: Dec 4, 2026, 23:59 UTC
  title: Perplexity confirms Slack-key access
  body: A small number of customers’ Slack API keys were accessed. Slack for Computer remains disabled while Perplexity works with Slack; this is not a completed recovery announcement.
- date: Dec 5, 2026, 02:03 UTC
  title: Perplexity says affected customers have been contacted
  body: Its third-party connector update says all customers with affected credentials were contacted. Pipedream connectors remain disabled.
- date: Dec 5, 2026, 20:22 UTC
  title: Preliminary findings separate two vulnerabilities and request key revocation
  body: Pipedream describes the December 2 and 3 intrusions, additional December 4 suspicious attempts, continued shutdown and requests for customers to notify impacted end users and vendors to revoke affected end-user keys. Restoration and broader remediation remain pending.
- date: Dec 6, 2026, 17:49 UTC
  title: Pipedream announces restoration targets and further hardening
  body: The provider says exploited perimeter issues are patched, but broader remediation and architectural changes continue. Connect is targeted for December 8 at 17:00 PST (December 9 at 01:00 UTC), with Workflows following within 24 hours. These are estimates, not completed restoration.
- date: Dec 6, 2026, 18:01 UTC
  title: Perplexity publishes Slack recovery and workspace instructions
  body: Perplexity says Slack re-enabled its app on the evening of December 4 US Eastern, and Slack for Computer and the Slack connector now work. Some workspaces need reinstall, channel restoration or renewed sign-in; Pipedream-powered connectors remain separately disabled.
- date: Dec 6, 2026, 18:10 UTC
  title: Provider announces earlier OAuth Heartbeat resumption
  body: Pipedream now explicitly dates resumption of the service that maintains, refreshes and validates OAuth connections to December 6 at 02:41 UTC, earlier than this notice, so integrated applications should expect requests from Pipedream systems. It repeats its Connect and Workflows targets; this is not full recovery or a revocation-completion announcement.
- date: Dec 6, 2026, 20:42 UTC
  title: Internal usage-reporting and trace-logging services resume
  body: Pipedream says it has restarted the internal services enabling usage reporting and trace logging for Connect customers. It repeats the December 8 17:00 PST / December 9 01:00 UTC Connect target, with Workflows within 24 hours. This is partial service recovery, not full Connect availability or a statement about historical log completeness.
- date: Dec 7, 2026, 04:19 UTC
  title: More Connect action-execution backend services brought online
  body: Pipedream says it is bringing additional backend services supporting Connect action executions online. It remains on track for Connect by December 8 17:00 PST / December 9 01:00 UTC, with Workflows within 24 hours. This is further partial recovery, not customer-facing Connect reopening.
- date: Dec 7, 2026, 18:20 UTC
  title: Trigger backends started earlier; subscribed webhooks still receive no events
  body: Pipedream says it began bringing up some backend services supporting trigger invocations and emits on December 6 at 03:12 UTC. It is not yet emitting those events to subscribed webhooks. Connect and Workflows targets are unchanged; this announcement is not customer-facing trigger restoration.
- date: Dec 8, 2026, 04:32 UTC
  title: Remediation complexity puts the recovery estimate under review
  body: Pipedream says additional remediation complexity means overnight work will let it affirm or adjust the expected timeline. It promises a timing update by December 8 at 12:00 PST (20:00 UTC), not restoration by that time. The earlier Connect and Workflows estimates are not reaffirmed by this notice.
- date: Dec 8, 2026, 17:38 UTC
  title: Inbound events accepted; subscribed delivery still paused
  body: Pipedream says it began bringing up additional deployed-trigger services at 15:58 UTC. It now accepts inbound events from integrated applications but is not yet emitting them to subscribed webhooks or workflows. The notice does not confirm full recovery, event retention/replay guarantees or a revised restoration deadline.
- date: Dec 8, 2026, 20:46 UTC
  title: Connect estimate moves to December 11 PST; Workflows timing separate
  body: Pipedream now estimates Connect availability by December 11 at 17:00 PST, or December 12 at 01:00 UTC. It will update Workflows timing separately, superseding the earlier within-24-hours estimate. Additional architectural and feature hardening and validation extended recovery; the provider remains confident the exploited issues were remediated. This is an estimate, not restored service or completed credential revocation.
- date: Dec 10, 2026, 18:48 UTC
  title: Pipedream reports precautionary revocation
  body: Pipedream revoked Connect API client secrets and Pipedream user API keys. It reports no evidence that either group was compromised in this attack.
- date: Dec 10, 2026, 22:27 UTC
  title: Connect returns
  body: The vendor reports Connect available and directs customers using client-secret authentication to rotate. Some integrations are still unavailable or require extra configuration.
- date: Dec 14, 2026
  title: Perplexity closes its third-party connector status incident
  body: Its resolution notice gives no details on whether individual Pipedream-powered connectors were re-enabled.
- date: Dec 18, 2026, 00:06 UTC
  title: Pipedream restores Workflows exports and retires Workflows
  body: The vendor says the export tool is back, brings forward Workflows retirement from March 31, 2027 and says it emailed Workflows customers with next steps.
checklist:
- title: Rotate affected static keys at their issuing services
  hint: Perplexity explicitly urges immediate rotation of static API keys connected through Pipedream-powered connectors. Use the issuing provider’s official credential controls to revoke/replace those keys, then update legitimate consumers. Disabling a connector does not invalidate a copied key. Pipedream is asking vendors to revoke affected end-user keys; do not assume the request means revocation is already complete.
- title: Verify notices and review credential use
  hint: Check your established Pipedream or Perplexity account/contact route. Pipedream contacted affected customers; Perplexity says it contacted all customers with affected credentials. As defensive follow-up, review issuing-service audit logs for unexpected key use and escalate findings to that provider. Pipedream asks its customers to notify impacted end users and is contacting vendors with known impact. If you operate an affected integration, reconcile your vendor notice with the end-user keys you stored, notify those users through established channels and confirm issuing-provider revocation. No public hunting indicators are supplied.
- title: Replace Pipedream credentials and verify integrations
  hint: In workspace API Clients, choose Rotate secret for each Connect client that authenticates with a secret and replace PIPEDREAM_CLIENT_SECRET wherever that client runs. For the legacy REST API, regenerate your user key in account settings and deploy the replacement. When the CLI is available, run pd login for the default profile and pd login -p <profile> for each named profile, or update api_key in its config. Connect clients using private-key JWT need no rotation for this revocation. Review the client scopes in the restoration guide and check its app-specific reconnection instructions. Keep issuing-service audit logs alongside available Connect traces. Review the Connect proxy if your integration used include_credentials.
- title: Export Workflows and reconcile missing or undelivered events
  hint: Download each project’s ZIP using the vendor export tool and check manifest.json for warnings or workflows skipped because they were never deployed or exceeded export limits. The export guide lists a cap of 500 workflows or 256 MB per archive. Preserve needed event history, data and files separately where available. Rebuild on your replacement platform, reconnect accounts and enter fresh credentials. Check upstream delivery logs for events missed December 4–8. For later webhook-trigger events received but undelivered by Pipedream, use the list trigger events endpoint. Each deployed trigger retains up to its last 100 events for up to 30 days. Check downstream state before replaying to avoid duplicate processing.
- title: Restore Slack workspace access through Perplexity’s documented steps
  hint: If Computer is unresponsive, a Slack admin should reinstall from https://www.perplexity.ai/rest/slackbot/install. Reinstallation does not restore channel membership. For one channel, use /invite @Computer, add it through the channel apps tab, or mention @Computer in a task and approve Slack’s prompt. For multiple channels, send !restore-channels as the entire message in a direct message with Computer, wait for its channel list and estimate, then reply OK or specify exclusions; no channels are added before your reply. It adds up to 30 per minute and reports successes/failures. Each person must run this for their own channels with Slack connected under Perplexity Connectors. Sign in again or reconnect Slack in connector settings if prompted. Continue affected-key rotation separately.
sources:
- name: Pipedream complete original security-incident history
  url: https://status.pipedream.com/incidents/b0z0nrj3gdk9
  primary: true
  says: December 4 disclosure and December 5 at 20:22 UTC preliminary findings, including December 2 development/code access, separate December 3 workspace invitation exploitation, containment, rotations, notification/revocation requests; December 6 at 17:49/18:10 UTC adds estimated Connect/Workflows recovery, further hardening and resumed OAuth Heartbeat; 20:42 UTC resumes internal Connect usage-reporting and trace-logging services without changing full-recovery estimates; December 7 04:19 UTC brings additional Connect action-execution backends online, and 18:20 UTC says subscribed webhooks are not receiving events. December 8 04:32 UTC puts recovery timing under review and promises a timing update by December 8 12:00 PST (20:00 UTC), not completed restoration.
- name: Perplexity complete third-party connector incident history
  url: https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE
  primary: true
  says: Malicious static-key use, immediate rotation advice, contacted affected customers and disabled connectors; distinguishes credentials held on Perplexity and OAuth tokens. Public page metadata gives UTC publication times despite localized display times.
- name: Perplexity complete Slack incident history
  url: https://status.perplexity.com/incidents/01M910J9KVFNZVQ1SESSS2VFZF
  primary: true
  says: December 4 at 23:59 UTC in public page metadata confirms access to some customers’ Slack API keys and then-disabled connector; December 6 at 18:01 UTC metadata dates the Slack recovery notice with complete reinstall/channel/sign-in steps. Same Perplexity origin as the other notice.
- name: Pipedream December 8 inbound-event recovery update
  url: https://status.pipedream.com/incidents/b0z0nrj3gdk9
  primary: true
  says: Posted at 17:38 UTC; additional deployed-trigger services began coming up at 15:58 UTC. Inbound application events are accepted, but emission to subscribed webhooks and workflows remains paused. Same provider and incident history as the first source; no new recovery deadline or retention/replay assurance.
- name: Pipedream December 8 revised restoration estimate
  url: https://status.pipedream.com/incidents/b0z0nrj3gdk9
  primary: true
  says: The 20:46 UTC notice moves the Connect estimate to December 11 17:00 PST and separates Workflows timing. Architecture/feature improvements and validation extended the schedule; confidence in remediating exploited issues does not announce restored service. Same provider history as its earlier notices.
- name: Pipedream December 18 status record
  url: https://status.pipedream.com/api/v2/incidents/b0z0nrj3gdk9.json
  primary: true
  says: Structured incident history dates Connect recovery, credential revocation, export restoration and early Workflows retirement.
- name: Pipedream service restoration guide
  url: https://pipedream.com/docs/service-restoration
  primary: true
  says: Documents credential rotation, app restrictions and trigger-event recovery.
- name: Pipedream Workflows export guide
  url: https://pipedream.com/docs/workflows/export-workflows
  primary: true
  says: Documents project exports, manifest warnings and what the ZIP omits.
---

Perplexity confirms malicious use of integration credentials. Pipedream confirms keys of end users of a subset of customers were compromised; neither customer nor end-user totals are given. Its broad outage-component list is not a list of proven credential thefts.

Perplexity says data and credentials stored on its own platform were not compromised and there is no current indication that user OAuth tokens were affected. Those statements do not negate the static-key abuse at Pipedream. Pipedream has now described two entry paths in preliminary findings, while full scope and final remediation remain under investigation; no CVE, clean-release version or compensation is announced.

Pipedream’s December 5 preliminary report adds an earlier development-environment intrusion to its prior account of December 3 workspace-incident awareness. It dates development-environment access and access to a copy of some code to **December 2**, when it detected and contained the activity and mitigated that vulnerability. A **separate Workspace Invitation vulnerability** let the attacker join a limited number of workspaces on December 3, exfiltrate some static API keys and make calls to third-party systems on behalf of some end users. Pipedream says its existing logs identified the specific affected customers. The provider does not say the copied code directly caused the second intrusion or that every workspace or key was exposed.

For December 3, Pipedream reports mitigating the invitation flaw, removing all known attacker access from those workspaces, halting suspicious requests and rotating credentials widely. Additional suspicious attempts to regain access on December 4 preceded its precautionary shutdown for broader remediation. It describes the speed, scale and tactics as consistent with agentic-framework attacks; that is its assessment, not identification of a particular framework or actor.

Pipedream has contacted customers and vendors with known impact, asked customers to notify affected end users and is proactively asking vendors to revoke affected end-user API keys. Those requests do not establish completed notification of every end user or completed revocation of every copied key. Full service restoration remains pending while broader remediation continues; the reported mitigations are not a final security clearance.

**December 6 recovery update:** At 17:49 UTC, Pipedream said the perimeter security issues used by the attacker had been patched, while further threat remediation and architecture changes continue. Its target for Connect is **December 8 at 17:00 PST, or December 9 at 01:00 UTC**, with Workflows following within 24 hours. At 18:10 UTC, it reported resuming **OAuth Heartbeat**, which maintains, refreshes and validates OAuth connections. Requests from Pipedream systems are therefore expected again; this is neither full restoration nor evidence that copied static keys have been invalidated.

Perplexity’s **December 6 at 18:01 UTC** Slack notice reports Slack re-enabled its app on the evening of December 4 in US Eastern time. Slack for Computer and the Slack connector are available again, but some workspaces require reinstall, channel restoration and sign-in or reconnection. Follow the complete steps above. This recovery is separate from Perplexity’s still-disabled Pipedream connectors and does not replace static-key rotation or establish final forensic closure.

At **20:42 UTC on December 6**, Pipedream reported restarting the internal services that enable **Connect usage reporting and trace logging**. Its Connect and Workflows restoration estimates remain unchanged. This is another partial recovery step; it does not establish that customer-facing Connect is fully available, that all historical traces are complete, or that credential revocation and forensics have finished.

At **04:19 UTC on December 7**, Pipedream said it was bringing additional backend services supporting **Connect action executions** online. It still targeted Connect availability by **December 8 at 17:00 PST / December 9 at 01:00 UTC**, with Workflows within 24 hours. This is another backend recovery step, not an announcement that customer-facing Connect or every dependent connector has reopened; affected static-key revocation remains necessary.

The provider has clarified that OAuth Heartbeat actually resumed at **02:41 UTC on December 6**; **18:10 UTC** is the announcement time. Use the earlier timestamp when comparing expected OAuth maintenance activity with your own logs, while continuing to investigate unrelated suspicious requests. It does not date full service restoration or completed static-key revocation.

At **18:20 UTC on December 7**, Pipedream said some backends supporting trigger invocations and emits began coming up on **December 6 at 03:12 UTC**. It is **not yet emitting those events to subscribed webhooks**. The Connect and Workflows targets remain unchanged. This distinguishes backend startup from actual webhook delivery; check the latest recovery notice and downstream state before replaying work.

At **04:32 UTC on December 8**, Pipedream reported additional complexity in remediation and said overnight work would allow it to **affirm or adjust its expected timeline**. It promised a timing update by **December 8 at 12:00 PST (20:00 UTC)**. This is a deadline for another update, not a new restoration deadline or a confirmed delay to a specific later time. The earlier Connect and Workflows estimates remain historical targets pending that reassessment; keep affected-key rotation and recovery-state checks in place.

At **17:38 UTC on December 8**, Pipedream reported that additional services for deployed triggers began coming up at **15:58 UTC**. It is now **accepting inbound events from integrated applications**, but is **not yet emitting those events to subscribed webhooks or workflows**. This is partial recovery, not end-to-end trigger delivery, a guarantee of event retention or replay, a new recovery deadline or completed credential revocation. The promised 20:00 UTC timing update remains separate; continue affected-key rotation and verify downstream state before replaying work.

At **20:46 UTC on December 8**, Pipedream replaced its earlier Connect estimate with **December 11 at 17:00 PST (December 12 at 01:00 UTC)**. It will announce **Workflows timing separately**; the earlier expectation of Workflows within 24 hours of Connect is no longer the current plan. The provider attributes the extended schedule to further architecture and feature improvements and validation, while remaining confident the exploited issues were remediated. This updates its timing guidance, not completed recovery, subscribed event delivery or revocation of every copied static key. Continue key rotation and confirm availability before resuming work.

**Connect and credential recovery.** Pipedream announced Connect availability at 22:27 UTC on December 10, ahead of its prior estimate. It revoked Connect API client secrets and Pipedream user API keys as a precaution and reported no evidence that these two credential types were compromised in this attack. Connect clients that authenticate with private-key JWT do not need to rotate for this revocation. Independently, rotate static keys supplied through affected connectors at their issuing services. Perplexity marked its third-party connector incident resolved on December 14. Its resolution message gives no connector-by-connector restoration details.

**Workflows exports and migration.** Pipedream’s December 18 update at 00:06 UTC restored the [Workflows export tool](https://connect.pipedream.com/@/workflows-export) and brought forward Workflows retirement from March 31, 2027. The [earlier sunset guide](https://pipedream.com/docs/workflows) described workflows running through March. The December 18 incident notice supersedes that runtime schedule. Pipedream says it emailed Workflows customers with next steps. Exports describe deployed workflows. Reconnect accounts and enter fresh credentials on the replacement platform because the export omits secret values, connected-account credentials and OAuth tokens.

**Delivery reconciliation.** The restoration guide says inbound events did not reach Pipedream from approximately December 4 at 17:03 UTC through December 8 at 16:00 UTC. Check the originating apps’ delivery logs. Later events received by deployed webhook triggers are not replayed automatically. Retrieve retained events for each trigger.
