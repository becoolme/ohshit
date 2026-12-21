---
title: applog discloses theft of customer information and external-service credentials
level: 4
date: '2026-12-07'
tags:
- applog
- ORO
- SaaS
- credential exposure
ecosystems: []
summary: ORO identifies 261 affected applog customers and 495 credential-bearing integration records. OAuth access/refresh tokens were not leaked. Eight customers report possible unauthorized access to linked services. applog remains suspended with no restart date; follow individual notices and invalidate exposed integration credentials.
splash: 261 current, former and trial-only applog customers; integration credentials and other records have different per-customer scopes.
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
- date: Dec 9, 2026
  title: Second notice quantifies records and narrows credential scope
  body: ORO identifies 261 organizations (109 current, 152 former/trial-only), 1,314 integration records at 91 firms including 495 credential-bearing records, and 40,427 registered-user records at 132 firms. OAuth access/refresh tokens were not leaked. Eight customers report possible access to linked services; the investigation and suspension continue. Joint regulator reporting is planned for December 11, not confirmed completed.
checklist:
- title: Inventory credentials registered with applog and verify your notice
  hint: Use your known applog administrator or applog-support@jp.oro.com and include former/trial integrations. ORO now identifies 261 affected organizations, but credential and record scope differs. Ask which integration records and credentials were actually read and follow the individual instructions. For records whose customer-level attribution is unresolved, individual notifications describe potentially viewable scope; those per-customer figures are not proof that every listed record was copied.
- title: Revoke or replace exposed credentials at their issuing services
  hint: Through each issuing service’s trusted administration controls, invalidate and reissue the exposed integration-account passwords, API keys or client secrets identified in your notice; follow that provider’s recovery guidance for exposed two-factor configuration. Update authorized consumers and verify old credentials no longer work. ORO says OAuth access and refresh tokens were not leaked and clarifies that integration credentials are not each employee’s external-service login. Do not turn the incident into an unsupported blanket claim that every employee password or OAuth token was stolen. applog shutdown or ORO internal credential changes do not invalidate copied external secrets.
- title: Review affected external accounts before restoring integrations
  hint: Preserve and review sign-in, API and administrative activity with each relevant service owner, including unexpected permission changes or new credentials. ORO says eight customers reported events suggesting possible unauthorized access to connected services; those reports are still under investigation and are not eight confirmed breaches. Escalate suspicious activity through the issuing provider and ORO. Wait for a verified restart notice and validate renewed integrations; no restart date is supplied.
- title: Reject impersonation and follow the investigation
  hint: ORO says it will never ask for passwords or verification codes by email or phone. Independently use the published support route and retain incident notices. The December 9 second notice says the service remains suspended and no suspicious access has been detected since the December 6 shutdown; that does not establish completed remediation. Joint reporting to the Personal Information Protection Commission was scheduled for December 11, and police consultation is reported. Do not infer reporting, investigation, restoration or compensation is complete merely because the scheduled date passed. Do not access or circulate alleged stolen datasets.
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
- name: ORO December 9 second applog incident notice
  url: https://www.oro.com/ja/pressrelease/2026/2026120902.html
  primary: true
  says: Quantifies affected organizations and known-read records, separates unresolved customer mapping from notification exposure ranges, explains decrypted viewing through a misused account, excludes OAuth tokens, clarifies integration versus employee login credentials, and reports eight possible downstream-access cases. Service remains suspended; December 11 joint regulator report planned, not confirmed.
updated: '2026-12-12'
---

ORO’s December 9 second notice revises the earlier, unquantified account of the **applog (formerly dxeco)** incident. The company confirms **261 affected organizations: 109 current customers and 152 former or trial-only customers**. The incident remains L4 because customer integration credentials were actually accessed and stolen; this is not a finding that all connected platforms were breached.

ORO says a database holding part of applog’s data was accessed and read from December 4 onward. On December 6 an applog account was also misused to view and steal external-service integration information. Those records were encrypted at rest, but that account’s permissions allowed decrypted viewing. This does not establish that the encryption was cryptographically broken; the intrusion method is still under investigation. Discovery and shutdown retain the explicitly sourced JST-to-UTC times in the timeline.

The second notice distinguishes records whose affected customer can be identified from confirmed read counts whose customer-level mapping is still unresolved:

| Identified records | Company-reported scope |
| --- | --- |
| Integration configuration | 1,314 records at 91 organizations; 495 contained authentication information |
| Registered applog users | 40,427 records at 132 organizations: names, email, department, role, employee number, join/exit dates and temporary login codes |
| Customer organizations | 261 records, including organization names and allowed IP addresses |

The integration secrets include service-account IDs/passwords, API keys, client secrets and two-factor configuration. ORO clarifies that these are integration credentials, **not every employee’s external-service login**, and that **OAuth access tokens and refresh tokens were not leaked**. Do not infer the current validity of historical temporary codes or identical exposure for each organization.

Separately, ORO identifies **365 external-account records, 6,787 usage-history records, 384 contract records and 3,761 other records** as read, while it cannot yet identify which customers’ particular records were involved. Account/usage data include names, emails, employee numbers and visited URLs; contracts include service names, terms and notes; other data include departments and allowed domains. For these unresolved mappings, individual notices give potentially viewable ranges, **not proof that every notified record was copied**. Do not add overlapping organization categories or record counts into a unique-person total. This replaces the December 7 notice’s merely possible account/usage exposure with confirmed aggregate reading and unresolved individual attribution.

**Eight customers report events suggesting possible unauthorized access to linked external services.** ORO is investigating with them; this is not confirmation of eight downstream breaches. Its suspension and access-route block continue, with no suspicious access detected since the December 6 shutdown. Customers whose integration information leaked are asked to invalidate and reissue credentials. There is still no restart date, final root-cause report or confirmed compensation outcome.

The second notice schedules joint reporting to Japan’s Personal Information Protection Commission for **December 11** and reports police consultation. That is a December 9 plan, not proof the report was filed. Other ORO services are in separate environments and have no identified customer-data impact in the company’s current assessment. Keep this December applog event separate from the October Studio website-form incident; no CVE, fixed software release or full technical IoC set is published in the cited notices.
