---
title: Hylo confirms exchange-rate exploit burned 9.86 million hyUSD from its Earn Pool
level: 4
date: '2026-12-12'
tags:
- Hylo
- Solana
- DeFi
- price manipulation
summary: Hylo reports 9,863,670 hyUSD burned from Earn Pool and estimates $5.19M in attacker proceeds. It reopened xZEC, xBTC and xHYPE with volume safeguards. xONYC reopening is unconfirmed, xSOL awaits security checks, and the eHYUSD holder plan is still in development. The 10% bounty was conditional, and repayment and compensation remain unconfirmed.
splash: Earn Pool/eHYUSD bears the direct exploit loss; Hylo says xSOL/xBTC/xHYPE/xZEC/xONYC/hyUSD remain fully collateralized.
wipe: Preserve records; verify actual reopening market by market. xSOL and eHYUSD remain paused pending separate security and holder decisions.
inTheWild: 'yes'
inTheWildNote: Hylo confirms protocol exploitation; loss allocation and tracing remain preliminary.
cves: []
fixed: []
timeline:
- date: Dec 11, 22:16 UTC
  title: Exchange-rate discrepancy exploited
  body: Hylo says one wallet executed 11 flash-loan transactions in 12 seconds, using differing live and stored hyloSOL valuations. Losses were automatically charged to the Earn Pool.
- date: Dec 11, 22:29 UTC
  title: Emergency pause activated
  body: The team dates its pause to 13 minutes after the attack began. This does not establish that every market or external token transfer stopped.
- date: Dec 11, 22:55 UTC
  title: Team gives a bounded destination-wallet snapshot
  body: Its later report says the identified Ethereum wallet held approximately 4,169 ETH and 67,221 DAI at this time, including initial attack capital. That balance is not the net loss or proof of a human owner.
- date: Dec 12, 2026
  title: Preliminary report separates pool burn from attacker proceeds
  body: Hylo reports 9,863,670 hyUSD burned; estimates $5.19M net attacker proceeds, $2.68M protocol fees retained by Hylo, $1.61M value accruing to hyloSOL holders and $380K fees/costs/price impact. It says cbBTC, HYPE, ZEC and ONyc collateral vaults were unaffected.
- date: Dec 12, 2026
  title: Conditional recovery bounty offered
  body: Hylo offers a 10% bounty if 90% of stolen funds is returned within 48 hours; otherwise it intends to pursue legal action with law enforcement and linked exchanges. The offer is not confirmation of a return, full compensation or a restarted protocol.
- date: Dec 12, 07:58–08:03 UTC
  title: Two onward transfers move 1,428 ETH to another wallet
  body: Bitquery and Solana Tracker report the movement from the wallet Hylo identified. Original Ethereum records confirm 1 ETH at 07:58:11 UTC and 1,427 ETH at 08:03:23 UTC to 0x22280a2c4e20d3c70b934dc37f38e5359cb2e138. This is onward movement, not a second loss or a return to affected users.
- date: Dec 12, 13:15–14:01 UTC
  title: Team reports conversion and a yield-vault deposit
  body: Hylo says 1,428 ETH was converted to 2.08M USDS at 13:15 UTC and a deposit into Sky’s sUSDS vault was initiated at 14:01 UTC. Its 2,741 ETH/67,221 DAI original-wallet balance is a publication-time snapshot, not recovered funds or a current balance.
- date: Dec 12, 2026
  title: Team bounds direct losses to Earn Pool
  body: Hylo confines direct exploit losses to eHYUSD and says xSOL, xBTC, xHYPE, xZEC, xONYC and hyUSD remain fully collateralized. This does not establish reopened markets or completed holder compensation.
- date: Dec 13, 2026
  title: Four markets planned for sequential reopening; two remain paused
  body: After an internal audit and partner/auditor consultations, Hylo plans xBTC/xHYPE/xZEC/xONYC reopening one at a time, attributing their exclusion from the exploited LST discrepancy to collateral-specific Pyth feeds. xSOL awaits engineering/security checks; eHYUSD awaits approval of a holder plan. No completed restart or exact schedule is supplied.
- date: Dec 13, 2026
  title: Auditor confirms the prior pricing finding
  body: Accretion identifies audit finding ACC-I1 as the root cause and says it underestimated the risk.
- date: Dec 14, 2026
  title: Hylo announces volume safeguards
  body: Hylo said an external security review of its planned volume limits was in progress.
- date: Dec 15, 2026
  title: xZEC resumes
  body: Hylo confirmed that xZEC minting and redemptions had resumed with volume safeguards.
