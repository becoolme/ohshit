---
title: Scylla Cloud control-plane intrusion exposes cluster credentials
level: 4
date: '2026-12-18'
updated: '2026-12-31'
tags: [ScyllaDB, cloud, database, credentials]
summary: ScyllaDB confirms credential theft and data reads, with 11 customers notified. Registrations resumed and the status incident closed December 21. NebuSec’s December 26 correction puts last access at December 19, 19:25 UTC and says credential rotation and node replacement continue. Rotate credentials and review access; final data scope remains unquantified.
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
- date: Dec 22, 2026
  title: NebuSec publishes its investigation
  body: The report identifies an internal build-monitor flaw, credential theft and a second wave. Its initial last-access time of December 19 at 18:52 UTC was corrected on December 26.
- date: Dec 24, 2026
  title: ScyllaDB corrects the attack window and confirms the entry point
  body: The vendor expands its earlier December 16–18 window through December 19 and identifies SSRF in the internet-facing build monitor as the Jenkins-token theft mechanism.
- date: Dec 26, 2026
  title: NebuSec corrects the last-access time and remediation status
  body: Last confirmed access was December 19 at 19:25 UTC through an attacker-created console account, locked seconds later. The revised report adds its source IP and says credential rotation and node replacement remain in progress; remediation information was last updated December 25.
- date: Dec 27, 2026
  title: NebuSec separates an unrelated password-spray observation
  body: The revised Table 2 identifies seven published addresses as the most active of 154 in a separate SSO spray, with 1,737 failed attempts and no proven link to the intruder. These observations are not confirmed attacker infrastructure.
- date: Dec 31, 2026, 05:20 UTC
  title: Crypto.com reports possible Exchange transaction-data impact
  body: Crypto.com attributes the notice to its supplier ScyllaDB, says only its Exchange customers’ transaction data may have been affected and says it has contacted all potentially affected customers. It states customer funds are safe and were never at risk, without publishing a customer or record count.
checklist:
- title: Rotate database passwords and review privileges
  hint: Change passwords for all customer-owned CQL users, including any customer-owned superuser. Review unfamiliar users, roles and grants before removing unauthorized entries. Keep vendor-managed scylla_* roles, which ScyllaDB says it rotated; confirm your cluster’s current status with support. The FAQ separately directs customers to remove a scylla_user account they did not create. Review database authentication and audit logs from December 16 onward where available.
- title: Review allowlists and provider-side permissions
  hint: Review the Scylla Cloud allowlist and AWS or GCP firewall configuration. Compare inbound rules for 43.250.54[.]169 and 43.250.54[.]165 and unexpected IAM users, roles, keys and policies with authorized changes. Remove unauthorized entries. In AWS, remove individual unauthorized inbound rules and keep the security groups. A match warrants investigation and does not by itself establish data access.
- title: Export customer-account audit evidence
  hint: For clusters in your own cloud account, review ScyllaCloud or ScyllaCloudRole activity in CloudTrail or Cloud Audit Logs across regions from December 16 00:00 to December 18 10:00 UTC. NebuSec specifically highlights December 16 21:11 to December 17 07:28 UTC for AWS cross-account role activity. Preserve the broader window too. The FAQ identifies 18.158.243[.]142 and 3.221.205[.]29 as vendor control-plane addresses, not attacker indicators; verify expected vendor calls with support and submit exports through that verified channel.
- title: Restore portal access and automation securely
  hint: Open the official Cloud portal directly and use Forgot Password at first sign-in. Create replacements for revoked personal API tokens, update secret stores and integrations, and test automation. Do not share passwords or tokens with anyone contacting you about the incident.
- title: Check your cluster-specific notice
  hint: ScyllaDB says it notified all Cloud customers and sent additional details for potentially impacted clusters. Use independently verified ScyllaDB support if no notice arrived or findings are unclear. Verify the expected host key through a trusted channel before updating a local trust record.
