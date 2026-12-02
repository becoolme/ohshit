---
title: CTC Chain runtime exploit enables contract takeover and unbacked USD1 minting
level: 4
date: '2026-12-02'
tags:
- CTC Chain
- crypto
- runtime
- access control
summary: CTC Chain says one runtime weakness enabled two contract takeovers. It recovered 17.73 million CTC from the first attack; the second minted 1 billion unbacked USD1 and extracted about $33,000 from PenguinSwap. A network upgrade closed the flaw, but bridges and USD1 activity remain restricted.
splash: CTC Chain launchpad and USD1 contracts; USD1 holders and users of its paused Wormhole/Transporter bridges.
wipe: Wait for official bridge and USD1 guidance; the runtime fix is live and validators need no node software upgrade.
inTheWild: 'yes'
inTheWildNote: CTC Chain confirms both attacks, the runtime fix and its current loss estimate.
oneLiner: A weakness in upstream software as configured in the chain runtime let one attacker take owner rights over two contracts.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026, 00:23 UTC
  title: Attacker wallet receives funding
  body: The project says about 506 CTC arrived from Ethereum through a bridge.
- date: Dec 2, 2026, 00:59 UTC
  title: Two attack contracts deployed
  body: The official timeline associates them with the first attack.
- date: Dec 2, 2026, 01:19 UTC
  title: Launchpad auction contract taken over
  body: The attacker replaces its code and withdraws 17,733,828.63 CTC. The project later reports recovering this full amount through a chain-level action.
- date: Dec 2, 2026, 01:26–01:27 UTC
  title: CTC moved to a second address
  body: The project records three transfers; these are movements of the first theft, not an additional loss.
- date: Dec 2, 2026, 06:11 UTC
  title: USD1 contract taken over in a second attack
  body: The same attacker mints 1 billion unbacked USD1, swaps through PenguinSwap USD1/WCTC and WCTC/USDT.C pools, and bridges about $33,000 of USDT.C to Ethereum.
- date: Dec 2, 2026, 06:39:15 UTC
  title: Runtime upgrade closes the vulnerability
  body: CTC Chain says the attack method no longer works. Validators did not need new node software.
- date: Dec 2, 2026
  title: Project discloses recovery, restrictions and pending follow-up
  body: Recovered launchpad CTC is held in a project-controlled wallet. Wormhole and Transporter are paused; USD1 bridging and pairs remain restricted pending the issuer’s decision. A technical postmortem and future status updates are promised without a date.
checklist:
- title: Do not trade or accept USD1 on CTC Chain while resolution is pending
  hint: The project asks holders to wait for the USD1 issuer’s decision and not buy, sell or accept USD1 on this chain meanwhile. USD1 bridging is paused and its pairs are unsupported. Do not infer that the unbacked tokens are redeemable or that a $1 billion reserve loss occurred.
- title: Wait for official bridge reopening
  hint: Wormhole and Transporter routes on CTC Chain are paused. Follow @CTC_Chain and its official Discord for reopening notices; do not retry transfers through unofficial routes or treat the runtime fix as proof that bridges reopened.
- title: Follow the role-specific guidance rather than installing an unannounced patch
  hint: 'CTC Chain says CTC holders, validators and nominators need no action: ordinary-wallet, staked and exchange CTC were unaffected, and launchpad funds were recovered. Its runtime upgrade requires no node software update, and teams with fund-holding contracts on the chain need no contract changes after it.'
- title: Track the withheld upstream details and recovery separately
  hint: Teams using related upstream software should seek their own maintainers’ guidance and the promised technical postmortem. CTC Chain has not named the components, versions, other networks or mechanism publicly. Its recovered 17.73 million CTC is separate from roughly $33,000 of USDT.C still being traced; no refund completion or recovery of that second amount is announced.
- title: Reject refund and wallet-recovery impersonation
  hint: The official disclosure says there is no refund site or claim form and the project will not ask for private keys or seed phrases. Use the verified @CTC_Chain account and its linked Discord at discord.gg/ctc-chain; never give a purported support agent wallet secrets.
sources:
- name: 'CTC Chain: December 2 security incident disclosure'
  url: https://x.com/CTC_Chain/status/2128145807496872391
  primary: true
  says: 'Full founder-signed disclosure read from the public original post: two attacks and UTC timeline, upstream-runtime scope, recovered CTC versus estimated remaining pool loss, deployed runtime fix, bridge/USD1 restrictions and role-specific guidance. Recovery and impact are the project’s account; a full technical postmortem is still pending.'
---

CTC Chain disclosed two successful attacks on December 2. The project says a weakness in upstream open-source components, as configured in its runtime, allowed the attacker to gain owner rights over the launchpad auction and USD1 contracts. It says the weakness was not in those contracts’ own code. The components, affected versions and precise mechanism are withheld while upstream maintainers and other potentially affected projects respond; no named package or cross-chain root cause should be inferred.

The amounts represent different outcomes. The first attack removed 17,733,828.63 CTC, which the project says it recovered in full through a chain-level action and now holds in its own wallet. The second minted 1 billion unbacked USD1 on CTC Chain and extracted approximately $33,000 of USDT.C from PenguinSwap before bridging that asset to Ethereum. The latter is the project’s loss estimate so far and remains under investigation; neither the nominal minted quantity nor the recovered CTC should be added to it as a confirmed dollar loss.

The team says a runtime upgrade at 06:39:15 UTC closed the attack path without requiring validators to install new node software. This is a network-side fix, not an announced application patch or a requirement to migrate a wallet. CTC in ordinary wallets, staking and exchanges was not affected, according to the disclosure. The launchpad auction is also reported unaffected after recovery. Active exploitation of contract ownership at runtime warrants L4 despite the small remaining loss estimate.

Containment is not full recovery. Wormhole and Transporter remain paused on CTC Chain, and USD1 bridging is blocked. The project says unbacked USD1 cannot leave the chain and its trading pairs have no liquidity, but the issuer controls the USD1 contract and still has to decide how to resolve the tokens. The disclosure does not establish a compromise of Wormhole or Transporter themselves, or effects on USD1 on other networks. There is no published bridge-reopening date, completed reimbursement or final technical postmortem.
