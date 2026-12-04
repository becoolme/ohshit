---
title: Blockaid and PeckShield confirm the IBS/POTS Money pool exploit
level: 4
date: '2026-11-29'
tags:
- POTS Money
- IBS
- DeFi
- BNB Chain
ecosystems:
- crypto
summary: Later SigIntZero and BitOK analysis reports 101B IBS minted in two sales draining about 5.72M USDT, expanding the initial 1B/5.71M report. Treasury redirection preceded the sales. Key theft versus insider use, final customer losses and recovery remain unverified.
splash: IBS holders and liquidity providers on BNB Chain; match the exact token and pool contracts, not the ticker alone
wipe: Pause new IBS/POTS Money deposits and approvals; verify your exact contract and await verified project recovery instructions.
inTheWild: 'yes'
inTheWildNote: Blockaid and PeckShield report real exploitation; current containment is unverified.
cves: []
fixed: []
timeline:
- date: Nov 29, 04:14 UTC
  title: Treasury destination changes before the drain
  body: SigIntZero's later transaction analysis dates setTreasury to 04:14:42 UTC, redirecting the RBS Stabilizer's USDT destination from the documented Safety Treasury to 0x93f207f935a33df675a020846d6feaa50e56472c. The report identifies the documented executor as caller; this does not establish who controlled its key.
- date: Nov 29, 04:47 UTC
  title: Two mint-and-sell calls drain the pool
  body: SigIntZero reports 1 billion IBS minted at 04:47:23 UTC and 100 billion more at 04:48:25 UTC, 62 seconds apart. Its swap-log totals are 5,710,306.09 and 14,212.91 USDT, or 5,724,519 USDT combined. The latter includes funds traded into the pool between the sales; this is pool outflow, not an audited customer-loss total.
- date: Nov 29, 04:59 UTC
  title: Blockaid reports an ongoing pool exploit
  body: The security firm says a privileged governance account minted 1 billion IBS into the IBS/USDT pool and swapped for USDT. It estimates about 5.71 million USDT drained across approximately two mint-and-dump sequences and calls the attack ongoing at the time of its post; this is not a verified attack-start time.
- date: Nov 29, 05:00 UTC
  title: Blockaid publishes addresses and an example transaction
  body: Its follow-up identifies three exploiter-labeled addresses, the victim pool, token and contract, plus the same example transaction later linked by Lookonchain. Project documentation labels the first address RBS Executor and the victim contract RBS Stabilizer; those roles do not establish who controlled them during the incident.
- date: Nov 29, 05:30 UTC
  title: Lookonchain publishes its IBS mint-and-sell report
  body: Its own page reports 1 billion ibs-3:native tokens minted and sold for 5.71 million USDT, and calls @pots_money hacked. The page metadata gives 13:30:02 +08:00, or 05:30:02 UTC; this is publication time, not a verified attack-start time.
- date: Nov 29, 07:14 UTC
  title: PeckShield separately reports the exploit
  body: PeckShield reports about 5.7 million USDT lost and identifies a holding wallet using the shortened label 0x25D21c...ccceD2. This is corroboration of the reported exploit and approximate amount, not an audited customer-loss total or a final recovery balance.
- date: Nov 30, 2026
  title: BitOK reports the same two-sale total
  body: BitOK's own analysis reports 101 billion IBS minted and about 5.72 million USDT drained in two sales 62 seconds apart, following treasury redirection. It also reports only $1,100 returned after a request for 90% back to the treasury. That return and its wallet attributions are not independently verified here, and are not evidence of completed customer reimbursement.
- date: Dec 1, 2026
  title: SigIntZero publishes transaction reconstruction and permission analysis
  body: The researcher distinguishes 5,724,519 USDT of swap output from 5,726,655 USDT received by the redirected treasury, which also includes ordinary RBS flows and an existing stabilizer balance. It reports the stabilizer implementation is unverified and cannot rule out unseen checks; stolen-key versus insider use remains unconfirmed.
checklist:
- title: Pause new interactions with the affected deployment
  hint: Use the POTS Money site and contract addresses you already recorded to identify your exposure. Pause new deposits, liquidity additions and token approvals while the incident is clarified. Do not infer that a new contract, migration or withdrawal route is safe from a social reply or an unverified recovery link; no verified recovery procedure is available in the reports read.