- title: Correlate the complete responder indicator list with audit evidence
  hint: Search available logs from December 14 onward for all thirteen addresses, 43.250.54[.]169, 43.250.54[.]165, 84.201.5[.]230, 193.178.159[.]151, 35.150.207[.]230, 185.209.199[.]103, 203.86.122[.]227, 47.85.161[.]37, 18.217.207[.]216, 178.104.223[.]220, 37.187.109[.]70, 187.172.50[.]220 and 116.80.96[.]95. The December 26 revision adds 185.209.199[.]103 for the attacker-created console account. The December 27 Table 2 correction identifies the last seven listed IPs as the most active of 154 addresses in a separate SSO spray, with 1,737 attempts, all failed, with no proven link to this intruder. The report does not publish all 154 addresses. It also leaves 193.178.159[.]151 (Jenkins probing and 724 failed SSO attempts) unlinked and 35.150.207[.]230 (HTTP 401 sign-ins) unconfirmed. Do not label every address in this observation list attacker-controlled. Correlate matches with role sessions, credential creation, network changes, console-account activity and private-repository cloning with git/2.53.0-Linux. The client version also has legitimate uses. An IP match alone does not establish compromise.
- title: Revoke delegated cloud credentials at their issuer
  hint: Rotate cloud keys or delegated-role credentials configured in Scylla Cloud and review their use since December 16. Ask ScyllaDB to confirm cluster administrator password replacement. Follow cluster-specific notices when they differ from the general report.
- title: Confirm outstanding credential rotation and node replacement
  hint: Ask verified ScyllaDB support which credentials and database nodes remain to be replaced for your clusters, and coordinate completion and validation. NebuSec’s December 26 revision says rotation continues and some nodes are retained for evidence. Keep relevant audit exports and follow cluster-specific instructions; the closed status incident does not establish that all recovery work is complete.
- title: "Crypto.com Exchange customers: verify your individual notice"
  hint: Use the usual official Crypto.com app, bookmarked site or established support channel to check your notice. Crypto.com says the possible impact is limited to Exchange customer transaction data and says it contacted all potentially affected customers; it does not quantify that population. Its customer-fund safety statement is a company claim, not a final ScyllaDB data inventory. The database-operator rotation steps above apply to people administering Scylla Cloud, not automatically to every exchange customer.
sources:
- name: ScyllaDB official incident status history
  url: https://status.cloud.scylladb.com/incidents/8fs1nfq141x0
  primary: true
  says: Contains the initial disclosure, credential and audit instructions, portal and registration recovery, host-key replacement and the December 21 status closure.
- name: ScyllaDB CEO letter and incident FAQ
  url: https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/
  primary: true
  says: Explains cloud-only scope, outbound traffic and 11 customer notifications. Its December 24 update corrects the attack window and confirms SSRF, but still gives the earlier 18:52 UTC last-access time and broader completed-rotation claims.
- name: NebuSec independent incident response report
  url: https://nebusec.ai/research/scylladb-security-incident/
  primary: true
  says: Describes the entry point, second wave and customer actions. Its December 26 correction gives 19:25 UTC as last access, 22-minute security-group containment, thirteen IP indicators and continuing credential rotation and node replacement, with remediation information updated December 25. The December 27 Table 2 correction separates a 154-address SSO spray from the confirmed intrusion; the seven published spray IPs are not proven linked to the intruder.
- name: Crypto.com December 31 supplier-incident statement, public copy
  url: https://api.fxtwitter.com/cryptocom/status/2138505495875063824
  primary: true
  says: "Original https://x.com/cryptocom/status/2138505495875063824; public copy gives December 31, 05:20:16 UTC. Reports possible Exchange customer transaction-data impact, outreach to all potentially affected customers and a customer-funds-safe/never-at-risk statement. No affected customer or copied-record total is supplied."
---

