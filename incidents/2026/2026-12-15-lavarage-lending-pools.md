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
summary: Lavarage now names attacker addresses, says open positions were unaffected and offers a 10% bounty for 90% return by December 17, 02:00 UTC; freezes, recovery and compensation remain unconfirmed. Lavarage confirms the lending portions of its SOL and USDC staking pools were drained on December 14. The protocol is paused; selling and repayment remain open. The team is investigating with SIRN and promises to make affected stakers whole, without publishing a loss total or completed compensation.
splash: Stakers exposed to the lending portions of Lavarage’s SOL and USDC pools on Solana.
wipe: Stop adding exposure; check pool and debt records. Follow the official account for operational instructions and compensation updates.
inTheWild: yes
inTheWildNote: Lavarage confirms exploitation and drained lending assets.
cves: []
fixed: []
timeline:
  - date: Dec 14, 21:12 UTC
    title: SOL and USDC lending portions are drained
    body: Lavarage dates the exploit to this time; the initial statement does not provide asset amounts, attacker addresses or the technical mechanism. Later posts name addresses without publishing a loss total.
  - date: Dec 15, 2026
    title: Project discloses pause, investigation and compensation commitment
    body: The protocol is paused, with selling and repayment still open. Lavarage says it is investigating with the Solana Incident Response Network, led by Asymmetric Research, and directly contacting affected stakers. Making them whole is a commitment, not a completed payment.
  - date: Dec 15, 2026
    title: Project traces funds and publishes a return offer
    body: Lavarage names two Solana and one Ethereum attacker addresses, reports bridging and mixer use, and is working with CEXs on freezing funds. It says open positions were unaffected and offers a 10% bounty for 90% return by December 17, 02:00 UTC. No completed freeze, recovery or compensation is established.
checklist:
  - title: Stop new exposure and identify the relevant pool positions
    hint: Use your existing Lavarage account and records on Solana to identify SOL/USDC staking positions and their lending exposure. The disclosed loss concerns the lending portions of these pools; do not infer that every Solana wallet or all assets on the network were compromised. The notice provides no complete affected-wallet list.
  - title: Use only the explicitly available operations
    hint: Lavarage says selling and repaying remain open while the protocol is paused. Check the current official instructions before using the existing interface, verify the position and transaction in your wallet, and do not infer that ordinary staking withdrawals, new borrowing or deposits are available. If an operation fails, seek official guidance rather than sending extra funds to a purported recovery address.
  - title: Preserve position and transaction evidence
    hint: Save public wallet addresses, pool and debt records, balances, transaction hashes, timestamps and any direct incident notice. A transfer or balance discrepancy alone cannot establish this exploit as its cause, the receiving address’s owner or a wallet-key leak. The later official update identifies Solana addresses Dmbku99KBVBeoHDgZtksc8Ax7JQArScrGzykPRXLgrgU and Bk3W5GEaDu8uKqNkPHnoUntRRxDirt1jbzUZVhBjprvs, and Ethereum address 0xD2D5da7720c368D08c97B78199fAE2488E492cd1 as attacker addresses. Correlate these with your records; an address match alone does not prove compromise, ownership or loss.
  - title: Verify the recovery plan before expecting a payout
    hint: Follow https://x.com/Lavaragexyz and the original disclosure, which says further updates will come only from that account. The team promises to make affected stakers whole and says it is contacting them directly, but gives no completed compensation amount, payment date, eligibility procedure, final root cause or fixed deployment. A protocol pause is not proof of a permanent repair. The follow-up says open positions were unaffected and SIRN/SEAL 911 are tracing assets; working with exchanges to freeze funds is not confirmation of a successful freeze. The 90% return/10% bounty offer expires December 17, 2026, 02:00 UTC, with a promise not to pursue legal action if met. No acceptance, return or completed payout is confirmed.
  - title: Reject requests for wallet secrets or recovery payments
    hint: Independently verify any direct contact through the official account. Never provide a recovery phrase or private key, pay a fee to unlock compensation, or sign an unexplained recovery transaction. Retain access to the original wallet and records while the investigation proceeds; the announcement does not establish a general private-key compromise. The bounty post’s return destinations are Solana HgAEcU7k76rBupadeTxFbJhrygdURFgUDdGGfPa2i22o and Ethereum 0x20f152cCE3829B9Ed148e0A78e00e2db423b40Cf. They are instructions to the exploiter, not deposit or compensation-verification addresses for users; do not send funds there to claim repayment.
sources:
  - name: Lavarage original exploit disclosure
    url: https://x.com/Lavaragexyz/status/2132709558993002959
    primary: true
    says: Original December 15 post dates the exploit to December 14, 21:12 UTC, limits drained assets to lending portions of SOL/USDC staking pools, announces pause with selling/repayment open, SIRN investigation and promise to make stakers whole. No numerical loss, cause or completed compensation.
  - name: Lavarage tracing and scope update
    url: https://x.com/Lavaragexyz/status/2132765646178131995
    primary: true
    says: Names three attacker addresses, reports Solana-to-Ethereum tracing, mixer/CEX movements, SIRN and SEAL 911 assistance, and says open positions were unaffected. No confirmed freeze or recovery.
  - name: Lavarage original bounty offer
    url: https://x.com/Lavaragexyz/status/2132766514315231406
    primary: true
    says: Offers 10% for returning 90% by December 17, 02:00 UTC, provides two return destinations and promises no legal action if met; not a confirmed return or user compensation route.
updated: 2026-12-15
---

Lavarage confirms that the **lending portions of its SOL and USDC staking pools** on Solana were exploited and drained at **21:12 UTC on December 14**. The original public statement is dated **December 15**. It identifies the affected pool functions, but supplies no loss amount, victim count, attack transaction, vulnerable version or final technical cause.

The project has paused the protocol and is investigating with the **Solana Incident Response Network (SIRN), led by Asymmetric Research**. **Selling and repayment remain open**; the notice does not announce ordinary staking withdrawals or a fully repaired deployment. Do not equate an emergency pause with completion of the investigation.

Lavarage promises to make affected stakers whole and says it is contacting them directly. That is a **compensation commitment**, not proof of funding, completed payouts or recovered stolen assets. Payment timing and the eligibility process are not given. It says further updates will be published only through its official X account.

The project-confirmed exploit supports L4. The scope is the pools’ lending assets, not all SOL/USDC wallets, a network-wide compromise or a demonstrated theft of user private keys. Preserve position and transaction records, stop increasing exposure and verify any operational or compensation instruction against the original account.

**December 15 follow-up:** Lavarage says open positions were unaffected and names three attacker addresses in its tracing update. It reports bridging from Solana to Ethereum, most funds going through Tornado Cash and some reaching exchanges; SIRN and SEAL 911 are helping with tracing and recovery. Seeking exchange freezes does not establish any completed freeze or recovered amount. These are the project’s findings, not conclusions inferred here from transfers.

Its separate offer asks the exploiter to return **90%** and retain **10%** by **December 17, 2026, 02:00 UTC**, with no legal action promised if the deadline is met; otherwise tracing and recovery efforts continue with partners, exchanges and authorities. The two return addresses are for the exploiter, not a user claim mechanism. No acceptance, return, loss total, final cause or completed compensation is confirmed.
