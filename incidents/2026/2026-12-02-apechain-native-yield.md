---
title: ApeChain native-yield exploit inflates APE balances and forces a chain pause
level: 4
date: '2026-12-02'
updated: '2026-12-08'
tags: [ApeChain, ApeCoin, crypto, runtime]
summary: "ApeChain’s rollback bug inflated 1 APE to ~268M: 138M bridged out, ~130.4M frozen. Ethereum APE transfers/liquidity resumed; ApeChain routes remain blocked. Figge reports a 750k DAI bounty contract deployed and 138M APE standing by in Yuga’s multisig. Mainnet restart is targeted for Dec 8 Pacific time; validation and funding execution remain pending."
splash: ApeChain native-yield accounting and APE bridge/staking liquidity; the balance-inflation path requires no victim signature.
wipe: Await official sequencer and bridge reopening; verify APE transfers with the destination service and preserve affected transaction records.
inTheWild: 'yes'
inTheWildNote: ApeCoin confirms the exploit and pause; Blockaid and Yuga describe actual extraction.
oneLiner: A yield-delegation and contract-destruction accounting bug duplicated the attacker's balance, which was then bridged into real APE on Ethereum.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026
  title: Blockaid reports active balance inflation and bridge extraction
  body: The researcher reports a CREATE2/SELFDESTRUCT loop growing 1 native APE to about 268 million, with 138 million bridged through the official LayerZero OFT to release APE from ApeCoin Staking on Ethereum, valued by Blockaid at about $9.87 million.
- date: Dec 2, 2026
  title: ApeCoin confirms a chain pause; Yuga explains the native-yield flaw
  body: Blockchain lead 0xQuit describes yield delegation followed by contract destruction, 28 balance-doubling rounds in one transaction, about 130 million APE frozen on ApeChain, patch work with Caldera, and a 10% bounty offer. A full postmortem is promised.
- date: Dec 2, 2026
  title: Yuga reports containment and plans treasury backing
  body: CEO figge says the sequencer stopped, liquidity was pulled, Binance deposits stopped, LiFi and Chainlink CCIP bridges shut, and LayerZero DVN was rate-limited. The approximately 130 million frozen APE will be removed and another 138 million backed from Yuga's treasury. These are announced plans, not verified completed recovery.
- date: Dec 3, 2026
  title: Project publishes postmortem and debt-journal fix
  body: ApeCoin reproduced the exploit and says yield-delegate self-destruction cleared debt without journaling it; a deliberate revert restored the fixed balance but not debt. It reports 138M APE drained from the Ethereum adapter and about 130.4M synthetic APE left on ApeChain for governance removal. Treasury replenishment remains planned.
- date: Dec 4, 2026, 20:12 UTC
  title: Liquidity and selected exchange services resume; ApeChain routes stay blocked
  body: Figge reports DEX liquidity restored, deposits and withdrawals reopened on Binance, Coinbase and OKX, and market-maker liquidity restored for re-enabled exchanges. Relay/LiFi routes between other chains resume, but ApeChain ingress/egress remains blocked. Sequencer restart, bridge reopening, balance removal and a 130M APE bridge deposit remain on the to-do list. A 750,000 DAI bounty escrow is proposed, not confirmed funded or accepted.
- date: Dec 5, 2026
  title: ApeCoin reports patch deployment on Blue testnet
  body: The project says Blue is back online and initial patched-code testing succeeded. Further security testing and validation continue in preparation for mainnet restoration; no mainnet reopening or fixed release version is announced.
- date: Dec 8, 2026, 01:00 UTC
  title: Figge reports a deployed bounty contract and treasury funds on standby
  body: The update is explicitly dated December 7 at 17:00 Pacific time. Figge says a contract with 750,000 DAI has been deployed and 138M APE is standing by in Yuga's multisig. Patched code still awaits deployment to remove the attacker's balance; additional external validation is being arranged. Neither a contract address nor a completed transfer of the backing to the bridge is supplied.
- date: Dec 8, 2026 (scheduled, Pacific time)
  title: Team targets ApeChain restart, followed by Otherside
  body: Figge aims to restart the following day relative to the December 7 Pacific-time update, with Otherside shortly afterward. This is a target, not a confirmed restart time, bridge reopening or completed recovery.
