---
title: Curve reports $55,000 FPI/FRAX drain and safeguards for legacy pools
level: 4
date: '2026-12-26'
tags:
- Curve Finance
- DeFi
- legacy pools
- FPI/FRAX
summary: Curve confirms about $55,000 was drained from FPI/FRAX before safeguards for legacy cryptopools were deployed. It says remaining pools and funds are protected. Separately, 33 ETH left in the old CRV/ETH pool went to the DAO treasury; that is not recovery of the FPI/FRAX loss. Affected addresses and compensation details are not published.
splash: Liquidity providers and integrators using the FPI/FRAX pool or the unspecified legacy Curve cryptopools running pre-2023 code.
wipe: Pause new exposure to the implicated legacy pools; verify pool-specific guidance and preserve position records before taking action.
inTheWild: 'yes'
inTheWildNote: Curve confirms an approximately $55,000 FPI/FRAX drain before protections were deployed.
timeline:
- date: Dec 26, 2026, 15:43 UTC
  title: Curve discloses legacy-pool drain and protections
  body: The official post reports about $55,000 drained from FPI/FRAX before safeguards, says remaining pools/funds are protected and further attempts unsuccessful, and separately reports 33 ETH transferred from the old CRV/ETH pool to the DAO treasury. It does not date the individual transfers.
checklist:
- title: Identify the exact pool behind your position
  hint: Review your wallet transaction history and any vault or aggregator position to identify the network and pool contract, not just a token ticker. Compare with Curve’s official disclosure and request pool-specific clarification through its known channels. The post names FPI/FRAX and legacy cryptopools using pre-2023 code but gives no affected-address inventory; absence from an invented list cannot clear a position.
- title: Pause new exposure while verifying pool-specific guidance
  hint: As a precaution, stop adding liquidity to the implicated legacy pools until you can verify the applicable protection and withdrawal guidance. For an existing position, use the known official interface and verify the pool and transaction details before signing; do not follow unsolicited rescue links. The described quick pool interactions are a protocol protection mechanism, not published instructions for users to reproduce.
- title: Preserve evidence and reconcile the two amounts separately
  hint: Save pool/network identifiers, LP or vault balances, deposit and withdrawal transaction hashes, amounts and UTC timestamps. Curve’s approximately $55,000 FPI/FRAX drain is separate from 33 ETH (about $52,000 at disclosure) moved from the old CRV/ETH pool to the DAO treasury. Do not net these figures or treat the treasury transfer as a refund to FPI/FRAX LPs.
- title: Verify protection and any compensation through official updates
  hint: Follow the official Curve statement for a complete affected-pool list, technical report and any account-specific remediation. The post says remaining funds are protected and later attack attempts failed, but does not publish a patched version, migration contract, claim form or FPI/FRAX payout. Its reference to LP compensation concerns the 2023 CRV/ETH incident. Do not pay recovery fees or disclose a seed phrase to anyone promising a new reimbursement.
sources:
- name: Curve Finance original December 26 disclosure
  url: https://x.com/CurveFinance/status/2136850512896995725
  primary: true
  says: Official post at 15:43:57 UTC reports the approximately $55,000 FPI/FRAX drain before safeguards, protection of remaining funds, unsuccessful further attempts and separate 33 ETH CRV/ETH treasury extraction. Original web reader failed; the full public post and explicit +0000 timestamp were read through the FxTwitter copy listed below.
- name: Public FxTwitter copy of the same Curve statement
  url: https://api.fxtwitter.com/CurveFinance/status/2136850512896995725
  primary: true
  says: Readable copy of the original official post, including full text and UTC publication metadata; the same evidentiary origin, not independent corroboration. No pool addresses, exploit transactions, CVE or detailed technical cause supplied.
---

Curve Finance disclosed on December 26 that **approximately $55,000 was drained from its FPI/FRAX pool before protective measures were deployed**. The same statement says a few legacy cryptopools using pre-2023 code had an issue that could be defended against through quick pool interactions. Curve says the remaining pools and funds are protected and subsequent attack attempts have been unsuccessful. Confirmed exploitation supports L4, while the statement leaves the precise technical cause and complete affected-pool scope unspecified.

A separate part of the disclosure concerns the old **CRV/ETH pool affected by the 2023 Vyper compiler incident**. Curve says its LPs were compensated at that time, but 33 ETH remained extractable and has now been transferred to the DAO treasury, valued at about $52,000 in the post. This is a treasury extraction from a different pool, not evidence that the newly reported FPI/FRAX loss was recovered or its LPs compensated. Neither figure is a unique-victim count or a protocol-wide loss total.

The official post was published at **15:43:57 UTC**; this is the disclosure time, not a timestamp for the attack, protection deployment or treasury transfer. It publishes no contract-address list, transaction indicators, CVE, fixed software version or user migration procedure. Its protection statement is the protocol’s assessment at publication, not an independently completed audit of every Curve deployment. No new FPI/FRAX compensation program or completed payout is announced. Do not merge separate reports about Twocrypto or LlamaLend into this legacy-pool event without evidence of the same cause or scope.
