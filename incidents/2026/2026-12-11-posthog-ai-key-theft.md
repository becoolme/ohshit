---
title: PostHog confirms 329 AI provider keys stolen through a chained internal-system intrusion
level: 4
date: '2026-12-11'
tags:
- PostHog
- SaaS
- MCP
- API keys
summary: PostHog confirms theft of 329 plaintext AI provider keys and viewing of 321 customers’ names/emails. It closed known attack routes, signed out US/EU users and revoked connected-app tokens. Encrypted AI Observability keys are treated as exposed; customers must replace them. Reported impact is under 0.5% of organizations, not a key or person count.
splash: Notified PostHog organizations/users; plaintext traces/queries, stored AI keys and destination secrets have distinct exposure scopes.
wipe: Follow your notice; replace exposed provider and destination secrets at their issuers, review personal API keys, members and connected services.
inTheWild: 'yes'
inTheWildNote: PostHog confirms real intrusion and theft of 329 third-party AI keys.
cves: []
fixed: []
timeline:
- date: Dec 6, 19:35 UTC
  title: First successful internal-service request
  body: The attacker used a PostHog MCP-server bug to send requests to internal services. This is the attack start, not the public disclosure date.
- date: Dec 7, 2026
  title: Internal metrics, logs and a deprecated SQL endpoint accessed
  body: Metrics/log access ran from 15:20–19:30 UTC; from 17:30–23:50 UTC, the attacker ran 32 queries against the US database through an internal SQL-injection endpoint and gained elevated account access. During December 7–8 it also abused validation logic and accessed data-warehouse logs, settings and credentials.
- date: Dec 8, 05:56 UTC
  title: Last successful signed-in request
  body: PostHog identifies a credential-validity probe as the last successful authenticated request. This does not date every defensive action.
- date: Dec 8, 13:16–17:22 UTC
  title: Known entry routes and server access restricted
  body: PostHog restricted elevated access at 13:16, closed the deprecated endpoint at 13:53, blocked MCP internal access at 14:28 and internet access to warehouse servers at 14:29. It changed relevant server passwords at 16:29 and blocked unverified database extensions at 17:22.
- date: Dec 8, 15:28–20:41 UTC
  title: Sessions and connected-app tokens invalidated
  body: All US/EU users were signed out at 15:28; old-credential attempts against the US API at 15:31–15:41 failed. Attacker network addresses were blocked at 16:10, all US connected-app tokens revoked at 16:35 and 5,000 potentially affected EU tokens revoked at 20:41.
- date: Dec 9, 01:08 UTC
  title: Elevated sessions end on signs of theft
  body: PostHog changed elevated-session handling to terminate access at the first sign of theft. Broader infrastructure hardening continues.
- date: Dec 11, 12:10 UTC
  title: Temporarily disabled features restored
  body: Features including Workflows test-email triggering, disabled on December 8 during hardening, were restored. This is feature recovery, not withdrawal of credential-replacement advice.
- date: Dec 11, 2026
  title: Public report and PSA-2026-00003 published
  body: PostHog confirms the key theft and contact-data viewing, distinguishes potential exposures, and says affected users were contacted before disclosure. The advisory marks known attack routes fixed; no customer software version threshold is supplied.
checklist:
- title: Verify your individual notice and affected credentials
  hint: Use your established PostHog channel or security@posthog.com; managed accounts can use their known PostHog Slack channel. Project-key notices sent to 760 people identify the provider and last four key characters; other notices have account-specific instructions. Match any key identifiers to your own inventory and affected users; 760 notification recipients and 2,365 owners/admins are not unique affected-organization totals. PostHog says its incident emails come only from security@posthog.com and it will never ask you to send a key or password.
- title: Replace secrets in the services that issued them
  hint: 'Follow your notice. Replace AI provider keys saved in AI Observability settings: PostHog treats these encrypted keys as exposed and cannot revoke them for you. Also replace any secret sent in a prompt, event, trace, setup wizard, SQL query or notified plain destination field such as a webhook header. Use the issuing provider’s trusted controls to revoke the old key, create its replacement and update legitimate consumers. Verify old access is invalid; as a defensive check, review relevant provider usage/billing for unfamiliar activity. A key can belong to one of your users; coordinate with its owner.'
- title: Review PostHog access and restore integrations through trusted flows
  hint: In PostHog account settings examine personal API keys and remove unused ones. Review organization members and connected services and remove obsolete access. All US connected-app tokens and the specified 5,000 EU tokens were revoked; this is not a statement that every personal API key was stolen or every EU token revoked. If an integration needs reconnection, use its established authorization flow and validate it with the service owner. A PostHog sign-out does not revoke an external AI provider key.
- title: Keep secrets out of telemetry and preserve evidence
  hint: Never put secrets in prompts, events or traces. Review the data your product sends and redact secrets before collection; removing stored text does not invalidate a stolen key. Preserve your notice, key identifiers, relevant access/usage records and timestamps for the known support route, without sharing live secrets. PostHog reports trace redaction, query-log scrubbing and internal masking, but incomplete logging means absence of an alert is not forensic clearance.
sources:
- name: PostHog December 11 complete incident report
  url: https://posthog.com/blog/posthog-attack-dec-2026
  primary: true
  says: Original UTC attack/response timeline, 329-key provider breakdown, 321 customers’ contact data, under 0.5% organization impact, confirmed versus potential exposures, notification populations and full customer actions.
- name: PostHog PSA-2026-00003 security advisory
  url: https://posthog.com/handbook/company/security-advisories
  primary: true
  says: Dates disclosure to December 11, marks known routes fixed, confirms provider revocation work and user notifications; AI Observability stored keys require customer replacement. Same company origin, distinct from older June/August advisories.
---

PostHog disclosed **PSA-2026-00003 on December 11**, describing successful access from December 6–8. The attacker chained MCP access to internal services, a deprecated SQL-injection endpoint and account-validation flaws, then searched warehouse query logs and internal AI traces. It also ran commands on a warehouse server and read its configuration and credentials. This confirmed SaaS intrusion and customer-secret theft warrants L4; no CVE, public technical IoC inventory or customer fixed-version threshold is supplied.

The **329 stolen plaintext provider keys** comprise **Google 250, OpenAI 26, Anthropic 25, Groq 13, OpenRouter 12 and xAI 3**. They appeared in setup/SQL text, customers’ user traces, and copies produced by PostHog’s own AI features. These are keys, not organizations. Separately, elevated access exposed **321 customers’ names and email addresses**; that contact dataset did not itself contain keys or other information. PostHog reports total impact below **0.5% of organizations**, without a unique-person total or financial-loss figure.

PostHog has **no evidence of downloads of customer analytics events, session recordings or other product data**. Its logs do not record every action. It therefore treats US login sessions/connected-app tokens from December 7 17:30–23:50 UTC, encrypted AI Observability provider keys and notified plain destination secrets as potentially exposed. This is not confirmation that encrypted keys were decrypted or every customer’s data was copied.

The company closed known routes, invalidated sessions/tokens as dated above, rotated internal secrets and worked with providers to revoke exposed inference keys. It emailed **760 people** whose projects sent an exposed key, **2,365 owners/admins** with AI Observability keys, and the 321 customers whose contact information was viewed. These populations may overlap and must not be added into a victim total. Stored AI Observability keys still require action by their owners. PostHog also reports redaction, network isolation, reduced internal access and least-privilege database credentials, while additional logging and hardening continue. Feature restoration and an advisory marked fixed do not replace customer credential remediation.
