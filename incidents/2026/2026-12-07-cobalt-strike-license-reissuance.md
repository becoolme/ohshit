---
title: Cobalt Strike revokes current licenses and prepares 4.13.1 after Fortra security event
level: 3
date: '2026-12-07'
tags:
- Fortra
- Cobalt Strike
- license revocation
- supply chain
summary: Fortra reports a security event, takes Cobalt Strike downloads offline and revokes current licenses. It believes customer information and download packages were unaffected. Version 4.13.1 requires newly issued licenses; reissuance and service restoration are in progress. Existing 4.13 engagements can continue until their licenses expire.
splash: Licensed Cobalt Strike customers relying on its download service or current license files; no customer-package compromise is confirmed.
wipe: Obtain a new license through verified Fortra Customer Operations/support and migrate to official 4.13.1 when available.
inTheWild: unknown
inTheWildNote: Vendor reports a security event; entry method and exploitation details are undisclosed.
cves: []
fixed: []
timeline:
- date: Dec 7, 2026
  title: Vendor publishes license-reissuance and migration guidance
  body: 'The dated official blog archive links the full notice: current keys revoked, download server offline, 4.13.1 being released and new licenses being issued. Customer Operations has started reissuance, targeting the end of the week; neither completed delivery nor restored downloads is announced.'
checklist:
- title: Get the replacement license through verified vendor channels
  hint: Independently open the official Cobalt Strike notice and use Fortra Customer Operations or its linked support route. The vendor has begun issuing replacement license files to all customers; its end-of-week target is not proof yours has arrived. Confirm your own status through an established contact, and do not submit license files or credentials to an unsolicited replacement site.
- title: Plan the 4.13.1 migration with its new license
  hint: The vendor says 4.13.1 is functionally the same as 4.13, rejects 4.13 licenses and accepts new 4.13.1 licenses. Obtain the official release when available and pair it with the reissued license; do not treat an old license as usable with that release. This is a licensing migration, not evidence that 4.13 packages contain malware or that a CVE was patched.
- title: Check active engagements and license expiry before changing installations
  hint: The notice says an existing 4.13 engagement can continue until its 4.13 license expires. Record the expiry and arrange the migration through your normal change process. Download restoration and replacement delivery remain in progress; avoid unofficial mirrors or emergency download links while waiting for the official service.
- title: Follow the investigation without expanding its conclusions
  hint: The vendor currently believes Cobalt Strike customer information and download packages were unaffected, while the investigation continues. It calls the event AI-driven without explaining the method; that does not establish a particular actor or autonomous attack. Follow the full notice for restoration, license delivery and revised scope. No entry mechanism, CVE, public attack IoCs or customer-wide password-reset instruction is provided.
sources:
- name: Cobalt Strike original 4.13.1 and license-reissuance notice
  url: https://www.cobaltstrike.com/blog/cobalt-strike-4131-and-license-reissuance
  primary: true
  says: Full official notice confirms current-license revocation/download outage; preliminary customer/package exclusions; functionally equivalent 4.13.1 with new licenses; ongoing reissuance/restoration and continued 4.13 use until license expiry.
- name: Cobalt Strike official blog archive with publication date
  url: https://www.cobaltstrike.com/?cta_type=blog
  primary: true
  says: Dates the linked license-reissuance notice to December 7, 2026. Same vendor origin; establishes publication date, not an independent investigation.
---

The Cobalt Strike team’s **December 7** notice reports a Fortra security event, a download server already taken offline and revocation of current license keys. December 7 is the publication date; the blog does not date security detection or those actions. Its investigation is ongoing. The team currently believes that Cobalt Strike customer information and download packages were unaffected; this is an interim vendor assessment, not confirmation of a poisoned customer release.

The migration is to **4.13.1**, which the vendor describes as functionally equivalent to **4.13** but accepting newly issued 4.13.1 licenses and rejecting 4.13 licenses. Customer Operations has started replacement-license delivery, with an end-of-week goal. Download-service reinstatement is also underway. Neither action is reported complete. Existing 4.13 engagements can continue until their 4.13 license expires.

This affects the distribution and licensing trust path of an established security tool, warranting L3. It is not evidence of confirmed customer-data theft, malicious download packages or a fixed software vulnerability. The vendor calls the event “AI-driven” without technical detail; its entry method, actor, scope and public attack indicators remain undisclosed. Use known vendor channels for the replacement and migration, and follow the investigation for changes.
