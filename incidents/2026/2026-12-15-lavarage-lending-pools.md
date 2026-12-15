---
title: Lavarage confirms SOL and USDC pool exploit; protocol paused while selling and repayment remain open
level: 4
date: 2026-12-15
tags:
  - Lavarage
  - Solana
  - DeFi
ecosystems:
  - solana
summary: Lavarage confirms the lending portions of its SOL and USDC staking pools were drained on December 14. The protocol is paused; selling and repayment remain open. The team is investigating with SIRN and promises to make affected stakers whole, without publishing a loss total or completed compensation.
splash: Stakers exposed to the lending portions of Lavarage’s SOL and USDC pools on Solana.
wipe: Stop adding exposure; check pool and debt records. Follow the official account for operational instructions and compensation updates.
inTheWild: yes
inTheWildNote: Lavarage confirms exploitation and drained lending assets.
cves: []
fixed: []
timeline:
  - date: Dec 14, 21:12 UTC
    title: SOL and USDC lending portions are drained
    body: Lavarage dates the exploit to this time; the statement does not provide the asset amounts, attacker addresses or technical mechanism.
  - date: Dec 15, 2026
    title: Project discloses pause, investigation and compensation commitment
    body: The protocol is paused, with selling and repayment still open. Lavarage says it is investigating with the Solana Incident Response Network, led by Asymmetric Research, and directly contacting affected stakers. Making them whole is a commitment, not a completed payment.
checklist:
  - title: Stop new exposure and identify the relevant pool positions
    hint: Use your existing Lavarage account and records on Solana to identify SOL/USDC staking positions and their lending exposure. The disclosed loss concerns the lending portions of these pools; do not infer that every Solana wallet or all assets on the network were compromised. The notice provides no complete affected-wallet list.
  - title: Use only the explicitly available operations
    hint: Lavarage says selling and repaying remain open while the protocol is paused. Check the current official instructions before using the existing interface, verify the position and transaction in your wallet, and do not infer that ordinary staking withdrawals, new borrowing or deposits are available. If an operation fails, seek official guidance rather than sending extra funds to a purported recovery address.
  - title: Preserve position and transaction evidence
    hint: Save public wallet addresses, pool and debt records, balances, transaction hashes, timestamps and any direct incident notice. A transfer or balance discrepancy alone cannot establish this exploit as its cause, the receiving address’s owner or a wallet-key leak. No attacker address or transaction indicator is supplied in the cited announcement.
  - title: Verify the recovery plan before expecting a payout
    hint: Follow https://x.com/Lavaragexyz and the original disclosure, which says further updates will come only from that account. The team promises to make affected stakers whole and says it is contacting them directly, but gives no completed compensation amount, payment date, eligibility procedure, final root cause or fixed deployment. A protocol pause is not proof of a permanent repair.
  - title: Reject requests for wallet secrets or recovery payments
    hint: Independently verify any direct contact through the official account. Never provide a recovery phrase or private key, pay a fee to unlock compensation, or sign an unexplained recovery transaction. Retain access to the original wallet and records while the investigation proceeds; the announcement does not establish a general private-key compromise.
sources:
  - name: Lavarage original exploit disclosure
    url: https://x.com/Lavaragexyz/status/2132709558993002959
    primary: true
    says: Original December 15 post dates the exploit to December 14, 21:12 UTC, limits drained assets to lending portions of SOL/USDC staking pools, announces pause with selling/repayment open, SIRN investigation and promise to make stakers whole. No numerical loss, cause or completed compensation.
---

Lavarage confirms that the **lending portions of its SOL and USDC staking pools** on Solana were exploited and drained at **21:12 UTC on December 14**. The original public statement is dated **December 15**. It identifies the affected pool functions, but supplies no loss amount, victim count, attack transaction, vulnerable version or final technical cause.

The project has paused the protocol and is investigating with the **Solana Incident Response Network (SIRN), led by Asymmetric Research**. **Selling and repayment remain open**; the notice does not announce ordinary staking withdrawals or a fully repaired deployment. Do not equate an emergency pause with completion of the investigation.

Lavarage promises to make affected stakers whole and says it is contacting them directly. That is a **compensation commitment**, not proof of funding, completed payouts or recovered stolen assets. Payment timing and the eligibility process are not given. It says further updates will be published only through its official X account.

The project-confirmed exploit supports L4. The scope is the pools’ lending assets, not all SOL/USDC wallets, a network-wide compromise or a demonstrated theft of user private keys. Preserve position and transaction records, stop increasing exposure and verify any operational or compensation instruction against the original account.