checklist:
- title: Verify chain, bridge and exchange restrictions before transferring APE
  hint: Follow @apecoin and the destination service's own notices. Figge’s December 4 update reports Binance, Coinbase and OKX deposits/withdrawals and cross-chain DEX liquidity restored, with Relay/LiFi routes between other chains re-enabled; moving into or out of ApeChain is still deliberately blocked. Confirm your exact network with the receiving service before transferring. An online RPC or restored exchange route does not establish ApeChain sequencer/bridge reopening; avoid unofficial alternatives.
- title: Reconcile affected transfers and liquidity positions
  hint: Preserve network, transaction hash, destination, amount and position records, then check the receiving service's official support instructions. Distinguish synthetic ApeChain balances, APE released on Ethereum, frozen APE and any later treasury contribution; the announcement supplies no completed user reimbursement or claim process.
- title: Review all published attacker and transaction references in context
  hint: 'Blockaid lists attacker 0x484651ffacf3f43fc4861b4190b880a4e15f3db7, Ethereum drain transaction 0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6 and victim adapter 0x5182fede730b31a9cf7f49c5781214b4a99f2370. ApeCoin’s postmortem adds attacker addresses 0x6a3b551196998e97A83c7e318F723Ed2Be546fCD, 0x11206becccff37c6a36a995d21708f6af0bc7529 and 0x234a0b88c6f8b703fefe5feae837e24df40d3f06, plus ApeChain exploit transaction 0xee4ab556e8073393ee779d7381fed7528e520bf47f3e4145d56f643ac6cde949. Compare all references with your own transaction and integration logs. A match alone does not prove wallet compromise or establish your loss.'
- title: Wait for the technical fix and a confirmed recovery accounting
  hint: 0xQuit says the issue is in the chain's native-yield code, not the token or bridge contracts. Blue testnet testing succeeded; figge's later update targets a December 8 Pacific-time mainnet restart, with more external validation being arranged. Read the postmortem and explicit sequencer/bridge reopening notices before restoring integrations; a target date is not completed recovery. No fixed software version is named. Figge now reports a contract with 750,000 DAI deployed and 138M APE on standby in Yuga's multisig, without an address or completed bridge-funding transfer. Neither proves returned proceeds or user reimbursement. The repair records the debt change before clearing it and restores it on revert; operators of similar yield code should audit other state writes missing from the rollback journal. The bounty is not a user refund process. Reject recovery requests for wallet secrets.
sources:
- name: ApeCoin original chain-pause announcement
  url: https://x.com/apecoin/status/2128238314461577236
  primary: true
  says: The project acknowledges the exploit and says it paused ApeChain; no reopening or patch version is announced.
- name: Blockaid original exploit analysis
  url: https://x.com/blockaid_/status/2128199662834499933
  primary: true
  says: Reports 1 APE inflated to approximately 268 million and 138 million bridged through the official OFT to release Ethereum staking APE, valued at about $9.87 million. This valuation is the researcher's estimate, not a final compensation total.
- name: Blockaid published transaction and address references
  url: https://x.com/blockaid_/status/2128199800453816333
  primary: true
  says: Publishes the exploiter address, example transaction and victim adapter; the three full Etherscan targets are preserved in the hunting checklist.
- name: Yuga blockchain lead 0xQuit technical response
  url: https://x.com/0xQuit/status/2128222775961944275
  primary: true
  says: Explains native-yield delegation and balance duplication, 28 rounds, 138 million APE bridged, about 130 million frozen, Caldera patch coordination and a 10% bounty offer; distinguishes the chain bug from token or bridge contract bugs.
- name: Yuga CEO figge containment and treasury update
  url: https://x.com/mfigge/status/2128275785756901426
  primary: true
  says: Reports sequencer, liquidity and bridge containment and treasury-backing plans. An opening approximation says about 130 million bridged, but the later detailed accounting distinguishes 130 million frozen from 138 million to be treasury-backed, consistent with 0xQuit and Blockaid's 138 million bridge figure. Execution of the plans is not confirmed.
- name: ApeChain public RPC status monitor
  url: https://apechain.betteruptime.com/
  primary: true
  says: December 3 page shows the Rollup RPC Healthcheck online. It gives no exploit incident report or explicit confirmation of sequencer or bridge reopening.