ScyllaDB’s December 24 update confirms that an internet-facing build monitor had an SSRF flaw that disclosed its Jenkins administrator token. This replaces the original letter’s account of initial entry using stolen credentials. Credential theft then enabled access to development and test systems and the Cloud control plane. The vendor excludes self-managed ScyllaDB Enterprise and open-source deployments. It removed known unauthorized access and network changes, began credential rotation and temporarily shut down the portal and API. It says database clusters continued serving traffic. Cluster passwords alone were insufficient: the attacker also needed a permitted network path and opened firewall rules for targeted clusters.

ScyllaDB describes a small number of affected customers and reports that network metrics show data left a small number of clusters. In its December 20 update, ScyllaDB confirms reads on some clusters and says it notified 11 customers about the breach. It separately reports contacting cluster owners with an opened network path or unusual read activity. Some firewall changes did not lead to access. The company has not published an inventory of the data copied out or evidence of data alteration. ScyllaDB reports that NebuSec’s preliminary review found no active persistence in the cloud control plane. Host-level analysis was still ongoing. The December 20 recovery posts restore specific functions for existing users while node replacement and the investigation continue.

ScyllaDB restored new production account registrations at 17:58 UTC on December 21 and marked the status incident resolved at 18:08 UTC. The closure update did not confirm completion of customer node replacement, publish a final data inventory or provide a forensic postmortem. ScyllaDB linked the published NebuSec report on December 22. The database credential rotation and audit guidance still applies. Use a verified support channel or your Customer Success contact for cluster-specific findings.

**Revised investigation.** NebuSec’s December 22 report describes private-repository, platform-secret and customer-data access, followed by a second wave using credentials still valid at their issuers. ScyllaDB corrected its attack window on December 24 to **December 16–19 UTC**, replacing December 16–18. NebuSec’s **December 26 correction** changes the last confirmed access from December 19 at 18:52 UTC to **19:25 UTC** that day: an attacker-created console account was used and then locked seconds later. It adds **185.209.199[.]103** for that account and corrects removal of all attacker-added production AWS security-group rules to within **22 minutes** of starting December 18 containment. The vendor FAQ still shows the earlier last-access and 21-minute figures; this entry follows the responder’s later correction.

NebuSec verified that the original build monitor was no longer internet-accessible and that ScyllaDB redeployed a fixed version internally. It found no persistence in the Jenkins host or build-monitor disk snapshot and confirmed the backdoor IAM key was inactive on December 21. These bounded findings do not establish final recovery. The revised report says credential rotation is ongoing and database-node replacement remains in progress, with some nodes kept for evidence. This qualifies the vendor FAQ’s earlier claims that all database credentials and host keys had been rotated and affected-cluster VMs replaced. Findings retain a **December 21, 14:15 UTC** investigation cutoff, while remediation information was last updated **December 25**; the report was revised December 26. No successful third-party SSO, CRM or support sign-in is confirmed. That does not negate the attacker-created console account or platform access tokens, which the revised report separately lists. Customer data-read findings remain attributed to ScyllaDB’s review, and the final copied-data inventory remains unpublished.


A **December 27 correction to NebuSec’s Table 2** identifies seven published IPs as the most active of 154 addresses in a separate SSO password spray, totaling 1,737 failed attempts. No link to the intruder is proven. The table also leaves another probing/failed-SSO address unlinked and an HTTP-401 sign-in source unconfirmed. The thirteen published addresses are an investigation observation list, not thirteen confirmed attacker IPs; neither the two spray counts nor the IP counts establish additional compromised users.

**Downstream notice.** On December 31, Crypto.com identified ScyllaDB as the supplier in a notice saying only its **Exchange customers’ transaction data may have been affected**. It says it has reached out to all potentially affected customers and that customer funds are safe and were never at risk. These are Crypto.com’s statements, not confirmation that every Exchange customer was affected or that funds were stolen. The notice gives no affected-customer count or transaction-record inventory. ScyllaDB’s earlier 11-customer figure and Crypto.com’s end-customer population are different measures and must not be combined. The notice adds downstream scope to this existing supplier incident; it does not settle the responder’s outstanding rotation/node-replacement questions.
