---
title: Pipedream confirms end-user API-key compromise; Perplexity disables affected connectors
level: 4
date: '2026-12-04'
tags: [Pipedream, Perplexity, API keys, supply chain]
summary: Pipedream confirms compromised end-user API keys for a subset of customers and keeps its service offline. Perplexity detected malicious use of stored static keys, urges immediate rotation, and confirms some customers’ Slack keys were accessed. Full scope and recovery remain pending.
splash: End users whose API keys were stored through affected Pipedream customer integrations, including Perplexity Computer connectors.
wipe: Rotate static API keys supplied through affected connectors at their issuing services; verify notices and review credential activity.
inTheWild: 'yes'
inTheWildNote: Perplexity detected malicious activity using static keys stored on Pipedream.
cves: []
fixed: []
timeline:
- date: Dec 3, 2026
  title: Pipedream becomes aware of the incident
  body: Its later statement reports response activation, containment and external forensics; intrusion start remains undisclosed.
- date: Dec 4, 2026
  title: Service disabled and API-key compromise disclosed
  body: Pipedream publicly reports the incident at 17:27 UTC and confirms end-user key compromise at 21:37 UTC. Perplexity reports malicious static-key use and immediate rotation advice at 18:40 UTC, with Pipedream connectors disabled.
- date: Dec 4, 2026, 23:59 UTC
  title: Perplexity confirms Slack-key access
  body: A small number of customers’ Slack API keys were accessed. Slack for Computer remains disabled while Perplexity works with Slack; this is not a completed recovery announcement.
- date: Dec 5, 2026, 02:03 UTC
  title: Perplexity says affected customers have been contacted
  body: Its third-party connector update says all customers with affected credentials were contacted. Pipedream connectors remain disabled.
checklist:
- title: Rotate affected static keys at their issuing services
  hint: Perplexity explicitly urges immediate rotation of static API keys connected through Pipedream-powered connectors. Use the issuing provider’s official credential controls to revoke/replace those keys, then update legitimate consumers. Disabling a connector does not invalidate a copied key.
- title: Verify notices and review credential use
  hint: Check your established Pipedream or Perplexity account/contact route. Pipedream contacted affected customers; Perplexity says it contacted all customers with affected credentials. As defensive follow-up, review issuing-service audit logs for unexpected key use and escalate findings to that provider. No public hunting indicators are supplied.
- title: Confirm recovery before resuming dependent work
  hint: Follow the original incident pages below. Pipedream remains offline; Perplexity’s Pipedream and Slack Computer connectors remain disabled. Check failed workflow/connector jobs before retrying under your normal recovery process. Perplexity says its core web/app Computer service remains available.
sources:
- name: Pipedream complete original security-incident history
  url: https://status.pipedream.com/incidents/b0z0nrj3gdk9
  primary: true
  says: December 3 awareness, December 4 public disclosure and confirmed end-user key compromise; containment, forensics, customer contact and continuing shutdown.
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

Perplexity says data and credentials stored on its own platform were not compromised and there is no current indication that user OAuth tokens were affected. Those statements do not negate the static-key abuse at Pipedream. Full scope, entry mechanism and final remediation remain under investigation; no CVE, clean-release version or compensation is announced.
