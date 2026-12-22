---
title: "Click takes its platform offline after application-secret abuse across customer tenants"
level: 4
date: 2026-12-21
tags: [ClickDimensions, Entra ID, SaaS, credential theft]
summary: "Huntress observed abuse of ClickDimensions application secrets in 18 tenants it monitors. Click took its platform offline and advised online customers to remove their Entra application secret and on-premises customers to change the Click service account password."
splash: "Click integration customers. Huntress observed abuse in 18 monitored tenants. The wider scope is unknown."
wipe: "Online: remove the Click app secret and wait for clearance to replace it. On-premises: change the Click service account password. Audit access."
inTheWild: 'yes'
inTheWildNote: "Huntress observed unauthorized application-secret use in 18 monitored tenants."
timeline:
  - date: Dec 18, 2026
    title: "Huntress dates the observed application-secret abuse to December 18"
  - date: Dec 21, 2026
    title: "Click posts service disruption and credential guidance"
    body: "At 01:25 UTC, Click reported authentication and security errors across four regions. At 15:53 UTC, it reported a precautionary shutdown and published separate guidance for online and on-premises customers."
  - date: Dec 22, 2026
    title: "Huntress details the scope and containment in its public write-up"
    body: "Huntress says it revoked the secrets where it detected unauthorized activity in customer tenants it protects."
checklist:
  - title: "Follow the credential instructions for your deployment"
    hint: "Online customers should remove the secret from the Click app registration in Microsoft Entra ID. Create or enter a replacement only after Click confirms it is safe. On-premises customers should change the service account password associated with Click."
  - title: "Check tenant activity and contain unauthorized access"
    hint: "Preserve service-principal sign-ins and Entra audit logs. Review the Click app and its owners for unfamiliar sign-ins, permissions, owners and new credentials. Remove unauthorized changes, secure affected owner accounts and require MFA. Review resource audit logs for activity under the affected identity."
  - title: "Confirm restoration before reconnecting"
    hint: "Follow Click's status and support notices, verify that the app has only the permissions it needs, and monitor its sign-ins and activity after reconnecting."
sources:
  - name: "Click status incident and customer actions"
    url: https://status.clickdimensions.com/incidents/ssjkfrq1f1h4
    says: "Confirms the precautionary shutdown, affected regions and separate credential guidance for each deployment."
    primary: true
  - name: "Huntress public incident write-up"
    url: https://www.reddit.com/r/msp/comments/1yqg1fr/clickdimensions_secret_abuse_across_multiple/
    says: "Reports direct observations from 18 monitored tenants, credential revocation and tenant review guidance."
    primary: true
---

Click, formerly ClickDimensions, provides marketing automation integrated with Microsoft Dynamics 365. Click took its platform offline as a precaution while it investigated unusual activity. Its status report identifies service disruption in the US, Canada, Europe and Australia.

Huntress observed unauthorized use of Click application secrets in 18 tenants it monitors. It saw access tokens issued for Dataverse, Azure Resource Manager and Microsoft Graph. In one tenant, the intruder also took over an app owner's account and added six new secrets across three apps. Exposure depends on the permissions already granted to the affected app identity.

The 18 tenants represent Huntress's observations. Click has yet to publish a total, say how the secrets were obtained or confirm what customer data, if any, was taken. The token observations establish credential abuse, while the extent of downstream access remains under investigation.
