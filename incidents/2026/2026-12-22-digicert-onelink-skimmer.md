---
title: Sansec finds a card skimmer on DigiCert’s cart through OneLink settings
level: 4
date: '2026-12-22'
tags:
- DigiCert
- OneLink
- skimmer
- supply chain
summary: Sansec found a WebRTC card skimmer in DigiCert’s OneLink translation settings that collects card and contact details on payment clicks. Ohey reports checked DigiCert pages clean by December 23. Shopper losses, the exposure window and complete tenant-wide remediation remain unconfirmed.
splash: Shoppers who entered card data and clicked to pay on DigiCert’s cart/checkout while altered OneLink code ran.
wipe: Remove the injected configuration, secure provider access and verify checkout behavior. Shoppers should review card activity with their issuer.
inTheWild: 'yes'
inTheWildNote: Sansec observed the altered cart delivery and retrieved its card-skimming code.
timeline:
- date: Dec 22, 2026
  title: Sansec discloses the DigiCert OneLink delivery path
  body: The researcher finds altered translation settings and retrieves the checkout payload. No victim total, start date or completed cleanup is given.
- date: Dec 23, 2026
  title: Ohey reports checked DigiCert pages clean
  body: Its December24 report, updated December25, records clean results on the DigiCert pages it checked by December23. This is a bounded researcher observation, not vendor confirmation that every language, cached copy or tenant was remediated.
checklist:
- title: Preserve and remove the altered provider configuration
  hint: Compare OneLink custom JavaScript and all language versions against trusted copies. Save configuration history and logs before cleanup. Review provider-account access, reset exposed passwords/API keys and enable MFA. Retest the actual cart with test data; a clean homepage or an empty loader response on another site does not clear checkout. Ohey’s clean-page observation is scoped to its checks. Record which cart, checkout and language variants were tested and inspect configuration history and cached copies; a later clean check does not establish when exposure began or ended for every shopper.
- title: Hunt the published indicator catalog with its scope intact
  hint: 'Prioritize wxqzav[.]com and digicert[.]selusogrowh[.]com on cart/checkout pages. Sansec’s table lists 74 network names, four paths and one key fingerprint. Broader catalog — QuickFetch servers: gop4y[.]xyz, gfhiko[.]xyz, amoneg[.]com, anthorpic[.]workers[.]dev, sentry-34c[.]workers[.]dev, northbridgeads[.]com, bigbullmarketing[.]com, selusogrowh[.]com; loaders: cuxjib[.]com, debubo[.]com, detuwi[.]com, dovuwu[.]com, fogeri[.]com, fupitu[.]com, fuporo[.]com, gehedo[.]com, gilisu[.]com, gufitu[.]com, hekogu[.]com, hiwifu[.]com, jakeve[.]com, jehowo[.]com, jifupe[.]com, jqzwex[.]com, megudu[.]com, piwimi[.]com, puhomu[.]com, qjvuxi[.]com, qvzxen[.]com, qwxjol[.]com, qzmxui[.]com, rafuhu[.]com, rojuso[.]com, silubo[.]com, sisipe[.]com, sugage[.]com, sutevu[.]com, taruke[.]com, tasebe[.]com, topadi[.]com, tupegu[.]com, viwefu[.]com, vonuti[.]com, vuvemo[.]com, vuzqak[.]com, vzqxim[.]com, wivevi[.]com, wusefa[.]com, wvxqaz[.]com, wxqzav[.]com, xjzqev[.]com, xzwqen[.]com, zjxqav[.]com, zvxqur[.]com, arrosna-static[.]s3[.]amazonaws[.]com, fwrd-static[.]s3[.]amazonaws[.]com, penns-static[.]s3[.]amazonaws[.]com, userway-static[.]s3[.]amazonaws[.]com; related CcrtcClient toolkit: donorprefect[.]net, rn6lfa[.]pages[.]dev, pl7kqp[.]pages[.]dev, gagacapp[.]workers[.]dev, dangelokirlin800931-e84[.]workers[.]dev, peluunari[.]workers[.]dev, gougoujiatu-404[.]workers[.]dev, meroovano[.]workers[.]dev, bubuneeko[.]workers[.]dev, riribeeaar[.]workers[.]dev, riripuufff[.]workers[.]dev, nonoviraa[.]workers[.]dev, naroofexo[.]workers[.]dev, yoyonarii[.]workers[.]dev, shannon-swift[.]workers[.]dev; separate SeatEngine skimmer: heliumcomedy[.]site. Additional named subdomains: digicert[.]selusogrowh[.]com, uworld[.]anthorpic[.]workers[.]dev, fwrd[.]northbridgeads[.]com, livingspaces[.]bigbullmarketing[.]com, cdn[.]donorprefect[.]net, heliumcomedy[.]heliumcomedy[.]site. Paths: /pay/gateway/oob, /pay/gateway/api, /_cf/ice, /_cf/rel. Published key SHA-256: 789dbf42834d7ec7a8a103be4e59830778ec925cebafdb5e911ee067634466b3. Compare browser, DNS and script-change evidence with the original report’s target context; related-toolkit and separate-skimmer indicators are not proof of DigiCert exposure. A match alone does not prove compromise or stolen cards. HTTP-only logs and connect-src alone can miss WebRTC.'
