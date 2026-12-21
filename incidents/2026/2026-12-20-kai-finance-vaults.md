---
title: "Kai Finance pauses Sui lending after a contract exploit"
level: 4
date: 2026-12-20
tags: [Kai Finance, DeFi, lending]
ecosystems: [sui]
summary: "Kai Finance confirmed exploitation of its Sui lending contracts and paused the protocol. Reports put the estimated loss at $448,000 across five vaults. Users with positions in other vaults are also affected by the pause."
splash: "Depositors and leveraged borrowers using Kai Finance on Sui, including users whose vaults are paused as a precaution."
wipe: "Follow the official pause notice, check your position through a trusted interface, and reject unsolicited recovery requests."
inTheWild: 'yes'
inTheWildNote: "Kai Finance confirmed that an attacker exploited its lending contracts."
timeline:
  - date: Dec 20, 17:05 UTC
    title: "Kai Finance pauses its lending protocol"
    body: "The team later gives this as the time it paused the protocol in response to exploitation."
  - date: Dec 20, 18:06 UTC
    title: "Kai Finance discloses the attack"
    body: "The operator says the pause prevents further use of the exploit while it remains in place."
checklist:
  - title: "Check your vault and position"
    hint: "Use your saved Kai Finance entry point and official updates. Record the vault, wallet, position and transaction IDs. Treat dashboard balances and yields for affected vaults as provisional."
  - title: "Check which lending functions remain available"
    hint: "The guidance reported from Kai permits collateral top-ups and debt repayments. Deposits, withdrawals, liquidation and LP position management are paused, and interest accrues. Verify the latest official instructions before signing a repayment or collateral transaction. Kai's reported guidance says the incident itself does not require users to move funds or revoke approvals."
  - title: "Verify recovery instructions independently"
    hint: "Check Kai Finance's official account directly. Do not sign a transaction, reveal a seed phrase or send a fee in response to an unsolicited recovery message."
sources:
  - name: "Kai Finance original pause announcement (public copy)"
    url: https://api.fxtwitter.com/kai_finance_sui/status/2134712168671330406
    says: "Confirms exploitation in the lending contracts and dates the pause."
    primary: true
  - name: "Bitcoin.com News reporting on the affected vaults"
    url: https://news.bitcoin.com/security/kai-finance-halts-operations-after-448-000-exploit-hits-five-sui-vaults/
    says: "Reports the estimated loss and the affected vaults, and reproduces the operator's guidance on paused and available operations."
---

Kai Finance [confirmed exploitation on December 20](https://x.com/kai_finance_sui/status/2134712168671330406) and paused the protocol on Sui. Reports identify five vaults with losses: **USDC, USDSUI, SUI, DEEP and wBTC**. The **$448,000** estimate remains provisional. The wider pause also affects users whose vaults were outside that reported scope.

The entry conditions, final loss and recovery amounts remain unverified. Kai Finance has yet to establish a reopening date in the notices reviewed. The operator's confirmation that its lending contracts were exploited supports L4.
