---
title: Source Defense observes a card skimmer on Spectrum’s residential checkout
summary: Source Defense observed a payment skimmer on Spectrum’s residential checkout on December 15. A tampered third-party script was involved. The report does not establish when the compromise began, when it ended or how many shoppers were affected.
splash: Shoppers who entered payment details on an affected Spectrum residential checkout page.
wipe: Verify unusual charges with your card issuer. Operators should contain the altered script and preserve checkout evidence.
inTheWildNote: Source Defense observed the skimmer at the live residential checkout on December 15.
level: 4
date: '2026-12-16'
tags:
- Spectrum
- payment cards
- browser scripts
inTheWild: 'yes'
timeline:
- date: '2026-12-15'
  title: Researchers observe skimmer activity
  body: Source Defense captures activity at Spectrum’s residential checkout.
- date: '2026-12-16'
  title: Source Defense publishes its findings
  body: The report identifies a tampered vendor asset and publishes indicators for investigation.
checklist:
- title: Check for unfamiliar card charges
  hint: If you entered payment information at the residential checkout during possible exposure, review card activity and contact your issuer through a trusted number about suspicious charges and next steps.
- title: Preserve evidence and contain the modified asset
  hint: Preserve browser and CDN evidence and verify the origin and cached versions of the third-party script. If compromised, disable the altered dependency and coordinate with the provider to restore verified clean assets.
- title: Check the published indicators
  hint: Review browser telemetry for www.puhomu[.]com, spectrum.bigbullmarketing[.]com and 204.194.50[.]215. The legitimate vendor host is schema.milestoneinternet[.]com. Use the original report’s indicator table for URL, file hash and browser artifact details. A match alone does not prove that a shopper’s payment data was stolen.
sources:
- name: Source Defense original investigation
  says: Documents the live residential checkout observation, affected script and defensive indicators.
  url: https://sourcedefense.com/resources/sd-research/card-skimmer-on-spectrums-checkout-used-webrtc-to-steal-payment-data/
  primary: true
---

Source Defense observed a payment skimmer on Spectrum’s residential checkout on December 15 and published its findings on December 16. The researchers traced the activity to a modified JavaScript file served by a marketing vendor. They observed the skimmer on the residential purchase flow and did not reproduce it in their business-service browsing. Their findings do not establish the full scope of the business checkout or the duration of the residential exposure.

The code targeted payment card details and related contact and billing information. The report does not give a victim count, confirmed financial losses or a verified restoration time. The case shares some infrastructure with earlier industry reports, including the [Lowe’s checkout compromise](/incidents/lowes-checkout-skimmer/), but concerns a different merchant and modified script.