- date: Dec 16, 2026
  title: xBTC and xHYPE resume
  body: Hylo confirmed minting and redemptions for xBTC and xHYPE with volume safeguards. Its eHYUSD holder plan was still being developed.
checklist:
- title: Verify protocol status and the scope of your exposure
  hint: Use Hylo’s established official account and bookmarked front end. Compare your Earn Pool/eHYUSD positions with your records. Hylo says direct losses were limited to Earn Pool and xSOL/xBTC/xHYPE/xZEC/xONYC/hyUSD remain fully collateralized. xZEC, xBTC and xHYPE minting and redemptions resumed with volume safeguards. Confirm the market and its live limits before transacting. Hylo recommends its own front end for the reopened markets because aggregator prices may be less competitive. xONYC reopening remains unconfirmed, xSOL awaits engineering and security checks, and eHYUSD awaits a holder plan. The team gave no exact schedule, fixed program version or universal withdrawal workaround. Keep paused markets on hold until Hylo confirms reopening.
- title: Preserve records before seeking support or making a claim
  hint: Retain your wallet’s public addresses, transaction signatures, deposit/withdrawal history, position balances and timestamps from before and after December 11 22:16 UTC. Compare them with official scope and any later eligibility/compensation process. Keep hyUSD units, token market value, pool losses, protocol fees and net attacker proceeds separate. Do not send seed phrases, private keys or a recovery payment to anyone claiming to accelerate compensation.
- title: Use the team’s tracing indicators with their stated limits
  hint: Hylo identifies Ethereum wallet 0x076e8513e62c7779f0d6a97b59e6ae10d418b4a3 and 36 bridge transactions from Solana to Ethereum. Its December 11 22:55 UTC snapshot is approximately 4,169 ETH plus 67,221 DAI, including initial capital; it is not a current balance or a loss total. Its bounty post links Solana communication transaction RmJ5AgSZvZArboS8oSzopDXuQF3QsaLDdL4hdJwJ2zx5kJDvc2a747N4NKNLWqNz1GiyPgMGfapdMBZwEfz4T2b, a recovery message rather than an exploit transaction. A matching address or transfer alone does not establish the human controller, attack cause, wallet compromise or confirmed total loss. Route relevant public transaction evidence through established project/security support; do not interact with the identified wallet to request recovery.
- title: Track actual recovery and remediation separately from the offer
  hint: Follow the original preliminary-report thread and bounty announcement for a verified technical fix, program-review results, reopening decision, handling of the $2.68M protocol fees and a funded repayment/compensation plan. The 48-hour/90%-return condition is the team’s offer, not evidence the actor agreed or paid. The displayed social-post time has no verified timezone, so do not calculate a universal UTC return deadline from it. Do not assume a pause or a promised bounty repairs the pricing logic or restores Earn Pool balances.
- title: Track the onward recipient using full addresses and dated records
  hint: 'The new recipient is 0x22280a2c4e20d3c70b934dc37f38e5359cb2e138. Compare the December 12 1 ETH transaction 0x3a8764bc27e46ee1b09b79e07f39bc322cae541479250ccb65ac1407a82aa3a5 and 1,427 ETH transaction 0xb69f3799d12958112e9fdd3d70545ecde15a5fa542e7b5731e7a5b288a3d2891 with the original records. Preserve those references for the existing project/security support channel. Both researchers warn of lookalike-address poisoning: compare the entire address, not its prefix/suffix or unsolicited token label. Do not interact with a traced wallet, send a recovery payment or infer an owner, new loss, repayment or present balance from a transfer alone.'
- title: Keep the expanded research inventories separate from confirmed scope
  hint: Bitquery publishes a 13-row address/transaction record; Solana Tracker publishes 35 role-labeled address rows and a 37-successful-bridge-transfer table. Use their complete linked inventories rather than treating every listed project vault, bridge, service or upstream funder as an attacker. Solana Tracker also reports helper program 3vbBHRPS4mib1Y7DWCV5Y1mDxzSe47Vr7Cqu3snhU7Gc and SHA-256 9c1f5818c7df4d5e173660b389814ffa6e8bcd9629850fbe1b723eb199b0d2bb for its 2,656-byte binary, with error codes 0x10001–0x10003; this is researcher evidence, not an independently audited fix. No external C2 network indicators are supplied. An indicator or program-hash match is a correlation lead, not proof of identity or compromise. Hylo’s 36-count remains its preliminary statement; Solana Tracker’s extra Mayan transfer is a different inventory, not an official revised count.
