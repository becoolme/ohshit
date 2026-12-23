---
title: Exalate Cloud confirms node database access and urges ServiceNow credential rotation
level: 4
date: '2026-12-17'
updated: '2026-12-23'
tags: [Exalate, SaaS, integrations, OAuth]
summary: Exalate confirmed unauthorized access to Cloud node databases and creation of backups. It is treating customer data as copied while it investigates. ServiceNow administrators should rotate integration credentials immediately. Zendesk can be reauthorized.
splash: Exalate Cloud customers and administrators of connected systems, including Jira Cloud, Salesforce, ServiceNow and Zendesk.
wipe: Rotate ServiceNow credentials now. Audit activity from Dec 16 at 18:27 UTC. Keep paused integrations installed.
inTheWild: 'yes'
inTheWildNote: Exalate confirmed unauthorized access to part of its Cloud hosting environment.
timeline:
- date: Dec 16, 2026
  title: Unauthorized access affects part of Exalate Cloud hosting
  body: Exalate later confirmed the access and said it closed the identified routes and blocked further access through them.
- date: Dec 17, 2026, 06:29 UTC
  title: Exalate identifies a security incident
  body: The vendor initially assessed the previous evening’s alert as an outage and later closed the identified access paths.
- date: Dec 17, 2026, 21:33 UTC
  title: Exalate first posts the incident publicly
  body: The company says it is replacing credentials in affected environments and contacting affected customers directly.
- date: Dec 18, 2026
  title: Exalate releases Classic 5.39.1 security hotfixes
  body: The vendor lists connector-specific release notes. Salesforce separately disables Exalate connections to customer instances as a precaution.
- date: Dec 19, 2026, 00:15 UTC
  title: Exalate marks the Classic upgrade maintenance complete
  body: The rollout maintenance ended, while external provider suspensions remained in effect.
- date: Dec 19, 2026, 11:15 UTC
  title: Exalate consolidates suspension and recovery guidance
  body: The company lists four suspended integrations, reports broader sync downtime during maintenance, and supersedes earlier uninstall instructions.
- date: Dec 20, 2026, 19:34 UTC
  title: Exalate restores the Zendesk connector
  body: Reauthorization is available for Classic and New Exalate Cloud. Jira Cloud and Salesforce remain unavailable, and the update does not announce a ServiceNow restoration.
- date: Dec 21, 2026, 07:15 UTC
  title: Exalate completes infrastructure hardening maintenance
  body: The maintenance record covers Cloud hosting and connection services. The Classic 5.39.1 rollout was tracked separately. The security incident notice still gives no additional connector restoration.
- date: Dec 21, 2026, 19:12 UTC
  title: Exalate urges immediate ServiceNow credential rotation
  body: The update dated 19:10 UTC says the old credentials could still work. It confirms ServiceNow remains paused and plans an additional Cloud security release.
- date: Dec 22, 2026
  title: Exalate releases Classic for Jira Cloud 5.39.2
  body: The release note confirms incident-related security fixes. It does not establish completed deployment to every node or connector restoration.
- date: Dec 22, 2026, 20:15 UTC
  title: Exalate reports Cloud deployment and calls for Docker upgrades
  body: The incident notice says 5.39.2 is deployed to Exalate Cloud and other connectors run it. Jira Cloud, Salesforce and ServiceNow remain disabled with no restoration date; Zendesk still needs reauthorization.
checklist:
- title: Keep paused integrations installed
  hint: Leave the Exalate app installed for Jira Cloud, including Forge, and ServiceNow. Keep the Salesforce package installed. Exalate says the disabled integrations cannot be reinstalled. Wait for official reauthorization steps and verify sync after access returns.
- title: Reauthorize Zendesk and test synchronization
  hint: Open the Zendesk connection in the Classic node or New Exalate workspace. In New Exalate, choose Update authentication under System Authentication. Sign in as a Zendesk administrator and approve the new access request. Run a manual sync with a test ticket. If reauthorization fails, use the Exalate support portal.
