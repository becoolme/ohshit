---
title: "DexFi confirms vault losses and replaces suspect signing accounts"
level: 4
date: 2026-12-20
updated: '2026-12-22'
tags: [DexFi, DeFi, liquidity vaults]
ecosystems: [base, arbitrum, robinhood-chain]
summary: "DexFi says unauthorized use of two administrative signing accounts led to withdrawals across eight networks. Most of the approximately $1.62 million previously locked in affected infrastructure was impacted. Final losses are still being reconciled. Pause new deposits and vault approvals."
splash: "Affected DexFi vault and pool users, including on Base, Arbitrum and Robinhood Chain, and integrations that rely on DexFi Bonds."
wipe: "Avoid new deposits and vault approvals. Save transaction and position records, and follow instructions for your specific vault and network."
inTheWild: 'yes'
inTheWildNote: "DexFi confirms an exploit of its vault contracts caused losses."
timeline:
  - date: Dec 20, 21:12 UTC
    title: "Blockaid reports affected vaults on three chains"
    body: "The firm estimates $1.2 million or more in user liquidity positions withdrawn and says activity is ongoing at the time of the alert."
  - date: Dec 20, 23:30 UTC
    title: "DexFi confirms losses and gives a Bond Fund status update"
    body: "DexFi says its Bond Fund’s position on Aave remains intact. It plans to work with authorities on recovery and publish a postmortem."
  - date: Dec 21, 01:46 UTC
    title: "DexFi reports signer replacements and warns against new approvals"
    body: "The team reports signer replacements on five networks and precautionary pauses where possible for other protocols relying on DexFi Bonds."
  - date: Dec 21, 19:28 UTC
    title: "DexFi publishes its postmortem"
    body: "The operator reports withdrawals across eight networks, documents its latest asset tracking and says it intends to restore access to the unaffected Bond Fund position after a security review."
checklist:
  - title: "Stop new deposits and vault approvals"
    hint: "Pause deposit or approval automations for DexFi vaults. If your app integrates with DexFi Bonds, confirm the status of your exact product and network through the official channel before resuming."
  - title: "Keep records and reconcile positions by network"
    hint: "Save your wallet and vault addresses, position balances, timestamps and transaction IDs. Compare the vault’s records with chain history before reporting a discrepancy. Blockaid’s follow-up lists Base addresses 0xfa959BbbF772fD5cbe56d840e68ab64820ea1d9F, 0x9Bd3fd4Ec268854a4Bbc15845c804e7dCACd7A01 and 0x4C14FE74CF97dce6d5E3b0A3508588C60D1A98BC, affected Base contract 0x991872559f227337e300382077f0045ae9e50da2, affected Arbitrum contract 0x34cc57c7f1ce05e4be4b3e3f24b6c128f007089a and Base transaction 0x471688e5fd9eba8fce53f3d012dc05d6213e5a7af0403ff6bb0a0fdc83d84487. A match alone cannot establish your exposure, an address owner or a loss."
  - title: "Verify recovery messages independently"
    hint: "Open the official DexFi account or site yourself. Reject requests to pay a recovery fee, reveal a seed phrase or sign a transaction to verify a claim. The operator has yet to give a recovery timetable or claim instructions. Bond Fund holders should wait for an official notice before trying to withdraw."
sources:
  - name: "Blockaid original alert and follow-up (public copy)"
    url: https://www.nitter.cf/blockaid_/status/2134758938729906301
    says: "Reports the vault activity on three chains and gives an early estimate of liquidity positions withdrawn. The follow-up lists identifiers for investigation."
    primary: true
  - name: "DexFi original confirmation (public copy)"
    url: https://www.nitter.cf/DexFinance/status/2134793586218832048
    says: "Confirms contract exploitation and loss, describes the specific unaffected Aave position and promises a postmortem."
    primary: true
  - name: "DexFi original community update (public copy)"
    url: https://www.nitter.cf/DexFinance/status/2134827697931170016
    says: "Distinguishes three networks with traced transfers from five with signer replacements and gives deposit, approval and fraud-prevention guidance."
    primary: true
  - name: "DexFi original postmortem (public copy)"
    url: https://teapaw.org/DexFinance/status/2135095059121074268
    says: "Reports the eight-network scope, unreconciled losses, containment and recovery efforts, and the unaffected Base Aave position."
    primary: true
---

DexFi confirmed that exploitation of its vault contracts on December 20 caused financial losses. Blockaid reported unauthorized changes to the code used by vaults on **Base, Arbitrum and Robinhood Chain** and observed withdrawals of users’ Uniswap V3 and Aerodrome liquidity-provider positions. Blockaid estimated **approximately $1.2 million or more** in positions withdrawn as of its first alert. The protocol has yet to publish a reconciled loss total, a victim count or any recovery amount. Confirmed exploitation and losses across multiple networks warrant L4.

DexFi initially traced transfers on those three chains to a common address and replaced two suspect signing accounts on **Ethereum, Avalanche, Base, Arbitrum and Robinhood Chain**. In its December 21 postmortem, DexFi confirmed unauthorized use of two administrative signing accounts and reported withdrawals from vaults, liquidity pools and other protocol infrastructure across **eight networks**. The postmortem did not name all eight. Signer replacement alone does not establish vault losses on Ethereum or Avalanche. The access method is still under investigation.

DexFi says the affected infrastructure held **approximately $1.62 million** before the incident and that most of that value was affected. This figure measures pre-incident deposits and other assets locked in the infrastructure. DexFi says it identified **approximately 856.97 ETH across ten wallets**, with additional assets on other networks. The operator is still reconciling losses.

The team says it paused other protocols that rely on DexFi Bonds where possible. DexFi offered a 10% bounty conditional on return of 90% of the stolen assets within 72 hours of its on-chain message. The postmortem reports no recovery and says reports to the FBI’s Internet Crime Complaint Center (IC3) and other authorities are being prepared.

DexFi reports that the Bond Fund’s separate **Aave position on Base**, worth about **$916,000 net** when it published the postmortem, remains intact. It intends to restore access without withdrawal penalties after its security review and has given no reopening date. Check official notices for your exact vault and network before resuming activity.

The original posts are on X from Blockaid’s [alert](https://x.com/blockaid_/status/2134758938729906301) and [identifier follow-up](https://x.com/blockaid_/status/2134758995306938637), and DexFi’s [initial confirmation](https://x.com/DexFinance/status/2134793586218832048), [preliminary update](https://x.com/DexFinance/status/2134827697931170016) and [postmortem](https://x.com/DexFinance/status/2135095059121074268). The source list links to the public copies used in verification.
