---
title: Pipedream confirms end-user API-key compromise; Perplexity disables affected connectors
level: 4
date: '2026-12-04'
updated: '2026-12-06'
tags: [Pipedream, Perplexity, API keys, supply chain]
summary: Pipedream reports December 2 development/code access and a separate December 3 invitation flaw used to steal static keys and call third-party systems. It remains offline and seeks affected-key revocation. Perplexity urges rotation and confirms some Slack-key access; its affected connectors remain disabled.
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
checklist:
- title: Rotate affected static keys at their issuing services
  hint: Perplexity explicitly urges immediate rotation of static API keys connected through Pipedream-powered connectors. Use the issuing provider’s official credential controls to revoke/replace those keys, then update legitimate consumers. Disabling a connector does not invalidate a copied key. Pipedream is asking vendors to revoke affected end-user keys; do not assume the request means revocation is already complete.
- title: Verify notices and review credential use
  hint: Check your established Pipedream or Perplexity account/contact route. Pipedream contacted affected customers; Perplexity says it contacted all customers with affected credentials. As defensive follow-up, review issuing-service audit logs for unexpected key use and escalate findings to that provider. Pipedream asks its customers to notify impacted end users and is contacting vendors with known impact. If you operate an affected integration, reconcile your vendor notice with the end-user keys you stored, notify those users through established channels and confirm issuing-provider revocation. No public hunting indicators are supplied.
- title: Confirm recovery before resuming dependent work
  hint: Follow the original incident pages below. Pipedream remains offline; Perplexity’s Pipedream and Slack Computer connectors remain disabled. Check failed workflow/connector jobs before retrying under your normal recovery process. Perplexity says its core web/app Computer service remains available.
sources:
- name: Pipedream complete original security-incident history
  url: https://status.pipedream.com/incidents/b0z0nrj3gdk9
  primary: true
  says: December 4 disclosure and December 5 at 20:22 UTC preliminary findings, including December 2 development/code access, separate December 3 workspace invitation exploitation, containment, rotations, notification/revocation requests and continued shutdown.
- name: Perplexity complete third-party connector incident history
  url: https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE
  primary: true
  says: Malicious static-key use, immediate rotation advice, contacted affected customers and disabled connectors; distinguishes credentials held on Perplexity and OAuth tokens. Public page metadata gives UTC publication times despite localized display times.
- name: Perplexity complete Slack incident history
  url: https://status.perplexity.com/incidents/01M910J9KVFNZVQ1SESSS2VFZF
  primary: true
  says: December 4 at 23:59 UTC in public page metadata confirms access to some customers’ Slack API keys and continuing connector disablement; same Perplexity origin as the other notice.
---

Confirmed malicious use of integration credentials supports L4. Pipedream confirms keys of end users of a subset of customers were compromised; neither customer nor end-user totals are given. Its broad outage-component list is not a list of proven credential thefts.

Perplexity says data and credentials stored on its own platform were not compromised and there is no current indication that user OAuth tokens were affected. Those statements do not negate the static-key abuse at Pipedream. Pipedream has now described two entry paths in preliminary findings, while full scope and final remediation remain under investigation; no CVE, clean-release version or compensation is announced.

Pipedream’s December 5 preliminary report adds an earlier development-environment intrusion to its prior account of December 3 workspace-incident awareness. It dates development-environment access and access to a copy of some code to **December 2**, when it detected and contained the activity and mitigated that vulnerability. A **separate Workspace Invitation vulnerability** let the attacker join a limited number of workspaces on December 3, exfiltrate some static API keys and make calls to third-party systems on behalf of some end users. Pipedream says its existing logs identified the specific affected customers. The provider does not say the copied code directly caused the second intrusion or that every workspace or key was exposed.

For December 3, Pipedream reports mitigating the invitation flaw, removing all known attacker access from those workspaces, halting suspicious requests and rotating credentials widely. Additional suspicious attempts to regain access on December 4 preceded its precautionary shutdown for broader remediation. It describes the speed, scale and tactics as consistent with agentic-framework attacks; that is its assessment, not identification of a particular framework or actor.

Pipedream has contacted customers and vendors with known impact, asked customers to notify affected end users and is proactively asking vendors to revoke affected end-user API keys. Those requests do not establish completed notification of every end user or completed revocation of every copied key. The service remains offline while it checks and patches outstanding vulnerabilities; the reported mitigations are not a final security clearance or recovery announcement.
