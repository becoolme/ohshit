---
title: "ArrowPOS shared ordering script served a payment skimmer after initial cleanup"
date: 2026-12-20
level: 4
tags: [ArrowPOS, supply chain, Magecart, payments]
summary: "Reflectiz found a modified ArrowPOS script serving about 290 store ordering pages. A clean build replaced it on December 11, but the injection returned on December 16 and was still present on December 20. Card theft and the number of affected shoppers remain unconfirmed."
splash: "Customers who entered card data on affected ArrowPOS ordering pages, and merchants that load its shared JavaScript bundle."
wipe: "Pause affected payments, notify your processor, and require verified cleanup and access rotation. Shoppers should review card activity."
inTheWild: 'yes'
inTheWildNote: "Reflectiz observed the injected bundle served on live ordering pages."
timeline:
  - date: Dec 7, 2026
    title: "Injection appears in the shared bundle"
    body: "Reflectiz dates the first injection to December 7 and says it ran across pages that loaded the bundle."
  - date: Dec 11, 2026
    title: "A clean build replaces the modified file"
    body: "The reported original exposure window ended when ArrowPOS replaced the bundle."
  - date: Dec 16, 06:24 UTC
    title: "Cart-only injection returns"
    body: "Reflectiz dates the reinjection to 06:24 GMT. The changed script loaded the skimmer on cart pages."
  - date: Dec 20, 2026
    title: "Reflectiz publishes findings"
    body: "The researcher still observed the modified file that morning UTC and estimated about 290 store ordering pages load the bundle."
checklist:
  - title: "Pause affected card payments and preserve evidence"
    hint: "Use a clean test session to check the cart without entering real payment data. Preserve served file versions and timestamps, then notify your payment processor and Qualified Security Assessor. Investigate December 7–11 across pages and December 16 onward on cart pages until cleanliness is verified."
  - title: "Hunt for the observed files and connections"
    hint: 'Search browser telemetry, DNS and egress logs. Reflectiz lists d1a1ru1oi5ki3f.cloudfront.net/js/app.js (modified SHA-256 d7fc718c4a578552b70dbf7b11e356a8a53d9eced3e47e272ea61404ffc00f26), hxxps://www[.]cuxjib[.]com/v1/infoca.js (SHA-256 cbf83a358bbeb72422dc1ea6ef99a32447228db6264cc4701f53d72be18e072d), 39.109.59.58, 43.255.159.68, arrowpos[.]northbridgeads[.]com, /_cf/ice, /_cf/rel, KghRtc, quickfetch, scopeCovers and domain_not_allowed. Block the malicious infrastructure where appropriate. A match alone does not establish compromise or data theft. The shared bundle URL can also serve a clean build.'
  - title: "Have ArrowPOS verify cleanup before resuming"
    hint: "Ask the vendor to remove the injection, review and rotate bundle publishing access, and explain how the file was changed again. Confirm clean bundle content on the actual cart, and monitor for unexpected outbound hosts and WebRTC traffic before and after reopening."
  - title: "Review card activity if you used an affected ordering site"
    hint: "Check statements for the card used on an affected page since December 7. Report unrecognised charges through the phone number or app you normally use for your card issuer."
sources:
  - name: "Reflectiz original ArrowPOS investigation"
    url: https://www.reflectiz.com/blog/arrowpos-supply-chain-skimmer/
    primary: true
    says: "Identifies the altered bundle, two exposure windows, an estimated 290 ordering pages, indicators and remediation. The researcher did not confirm card theft."
---

Reflectiz found a skimmer loading from a modified JavaScript bundle used by about **290 store ordering pages**. Its examples include Rosati’s Pizza, Snappy Tomato, Guido’s, Cassano’s, Pizza Joe’s and a two-store Sbarro pilot. This estimate measures reach. The researcher did not establish how many shoppers entered card data or how many cards were stolen. The observed injection on live ordering pages warrants L4.

The first injection ran on pages loading the shared script between December 7 and the clean replacement on December 11. A reinjection reported on December 16 ran on cart pages and was still present the morning of December 20 UTC. Reflectiz found the external script fetched setup data over HTTPS and used WebRTC to receive further code. Ordinary HTTP logs can help find the setup requests. The final code’s collection behaviour and the initial path to bundle modification remain unknown.

The researcher links ArrowPOS and [UserWay](/incidents/userway-widget-skimmer/) through similar code and shared infrastructure. ArrowPOS’s affected file and ordering sites are a separate deployment from the [jsDelivr and RenCommerce skimmer wave](/incidents/jsdelivr-webrtc-skimmer/). A clean copy around December 11 did not stop the later reinjection. Merchants need vendor confirmation of both file cleanup and secured publishing access, plus checks on their own carts.