sources:
- name: Hylo preliminary incident report
  url: https://x.com/hylo_so/status/2131576253475946896
  says: December 12 public report explicitly dates the attack to December 11 22:16 UTC, with 11 flash-loan transactions in 12 seconds, pause at 22:29 UTC and approximately $875,000 initial cross-chain funding.
  primary: true
- name: Hylo original root-cause statement
  url: https://x.com/hylo_so/status/2131576255602397295
  says: Live stake-pool rate versus epoch-stored rate; about 13% manipulated discrepancy led to rebalancing losses charged to Earn Pool. This is the team’s preliminary finding, not an independently completed code audit.
  primary: true
- name: Hylo original financial-impact statement
  url: https://x.com/hylo_so/status/2131576257728991546
  says: 9,863,670 hyUSD burned, preliminary four-way economic split and four unaffected collateral vaults. Distinguishes attacker proceeds from pool burn.
  primary: true
- name: Hylo original tracing statement
  url: https://x.com/hylo_so/status/2131576259733868987
  says: 36 bridge transactions and the identified Ethereum address; December 11 22:55 UTC balance includes initial capital. No human identity or final recovery is established.
  primary: true
- name: Hylo original conditional bounty announcement
  url: https://x.com/hylo_so/status/2131594786154881122
  says: 10% bounty for a 90% return within 48 hours, with legal-action intent otherwise; links on-chain communication, not proof of repayment. Public HTML read after web-reader failures.
  primary: true
- name: Bitquery original Hylo on-chain investigation
  url: https://www.bitquery.io/investigations/hylo-exploit-solana-stablecoin
  primary: true
  says: Research reports the December 12 onward movement and 36 Relay transfers; its historical price/vault/funding figures are not adopted as verified loss revisions.
- name: Solana Tracker original Hylo investigation
  url: https://www.solanatracker.io/blog/hylo-exploit
  primary: true
  says: Independent reconstruction dated December 12 with a 15:45 UTC snapshot, two onward ETH transfers, a 37-successful-transfer inventory (36 Relay plus one Mayan), helper-program hash and role-labeled address lists. Not a vendor revision or proof of human identity.
- name: Ethereum record of the 1 ETH transfer
  url: https://etherscan.io/tx/0x3a8764bc27e46ee1b09b79e07f39bc322cae541479250ccb65ac1407a82aa3a5
  primary: true
  says: Success, December 12 07:58:11 UTC, 1 ETH from the vendor-identified 0x076e…b4a3 to 0x2228…e138. Read original public HTML after web-reader failure. Confirms a transfer, not ownership, cause or loss.
- name: Ethereum record of the 1,427 ETH transfer
  url: https://etherscan.io/tx/0xb69f3799d12958112e9fdd3d70545ecde15a5fa542e7b5731e7a5b288a3d2891
  primary: true
  says: Success, December 12 08:03:23 UTC, 1,427 ETH between the same two addresses. Dollar labels and current balances are not used as incident-loss estimates.
- name: Hylo December 12 investigation update
  url: https://x.com/hylo_so/status/2131783639587340650
  primary: true
  says: Confirms onward wallet, timed ETH-to-USDS conversion, initiated sUSDS deposit, bounded original-wallet snapshot and ongoing tracing/fix work; public HTML read after web-reader failure.
- name: Hylo December 12 direct-loss scope statement
  url: https://x.com/hylo_so/status/2131825879240335670
  primary: true
  says: Direct losses confined to eHYUSD; six named markets/tokens fully collateralized in the team’s assessment. No completed reopening or compensation.
- name: Hylo December 13 market-status statement
  url: https://x.com/hylo_so/status/2132185322440315248
  primary: true
  says: Plans four sequential reopenings after internal audit and partner/auditor consultations; Pyth/LST distinction, xSOL security hold and eHYUSD holder-plan hold. No exact schedule; displayed time has no stated timezone.
- name: Accretion incident statement
  url: https://x.com/accretion_xyz/status/2131938189493375050
  primary: true
  says: Identifies ACC-I1 as the root cause and explains how its prior risk assessment changed.
- name: Hylo December 14 volume safeguards notice
  url: https://x.com/hylo_so/status/2132593751960715441
  primary: true
  says: Announces planned volume limits and external security review.
- name: Hylo xZEC reopening notice
  url: https://x.com/hylo_so/status/2132973385911062693
  primary: true
  says: Confirms xZEC minting and redemptions resumed with volume safeguards.
- name: Hylo xBTC and xHYPE reopening notice
  url: https://x.com/hylo_so/status/2133279388745572723
  primary: true
  says: Confirms two more reopenings with volume safeguards and says work on an eHYUSD holder plan continues.
