---
title: Exalate Cloud restores Zendesk sync after unauthorized hosting access
level: 4
date: '2026-12-17'
updated: '2026-12-21'
tags: [Exalate, SaaS, integrations, OAuth]
summary: Exalate confirmed unauthorized access to part of Cloud hosting on December 16. Providers revoked integration tokens. Exalate finished infrastructure hardening maintenance. Zendesk is available for reauthorization. Jira Cloud and Salesforce remain paused. ServiceNow recovery, customer data access and the affected count remain unconfirmed.
splash: Exalate Cloud customers and administrators of connected systems, including Jira Cloud, Salesforce, ServiceNow and Zendesk.
wipe: Reauthorize Zendesk and verify a test ticket. Keep paused integrations installed and audit integration-user activity from December 16.
inTheWild: 'yes'
inTheWildNote: Exalate confirmed unauthorized access to part of its Cloud hosting environment.
timeline:
- date: Dec 16, 2026
  title: Unauthorized access affects part of Exalate Cloud hosting
  body: Exalate later confirmed the access and said it closed the identified routes and blocked further access through them.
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
checklist:
- title: Keep paused integrations installed
  hint: Leave the Exalate app installed for Jira Cloud, including Forge, and ServiceNow. Keep the Salesforce package installed. Exalate says the disabled integrations cannot be reinstalled. Wait for official reauthorization steps and verify sync after access returns.
- title: Reauthorize Zendesk and test synchronization
  hint: Open the Zendesk connection in the Classic node or New Exalate workspace. In New Exalate, choose Update authentication under System Authentication. Sign in as a Zendesk administrator and approve the new access request. Run a manual sync with a test ticket. If reauthorization fails, use the Exalate support portal.
- title: Confirm timing before rotating ServiceNow credentials
  hint: Coordinate with verified Exalate support while synchronization is paused. For OAuth, open the node console before changing the ServiceNow client secret. When rotation and reauthorization are available, save the new secret in the node, authorize, test sync and revoke old tokens in ServiceNow. For Basic Auth, change the proxy-user password and reauthenticate it in the Exalate console.
- title: Rotate Azure DevOps and Microsoft Entra integration credentials
  hint: Keep the authenticated Exalate console open. Remove the old Entra application client secret or revoke the Azure DevOps PAT, as applicable. Revoke the integration user’s Entra sessions, create a replacement credential, save it in Exalate and verify synchronization when available. Report the revocation time and time zone and the audit outcome through the established support channel.
- title: Replace Freshdesk and Freshservice keys and reauthorize GitHub
  hint: Keep the Exalate console open, remove the old Freshdesk or Freshservice credential, create a new proxy-user API key and enter it under General Settings → Configure. For GitHub, Exalate revoked token access. Reauthorize under General Settings in Classic or System Properties in New Exalate. Verify synchronization when available and report the revocation time and time zone and the audit outcome through verified support for Freshdesk or Freshservice.
- title: Audit and preserve integration activity
  hint: Review connected systems’ audit logs from December 16 onward for activity by the Exalate integration user that you cannot account for. Preserve the records and report findings through the Exalate support portal. Exalate makes its incident indicators available through its Trust Center under NDA. Request access through your organization’s authorized contact. Keep credentials and tokens out of email replies.
- title: Verify Classic connector rollout and service status separately
  hint: Check the vendor’s Classic 5.39.1 release notes for your connector. Check the incident detail and provider advisories before reauthorizing and testing sync. Check the incident notice for your connector even after the hotfix rollout or infrastructure maintenance completes.
sources:
- name: Exalate Cloud security incident detail
  url: https://status.exalate.com/incidents/l5vdzxzzg0pr
  primary: true
  says: Documents the first disclosure, credential guidance, integration suspension and Zendesk reauthorization after restoration.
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
---

Exalate says it detected the intrusion on December 17, after unauthorized access on December 16. The public notice describes access to part of its hosting environment. It does not identify a CVE, publish a customer count or establish that data was copied from any connected service. Suspended syncs reflect containment measures. Exalate attributes app and token restrictions to Atlassian, Salesforce and Zendesk, and lists ServiceNow among the paused Exalate integrations without attributing a separate platform action to ServiceNow.

On December 19, Exalate said the wider maintenance would interrupt sync on all Exalate Cloud nodes, including other connectors. The separate maintenance entry listed an end time of December 21 at 07:15 UTC. That time was a schedule, and Exalate gave no confirmed restoration date for the four suspended integrations at the time. The Classic 5.39.1 upgrade record links release notes for Jira Cloud, GitHub, Azure DevOps, Salesforce, ServiceNow, Zendesk, Freshdesk, Freshservice and Asana. Check the release notes for the connector in use.

At 19:34 UTC on December 20, Exalate reported Zendesk restoration for Classic and New Exalate Cloud. Administrators need to reauthorize and test synchronization. Jira Cloud and Salesforce remain unavailable. The update gives no new ServiceNow restoration status or customer data findings.

At 07:15 UTC on December 21, Exalate marked the separate infrastructure hardening maintenance complete. It covered the Cloud mapper, hosting platform and connection service. The incident notice still only confirms Zendesk restoration. Continue to check the incident notice and the relevant platform before reauthorizing or testing a paused connector.
