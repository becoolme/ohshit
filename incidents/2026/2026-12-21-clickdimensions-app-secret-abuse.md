---
title: "Click takes its platform offline after application-secret abuse across customer tenants"
level: 4
date: 2026-12-21
updated: 2026-12-22
tags: [ClickDimensions, Entra ID, SaaS, credential theft]
summary: "Huntress observed abuse of ClickDimensions application secrets in 18 tenants it monitors. Click took its platform offline and advised online customers to remove their Entra application secret and on-premises customers to change the Click service account password. Click later advised restoring CRM service-user permissions after service recovery."
splash: "Dynamics 365 Online customers whose Click integration uses an Entra app secret. On-premises customers received precautionary guidance."
wipe: "Online: remove the Click app secret and wait for clearance to replace it. On-premises: change the Click service account password. Audit access."
inTheWild: 'yes'
inTheWildNote: "Huntress observed unauthorized application-secret use in 18 monitored tenants."
timeline:
  - date: Dec 18, 2026
    title: "Huntress dates the observed application-secret abuse to December 18"
  - date: Dec 21, 2026
    title: "Click posts service disruption and credential guidance"
    body: "At 01:25 UTC, Click reported authentication and security errors across four regions. At 15:53 UTC, it reported a precautionary shutdown and published separate guidance for online and on-premises customers."
  - date: Dec 21, 19:32 UTC
    title: "Huntress reports abuse and credential revocation"
    body: "Huntress says it revoked the secrets where it detected unauthorized activity. In a separate December 21 advisory, eSentire reports Dynamics 365 file downloads in some environments."
  - date: Dec 22, 11:41 UTC
    title: "Click posts CRM service-user permission guidance"
    body: "Click says it is attempting to remove the permissions of the service user it uses to access customers’ CRM. Customers need to restore those permissions when Click services are back online."
checklist:
  - title: "Follow the credential instructions for your deployment"
    hint: "Online customers should remove the secret from the Click app registration in Microsoft Entra ID. Create or enter a replacement only after Click confirms it is safe. On-premises customers should change the service account password associated with Click."
  - title: "Check tenant activity and contain unauthorized access"
    hint: "Preserve Entra service-principal sign-ins and audit logs. Review activity from December 18, including Dynamics 365 downloads. Correlate suspicious sign-ins with 38.179.74.0/24, 149.126.93.0/24 and 154.64.155.0/24 and the user agents Python-urllib/3.12 and python-requests/2.34.2. A match alone does not prove compromise. Remove unauthorized credentials or grants, check other apps managed by affected owners and secure those accounts with MFA."
  - title: "Confirm restoration before reconnecting"
    hint: "Wait for Click to confirm restoration. If permissions were removed from the CRM service user, restore the permissions it needs once Click services are online. Verify least privilege and monitor sign-ins and activity after reconnecting."
sources:
  - name: "Click status incident and customer actions"
    url: https://status.clickdimensions.com/incidents/ssjkfrq1f1h4
    says: "Confirms the precautionary shutdown, affected regions, separate credential guidance for each deployment, and the CRM service-user permission update."
    primary: true
  - name: "Huntress public incident write-up"
    url: https://www.reddit.com/r/msp/comments/1yqg1fr/clickdimensions_secret_abuse_across_multiple/
    says: "Reports direct observations from 18 monitored tenants, credential revocation and tenant review guidance."
    primary: true
  - name: "Huntress December 21 first post (public copy)"
    url: https://api.fxtwitter.com/HuntressLabs/status/2135095973110235579
    says: "Dates Huntress’s first public report and gives the beginning and observed tenant count."
    primary: true
  - name: "eSentire independent observations"
    url: https://www.esentire.com/security-advisories/clickdimensions-application-secrets-abused-to-access-microsoft-cloud-environments
    says: "Confirms matching credential abuse and observed Dynamics 365 file downloads. Lists indicators and response guidance."
    primary: true
---

Click, formerly ClickDimensions, provides marketing automation integrated with Microsoft Dynamics 365. Click took its platform offline as a precaution while it investigated unusual activity. Its status report identifies service disruption in the US, Canada, Europe and Australia. On December 22, Click said it was attempting to remove CRM service-user permissions and would require customers to restore them when services returned.

[Huntress’s original announcement](https://x.com/HuntressLabs/status/2135095973110235579) reports unauthorized use of Click application secrets in 18 monitored tenants. It saw access tokens issued for Dataverse, Azure Resource Manager and Microsoft Graph. In one tenant, the intruder also took over an app owner's password-only account and added six new secrets across three apps. Exposure depends on the permissions already granted to the affected app identity.

eSentire independently observed matching abuse and says files were downloaded from Dynamics 365 in some environments. Whether those environments overlap Huntress’s 18 is unknown. Click has yet to publish the overall scope or how the secrets were obtained. No public source reviewed establishes compromise of Click’s own systems.