- title: Protect payment and customer data
  hint: Use hosted payment fields in a separate origin and monitor for fake replacement forms and unexpected WebRTC. If you used an affected checkout, review statements and contact your card issuer about suspicious activity using the number on your card or statement. Verify unsolicited incident messages independently. Visa’s guidance below is general cardholder advice, not evidence of this incident.
sources:
- name: Sansec original QuickFetch investigation
  url: https://sansec.io/research/quickfetch-supply-chain-attacks
  primary: true
  says: Original DigiCert/OneLink observations, conditional delivery, code behavior and complete broader indicator catalog. No confirmed shopper-loss total or CA compromise.
- name: Source Defense original related-campaign research and defensive guidance
  url: https://sourcedefense.com/resources/sd-research/one-attacker-toolkit-four-third-party-providers-inside-a-webrtc-magecart-campaign/
  primary: true
  says: Supports configuration review, access rotation, evidence preservation and hosted payment-field guidance; does not independently establish the DigiCert case.
- name: Visa official cardholder contact and fraud guidance
  url: https://usa.visa.com/contact-us.html
  primary: true
  says: General guidance to contact the issuing bank using contact details printed on a statement/card and reject requests for personal card information.
- name: Ohey Christmas skimmer report, updated December25
  url: https://ohey.ca/research/christmas-2026-checkout-skimmers/
  primary: true
  says: Reports DigiCert checked pages clean by December23, in a wider multi-family investigation. This is limited researcher follow-up, not a DigiCert postmortem, proof about every OneLink tenant, a stolen-card total or a CA compromise.
updated: '2026-12-26'
---

Sansec says attackers changed DigiCert’s customer-specific OneLink JavaScript in every language version. The loader came from `wxqzav[.]com` and contacted `digicert.selusogrowh[.]com`. It targets payment clicks and card number, expiry, CVV, name, address, phone and email. The 77 other OneLink customer files checked were clean at that check, not proof about every tenant.

This separately disclosed OneLink path is related to the broader QuickFetch activity tracked in [UserWay](/incidents/userway-widget-skimmer/) and [ArrowPOS](/incidents/arrowpos-ordering-skimmer/). It concerns browser checkout code; the report does not establish compromise of certificate issuance or signing keys. L4 reflects the observed malicious deployment, without asserting confirmed shopper theft. How the settings were modified and the exposure window remain unknown. The later scoped cleanup observation is described below; complete remediation remains unconfirmed.

**December 23 follow-up, published December 24 and updated December 25:** Ohey reports that the DigiCert pages it checked were clean by December 23. That is narrower than a vendor-confirmed recovery across all cart routes, language variants and caches. Sansec’s original malicious-code observation remains valid for its earlier check; the newer result does not establish an exact exposure end for every shopper, initial access or whether cards were actually stolen. It also does not clear other OneLink tenants or the broader QuickFetch campaign. Keep reviewing provider access and deployed configuration, and validate the real checkout before treating recovery as complete.
