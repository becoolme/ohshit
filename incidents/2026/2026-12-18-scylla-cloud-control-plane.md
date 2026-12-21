---
title: Scylla Cloud control-plane intrusion exposes cluster credentials
level: 4
date: '2026-12-18'
updated: '2026-12-21'
tags: [ScyllaDB, cloud, database, credentials]
summary: ScyllaDB says an intruder read cluster credentials and changed network access for some Scylla Cloud clusters. ScyllaDB confirmed data reads on some clusters and says it notified 11 customers about the breach. ScyllaDB restored new account registration on December 21 and closed its status incident. It has yet to publish a final data inventory.
splash: Scylla Cloud customers, including clusters in customer-owned cloud accounts. The vendor excludes self-managed ScyllaDB.
wipe: Rotate customer-owned CQL passwords, review network and cloud permissions, reset portal access and replace revoked personal API tokens.
inTheWild: 'yes'
inTheWildNote: ScyllaDB confirmed that an intruder read cluster credentials.
timeline:
- date: Dec 16–17, 2026 UTC
  title: Unauthorized access to the Scylla Cloud control plane
  body: ScyllaDB says accessed credentials included database passwords and network access was opened on some clusters.
- date: Dec 18, 2026, 10:51 UTC
  title: ScyllaDB publishes its initial incident notice
  body: After detecting unexpected security-group entries and declaring an incident at about 09:00 UTC, the vendor confirms credential access and asks customers to rotate database passwords.
- date: Dec 19, 2026, 10:56 UTC
  title: All personal API tokens revoked and account passwords reset
  body: Portal and ScyllaDB University passwords were reset as a precaution. Existing automation needs replacement personal API tokens.
- date: Dec 19, 2026
  title: ScyllaDB reports outbound traffic from a small number of clusters
  body: The company reports no evidence of customer data alteration and is investigating what left the clusters. It provides no exact count or data inventory.
- date: Dec 20, 2026, 00:12–00:32 UTC
  title: Existing customers regain portal, API and cluster creation
  body: Use the password reset on the official portal at first login. ScyllaDB separately restored cluster creation for existing customers and directed them to standalone Zendesk while in-app ticketing was disabled.
- date: Dec 20, 2026, 16:34 UTC
  title: Host keys replaced and precautionary node replacement underway
  body: ScyllaDB says all Cloud host keys were replaced and customer node replacement is underway. New account creation remains unavailable.
- date: Dec 20, 2026
  title: ScyllaDB confirms reads on some clusters and reports 11 customer notifications
  body: The vendor says it notified the 11 customers about the breach and separately contacted cluster owners with opened network paths or unusual reads.
- date: Dec 21, 2026, 17:58–18:08 UTC
  title: New account registration restored and status incident closed
  body: ScyllaDB reopened production registration. The closure notice did not establish final customer impact or confirm completion of the node replacements.
checklist:
- title: Rotate database passwords and review privileges
  hint: Change passwords for all customer-owned CQL users, including any customer-owned superuser. Review unfamiliar users, roles and grants before removing unauthorized entries. Keep vendor-managed scylla_* roles, which ScyllaDB rotated. The FAQ separately directs customers to remove a scylla_user account they did not create. Review database authentication and audit logs from December 16 onward where available.
- title: Review allowlists and provider-side permissions
  hint: Review the Scylla Cloud allowlist and AWS or GCP firewall configuration. Compare inbound rules for 43.250.54[.]169 and 43.250.54[.]165 and unexpected IAM users, roles, keys and policies with authorized changes. Remove unauthorized entries. In AWS, remove individual unauthorized inbound rules and keep the security groups. A match warrants investigation and does not by itself establish data access.
- title: Export customer-account audit evidence
  hint: For clusters in your own cloud account, review ScyllaCloud or ScyllaCloudRole activity in CloudTrail or Cloud Audit Logs across regions from December 16 00:00 to December 18 10:00 UTC. Distinguish calls from vendor addresses and send the export through a verified ScyllaDB support ticket.
- title: Restore portal access and automation securely
  hint: Open the official Cloud portal directly and use Forgot Password at first sign-in. Create replacements for revoked personal API tokens, update secret stores and integrations, and test automation. Do not share passwords or tokens with anyone contacting you about the incident.
- title: Check your cluster-specific notice
  hint: ScyllaDB says it notified all Cloud customers and sent additional details for potentially impacted clusters. Use independently verified ScyllaDB support if no notice arrived or findings are unclear. Verify the expected host key through a trusted channel before updating a local trust record.
sources:
- name: ScyllaDB official incident status history
  url: https://status.cloud.scylladb.com/incidents/8fs1nfq141x0
  primary: true
  says: Contains the initial disclosure, credential and audit instructions, portal and registration recovery, host-key replacement and the December 21 status closure.
- name: ScyllaDB CEO letter and incident FAQ
  url: https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/
  primary: true
  says: Explains the credential-related intrusion, cloud-only scope, outbound traffic, the 11 customer notifications and the forthcoming NebuSec report.
---

ScyllaDB says stolen credentials enabled access to an internal development and test environment before the Cloud control plane was reached. It attributes the breach to its hosted environment and excludes self-managed ScyllaDB Enterprise and open-source deployments. The provider removed unauthorized access and network changes, rotated credentials, and temporarily shut down the portal and API. It says database clusters continued serving traffic.

ScyllaDB describes a small number of affected customers and reports that network metrics show data left a small number of clusters. In its December 20 update, ScyllaDB confirms reads on some clusters and says it notified 11 customers about the breach. It separately reports contacting cluster owners with an opened network path or unusual read activity. Some firewall changes did not lead to access. The company has not published an inventory of the data copied out or evidence of data alteration. ScyllaDB reports that NebuSec’s preliminary review found no active persistence in the cloud control plane. Host-level analysis was still ongoing. The December 20 recovery posts restore specific functions for existing users while node replacement and the investigation continue.

ScyllaDB restored new production account registrations at 17:58 UTC on December 21 and marked the status incident resolved at 18:08 UTC. The closure update did not confirm completion of customer node replacement, publish a final data inventory or provide a forensic postmortem. ScyllaDB says its external incident responder, NebuSec, will publish a report, without giving a date. The database credential rotation and audit guidance still applies. Use an existing verified support ticket or your Customer Success contact for cluster-specific findings.