- name: ApeCoin original Blue testnet patch update
  url: https://x.com/i/status/2129333058147119208
  primary: true
  says: December 5 post confirms Blue testnet patch deployment, Blue online and successful initial testing; further security validation precedes mainnet restoration. The displayed time has no timezone, so only the date is used.
- name: ApeCoin original incident postmortem
  url: https://x.com/apecoin/status/2128610021529325674
  primary: true
  says: December 3 project report reproduces the debt-journal rollback flaw, gives the repair, affected/excluded deployments, 138M extracted and about 130.4M left on ApeChain, planned treasury replenishment, four attacker addresses and two key transactions. Its original bounty requested proceeds by December 4 18:00 UTC for 10% in USDC; this is not accepted settlement.
- name: Public full copy of ApeCoin's postmortem
  url: https://teapawt.org/apecoin/article/2128610021529325674
  primary: false
  says: Full readable copy reached from the project's original post; same evidentiary origin, not independent corroboration. Internal timeline clock times have no stated timezone, so they are not used as UTC times here.
- name: Figge December 4 recovery and bounty update
  url: https://x.com/mfigge/status/2128945507552874880
  primary: true
  says: The post explicitly says 12:12p PT, converted to 20:12 UTC. Reports selected liquidity/exchange recovery and continued blocking of ApeChain routes; lists remaining restart tasks, a planned 130M bridge deposit and proposed 750,000 DAI escrow bounty, with no completion or acceptance confirmation.
- name: Public full copy of figge's December 4 update
  url: https://teapawt.org/mfigge/status/2128945507552874880
  primary: false
  says: Full project-lead statement read alongside its official embed; same origin, not another independent source.
- name: Figge December 7 Pacific-time recovery update
  url: https://x.com/mfigge/status/2130105141521236191
  primary: true
  says: Official embed identifies the December 7 17:00 PT update, corresponding to December 8 01:00 UTC. Reports a deployed 750,000 DAI bounty contract, 138M APE on standby, patch work and a next-day restart target; does not confirm mainnet restoration, returned proceeds or completed bridge replenishment.
- name: Public full copy of figge's latest recovery update
  url: https://teapawt.org/mfigge/status/2130105141521236191
  primary: false
  says: Full statement read alongside the official truncated embed. Same project-lead origin, not independent verification of the contract funding, treasury balance or security review. No contract address or specific fixed software release is provided.

---

ApeCoin confirmed an exploit affecting ApeChain and paused the chain on December 2. Blockaid observed an attacker inflate a native APE balance from 1 to roughly 268 million, then bridge 138 million through the official LayerZero OFT to release real APE from ApeCoin Staking on Ethereum. Blockaid valued that released amount at approximately $9.87 million; that estimate is not a reconciled final loss or reimbursement figure.

Yuga's blockchain lead 0xQuit attributes the failure to ApeChain's native-yield accounting. An account could delegate yield to a contract and destroy it in the same transaction. Instead of the expected rollback, the bug retained a duplicate balance; 28 rounds doubled 1 APE to about 268 million within one transaction. This is described as a chain-level bug, not a flaw in the token or bridge contracts. A victim does not have to approve a phishing transaction for this balance-inflation path. The December 2 posts do not identify a vulnerable software range, CVE or released patch; they describe ongoing patch work with Caldera and response help from SEAL911 and exchanges, and promise a full postmortem.

The figures describe different buckets. Figge reports approximately 1.26 billion APE in circulation, including 268 million without backing; this is the team's rounded supply accounting, not a separately verified loss. About 130 million inflated APE were frozen on ApeChain; 138 million were bridged out. Yuga CEO figge's update initially approximates the bridged amount as 130 million, but its detailed accounting identifies 130 million frozen and another 138 million to be backed from Yuga's treasury. Blockaid and 0xQuit both give 138 million for the bridge extraction. Do not add the approximately 268 million inflated balance to the bridged amount as another theft, or treat frozen tokens as recovered Ethereum proceeds.