- title: Rotate ServiceNow credentials now
  hint: Set a new ServiceNow client secret and reset the integration-user password even while sync is paused. For OAuth, open the authenticated node console before changing the secret. Save the replacement under General Settings when the node console is accessible. Revoke old tokens in ServiceNow, then reauthorize and test once the connector is available. With Basic Auth, reauthenticate the integration user in the Exalate console when available.
- title: Rotate Azure DevOps and Microsoft Entra integration credentials
  hint: Keep the authenticated Exalate console open. Remove the old Entra application client secret or revoke the Azure DevOps PAT, as applicable. Revoke the integration user’s Entra sessions, create a replacement credential, save it in Exalate and verify synchronization when available. Report the revocation time and time zone and the audit outcome through the established support channel.
- title: Replace Freshdesk and Freshservice keys and reauthorize GitHub
  hint: Keep the Exalate console open, remove the old Freshdesk or Freshservice credential, create a new proxy-user API key and enter it under General Settings → Configure. For GitHub, Exalate revoked token access. Reauthorize under General Settings in Classic or System Properties in New Exalate. Verify synchronization when available and report the revocation time and time zone and the audit outcome through verified support for Freshdesk or Freshservice.
- title: Inventory the data held on your node
  hint: Ask Exalate support for the issue list via a secure link. Review exchanged fields, failed syncs and attachments against the FAQ. Treat data as copied when assessing disclosure obligations. A clean Jira audit log does not rule out reads.
- title: Audit and preserve integration activity
  hint: Review connected systems’ audit logs from December 16 at 18:27 UTC onward for activity by the Exalate integration user that you cannot account for. Preserve the records and report findings through the Exalate support portal. Replace credentials embedded in sync scripts and notify the relevant regulator if needed. Exalate makes its incident indicators available through its Trust Center under NDA. Request access through your organization’s authorized contact. Keep credentials and tokens out of email replies.
- title: Verify Classic connector rollout and service status separately
  hint: The December 22 incident notice says 5.39.2 is deployed to Exalate Cloud and asks Docker users to upgrade now. Verify your managed node through official support or update your self-hosted installation to 5.39.2. Jira Cloud, Salesforce and ServiceNow remain disabled without a restoration date. Check connector status before reauthorizing or testing sync; do not uninstall paused apps.
sources:
- name: Exalate Cloud security incident detail
  url: https://status.exalate.com/incidents/l5vdzxzzg0pr
  primary: true
  says: Documents the first disclosure, Zendesk reauthorization, urgent ServiceNow rotation, connector status and planned hotfix.
- name: Exalate Classic 5.39.1 upgrade record
  url: https://status.exalate.com/incidents/d6z33vxyvwzf
  primary: true
  says: Records the completed upgrade maintenance and links the connector release notes.
- name: Exalate status and infrastructure maintenance schedule
  url: https://status.exalate.com/
  primary: true
  says: Lists incident updates and the separate infrastructure hardening window.
- name: Exalate Classic Jira Cloud hotfix release notes
  url: https://community.exalate.com/t/jira-cloud-version-5-39-1/8657
  primary: true
  says: Identifies Classic 5.39.1 as the Jira Cloud security hotfix associated with the incident.
- name: Exalate Cloud infrastructure maintenance record
  url: https://status.exalate.com/incidents/789tr1ftwrr3
  primary: true
  says: Records completion of the security-related Cloud maintenance on December 21 at 07:15 UTC.
- name: Exalate incident FAQ and data scope
  url: https://community.exalate.com/t/exalate-cloud-security-incident-frequently-asked-questions/8659
  primary: true
  says: Describes the database access and backup windows, affected fields, credential exposure, containment and self-hosted update guidance.
