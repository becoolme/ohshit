---
title: Cobalt Strike downloads return; customers receiving new licenses must move to 4.13.1
level: 3
date: '2026-12-07'
updated: '2026-12-09'
tags:
- Fortra
- Cobalt Strike
- license revocation
- supply chain
summary: Cobalt Strike downloads returned December 8 after Fortra’s security event and license revocation. New licenses are still being distributed; customers receiving one must download 4.13.1 and stop using the old version. The vendor’s customer/package exclusions remain preliminary, and the investigation continues.
splash: Licensed Cobalt Strike customers relying on its download service or current license files; no customer-package compromise is confirmed.
wipe: Obtain the reissued license through verified Fortra channels, download official 4.13.1 and discontinue the old version once your new key arrives.
inTheWild: unknown
inTheWildNote: Vendor reports a security event; entry method and exploitation details are undisclosed.
cves: []
fixed: []
timeline:
- date: Nov 30, 15:38 UTC
  title: Fortra takes the Cobalt Strike download server offline
  body: Fortra’s status history dates the shutdown to this time. It describes precautionary disabling of externally facing Cobalt Strike, Brand Protection, SEA and CEP services and an external response firm; these other measures have no separate timestamps, and this does not date initial security detection or establish each product’s final impact.
- date: Dec 7, 2026
  title: Vendor publishes license-reissuance and migration guidance
  body: 'The dated official blog archive links the full notice: current keys revoked, download server offline, 4.13.1 being released and new licenses being issued. Customer Operations has started reissuance, targeting the end of the week; neither completed delivery nor restored downloads is announced.'
- date: Dec 8, 21:55 UTC
  title: Download server restored; replacement-license delivery continues
  body: Fortra says downloads are back online. Once customers receive their new license, they should download 4.13.1 and discontinue the old version. This does not confirm delivery of every replacement key or recovery of other Fortra services.
checklist:
- title: Get the replacement license through verified vendor channels
  hint: Independently open the official Cobalt Strike notice and use Fortra Customer Operations or its linked support route. The vendor has begun issuing replacement license files to all customers; its end-of-week target is not proof yours has arrived. Confirm your own status through an established contact, and do not submit license files or credentials to an unsolicited replacement site.
- title: Install 4.13.1 with its reissued license
  hint: The vendor says 4.13.1 is functionally the same as 4.13, rejects 4.13 licenses and accepts new 4.13.1 licenses. The download server is back online; obtain the official release and pair it with the reissued license, then discontinue the old version as the December 8 status update directs; do not treat an old license as usable with that release. This is a licensing migration, not evidence that 4.13 packages contain malware or that a CVE was patched.
- title: Check active engagements and license expiry before changing installations
  hint: The original blog allowed an existing 4.13 engagement to run until its license expired. The later December 8 status update directs customers to download 4.13.1 and discontinue the old version once the new key arrives; do not treat the earlier expiry allowance as a reason to delay that migration. Record your current license’s expiry and replacement-delivery status, and use the restored official service, avoiding unofficial mirrors or unsolicited replacement links. Delivery of all new keys is not confirmed.
- title: Follow the investigation without expanding its conclusions
  hint: The vendor currently believes Cobalt Strike customer information and download packages were unaffected, while the investigation continues. It calls the event AI-driven without explaining the method; that does not establish a particular actor or autonomous attack. Follow the full notice for restoration, license delivery and revised scope. No entry mechanism, CVE, public attack IoCs or customer-wide password-reset instruction is provided.
sources:
- name: Cobalt Strike original 4.13.1 and license-reissuance notice
  url: https://www.cobaltstrike.com/blog/cobalt-strike-4131-and-license-reissuance
  primary: true
  says: Full official notice confirms current-license revocation/download outage; preliminary customer/package exclusions; functionally equivalent 4.13.1 with new licenses; ongoing reissuance, restored downloads and the earlier 4.13 license-expiry allowance. The later status update supplies the current discontinue-old-version instruction.
- name: Cobalt Strike official blog archive with publication date
  url: https://www.cobaltstrike.com/?cta_type=blog
  primary: true
  says: Dates the linked license-reissuance notice to December 7, 2026. Same vendor origin; establishes publication date, not an independent investigation.
- name: Fortra complete Cobalt Strike incident status history
  url: https://status.fortra.com/incidents/563daeea-043f-4ecb-9a16-f1dd19c77974
  primary: true
  says: Dates download shutdown to November 30 15:38 UTC; December 8 21:55 UTC confirms restored downloads, ongoing new-key distribution and instruction to download 4.13.1 and discontinue the old version once the key arrives. Broader investigation remains open.
---

The Cobalt Strike team’s **December 7** notice reports a Fortra security event, a download server already taken offline and revocation of current license keys. December 7 is the blog publication date retained for this incident. The newly read Fortra status history dates the download shutdown to **November 30 at 15:38 UTC**; neither notice gives a precise security-detection time. Its investigation is ongoing. The team currently believes that Cobalt Strike customer information and download packages were unaffected; this is an interim vendor assessment, not confirmation of a poisoned customer release.

The migration is to **4.13.1**, which the vendor describes as functionally equivalent to **4.13** but accepting newly issued 4.13.1 licenses and rejecting 4.13 licenses. Customer Operations has started replacement-license delivery, with an end-of-week goal. At **21:55 UTC on December 8**, Fortra confirmed the download server was back online. License distribution remains in progress. The original blog allowed existing 4.13 engagements to run until license expiry, but the later status directs recipients of new keys to download 4.13.1 and discontinue the old version. Do not interpret download recovery as completed key delivery or final forensic closure.

Fortra’s initial status describes precautionary disabling of externally facing services associated with Cobalt Strike, Brand Protection, Suspicious Email Analysis (SEA) and Cloud Email Protection (CEP). The December 8 recovery statement is about Cobalt Strike downloads, not confirmation that every other service has recovered or that customer information in those services was stolen. Fortra says an external incident-response firm is assisting.

This affects the distribution and licensing trust path of an established security tool, warranting L3. It is not evidence of confirmed customer-data theft, malicious download packages or a fixed software vulnerability. The vendor calls the event “AI-driven” without technical detail; its entry method, actor, scope and public attack indicators remain undisclosed. Use known vendor channels for the replacement and migration, and follow the investigation for changes.
