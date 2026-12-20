---
title: Impossible Cloud revokes storage keys after backend incident and account-data access
level: 3
date: '2026-11-30'
tags:
- Impossible Cloud
- S3
- cloud
- credentials
summary: Impossible Cloud’s postmortem identifies a self-hosted registry as the entry point and confirms access to account data, including addresses and invoices for a small subset. The vendor found no signs of object access, key export or console password exposure. Services are restored and revoked S3 and partner API keys still need replacement.
splash: Impossible Cloud storage and partner customers using revoked S3 access/secret keys or partner API keys, including backup integrations.
wipe: Create replacement keys in the official consoles, update every integration and verify backups; revoked keys will not be re-enabled.
inTheWild: 'yes'
inTheWildNote: The provider confirms account-information access during the backend security incident.
oneLiner: A key-management backend incident exposed administration-account information and forced precautionary key revocation and storage-access disruption.
cves: []
fixed: []
timeline:
- date: Nov 30, 2026, 20:20 UTC
  title: Security incident disclosed and affected S3 keys disabled
  body: After earlier console and service outages, the provider reports suspicious backend key-management activity and precautionary key disablement. Requests using disabled keys are rejected.
- date: Dec 1, 2026, 09:18 UTC
  title: Old keys will not return
  body: The provider says console passwords are unaffected and disabled keys will not be re-enabled. New S3 keys will be required in applications and backup jobs once console access returns.
- date: Dec 1, 2026, 14:15 UTC
  title: Provider says stored objects were not accessed
  body: Its investigation reaches this conclusion; service restoration is still pending. Later launch attempts miss the planned December 2 08:00 CET target.
- date: Dec 2, 2026, 17:34 UTC
  title: Resolved update confirms services available and account information accessed
  body: The provider says users can create S3 and partner API keys again. Account names, email addresses and usage data were accessed. It found no evidence of S3 access/secret-key exposure but cannot rule it out; forensic analysis and a full postmortem remain pending.
- date: Dec 3, 2026
  title: Vendor expands the public account-data scope
  body: Depending on account type, accessed information includes contact names, email addresses and usage metrics; a small number of accounts also had postal addresses and invoice data accessed. The vendor says credit card data and login passwords remained safe and a full postmortem is still forthcoming.
- date: Dec 17, 2026
  title: Provider publishes its postmortem after forensic review
  body: The provider identifies its self-hosted software registry as the entry point. Independent forensics reviewed the storage-access analysis. The provider found no evidence of malicious access to customer buckets or key export.
checklist:
- title: Replace revoked S3 and partner API credentials everywhere
  hint: Sign in through the official Impossible Cloud storage or partner console, create replacement keys and update applications, integrations and backup jobs. Disabled keys will not be re-enabled. Inventory CI secrets, credential stores and scheduled jobs so a working console does not leave integrations using rejected keys.
- title: Verify backup and application recovery with the new credentials
  hint: Check job logs for rejected requests during the incident, rerun failed backups as appropriate and verify that a representative backup can be read or restored under your normal recovery procedure. The provider reports service restoration; this does not prove your own jobs caught up or that your old keys work.
- title: Separate confirmed account-data access from unproved key or object theft
  hint: Check the provider notice and customer-specific GDPR notification for your scope. The December 3 blog adds contact names and, for a small subset, postal addresses and invoice data to the account/email/usage information. The provider found no indication of stored objects being accessed, changed or deleted; console passwords and credit card data were unaffected, while key exposure remains uncertain. Retain access/audit logs and report unexplained activity to help@impossiblecloud.com; a match alone is not proof of compromise.
- title: Verify notices and the postmortem through official support
  hint: The provider warns about emails or calls seeking credentials or payment and says it will never ask for secret keys, passwords or payment details. Verify requests through your existing official support channel. The December 17 postmortem identifies the entry point. The provider has not disclosed a total affected count or financial loss.
sources:
- name: Impossible Cloud complete incident history and resolved security update
  url: https://status.impossiblecloud.com/incidents/257746
  primary: true
  says: 'Original history read in full: November 30 security disclosure and key disablement, December 1 permanent revocation guidance, December 2 recovery, confirmed administration-account data access and uncertain key exposure. The resolved post is timestamped 18:34 CET; the page header ends maintenance at 18:38 CET, four minutes later. Its referenced customer GDPR notice is not reproduced on this public page.'
- name: Impossible Cloud December 3 service and incident explanation
  url: https://www.impossiblecloud.com/blog/service-update
  primary: true
  says: Confirms unauthorized backend access, expands account-data scope to contact names and a small subset’s postal addresses/invoice data, excludes credit card data/passwords, reports no indication of object access/change/deletion, reiterates replacement keys and a forthcoming full postmortem.
- name: Impossible Cloud December 17 forensic postmortem
  url: https://www.impossiblecloud.com/blog/incident-post-mortem
  primary: true
  says: Identifies the registry entry point, administrative information accessed, forensic findings and recovery actions.
updated: '2026-12-20'
---

Impossible Cloud disclosed suspicious activity in a backend system used for key management on November 30. It disabled affected S3 keys at 21:20 CET (20:20 UTC), after console and service outages earlier that day. The first explicit security disclosure in this history is that evening, rather than the maintenance start at 12:04 CET.

The December 2 resolved update confirms access to account information in administration systems, including account names, email addresses and usage data. It says stored objects were not accessed and storage/partner console login credentials were unaffected. S3 access and secret-key exposure is different: the provider found no evidence of it but could not rule it out, so it revoked potentially affected S3 and partner API keys. Do not turn that precaution into proof that keys or stored files were stolen.

All services are available again according to the resolved post at 18:34 CET on December 2 (17:34 UTC). The page header ends the maintenance at 18:38 CET; those are distinct timestamps, not an independently measured security-outage interval. Disabled keys will not be re-enabled. Customers must create replacements in the consoles and update every consuming application, integration and backup job. Earlier restoration estimates were missed, so use the actual recovery statement rather than those superseded targets.

This is rated L3 because a storage provider's key-management incident required widespread integration and backup remediation, with account-data access confirmed. The public evidence does not establish mass object theft, proven key theft, a victim count or a loss total. The December 17 postmortem identifies the entry point. The public page refers to a separate customer GDPR notice without reproducing it; more detailed customer scope must be checked against that notice rather than inferred.


The company’s December 3 explanation expands the public data scope: contact names, email addresses and usage metrics depend on account type; for a small number of accounts, postal addresses and invoice data were also accessed. It does not quantify that subset. Credit card data and login passwords remained safe, according to the provider. It found no indication that stored objects were accessed, changed or deleted. This remains the provider’s investigation finding, not an independent forensic guarantee. The new post confirms unauthorized backend access, retains the uncertain-key-exposure distinction and replacement-key instructions, and still promises a later full postmortem.


The December 17 postmortem identifies a self-hosted software registry as the entry point. The provider attributes the intrusion to a third-party component used by the registry. It has not published a component name, CVE or affected version. It removed the registry, rebuilt affected systems from verified images, rotated application secrets and certificates, and tightened build permissions and network access.

Independent forensics reviewed the provider’s storage-log analysis, which found no indication of malicious access to customer buckets. The examined systems showed no malware, persistence or unauthorized production software changes. The provider found no evidence that S3 or partner API keys were exported and revoked all such keys as a precaution. It reaffirmed that some administrative account data was accessed, notified affected customers and partners directly, and reported the incident to the data protection authority and Germany’s Federal Office for Information Security.