Figge reports stopping the sequencer, pulling centralized-exchange liquidity through market makers, stopping Binance deposits, pulling decentralized-exchange liquidity on Ethereum mainnet, BNB, Solana, Arbitrum and HyperEVM, notifying screening platforms and industry groups, shutting LiFi and Chainlink CCIP bridges, rate-limiting LayerZero DVN and messaging the attacker with a settlement offer. Figge also says the attacker had sold all available APE and that exchanges were asked to preserve records and freeze related withdrawals. Those are the team's statements, not independent confirmation of every exchange freeze or recovery. They do not establish compromises of those bridge providers or exchanges.

Yuga plans to remove the frozen 130 million APE and provide treasury backing for the other 138 million. 0xQuit separately offered 10% of stolen value for return of APE or sale proceeds. Neither statement confirms settlement, completed treasury funding or user reimbursement. Figge says the sequencer will remain disabled until the issues are resolved and that Otherside's launch will be rescheduled, without a replacement date. The December 3 status page only reports RPC health; an online endpoint is insufficient evidence that these security restrictions ended.

On December 5, ApeCoin reported that a patch for the native-yield vulnerability had been deployed on Blue testnet, which was back online, and that initial testing succeeded. Further security testing and validation were still underway ahead of mainnet restoration. This is testnet progress, not confirmation of mainnet sequencer/bridge reopening, a final audit, completed treasury backing or returned proceeds.

ApeCoin published its postmortem on December 3. It says the team reproduced the exploit against earlier chain state and SEAL911 independently identified the same code blocks. Yield delegation tracks a fixed balance offset by debt. Self-destruction cleared that debt without recording the change in the rollback journal; deliberately reverting the call restored the fixed amount while leaving debt at zero, creating spendable APE. The described fix journals the debt change before clearing it and restores it on revert; the team is also auditing other yield-code writes for missing journal entries. The project dates the bug to at least April 2026, possibly the October 2024 launch, without a complete affected-release matrix. LayerZero verified a valid bridge message as designed; the Ethereum APE token and other APE deployments are excluded from this particular bug by the project, not given a general security guarantee.

The postmortem refines the retained synthetic balance to about **130.4 million APE**, distinct from the **138 million** released by the Ethereum adapter, and reports sale proceeds consolidated as **4,431.84 ETH**. These are project accounting categories, not amounts to add together as separate losses. Full treasury replenishment and governance removal were still promises. The original bounty requested return by **December 4 at 18:00 UTC**, for 10% of returned value in USDC; no acceptance is reported.

At **20:12 UTC on December 4** (12:12 Pacific time stated in the post), figge reported restored DEX liquidity, reopened Binance/Coinbase/OKX deposits and withdrawals, and restored market-maker liquidity for exchanges that had re-enabled transfers. Relay and LiFi routes between other chains were re-enabled, while ApeChain entry/exit stayed blocked. Removing attacker balances, securing the chain, restarting the sequencer, reopening its bridges and depositing **130 million APE** into the bridge remained to do. That planned deposit is not confirmation of the earlier 138 million replenishment promise being fulfilled; no reconciliation of those two funding figures is supplied.

Figge also warned about onchain impersonation and proposed publishing a **750,000 DAI** escrow bounty for return of the stolen ETH, conditional on the attacker returning funds before law-enforcement capture. This is a later proposal than the postmortem’s USDC offer, not evidence of a funded escrow, acceptance, returned proceeds or a user refund application. Follow official announcements; do not interact with purported recovery or refund agents.

At **01:00 UTC on December 8** (**December 7 at 17:00 Pacific time**, stated in the post), figge reported that a contract with **750,000 DAI** had been deployed and **138 million APE** was standing by in Yuga's multisig. This advances the earlier bounty proposal, but the update supplies no contract address, independently verified funding or completed transfer of the backing into the bridge. It does not reconcile the earlier proposed 130M deposit with the 138M backing figure, confirm bounty acceptance or announce returned proceeds or user compensation.

Figge says the code has been patched and the attacker's balance will be removed once deployed, while more external validation is being arranged. The stated aim is to restart ApeChain on **December 8 Pacific time**, followed shortly by Otherside. These are prospective steps; the post does not confirm mainnet deployment, sequencer/bridge reopening or a final audit, and names no fixed software release. The update also attributes extensive code scanning to AI models; that claim does not establish independent assurance that all vulnerabilities have been removed.