updated: '2026-12-17'
---

Hylo’s December 12 preliminary disclosure confirms a **protocol exploit**, rather than an inference based solely on suspicious transfers. The team dates the attack to **December 11 at 22:16 UTC**, with eleven flash-loan transactions from one wallet in twelve seconds, and an emergency pause at **22:29 UTC**. The public-report date is distinct from the attack date.

The team attributes the flaw to inconsistent hyloSOL valuation: some operations used its live stake-pool exchange rate and others an epoch-stored rate. It says the attacker manipulated the underlying rate to create roughly a 13% gap. The protocol treated the resulting shortfall as rebalancing losses and settled them against the Earn Pool. This is the team’s preliminary explanation; the notices do not publish a completed independent code-review report or a verified fixed program version. The later market notice reports an internal audit and consultations with its auditor, not publication of an independent audit report.

**9,863,670 hyUSD was burned from the Earn Pool.** Hylo’s estimated economic allocation is **$5.19M net attacker proceeds**, **$2.68M protocol fees retained by Hylo**, **$1.61M additional underlying value for hyloSOL holders**, and **$380K in fees, execution costs and price impact**. These preliminary, rounded dollar estimates are not interchangeable with the token-unit burn, the current market value of hyUSD or the destination wallet’s total holdings. The team says cbBTC, HYPE, ZEC and ONyc collateral vaults were unaffected; that is a bounded vault claim, not a guarantee for every user’s position.

Hylo traces thirty-six bridge transactions and identifies an Ethereum destination subsequently linked to the funding wallet. Its **December 11 22:55 UTC** snapshot of roughly 4,169 ETH and 67,221 DAI includes initial capital. A transfer trail cannot establish the person controlling a wallet, and that snapshot does not establish current balances or final loss. The incident’s serious rating reflects confirmed exploitation and a material pool loss, without attributing an actor or claiming a platform-wide private-key breach.

The team later offers a **10% bounty conditional on returning 90% within 48 hours**, and otherwise says it intends to work with law enforcement and exchanges. The offer does not establish repayment, an agreed settlement or funded compensation. The December13 notice plans a partial reopening, without confirming completed activation, a published fixed program version, repayment or compensation. Preserve records and monitor original remediation and recovery announcements through established channels.


The original **December 11 22:55 UTC** balance is a historical snapshot. Bitquery and Solana Tracker subsequently report **1,428 ETH moving to 0x22280a2c4e20d3c70b934dc37f38e5359cb2e138 on December 12**. The two original Ethereum records confirm **1 ETH at 07:58:11 UTC** and **1,427 ETH at 08:03:23 UTC** from the wallet Hylo identified. These transfers extend the trail; they do not add another 1,428 ETH to the exploit loss, identify a person or establish repayment to users. Neither that old balance nor a later researcher snapshot should be presented as a live balance.

The tracing inventories differ. Hylo initially states **36 bridge transactions**, and Bitquery describes 36 Relay transfers. Solana Tracker counts **37 successful transfers: 36 Relay and one Mayan**, separately excluding a refunded attempt. Retain these as attributed counts; the researcher inventory is not a vendor correction. Its service labels and upstream funding links do not establish that an exchange, bridge or linked wallet participated in the attack.


**December12–13 team updates:** Hylo now confines direct losses to Earn Pool/eHYUSD and says xSOL, xBTC, xHYPE, xZEC, xONYC and hyUSD remain fully collateralized. It reports converting the onward 1,428 ETH into 2.08M USDS at December12 13:15 UTC and initiating an sUSDS deposit at 14:01 UTC. Neither is repayment. Its 2,741 ETH/67,221 DAI original-wallet balance is a dated publication snapshot.

After an internal audit and partner/auditor consultations, Hylo announced plans to reopen xBTC, xHYPE, xZEC and xONYC sequentially. The team says their collateral-specific Pyth feeds avoid the exploited LST discrepancy. **xSOL remains paused for engineering/security checks; eHYUSD remains paused until a holder plan is approved.**

Accretion identified its July audit finding **ACC-I1** as the root cause and said it had underestimated the risk. It was working with Hylo to review the fix. On December 14 Hylo said planned volume limits were under external review. It confirmed xZEC minting and redemptions had resumed on December 15, followed by xBTC and xHYPE on December 16, each with volume safeguards. No cited notice confirms xONYC reopening or gives a completed review result for the safeguards, a fixed program version, or a funded repayment plan. Hylo said it was still working on a plan for eHYUSD holders.
