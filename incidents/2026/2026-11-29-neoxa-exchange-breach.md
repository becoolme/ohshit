---
title: Neoxa Exchange confirms breach and urges withdrawals; old deposit addresses unsafe
level: 4
date: 2026-11-29
updated: 2026-12-01
tags: [NeoxEX, exchange, crypto, breach]
ecosystems: [crypto]
summary: Neoxa Exchange confirms a breach, closes deposits and asks everyone to queue withdrawals. It says funds appear safe, but warns that old deposit addresses must be treated as compromised. Immature CBM may also be at risk. Withdrawals can be delayed; losses, root cause and completed recovery remain unverified.
splash: Users holding funds at neoxa.exchange, including miners paying into exchange deposit addresses
wipe: Stop deposits and trading, replace exchange payout addresses and queue withdrawals through the established official site.
inTheWild: 'yes'
inTheWildNote: The exchange confirms a breach and says to treat old deposit addresses as compromised.
cves: []
fixed: []
timeline:
  - date: Nov 29, 2026
    title: Exchange confirms a breach and requests queued withdrawals
    body: The official account says funds appear safe based on its current assessment. It plans to move funds from cold to hot wallets as withdrawal requests arrive and warns withdrawals will not be instant. Its reply says XBT mined directly to the exchange might be at risk.
  - date: Nov 29, 2026
    title: Exchange repeats its withdrawal request and warns against old deposit addresses
    body: Later official posts urge XBT withdrawals and ask users to stop trading and depositing to old addresses, which it says to treat as compromised. The website separately states deposits are closed. These are response instructions, not proof every withdrawal has been completed.
  - date: Nov 29, 2026
    title: Official reply warns about immature CBM and potentially compromised keys
    body: Responding to a question about CBM still maturing, the exchange says those keys might be compromised and it will try to move the coins when they mature. It does not guarantee it can move them before an attacker; this is a risk warning, not confirmed CBM theft or completed recovery.
checklist:
  - title: Stop new deposits and replace automated payout destinations
    hint: Remove saved neoxa.exchange deposit addresses from mining-pool payouts and other scheduled transfers; choose a receiving wallet you control on the correct network. The exchange says to treat old addresses as compromised and specifically flags XBT mined to it as potentially at risk. Do not send a test deposit or continue trading while waiting for a withdrawal.
  - title: Queue withdrawals through the official site you already used
    hint: Open your established neoxa.exchange bookmark independently and follow the exchange's withdrawal instruction. Check the asset, network and full receiving address before submitting. The exchange says it must transfer cold-storage funds to service requests, so a queued request is not confirmation of an on-chain payment. Do not use unsolicited recovery links, disclose a seed phrase/private key or pay a stranger an unlock fee.
  - title: Preserve records and verify completion independently
    hint: Save account balances, withdrawal request identifiers, receiving addresses, amounts and times. If a transaction hash is provided, verify the correct chain and receipt in your receiving wallet; retain unresolved requests for support through the exchange's established channels. No processing deadline, guaranteed reimbursement or completed recovery is established by the official posts read.
  - title: Track immature CBM separately from immediately withdrawable balances
    hint: The official reply about CBM still maturing warns those keys might be compromised and describes a best-effort move after maturity. Record the affected balance, maturity state and any withdrawal request, and follow up through established exchange support. A queued withdrawal or the passage of maturity is not proof the coins reached a safe wallet. Do not assume the exchange can beat an attacker or infer that every customer self-custody key was exposed.
  - title: Follow incident updates before resuming use
    hint: Recheck the homepage notice and the original @NeoxaPortal posts for an explanation, containment and withdrawal updates. The initial assessment that funds appear safe is not a final loss audit. The sources publish no attack addresses, hashes, software patch or verified reopening procedure; do not infer that a similarly named token, a wallet app or the Neoxa blockchain itself was breached.
sources:
  - name: Neoxa Exchange official homepage breach notice
    url: https://neoxa.exchange/
    primary: true
    says: Confirms the breach, reports no apparent fund loss based on its current assessment, urges immediate withdrawal and says deposits are closed.
  - name: Neoxa Exchange original breach announcement and mining-payout reply
    url: https://x.com/NeoxaPortal/status/2126921265806037349
    primary: true
    says: Confirms the breach, requests withdrawals, explains cold-to-hot transfers and delays, and includes an official reply warning that XBT mined to the exchange might be at risk.
  - name: Neoxa Exchange later XBT withdrawal request
    url: https://x.com/NeoxaPortal/status/2127047373851693567
    primary: true
    says: Repeats the request to withdraw XBT without waiting; does not establish shutdown, quantified loss or successful payment to all users.
  - name: Neoxa Exchange warning about old deposit addresses
    url: https://x.com/NeoxaPortal/status/2127079624295502176
    primary: true
    says: Asks users to stop trading and depositing to old addresses, treat those addresses as compromised and allow it to process withdrawals.
  - name: Public copy of the official withdrawal post and CBM reply
    url: https://teapaw.org/NeoxaPortal/status/2127047373851693567
    primary: true
    says: Public copy read after the original X URL returned 403. Preserves the official reply warning that immature CBM keys might be compromised and describing an attempt to move coins after maturity, without guaranteeing success. It is a copy of the same official thread, not independent corroboration.
---

Neoxa Exchange (NeoxEX), the service at **neoxa.exchange**, publicly confirms a breach on November 29. Its official account asks all users to queue withdrawals and says it will move funds from cold to hot wallets to process them. The website closes deposits and urges immediate withdrawal. Later posts tell users to stop trading and treat old deposit addresses as compromised. This is an exchange-confirmed intrusion, supporting L4 even though no stolen-money total is established.

The exchange's early statement that funds appear safe is a preliminary assessment, not independently verified proof of zero losses. Withdrawal requests, completed transfers and eventual recovery are separate milestones. The official material read does not quantify affected users, stolen assets or customer losses, identify the entry point or confirm which systems or keys were accessed. Its CBM reply warns those keys might be compromised, without establishing actual key use or a quantified loss. No software version, CVE, patch, attack indicators or authentication prerequisites are disclosed.

The immediate exposure is funds held at the exchange and future payments to its old deposit addresses. Its official reply specifically warns about XBT mined to the exchange. Changing a mining-pool payout destination is a precaution against sending more funds to those addresses; it does not retrieve earlier payments. The exchange says withdrawals will not be instant, without giving a completion deadline. No final containment report, reimbursement commitment, confirmed wind-down or safe reopening is established by the primary statements read. The disclosure does not establish a compromise of the Neoxa blockchain, unrelated exchanges or every user's self-custody wallet. Only dates are used here; no timestamp is inferred from the original post display.

The November 29 official reply about CBM still in maturity adds a specific qualification to the early funds-safe assessment: the exchange says those keys might be compromised and it will try to move the coins once they mature, hoping to do so before an attacker. This does not establish actual CBM theft, a loss amount or a completed transfer. It does mean that an immature balance cannot be treated as safely recovered merely because other users can request withdrawals.
