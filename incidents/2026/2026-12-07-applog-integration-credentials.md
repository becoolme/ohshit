---
title: applog discloses theft of customer information and external-service credentials
level: 4
date: '2026-12-07'
tags: [applog, ORO, SaaS, credential exposure]
ecosystems: []
summary: ORO confirms customer data and external-service credentials were stolen from applog, formerly dxeco. The service is suspended, with no restart date. Current and former customers are under review; affected counts and the cause remain unknown. Follow individual notices and revoke or replace exposed credentials at the issuing services.
splash: Current and former applog customers, particularly those who registered external-service credentials for integrations.
wipe: Verify ORO notices; revoke or replace exposed external-service credentials, review their activity and track the investigation.
inTheWild: 'yes'
inTheWildNote: ORO confirms unauthorized access and theft of customer data and integration credentials.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Reported unauthorized-access window begins
  body: ORO later says the third party accessed applog and stole some customer information from December 4 onward; it gives no precise start time.
- date: Dec 5, 2026, 20:53 UTC
  title: ORO confirms unauthorized access
  body: The company's English disclosure explicitly dates discovery to December 6 at approximately 05:53 JST, equivalent to December 5 at 20:53 UTC.
- date: Dec 6, 2026, 02:52 UTC
  title: applog suspended and access route blocked
  body: ORO says it stopped the service at approximately 11:52 JST on December 6. Related-system shutdowns and credential changes or invalidation are also reported; customer contact starts sequentially that day, without a separate notification time.
- date: Dec 7, 2026
  title: Public notice separates confirmed theft from possible exposure
  body: ORO lists confirmed stolen data and credentials, investigates current and former customers and gives no affected count or restart date. Reporting to Japan's Personal Information Protection Commission is being prepared, and police consultation is in progress.
checklist:
- title: Inventory credentials registered with applog and verify your notice
  hint: Contact your known applog administrator or applog-support@jp.oro.com using ORO's original notice. Include former integrations when identifying registered credentials. ORO is investigating all current and former customers; this is not confirmation that every customer or every listed field was affected. Follow the individual credential-change instructions and ask which external accounts and secrets are in scope.
- title: Revoke or replace exposed credentials at their issuing services
  hint: ORO individually asks customers to change external-service credentials. Through each issuing service's trusted administration controls, invalidate exposed passwords, API keys or client secrets and issue replacements where needed; handle any exposed two-factor authentication configuration through that provider's recovery guidance. Update authorized consumers and verify that old credentials no longer work. applog's shutdown or ORO's internal credential changes do not establish that copied external credentials have been invalidated.
- title: Review affected external accounts before restoring integrations
  hint: As a precaution for exposed credentials, preserve and review available sign-in, API and administrative activity with each service owner, including unexpected permission changes or newly created credentials. Investigate suspicious activity through the provider's support process. The notice confirms credential theft, but does not establish that every connected service was subsequently breached. Wait for a verified restart notice and validate renewed integrations before relying on them.
- title: Reject impersonation and follow the investigation
  hint: ORO says it will never ask for passwords or verification codes by email or phone. Verify unexpected messages through the published support route and keep incident notices. Follow the company website for individual scope, completed remediation and a restart date; none is final in the December 7 notice. Do not access or circulate alleged stolen datasets.
sources:
- name: ORO original December 7 applog incident notice
  url: https://www.oro.com/ja/pressrelease/2026/20261207.html
  primary: true
  says: Confirms unauthorized access, customer-data and integration-credential theft, separate possible fields, service suspension, individual notices, ongoing investigation, contact route and unknown restart date.
- name: ORO English stock-exchange disclosure
  url: https://tdnet-pdf.kabutan.jp/20261207/140120261207592725.pdf
  primary: true
  says: Company's reference translation explicitly gives JST for discovery and suspension. It corroborates the scope and response of the Japanese notice, which takes precedence; this is the same evidentiary origin.
- name: ORO separate October 20 Studio website-form notice
  url: https://www.oro.com/ja/pressrelease/2026/20261020.html
  primary: true
  says: Earlier, distinct incident concerned website contact-form submissions through Studio, not the December applog service and stored integration-credential incident. Used only to distinguish events.
---

ORO disclosed on December 7 that an intruder stole information from its SaaS management service **applog, formerly dxeco**. Its investigation traces unauthorized access to December 4 onward. Confirmed theft of credentials for customers' external integrations creates a risk beyond the service itself and supports L4, even though the affected-customer and record counts are still unknown.

Confirmed stolen categories are customer organization information; subscribed SaaS products and contract information; applog user information such as email addresses, organizations and roles; and **external-service credentials registered for integration**, including IDs/passwords, API keys, client secrets and two-factor authentication settings. ORO separately lists managed SaaS-account and usage information, departments and permitted domains as **possibly** viewed or stolen. These categories do not establish identical exposure for every customer.

ORO is reviewing current and former customers, contacting customers sequentially since December 6 and individually requesting external-credential changes. It has suspended applog, blocked the known access route and is stopping related systems and changing or invalidating credentials. The cause, full scope and restart date remain under investigation. Its privacy-regulator report is being prepared and police consultation is underway; neither is described as completed. The notice gives no CVE, fixed software version, technical indicators or confirmed downstream account takeover.

The company says its other services run in separate environments, remain operational and have no identified customer-information impact at this stage. That is its current finding, not a completed forensic conclusion. The notice concerns the applog service and stored integration credentials; do not combine it with ORO's separate October notice about website-form exposure through Studio or with another SaaS vendor's breach.
