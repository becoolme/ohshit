---
title: "Alpha confirms theft and unauthorized redemption of QUO Card Pay codes from its campaign system"
level: 3
date: 2026-12-21
tags: [Alpha, QUO Card Pay, LINE, data breach, gift cards]
summary: "Alpha confirmed theft of unused digital gift codes issued through its campaign system and unauthorized use of some of them. It shut down the affected server and is investigating possible exposure of LINE integration credentials and applicant data."
splash: "Winners with unused QUO Card Pay codes from Alpha’s API-linked campaigns in the three years ending December 16, and campaign operators."
wipe: "Verify any replacement with the campaign organizer, preserve redemption evidence and confirm exposed integration credentials are revoked."
inTheWild: 'yes'
inTheWildNote: "Alpha confirmed intrusion, code theft and unauthorized redemptions."
timeline:
  - date: Dec 16, 2026
    title: "Alpha detects unauthorized access and shuts down the affected server"
    body: "Alpha blocked the electronic-gift integration key. It shut down the server after the attack continued despite initial containment."
  - date: Dec 17, 2026
    title: "Alpha puts campaigns into maintenance and contacts clients"
  - date: Dec 18, 2026
    title: "Unauthorized redemptions reveal theft of previously issued codes"
    body: "Alpha also identifies potential exposure of LINE channel credentials and applicant information."
  - date: Dec 19–20, 2026
    title: "Alpha starts invalidating and reissuing LINE integration credentials"
  - date: Dec 21, 2026
    title: "Alpha publishes its first notice"
    body: "The company says it will contact affected organizers once scope is determined and discuss replacement or compensation."
checklist:
  - title: "Verify gift balances and replacement instructions"
    hint: "Check through the original campaign organizer or official gift channel. Preserve any unexpected redemption information. Keep the value code and redemption link private and ignore offers to replace it sent through unfamiliar channels."
  - title: "Coordinate code containment and credential rotation"
    hint: "Organizers should identify affected campaigns with Alpha, ask the issuer to reconcile unauthorized redemptions and check whether outstanding codes can be invalidated. Confirm old integration credentials no longer work, including the LINE channel secret and access token where applicable."
sources:
  - name: "Alpha first campaign-system incident report"
    url: https://www.popalpha.co.jp/news/post-5324/
    says: "Confirms the intrusion, theft and abuse of unused codes, response, and possible LINE exposure."
    primary: true
---

Alpha says a vulnerability allowed unauthorized access to its campaign server on December 16. It disabled the electronic-gift integration key and shut down the affected server after initial measures failed to stop the attack. On December 18 a report of unauthorized use led it to confirm theft of previously issued, unused QUO Card Pay value codes. The scope covers API-linked campaigns in the three years ending December 16, the codes’ validity period. Alpha found no unauthorized issuance in its initial check. Some existing codes taken before the key was blocked were redeemed without authorization.

Alpha is investigating whether LINE channel secrets, channel access tokens or applicant information such as LINE IDs were also taken. It says the system did not collect or store payment-card data. The number of stolen codes, redeemed value and compensation details remain undisclosed. The incident concerns Alpha’s campaign system.
