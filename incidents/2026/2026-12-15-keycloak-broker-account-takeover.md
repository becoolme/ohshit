---
title: Keycloak fixes account takeover in external identity brokering
summary: Keycloak fixed CVE-2026-127227, an authentication bypass in deployments using external identity brokering. An attacker needs a valid brokered account and can impersonate local users, including realm administrators.
splash: Prioritise deployments that allow sign-in through an external identity provider.
wipe: Upgrade community Keycloak to 26.8.3 or later. Use the applicable security update for Red Hat builds.
inTheWildNote: The vendor and CERT-EU advisories do not confirm exploitation in the wild.
level: 3
date: '2026-12-15'
tags:
- Keycloak
- authentication
- identity
inTheWild: 'no'
cves:
- id: CVE-2026-127227
  name: Identity brokering authentication bypass
  description: A valid external broker account can be used to impersonate a local Keycloak user in affected deployments.
  score: 9.6
fixed:
- product: Community Keycloak
  version: 26.8.3
- product: Red Hat build of Keycloak for OpenShift
  version: 26.4.19
- product: Red Hat Single Sign-On for OpenShift
  version: 7.6.15
timeline:
- date: '2026-12-15'
  title: Vendor and project publish updates
  body: Red Hat discloses the flaw and the community release notes list the fix in 26.8.3.
- date: '2026-12-17'
  title: CERT-EU advises updating
  body: CERT-EU highlights the identity brokering prerequisite and recommends promptly upgrading affected deployments.
checklist:
- title: Patch deployments with external identity brokering first
  hint: Review Identity providers in each realm and inventory the version running on every node. Apply the community fix or your Red Hat erratum. Confirm replacement images and verify intended sign-ins after rollout.
- title: Investigate unexpected account activity
  hint: Review recorded authentication and administrative events for unexpected local or privileged sessions. Follow your incident response process for suspicious sessions and preserve available logs.
sources:
- name: Keycloak 26.8.3 release notes
  says: Lists the fix in the upstream community release.
  url: https://www.keycloak.org/2026/12/keycloak-2683-released
  primary: true
- name: Red Hat CVE record
  says: Describes the prerequisite, severity and Red Hat remediation.
  url: https://access.redhat.com/security/cve/cve-2026-127227
  primary: true
- name: Red Hat Keycloak container erratum
  says: Publishes the patched Keycloak and operator images.
  url: https://access.redhat.com/errata/RHSA-2026:115616
  primary: true
- name: Red Hat Single Sign-On container erratum
  says: Publishes the patched Single Sign-On image.
  url: https://access.redhat.com/errata/RHSA-2026:115641
  primary: true
- name: CERT-EU advisory 2026-029
  says: Summarises impacted configurations and recommends upgrading.
  url: https://cert.europa.eu/publications/security-advisories/2026-029/pdf
  primary: true
---

CVE-2026-127227 affects Keycloak deployments using an external identity provider for brokered sign-in. Red Hat says someone who already has access through that provider could gain a session as an arbitrary local user, including a realm administrator. The attacker does not need the target’s password or multifactor authentication. Red Hat rates the flaw critical with a CVSS 3.1 score of 9.6. The vendor and CERT-EU notices do not confirm active exploitation.

The community project lists 26.8.2 as affected and the fix in 26.8.3. Red Hat publishes updated OpenShift images for its Keycloak 26.4.19 build and Single Sign-On 7.6.15. Use the CVE page to locate the erratum for your actual distribution and platform. Check every realm for configured identity providers and verify the updated version and normal sign-ins after rollout.

This is a separate December identity-brokering issue from the [November SAML redirect incident](/incidents/keycloak-saml-redirect/).
