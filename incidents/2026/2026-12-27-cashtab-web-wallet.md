---
title: eCash confirms malicious Cashtab web wallet; exposed users must migrate to new wallets
level: 4
date: '2026-12-27'
tags: [Cashtab, eCash, web wallet, supply chain]
summary: eCash confirms attackers published a malicious Cashtab web wallet on December 27, approximately 15:35–20:15 UTC. Anyone who opened it in that window should treat the wallet seed as compromised and move remaining funds to a newly created wallet. The site is offline and XECX redemptions are paused; loss and user counts are undisclosed.
splash: Users who opened cashtab.com on December 27, approximately 15:35–20:15 UTC; mobile/extension exclusions are preliminary.
wipe: Close Cashtab tabs; use a trusted unaffected wallet to create a new seed, move remaining funds, and stop deposits to the exposed wallet.
inTheWild: 'yes'
inTheWildNote: eCash confirms deployment infrastructure compromise and a malicious web-wallet release.
cves: []
fixed: []
timeline:
- date: Dec 27, 2026
  title: Malicious web wallet published through compromised deployment infrastructure
  body: eCash later identifies approximately 15:35–20:15 UTC as the exposure window and tells anyone who opened the website during it to treat that wallet's seed phrase as compromised. It does not limit the warning to users who made a transaction.
- date: Dec 27, 2026, 21:36 UTC
  title: eCash publishes its security notice and migration instructions
  body: The project says the website has been taken offline and XECX redemptions temporarily paused. Its investigation so far finds the mobile app and browser extension unaffected; investigation and mitigation continue.
checklist:
- title: Close the affected website and identify exposed wallets
  hint: Do not access cashtab.com; close any open Cashtab tabs. Review your browser history and wallet-use records for December 27, approximately 15:35–20:15 UTC. eCash's instruction applies if you opened the website in that window, even without a reported transfer. Record which wallets were open without sending their seed phrases to anyone.
- title: Create a new wallet through an independently trusted route
  hint: eCash recommends the mobile app, browser extension or another trusted eCash wallet; its mobile/extension exclusion is based on the investigation so far. Use a known installation or independently verified official distribution route, rather than the compromised website or an unsolicited recovery link. Generate a genuinely new wallet and seed; importing the exposed seed into a different interface does not change the affected wallet's keys.
- title: Move remaining funds and retire the exposed receiving address
  hint: Transfer remaining funds to the newly created wallet and verify the destination before approving. Do not send further funds to the exposed wallet; update saved receiving addresses and anyone who regularly pays it. Keep recovery access until you have confirmed the migration. Taking the website offline cannot invalidate an already copied seed phrase.
- title: Preserve evidence and track the separate redemption pause
  hint: Retain browser-use times, wallet addresses and transaction IDs for support or incident response, without publishing secret recovery material. Follow eCash's original notice for the investigation, website restoration and XECX redemption status. The pause is intended to prevent redemption of stolen XECX; it is not a reimbursement announcement. No victim count, final loss total, fixed release or completed recovery is supplied.
sources:
- name: eCash original Cashtab security notice
  url: https://x.com/eCash/status/2137301617942872143
  primary: true
  says: December27 notice gives approximately15:35–20:15UTC exposure, deployment compromise, malicious web release, offline website, preliminary mobile/extension exclusions, XECX redemption pause and new-wallet migration instructions. Original web reader unavailable; full post read through the public copy below.
- name: Public FxTwitter copy of the same eCash notice
  url: https://api.fxtwitter.com/eCash/status/2137301617942872143
  primary: true
  says: Full original text and explicit Sun Dec27 21:36:29 +0000 2026 publication metadata were read. Same evidentiary origin as the official post, not independent corroboration.
---

eCash says an attacker compromised **Cashtab's deployment infrastructure** and published a malicious version of its web wallet on December 27, between approximately **15:35 and 20:15 UTC**. Its official warning covers anyone who opened the website in that interval: treat that wallet's seed phrase as compromised and move remaining funds to a newly created wallet. This is a confirmed malicious wallet deployment, supporting L4; the notice does not establish how many seeds were actually copied or how much money was lost.

The project says it took the website offline while investigating. Based on its findings so far, the **mobile app and browser extension are not affected**. That is a preliminary product distinction, not proof that an exposed web-wallet seed becomes safe when reused in an app. A different interface with the same seed is still the same wallet; migration requires a new wallet.

eCash also temporarily paused **XECX redemptions** to prevent the attacker from redeeming stolen XECX. The notice gives no stolen-token amount, confirmed overall loss, affected-user count, restart date or compensation program. Do not infer those from the pause or from individual transfers.

Close the affected tabs, preserve non-secret evidence and stop further deposits to exposed wallets. No exploit IP, payload hash, technical root cause or fixed software version is published in the notice. The legitimate website address identifies the affected service; it is not an unrelated malicious domain to which users should browse for a test.