- name: Exalate Classic for Jira Cloud 5.39.2 release note
  url: https://community.exalate.com/t/jira-cloud-version-5-39-2/8670
  primary: true
  says: Confirms the December 22 release with incident-related security fixes, without a fleet-wide rollout or connector-recovery claim.
---

Exalate says it detected the intrusion on December 17, after unauthorized access on December 16. The initial public notice described access to part of its hosting environment. Suspended syncs reflect containment measures. The later FAQ confirms that Atlassian, Salesforce and ServiceNow disabled the affected apps. Atlassian replaced Jira Cloud credentials, and Salesforce and Zendesk revoked their credentials. ServiceNow administrators still need to act.

On December 19, Exalate said the wider maintenance would interrupt sync on all Exalate Cloud nodes, including other connectors. The separate maintenance entry listed an end time of December 21 at 07:15 UTC. That time was a schedule, and Exalate gave no confirmed restoration date for the four suspended integrations at the time. The Classic 5.39.1 upgrade record links release notes for Jira Cloud, GitHub, Azure DevOps, Salesforce, ServiceNow, Zendesk, Freshdesk, Freshservice and Asana. Check the release notes for the connector in use.

At 19:34 UTC on December 20, Exalate reported Zendesk restoration for Classic and New Exalate Cloud. Administrators need to reauthorize and test synchronization. Jira Cloud and Salesforce remain unavailable. The update gives no new ServiceNow restoration status or customer data findings.

At 07:15 UTC on December 21, Exalate marked the separate infrastructure hardening maintenance complete. It covered the Cloud mapper, hosting platform and connection service. The incident notice still only confirms Zendesk restoration. Continue to check the incident notice and the relevant platform before reauthorizing or testing a paused connector.

In a December 21 update dated 19:10 UTC and posted at 19:12 UTC, Exalate confirmed Jira Cloud, Salesforce and ServiceNow remained disabled without a restoration date. Its guidance now calls for replacing the ServiceNow client secret and resetting the integration-user password immediately, since old credentials may still be accepted. Other Exalate Cloud connectors are running 5.39.1. Version 5.39.2 is planned for Cloud on December 22, and self-hosted Docker users will be notified when it is available. Exalate published a restricted root-cause summary in its Trust Center under NDA and plans a detailed report for December 30. The public FAQ provides the data scope below.

Exalate’s public FAQ says weaknesses in hosting isolation gave the attacker access to Cloud node databases between December 16 at 18:27 UTC and December 17 at 04:47 UTC. The attacker caused full node backups to be created inside Exalate between December 16 at 21:59 UTC and December 17 at 02:03 UTC. Exalate treats the customer data as copied while it investigates whether the backups left its environment. It has found no evidence of modifications or deletions in node databases. The number of affected people remains unknown. Exalate plans to contact customers whose synchronized content contains additional personal data before December 25.

The scope includes integration credentials, connection settings, sync rules and embedded secrets, the latest sent and received snapshots of synchronized items, attachment metadata and files that remained pending or failed, and failed sync records. Exalate says every Cloud node should be treated as affected, including pinned or custom nodes and nodes used with New Exalate. The accessed environment excluded self-hosted installations, although data those installations exchanged with Cloud nodes may have been exposed there. The FAQ says Exalate blocked the identified routes, deployed Classic 5.39.1 on December 18 and finished rebuilding affected clusters with new servers and keys on December 20. It says ServiceNow integration credentials for users with the admin role remain valid until changed.

The December 22 release note confirms **Exalate Classic for Jira Cloud 5.39.2** is released with incident-related security fixes. At **20:15 UTC**, the incident notice reports deployment to Exalate Cloud and asks Docker users to upgrade to 5.39.2 as soon as possible. This supersedes the FAQ’s planned-rollout wording. Jira Cloud, Salesforce and ServiceNow remain disabled with no restoration date; Zendesk needs reauthorization. Deployment does not invalidate copied integration or sync-script credentials, establish customer-side upgrades, or complete the investigation. The detailed report remains scheduled for December 30.