- title: Match the exact transaction and preserve your own records
  hint: 'On BNB Chain, Blockaid labels these three addresses as exploiters: 0xED8b85788E15305c59De904fCAAC0F2c9c4Bd41b, 0x93f207f935a33df675a020846d6feaa50e56472c, 0x25d21cf1d1036379a9e1ac6fcc0b9464c5ccced2. It identifies the IBS/USDT pool 0x2a4B99A9c4544D35e8D266111c50B67fEA01d53d, IBS token 0x255e746aBb8D9Acac00d6d023e5E63E3b8DFA7cd, and victim contract 0xCBA922f6aff0EC8CB0703D44249456Ef779A394C. Its example transaction is 0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6. These are the complete six addresses and one example hash in the published follow-up. Compare them with your existing wallet records; preserve your own hashes, amounts, approvals and times. The explorer remains inaccessible here; labels are the researcher''s, not independently proved identities. A match alone does not prove compromise, ownership or your loss. Do not treat an unrelated IBS ticker as affected.'
- title: Review approvals without signing an unfamiliar replacement transaction
  hint: Inspect existing wallet approvals and protocol positions using your established wallet or a trusted read-only tool. If you decide to revoke an allowance, verify the chain, token contract and spender in the wallet before signing; revocation does not recover tokens already transferred or repair a protocol mint permission. No universal revoke-all, forced migration or safe withdrawal claim is established by this report.
- title: Check treasury redirection and both sales
  hint: 'The documented Safety Treasury is 0x5BB0d5Cb2276a054d933B14D023A2063CF8F28Ce; it is the previous destination, not an attacker label. Together with the six addresses above, this is the full set of exact incident addresses in the reconstruction and baseline alerts; abbreviated proxy/admin references must not be guessed. SigIntZero links five distinct transaction hashes: the original example above, setTreasury 0x2616307a0c5cdb8f57306bf462817fc31ab7ccf1d1d392ab0f36a34887a17eeb, routing test 0xd24175ae718e14f3f47668e46e5a0821725c935e21eb98c76258731e9858c3fa, first sweep 0xfa14e80bbdd33a41faea301b9d523bf28073cc9233294095849a94a512214795 and second mint 0x3eadea3c208be69b2b9d5b7fe99354ed09f85e6d0f9de3203054868ab02d5caa. Preserve these alongside your own records; a match does not prove compromise or your loss. Operators should inspect actual mint-role grants, governance and payout destinations, separate automated execution from treasury/role changes, and verify emergency revoke/pause authority rather than assume this deployment can be stopped. Wallet allowance revocation alone cannot remove a protocol minter role.'
- title: Verify later project and researcher updates before relying on recovery
  hint: Reopen the original Lookonchain, Blockaid and PeckShield reports and the project channels you used before the incident. Look for a technical explanation, exact affected contracts, containment and recovery instructions. Treat unsolicited refund requests, requests for seed phrases/private keys and payments to unlock assets as suspicious. The reports read give no confirmed victim count, compensation completion or final customer-loss total.
sources:
- name: Lookonchain original IBS/POTS Money report
  url: https://lookonchain.com/feeds/84639
  primary: true
  says: Original researcher page, read in full by ordinary public request. Reports 1B ibs-3:native tokens minted and sold for 5.71M USDT, calls @pots_money hacked and cites one BNB Chain transaction. This is one evidentiary origin, not independent confirmation of customer losses or how control was obtained.
- name: Blockaid original exploit disclosure
  url: https://x.com/blockaid_/status/2126903947679904206
  primary: true
  says: Read in full by ordinary public request. Reports privileged-account minting, approximately two mint-and-dump sequences and about 5.71M USDT drained; ongoing is its status at publication, not a current containment assessment. No explanation of how account control was obtained.
- name: Blockaid original address follow-up
  url: https://x.com/blockaid_/status/2126904029452312685
  primary: true
  says: Lists three exploiter-labeled addresses, the victim pool, IBS token, victim contract and one example transaction. These are researcher labels, not proof of personal ownership or credential theft.
- name: PeckShield original exploit report
  url: https://x.com/PeckShieldAlert/status/2126937785773039745
  primary: true
  says: Separately reports an exploit and about 5.7M USDT lost, giving a shortened holding-wallet label. It does not establish a final audited customer-loss total or root cause.
