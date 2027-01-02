---
title: Keycloak fixes account takeover in external identity brokering
summary: Keycloak's identity-brokering bypass also affects Siemens Industrial Edge Management. Cloud was fixed centrally on January 1; Pro V1/V2 and Virtual with an external IdP have no fix yet. A valid brokered account can impersonate local users, including admins. Disable affected IEM external IdPs, end sessions and audit linked users.
splash: External-IdP Keycloak deployments, including all Siemens IEM Pro V1/V2 and Virtual versions using an external IdP.
wipe: Use Keycloak 26.8.3+ or the Red Hat fix. For unfixed Siemens IEM Pro/Virtual, disable external IdPs, end sessions and audit users.
inTheWildNote: The vendor and CERT-EU advisories do not confirm exploitation in the wild.
level: 3
date: '2026-12-15'
updated: '2027-01-02'
tags:
- Keycloak
- authentication
- identity
inTheWild: 'no'
cves:
- id: CVE-2026-127227
  name: Identity brokering authentication bypass
  description: A valid external broker account and the target username allow impersonation of a local Keycloak user in affected deployments.
  score: 9.6
fixed:
- product: Community Keycloak
  version: 26.8.3
- product: Red Hat build of Keycloak 26.4 (standalone / OpenShift)
  version: 26.4.19
- product: Red Hat build of Keycloak 26.6 for OpenShift
  version: 26.6.10
- product: Red Hat Single Sign-On for OpenShift
  version: 7.6.15
- product: Siemens Industrial Edge Management Cloud
  version: Service-side fix
  status: Fixed centrally from January 1, 2027; no user action necessary
- product: Siemens Industrial Edge Management Pro V1
  version: none
  status: All versions with external IdP; no fix yet; apply mitigations
- product: Siemens Industrial Edge Management Pro V2
  version: none
  status: All versions with external IdP; no fix yet; apply mitigations
- product: Siemens Industrial Edge Management Virtual
  version: none
  status: All versions with external IdP; no fix yet; apply mitigations
timeline:
- date: '2026-12-15'
  title: Vendor and project publish updates
  body: Red Hat discloses the flaw and the community release notes list the fix in 26.8.3.
- date: '2026-12-17'
  title: CERT-EU advises updating
  body: CERT-EU highlights the identity brokering prerequisite and recommends promptly upgrading affected deployments.
- date: Jan 1, 2027
  title: Siemens discloses IEM scope and interim response
  body: SSA-252411 V1.0 identifies the same CVE in Industrial Edge Management. Cloud is fixed centrally from this day with no user action necessary; Pro V1, Pro V2 and Virtual have no fix for any version configured with an external IdP. Siemens supplies IdP-disable, session-sign-out and user/link-review mitigations while further fixes are prepared.
checklist:
- title: Contain unfixed Siemens IEM deployments
  hint: Inventory IEM Pro V1, Pro V2 and Virtual instances using an external IdP; all their versions are listed without a fix. In the Keycloak Admin Console select the IEM realm, open Identity providers and set Enabled to off for every external IdP. As an operational precaution, verify local administrator access before disabling SSO; use local accounts while the IdP is off and inform users that SSO is unavailable. IEM Cloud has the central January 1 fix and requires no user action for that remediation.
- title: Patch deployments with external identity brokering first
  hint: For community Keycloak or Red Hat deployments, review Identity providers in each realm and inventory the version running on every node. Apply the community fix or your Red Hat erratum. Confirm replacement images and verify intended sign-ins after rollout. Do not assume an upstream Keycloak release updates a Siemens IEM product; its product-specific fixes and mitigations are separate.
- title: End Siemens realm sessions and inspect brokered users
  hint: Use Sessions > Sign out all active sessions in the affected IEM realm. Review users created or linked through each IdP, including federated identity links and users created at first login. Preserve relevant audit evidence and disable or delete unexplained users or links. Re-enable an IdP only after installing an applicable fixed IEM release and confirming the fix; no such Pro/Virtual release is identified in SSA-252411 V1.0.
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
- name: Siemens SSA-252411 V1.0
  says: January 1 advisory for the same CVE lists centrally fixed IEM Cloud, all external-IdP Pro V1/V2 and Virtual versions without fixes, and IdP disabling, user/link review, realm-wide sign-out and local-account mitigations.
  url: https://productcert.siemens.com/productcert/html/ssa-252411.html
  primary: true
- name: Red Hat Keycloak 26.6.10 container erratum
  says: December 15 RHSA-2026:115627 explicitly lists CVE-2026-127227 in the 26.6.10 Keycloak and Operator image update, completing the previously omitted 26.6 image path.
  url: https://access.redhat.com/errata/RHSA-2026:115627
  primary: true
- name: Red Hat Keycloak 26.4.19 standalone erratum
  says: December 15 RHSA-2026:115617 explicitly lists the same CVE in the standalone 26.4.19 packages, separately from the existing OpenShift image erratum.
  url: https://access.redhat.com/errata/RHSA-2026:115617
  primary: true
---

CVE-2026-127227 affects Keycloak deployments using an external identity provider for brokered sign-in. Red Hat says someone who already has access through that provider and knows the target username could gain a session as an arbitrary local user, including a realm administrator. The attacker does not need the target’s password or multifactor authentication. Red Hat rates the flaw critical with a CVSS 3.1 score of 9.6. The vendor and CERT-EU notices do not confirm active exploitation.

The community project lists 26.8.2 as affected and the fix in 26.8.3. Red Hat publishes Keycloak 26.4.19 standalone packages and OpenShift images, Keycloak 26.6.10 OpenShift images, and Single Sign-On 7.6.15 OpenShift images. The 26.6.10 image path was omitted from this entry's earlier table; its December 15 erratum explicitly includes this CVE. Use the CVE page to locate the erratum for your actual distribution and platform. Check every realm for configured identity providers and verify the updated version and normal sign-ins after rollout. These distribution-specific rows do not establish a complete supported-branch checker, so none is provided.

**Siemens product scope on January 1.** SSA-252411 identifies this same Keycloak CVE in **Industrial Edge Management**, so it belongs to this existing event. Siemens says its **Cloud** service was fixed centrally starting January 1 and needs no user action for that fix. In contrast, **IEM Pro V1, Pro V2 and Virtual** list **all versions with an external identity provider configured** as affected, with no product fix yet. This is not a claim that local-account-only deployments are affected or that every connected edge device has been compromised.

For those unfixed deployments, Siemens directs operators to disable external IdPs, review brokered users and federated links, sign out all active realm sessions and use local accounts while SSO is unavailable. Re-enable an IdP only after an applicable fixed IEM release is installed and its fix confirmed. Keep the upstream and Siemens remediation paths separate: the upstream fixed versions do not establish that an appliance or managed product has incorporated them. No Pro/Virtual fixed version or availability deadline is supplied in V1.0. The advisory adds product-specific exposure and response, not confirmed exploitation or victim figures; the incident remains L3.

This is a separate December identity-brokering issue from the [November SAML redirect incident](/incidents/keycloak-saml-redirect/).
