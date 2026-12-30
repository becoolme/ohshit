---
title: "Click expands credential-abuse response to 14 connectors while its platform remains offline"
level: 4
date: 2026-12-21
updated: 2026-12-30
tags: [ClickDimensions, Entra ID, SaaS, credential theft]
summary: "Huntress observed app-secret abuse in 18 monitored tenants. Click expanded credential-revocation guidance to 14 connectors and reviews to related identities and providers from December 18. Its platform remained offline on December 29; replacing the Dynamics secret alone may leave other access active."
splash: "Click Dynamics customers and users of 14 named connectors asked to review credentials; actual exposure depends on granted permissions."
wipe: "Revoke Click and named connector credentials at each provider; change on-premises passwords, audit from Dec 18 and await clearance before reconnecting."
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
  - date: Dec 23, 18:12 UTC
    title: "Click expands the credential response to fourteen connectors"
    body: "The vendor says the credentials involved may extend beyond Dynamics and gives provider-specific revocation steps, two connector exclusions and broader log-review instructions. This is a precautionary response scope, not proof that every connector was compromised."
checklist:
  - title: "Revoke the Dynamics secret and await clearance for replacements"
    hint: "Delete the existing Click application-registration client secret in Microsoft Entra ID. The December 21 instruction forbids creating or entering a replacement pending safety confirmation. December 23 requests rotation, including deletion, without explicitly lifting that restriction. Revoke the old secret now; obtain vendor clarification/clearance before creating a replacement or entering it into Click. On-premises customers must change the Click service account password."
  - title: "Delete the affected SMS and Twilio API credentials"
    hint: "BulkSMS: Settings > Developer Settings > API Tokens, delete the Click token. MessageMedia (Sinch Engage): an account administrator opens Settings > API Settings, selects the key, then Delete selected > Delete keys. Twilio: Settings > Account settings > API keys & auth tokens > API keys, select the Click key and confirm Delete this key."
  - title: "Remove both Cvent integration credentials where used"
    hint: "Cvent REST: in the developer portal open Applications, record the Click application scopes and delete the application. If deletion is disabled, turn off Termination Protection in Settings; its credentials stay valid until the application is deleted. Cvent SOAP (Legacy): Admin > Integrations > SOAP API Usage, edit and deactivate the Click API user. Ask Cvent support/account management if that page is unavailable."
  - title: "Disconnect Eventbrite, Google and Zoom integrations"
    hint: "Eventbrite: Organization settings > Apps, remove the app with the trash icon; contact Eventbrite support if absent. For each of Google Analytics and Google Search Console, open the Google account linked apps, select ClickDimensions > See details and remove access. Zoom: in Zoom App Marketplace > Added Apps, remove ClickDimensions."
  - title: "Change the MessageNet password"
    hint: "In MessageNet by Sinch, change the password used by ClickDimensions. If that cannot be done, ask Sinch support to disable it."
  - title: "Remove both Teams connector secrets"
    hint: "For Microsoft Teams Meetings and Microsoft Teams Webinars, open Microsoft Entra > App Registrations > the relevant app > Certificates & secrets and remove its client secret. Review each application sign-in log as the vendor requests."
  - title: "Uninstall the Shopify custom app rather than deleting it"
    hint: "In Shopify admin > Settings > Apps, uninstall the custom app used by Click. The vendor distinguishes uninstalling from permanent deletion. Reinstalling later creates a new token; wait for safe-reconnection guidance."
  - title: "Revoke Webex Webinars access with an administrator"
    hint: "A Webex administrator opens Control Hub > Management > Apps > Integrations and selects Revoke Access for the integration. This revocation affects all users of that integration."
  - title: "Keep the stated connector exclusions narrow"
    hint: "The December 23 vendor guidance requires no action at that time for Oktopost Social Marketing, including LinkedIn/Facebook, and GoToWebinar. This does not clear other credentials or prove the tenant is uncompromised. Check the current official guidance before reconnecting."
  - title: "Audit every related identity and connector from December 18"
    hint: "Export Entra service-principal sign-ins and audit logs now, and preserve Dynamics 365 download records and each connector provider’s activity/audit logs from December 18. Look for 38.179.74.0/24, 149.126.93.0/24 and 154.64.155.0/24 with Python-urllib/3.12 or python-requests/2.34.2. These user agents also occur in legitimate automation; a match alone is not proof, and no match does not clear exposure. Review added secrets/certificates, app registrations, owners, permissions/consents and provider users/integrations/keys/settings. Remove unauthorized changes, check other apps managed by affected owners, enforce MFA and reset owner passwords if sign-ins are unrecognized. Deleting the original Click secret alone does not remove separately added access."
  - title: "Confirm restoration before reconnecting"
    hint: "The December 29 update still says services are offline and prior actions remain in force. Wait for Click to confirm safe restoration and credential entry. If the CRM service user permissions were removed, restore only the required permissions once services are back online. Verify least privilege and monitor sign-ins and provider activity after reconnecting."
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
  - name: "Click incident-update API and December 23 connector actions"
    url: https://status.clickdimensions.com/api/v2/incidents/ssjkfrq1f1h4.json
    says: "Full vendor updates with UTC timestamps: fourteen named connectors, two exclusions, provider-specific revocation, expanded December 18 log review and continuing offline status on December 29."
    primary: true
---

Click, formerly ClickDimensions, provides marketing automation integrated with Microsoft Dynamics 365. Click took its platform offline as a precaution while it investigated unusual activity. Its status report identifies service disruption in the US, Canada, Europe and Australia. On December 22, Click said it was attempting to remove CRM service-user permissions and would require customers to restore them when services returned. The on-premises password change remains precautionary guidance.

[Huntress’s original announcement](https://x.com/HuntressLabs/status/2135095973110235579) reports unauthorized use of Click application secrets in 18 monitored tenants. It saw access tokens issued for Dataverse, Azure Resource Manager and Microsoft Graph. In one tenant, the intruder also took over an app owner's password-only account and added six new secrets across three apps. Exposure depends on the permissions already granted to the affected app identity.

eSentire independently observed matching abuse and says files were downloaded from Dynamics 365 in some environments. Whether those environments overlap Huntress’s 18 is unknown. Click has yet to publish the overall scope or how the secrets were obtained. No public source reviewed establishes compromise of Click’s own systems.

On December 23, Click broadened its precautionary response: credentials involved may also include connectors configured in Click. It named fourteen connectors and gave provider-specific revocation or replacement actions, while excluding Oktopost and GoToWebinar from those connector actions at that time. This is not confirmation that every named connector or customer was compromised. Audit each provider as well as Entra; old secrets and separately added access require separate containment.

The December 21 instruction forbids creating or entering replacement secrets before safety confirmation. The December 23 rotation request does not explicitly lift that restriction; obtain clarification before creating a replacement or giving it back to Click. Its December 29 update still keeps services offline with prior guidance unchanged. Retain that reconnection gate and the CRM service-user permission-restoration step. Huntress’s 18 monitored tenants remain an observed subset, not a vendor-wide victim total.