- name: POTS Money contract-address documentation
  url: https://docs.pots.money/resources/contract-address
  primary: true
  says: Lists the matching IBS token and pool, RBS Executor and RBS Stabilizer addresses. This is project contract documentation, not an incident statement, forensic clearance or proof of who controlled the executor.
- name: SigIntZero original transaction and permission reconstruction
  url: https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain
  primary: true
  says: December 1 original research using public RPC logs; gives two mint/swap amounts and UTC times, treasury redirection and different accounting totals. Its unverified-code caveat limits conclusions about checks or control of the key; bot operation is its inference, not a project disclosure.
- name: BitOK original two-sale analysis
  url: https://x.com/BitOK_org/status/2127413225121890792
  primary: true
  says: November 30 original research reports treasury redirection, 101B IBS minted and about 5.72M USDT drained across two sales 62 seconds apart. Also reports a $1,100 return after a 90% return request; the return and wallet attributions are not independently verified here and do not establish final customer losses or compensation.
- name: ScaleBit original IBS POTS CONTRACT audit
  url: https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf
  primary: true
  says: March 23 report, sections 1.2 and TSY-7. Four listed files exclude the RBS Stabilizer; centralization finding remains Partially Fixed, noting unlimited minter authority and recommending multisig/timelock. It does not certify the incident deployment or identify who controlled its key.
updated: '2026-12-04'
---

Lookonchain’s November 29 report attributed a **1-billion-IBS mint and 5.71-million-USDT sale** to an actor targeting IBS/POTS Money. Its original estimate remains part of the record. The linked transaction explorer could not be read during verification.

**Additional primary disclosures now read:** Blockaid reports that a privileged governance account minted IBS and exchanged it against the IBS/USDT pool on BNB Chain, estimating **about 5.71 million USDT** drained across roughly two mint-and-dump sequences. PeckShield separately reports an exploit with **about 5.7 million USDT** lost. The security firms' reports support raising this incident from provisional L3 to **L4** and treating real exploitation as confirmed. The previous disputed assessment reflected the original-source gap, which is now resolved; the reports do not establish an audited final customer-loss total.

Blockaid's follow-up identifies the exact token, pool and contract plus three exploiter-labeled addresses, all reproduced in the checklist. Project documentation labels the first address **RBS Executor** and the victim contract **RBS Stabilizer**. A documented privileged role is not evidence that an outsider stole a key, that an insider acted, or that every POTS Money contract was compromised. How account control was obtained, attack prerequisites beyond access to that role, and a specific software vulnerability remain unverified.

Blockaid called the attack ongoing when it posted. That wording does not establish its present status. No project incident explanation, verified containment or recovery plan, safe replacement contract/version, victim count or completed compensation has been verified in the material read. General approval review does not repair protocol mint permissions or recover assets already transferred. Keep later transfers, frozen funds, replacement funding and compensation separate from the reported pool outflow. A transaction, price change or wallet label alone cannot establish cause, ownership or an individual customer's loss.

**December follow-up:** SigIntZero's December 1 reconstruction and BitOK's November 30 report expand the original account to **101 billion IBS minted across two sales, about 5.72 million USDT in combined swap output**. The initial 1-billion/5.71-million figures remain the earlier reports' estimates; SigIntZero's first swap alone closely matches that amount. Its higher treasury-receipt total includes routine flows and an existing balance and must not be added to the swap total as extra theft. BitOK also claims only $1,100 was returned after a request for 90% back to the treasury; this single-researcher return figure is unverified here. Neither it nor later transfers establishes customer compensation.

The reported treasury change preceded the first large mint by 32 minutes 41 seconds. SigIntZero observes privileged calls accepting caller-selected mint sizes; its conclusion about off-chain bot enforcement is an inference because the stabilizer implementation was unverified. Neither this reconstruction nor BitOK establishes whether the executor key was stolen or misused by an insider. No specific code flaw or independently usable emergency pause is demonstrated.

ScaleBit's **March 23 audit** listed `constant/constant.sol`, `TokenSystem.sol`, `Token.sol` and `Distributor.sol`, excluding the RBS Stabilizer. Its **TSY-7 centralization finding remained partially fixed**, describing unlimited mint authority and recommending multisig plus timelock. The team's recorded LP-burn and token-ownership-renunciation measures do not establish that this stabilizer's mint role was removed. Do not treat a token audit or ownership renunciation as clearance of every privileged contract. No verified project recovery plan or completed customer reimbursement is established by these materials.
