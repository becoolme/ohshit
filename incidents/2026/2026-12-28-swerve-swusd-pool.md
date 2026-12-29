---
title: Swerve swUSD pool exploited; GoPlus warns new liquidity remains at risk
level: 4
date: '2026-12-28'
tags: [Swerve Finance, DeFi, swUSD, liquidity pool]
summary: Researchers report exploitation of Swerve's Ethereum swUSD pool. GoPlus estimates about $301,200 in losses and separately counts roughly 284,500 stablecoins extracted net of deposits across 17 transactions from seven addresses. It warns the old contract cannot be emergency-paused and users should stop adding liquidity.
splash: Liquidity providers and vault/integration users exposed to Swerve's Ethereum DAI/USDC/USDT/TUSD swUSD pool.
wipe: Stop adding liquidity to the affected pool; preserve position records and verify official updates before signing any recovery transaction.
inTheWild: 'yes'
inTheWildNote: GoPlus reports real exploitation; earlier reporting cites SlowMist and ExVul observations.
cves: []
fixed: []
timeline:
- date: Dec 28, 2026
  title: Researchers report attacks against Swerve's stablecoin pool
  body: The Defiant reports two transactions less than four minutes apart, citing an unverified early SlowMist loss estimate of about $112,840. Its separate accounting reports about 112,895 stablecoin units removed in those two transactions; this unverified token count is not a dollar valuation or the full later population.
- date: Dec 29, 2026, 02:10 UTC
  title: GoPlus publishes broader scope and warns against new deposits
  body: GoPlus reports approximately $301,200 in losses and about 284,500 stablecoins extracted net of deposits in 17 same-pattern transactions from seven initiating addresses. It says the pool cannot be emergency-paused through existing permissions and new liquidity is at risk.
checklist:
- title: Identify and stop new exposure to the affected Swerve pool
  hint: Check your wallet, vault and aggregator records for the Ethereum Swerve DAI/USDC/USDT/TUSD swUSD pool, rather than assuming every Curve-derived pool is affected. Stop new deposits and automated strategies that add liquidity to this pool. GoPlus warns that its owner is the zero address and its original pause period has expired; waiting for an administrator to pause it is not a containment plan.
- title: Preserve positions and reconcile reported amounts separately
  hint: Save network and pool identifiers, LP/vault balances, transaction IDs and timestamps. GoPlus's approximately $301,200 loss estimate differs from its 284,500 stablecoin net-extraction count. Its nearly 38 ETH initial profit is another measure; do not add these figures together. The unverified earlier $112,840 reporting and two-transaction token count cover a narrower sample, not a confirmed final dollar loss or unique-user total.
- title: Check the complete published transaction and wallet indicators
  hint: 'GoPlus lists initial address 0xB929C7215c0ec8EbAD5fBf73b1Da63bccfFf1896, transaction 0xe5f97a904ff73b805630692cf409c3f0f1029840479f2f866761c067fe1d6fb5, and example copycat addresses 0xFDe0d1575Ed8E06FBf36256bcdfA1F359281455A and 0xAA5FF0611e2eada0f5feF3FFcAca839dbCd4FE26. Compare these with your exposure and incident-response records; a matching transfer alone does not prove your wallet was compromised, address ownership or the full loss. The three addresses are not a complete list of all seven initiating addresses.'
- title: Verify recovery guidance without trusting unsolicited claims
  hint: Follow the original researcher alert and known Swerve channels for a verified migration, recovery or compensation announcement. Do not add liquidity as a test, pay an upfront recovery fee or sign an unsolicited compensation/LP-redemption transaction. The cited sources supply no patched deployment, completed refund or restored asset backing. GoPlus's near-zero remaining value is a disclosure-time observation, not a live balance guarantee.
sources:
- name: GoPlus Security original Swerve alert
  url: https://x.com/GoPlusSecurity/status/2137732944202785268
  primary: true
  says: December29 original research gives the affected pool, legacy StableSwap calculation issue, loss and net-extraction estimates,17transactions/sevenaddresses, initial profit, all three wallet indicators and initial transaction, expired pause/zero owner and stop-deposit/phishing guidance. Original web reader unavailable; full post read through the public copy below.
- name: Public FxTwitter copy of the same GoPlus alert
  url: https://api.fxtwitter.com/GoPlusSecurity/status/2137732944202785268
  primary: true
  says: Full original text and explicit Tue Dec29 02:10:25 +0000 2026 metadata read. Same researcher origin, not independent corroboration.
- name: The Defiant December 28 report and two-transaction accounting
  url: https://thedefiant.io/news/hacks/two-attacks-hit-swerve-finance-s-stablecoin-pool
  says: Establishes earlier public reporting, cites SlowMist's approximately$112840 estimate and ExVul's no-new-liquidity warning, and independently distinguishes112895netstablecoinunits in two transactions from dollar valuation or attacker proceeds.
---

Swerve Finance's **Ethereum swUSD pool holding DAI, USDC, USDT and TUSD** was exploited on December 28. GoPlus's December 29 original analysis attributes the attack to an extreme-balance calculation problem in reused legacy Curve StableSwap code. Its warning is about Swerve's pool; it does not establish that every Curve pool or deployment shares the exposure. Confirmed researcher-observed exploitation supports L4.

GoPlus says reserve manipulation distorted liquidity-share pricing, allowing disproportionate shares to be minted and existing pool assets to be withdrawn. It estimates **about $301,200 in losses**, while separately counting **roughly 284,500 stablecoins extracted net of deposits across 17 same-pattern transactions from seven initiating addresses**. The initial attack's nearly **38 ETH** profit is a third measure. These are researcher estimates with different units and populations, not amounts to add into a final loss total.

Earlier December 28 reporting cited SlowMist's **about $112,840** estimate. The Defiant's two-transaction accounting reported **about 112,895 stablecoin units** removed, expressly distinguishing tokens lost by the pool from dollar valuation and what the wallets retained. Those early figures remain unverified here; the later GoPlus population is broader and does not independently confirm the narrower totals. Multiple addresses and rapid copying do not prove a single operator or a confirmed connection to other exploits; the alert's cross-incident and automation suspicions are not established attribution.

GoPlus reports that the contract owner is the zero address and the original pause window has expired, so existing permissions cannot provide an emergency pause. Its stated remaining nominal asset value, approximately **$0.077**, is a snapshot and does not make new deposits safe. Stop adding liquidity, preserve position evidence and reject unsolicited compensation or redemption links. No final victim count, patch, completed recovery or reimbursement is established.

The separately reported [Curve FPI/FRAX legacy-cryptopool incident](/incidents/curve-legacy-pools/) concerns different named pools and a December 26 disclosure. Reused Curve code alone is insufficient evidence to merge the incidents or add their losses together.
