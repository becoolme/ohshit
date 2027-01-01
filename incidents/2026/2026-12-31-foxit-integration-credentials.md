---
title: Foxit Admin Console breach exposes integration credentials used in Entra sign-ins
level: 4
date: 2026-12-31
tags: [Foxit, Entra ID, credentials]
summary: Foxit says attackers accessed Admin Console integration credentials; Huntress confirms malicious Entra sign-ins. Revoke directory-sync secrets, keep affected apps disabled and investigate their permissions before reconnecting.
splash: Foxit Admin Console integrations, including SAML SSO credentials and Entra directory-sync client secrets.
wipe: Delete all Foxit directory-sync secrets, pause integrations, preserve logs and wait for Foxit's reconnection guidance.
inTheWild: yes
inTheWildNote: Huntress confirms malicious service-principal sign-ins; Foxit confirms credential access.
timeline:
  - date: Nov 24, 2026
    title: Earlier reconnaissance later linked to the incident
    body: Foxit says its investigation linked the December activity to this separate reconnaissance event.
  - date: Dec 29, 22:52 UTC
    title: Foxit detects suspicious Admin Console activity
    body: The vendor attributes access to a cross-tenant authorization vulnerability.
  - date: Dec 31, 00:00 UTC
    title: Foxit deploys an emergency hotfix
    body: The vendor's December 30, 16:00 PT hotfix addresses the vulnerability but does not revoke existing credentials.
  - date: Dec 31, 2026
    title: Public disclosures confirm credential exposure and malicious sign-ins
    body: Huntress confirms activity around 07:00–07:34 UTC. Its initial sweep found attempts against 100 tenants and successful sign-ins in 75; further review found more affected tenants, without a final count.
checklist:
  - title: Revoke directory-sync secrets and keep affected apps disabled
    hint: In Entra, open App registrations, select the Foxit integration, then Certificates & secrets. Delete current, older and replacement directory-sync secrets even without an alert. Pause synchronization; verify the enterprise app is disabled rather than assuming Huntress's fleet action succeeded. Do not create another secret or reconnect until Foxit confirms safety. Review other secrets, certificates and federated credentials too.
  - title: Hunt across retained sign-in logs and preserve evidence
    hint: "Open Sign-in logs > Service principal sign-ins. Search all apps and retained dates for 149.88.98.71 and user agent python-requests/2.34.2, including December 31 around 07:00–07:34 UTC. Check other unexpected activity too; app names vary. Huntress's usual Foxit source addresses are 52.6.134.71, 35.183.242.200, 52.65.244.216 and 3.64.29.211, not attack indicators. An indicator match alone does not prove compromise; distinguish successful from failed attempts. Export logs before retention expires."
  - title: Investigate what the application could access and actually did
    hint: Review API permissions/admin consent, Entra roles, Azure roles and Key Vault access policies; remove unnecessary grants. Prioritize apps with mail, write or Azure permissions. Check Entra audit logs for credentials/permission changes, existing Microsoft Graph activity logs for access, and Azure Activity Log for changes if Azure roles exist. Azure Activity Log does not record reads; enabling Graph logging now cannot recover earlier activity.
  - title: Review SAML and every other customer integration separately
    hint: Deleting a directory-sync secret does not disable SAML sign-in. Work with the identity-provider administrator to identify exposed SAML credentials and await Foxit's separate guidance. For other suspected exposed credentials, revoke them in the connected service and pause the integration before contacting Foxit Support to reconnect. MSPs should check every customer even without a notice. Disabling the app interrupts dependent Foxit sign-in/sync. Report times and source IPs to security-ml@foxit.com, never passwords, tokens or secret values.
sources:
  - name: Foxit original Business Wire incident announcement
    url: https://www.businesswire.com/news/home/20261231559500/en/
    says: Original announcement URL; read through the public FinancialContent reproduction linked below because direct retrieval was unavailable.
  - name: Public reproduction of Foxit's Business Wire announcement
    url: https://markets.financialcontent.com/wedbush/article/bizwire-2026-12-31-foxit-provides-notice-of-coordinated-cyberattack-affecting-foxit-systems
    primary: true
    says: Reproduces Foxit's statement about the authorization vulnerability, integration credentials, hotfix, response and customer instructions; this is the same evidentiary origin as Business Wire.
  - name: Huntress incident investigation and response FAQ
    url: https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit
    primary: true
    says: Direct observations of successful sign-ins, preliminary tenant counts, indicators, app-disable limitations and investigation steps; data access with issued tokens remains unconfirmed.
---

Foxit says attackers exploited a cross-tenant authorization flaw to obtain certain integration settings and credentials, including SAML SSO credentials and some Microsoft Entra directory-sync client secrets. Its statement reports no evidence so far of direct attacker sign-in to an affected customer's Admin Console. That narrower statement does not negate the credential exposure or the confirmed Entra sign-ins.

The affected population and downstream data access remain under investigation. Directory permissions can expose users, groups and memberships; Group.Read.All can also permit access to some Microsoft 365 group content. Huntress observed token requests for Microsoft Graph, Azure Resource Manager, Key Vault, Storage, Cognitive Services, Machine Learning and Exchange Online. Requests alone do not establish access to those services' data. The tenant figures describe Huntress's initial observation set, not Foxit's total customer impact.

Foxit reports restricting some internal systems, resetting some Foxit account passwords and replacing some service credentials. Its server-side hotfix does not remove customer-held secrets. No CVE, downloadable fixed-version range, completed investigation or all-clear for reconnection is provided in these disclosures. This is L4 because malicious use of integration credentials is confirmed; it does not establish a breach of Microsoft's platform or every Foxit desktop installation.
