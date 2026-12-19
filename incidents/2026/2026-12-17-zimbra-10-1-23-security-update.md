---
title: "Zimbra 10.1.23 fixes Classic Web App script injection and mailbox delegation bypass"
level: 3
date: 2026-12-17
tags: [zimbra, email, xss, authorization]
summary: >-
  Zimbra Collaboration 10.1.23 fixes several Classic Web App script injection flaws and removes legacy mailbox delegation handlers that could grant unauthorized access. The patch also changes how Modern Web App packages are installed.
splash: "Administrators of self-hosted Zimbra Collaboration 10.1 deployments."
wipe: "Upgrade to 10.1.23, audit existing loginAs grants, and follow Zimbra’s staged Modern Web App and CSP rollout."
inTheWild: unknown
inTheWildNote: "The vendor and researcher disclosures do not report exploitation of these two CVEs."
cves:
  - id: CVE-2026-93648
    name: Classic Calendar stored XSS
    description: A crafted organizer address can execute script in the signed-in Classic Web App when a recipient proposes a new meeting time.
  - id: CVE-2026-137843
    name: Legacy mailbox delegation authorization bypass
    description: A request acting with authority over the target mailbox can grant an existing local account persistent loginAs access.
fixed:
  - { product: Zimbra Collaboration, branch: "10.1", version: "10.1.23" }
timeline:
  - date: Dec 2, 2026
    title: Rapid7 publishes calendar and delegation findings
    body: Fixes for the two CVEs followed in 10.1.23.
  - date: Dec 17, 2026
    title: Zimbra releases 10.1.23
    body: The update fixes both CVEs and adds native Content Security Policy enforcement to Modern UI 5.0.0.
checklist:
  - title: Back up and patch each Zimbra node
    hint: Use the supported Red Hat or Ubuntu procedure. On multi-node installs, start with LDAP, then follow the documented LDS, MTA, proxy and mailbox order.
  - title: Prepare custom Modern Web App Zimlets
    hint: Patch the core mailstore first if you need to stage the rollout. Rebuild or obtain compatible Zimlets before installing Modern UI 5.0.0 and the updated bundled Zimlets.
  - title: Restore Content Security Policy enforcement
    hint: On multi-node installs, follow the guide for the temporary CSP off period. After migrating Zimlets, switch to report-only, test, then enforce. Restart the proxies as directed and check effective headers for any domain overrides.
  - title: Audit and remove unauthorized mailbox delegation
    hint: Compare existing LDAP loginAs grants with approved delegation records and remove unauthorized entries. Preserve relevant mail and logs if you suspect compromise. Password changes and session revocation alone do not remove these grants.
  - title: Verify services and follow outstanding fixes
    hint: Check node versions, mail flow, the web clients enabled in your deployment and migrated Zimlets. Track Zimbra’s next advisories for the remaining research findings.
sources:
  - name: Zimbra 10.1.23 release notes
    url: https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23#Security_Fixes
    says: Lists the browser and delegation fixes and the Modern UI packaging changes.
    primary: true
  - name: Zimbra 10.1.23 patch installation guide
    url: https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation
    says: Documents platform-specific patching, multi-node order, CSP rollout and custom Zimlet handling.
    primary: true
  - name: Rapid7 calendar and delegation remediation
    url: https://www.rapid7.com/blog/post/ve-calendar-forgery-and-stored-xss-in-zimbra-part-2/#remediation
    says: Maps the two CVEs to 10.1.23 and explains why existing loginAs grants require a separate audit.
    primary: true
  - name: Rapid7 local privilege escalation remediation
    url: https://www.rapid7.com/blog/post/ve-zimbra-privilege-escalation-and-email-to-root-part-4/#remediation
    says: Describes remaining local privilege escalation findings that require additional fixes.
    primary: true
---

Zimbra’s December 17 release also fixes a separate critical stored XSS involving HTML email viewed in the Classic Web App. The vendor lists additional fixes for browser script injection, command injection, administrator operations and bundled dependencies.

Rapid7 reports that three separate iCalendar findings still lack a confirmed fix and that the patch does not fully address the local privilege escalation findings in its companion report. Those local findings require prior access at the Zimbra service-account level. Track their status separately from the two CVEs fixed in this release.
