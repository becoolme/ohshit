---
title: Coinbase estimates $87.5m corporate loss in Solana deposit-processing postmortem
level: 4
date: 2026-12-25
tags:
  - Coinbase
  - exchange
  - deposit processing
summary: Coinbase estimates $87.5m in corporate funds lost through false Solana deposit credits, while saying customer assets were unaffected. Its December 29 report gives the ownership-check failure and response timeline. Blocked credits, reversed credits and Salus’s reported Bybit freeze are separate from returned funds.
splash: Coinbase corporate funds; customers saw delayed Solana sends/receives, but the company says their funds and accounts were unaffected.
wipe: "Operators: verify final token-account ownership before crediting and auto-pause on balance gaps. Customers: follow official guidance; no recovery transfers."
inTheWild: yes
inTheWildNote: Coinbase Support and its CSO confirm exploitation of the company-funds bug.
cves: []
fixed:
  - product: Coinbase deposit processing
    version: patched
    status: Company reports fix deployed December 25 at 09:09 UTC; no public package-version threshold
timeline:
  - date: Dec 25, 2026, 07:45 UTC
    title: False credits begin; monitoring detects the discrepancy eight minutes later
    body: The later postmortem dates the false-credit window to 07:45–08:19 UTC. Independent balance monitoring alerts at 07:53 and engineers open an incident at 08:05. These are vendor-reported operational times.
  - date: Dec 25, 2026, 08:16 UTC
    title: Solana processing is paused in stages
    body: The detailed timeline gives 08:16–08:23 for staged pausing, with the last false credit at 08:19. Further false deposits at 08:22–08:51 were not credited; a pause start is not the end of all processing.
  - date: Dec 25, 2026, 09:09 UTC
    title: Coinbase reports deploying the ownership-check fix
    body: The prose says Solana was re-enabled at 10:24, while the detailed timeline says deposits and sends resumed at 10:49. Both times are UTC; the report does not reconcile them, so neither is silently treated as the sole restoration time.
  - date: Dec 25, 2026, 12:10 UTC
    title: Coinbase Support confirms corporate-funds theft
    body: The initial statement says the bug is patched, recovery is being pursued, and no systems/accounts access or customer-fund impact occurred. Its broad no-operations-impact wording is later qualified by the postmortem’s Solana transfer delays.
  - date: Dec 25, 2026, 13:06 UTC
    title: CSO identifies deposit-processing bug
    body: Jeff Lunglhofer says detection occurred earlier that morning and repeats patch/no-customer-fund-impact statements. No total or recovered amount was given in that initial post.
  - date: Dec 26, 2026, 05:54 UTC
    title: Salus reports a coordinated freeze at Bybit
    body: Darcy Niu reports approximately 604,095 USDC sent to six Bybit deposit addresses across 17 transactions and a coordinated freeze. This does not establish a returned amount or reconcile the freeze with Coinbase’s later company-loss estimate.
  - date: Dec 29, 2026
    title: Coinbase publishes its postmortem and company-loss estimate
    body: The official page estimates $87.5m lost, 298 attempted false deposits across 54 attacker-controlled accounts, $16.2m never credited and approximately $11m reversed before withdrawal. It describes final-ownership checks and automatic discrepancy pausing. This is a company estimate, not a final independently audited recovery ledger.
checklist:
  - title: Keep loss, prevented credits and freezes separate
    hint: Use the official report’s approximately $87.5m company-loss estimate. Its $16.2m covers 42 attempted deposits never credited; approximately $11m was reversed before withdrawal. Another 162 attempts were rejected after restarting. Do not add these categories into a loss total, assume all attempt counts share one denominator, or subtract Salus’s approximately 604,095 USDC freeze from the loss without a reconciled ledger. The 54 accounts were attacker-controlled, not a count of affected customers. A complete asset-by-asset loss breakdown and public attacker identity are not given.
  - title: "Customers: follow official guidance and resist recovery scams"
    hint: Coinbase says no incident-specific customer action is needed, customer assets remain held 1:1 and no customer funds/accounts were affected. These are company statements. Open the usual official app or bookmarked site to review concerns and use established support. Do not move assets to a recovery wallet or provide passwords, recovery phrases or codes in response to unsolicited incident messages.
  - title: "Deposit operators: validate custody before issuing a credit"
    hint: Compare the intended receiving token account and its final owner at transaction end, not just its unchanged address or a positive balance delta. Review close/reopen and authority-change handling, including the vendor examples’ preTokenBalances/postTokenBalances. In an isolated test environment, verify that funds still outside exchange custody never create spendable internal credit. Preserve the original transaction and accounting evidence; do not replay fraudulent deposits against live exchanges.
  - title: Reconcile balances independently and pause automatically
    hint: Coinbase reports adding ownership checks and an automatic stop for significant balance discrepancies. For your own deposit service, independently reconcile chain custody against the internal ledger, test pause thresholds, account blocking, withdrawal containment and safe resumption. Preserve detection, incident-open, staged-pause and customer-resumption timestamps separately. The official report’s 10:24 versus 10:49 UTC ambiguity is unresolved; do not invent a reconciliation.
  - title: Track returned funds separately from recovery efforts
    hint: Coinbase says some fraudulent credit was stopped before funds left; it is tracing the remainder with law enforcement and other exchanges. That does not quantify money returned after withdrawal. Salus’s Bybit freeze is a researcher claim, not completed release/return or reimbursement. Confirm release and return separately through the exchanges. Keep this incident separate from the AU10TIX identity-records breach; never send money to a deposit address to help recovery.
  - title: Correlate all six published exchange-deposit leads
    hint: "Salus lists Ethereum: 0xe4117bafbe6493cb383be73aff821e0c7ba304aa (401,992.28 USDC); Base: 0x9607c9b1c59f92be974e2f2ffad8205bd3ead285 (150,985 USDC), 0xfc342fc90728eaadfdc38865a7d35787d24d70e5 (3,031.69 USDC); Arbitrum: 0x30a3445ec138eecba5e823d27ef54984f67206ef (42,956.70 USDC); Ethereum and Optimism: 0xcc55ab3ee09365c9030138e15278b2575359a777 (2,619.69 USDC combined), 0xae72debe8568daa202fccae31824ffe7d28edf7e (2,509.52 USDC combined). Preserve chain, transaction IDs, amounts and UTC times. These are researcher-labelled Bybit deposit addresses, not all attacker-owned wallets; a match alone does not prove compromise or causal attribution. The original post at https://x.com/DarcyAri/status/2136702285522895154 includes three supplemental flow graphs with abbreviated node labels; use those for context and do not reconstruct full addresses from abbreviations."
  - title: Preserve all four published Solana transaction examples
    hint: The vendor links setup 41EUbN3VUjXW9UzKabsLijHb6iR9xUCiwbeyzjt7c9UQt9jBPcs69X1BnXcKxrUrgym39vL6DQg8pvpi32kMKqh5, false USDC deposit 2FmfvkhhCtjmf8roUrwn4cUhqyeV6tnvUqbUNzYrGDQp3tgr5efK3auarrKZLy4pij5fALbTLfpAAsNEpsHpVsCt, reuse/sweep 2LADVcmKF5q549rFQd6h1j2SkAAk5nKfZHADJDBiUQmFpKkrka2zcP5iRvzstbnD1CKjszvpwZuoWhfNaieVL8GL, and false cbBTC deposit 2Apo7NXaeVRM4WVv2jtXTtC7ZdRZ4jXg9kqgE4iiNCaB2wQe8A2KEcyEYGj3BkSkBqv6SCC5UXHkxUzTKzsrHAMi. Use the four Solscan links in the official report to compare the transaction’s account ownership and credited internal ledger entry. Preserve chain, signature, UTC time and provider/accounting records. These are case-specific correlation examples, not proof that every matching wallet is attacker-controlled or that another exchange credited a deposit. Do not reconstruct complete identifiers from abbreviated graph labels.
sources:
  - name: Coinbase Support original statement, readable public copy
    url: https://api.fxtwitter.com/CoinbaseSupport/status/2136434487609184487
    primary: true
    says: Public copy attributes the corporate-cash theft, patch, no systems/accounts access and no customer/operations impact to Coinbase Support.
  - name: Coinbase CSO original statement, readable public copy
    url: https://api.fxtwitter.com/JLunglhofer/status/2136448524996812950
    primary: true
    says: Public copy attributes deposit-processing cause and earlier-morning detection to Jeff Lunglhofer. Both statements originate from the same company, not independent corroboration.
  - name: Salus investigator original freeze report, readable public copy
    url: https://api.fxtwitter.com/DarcyAri/status/2136702285522895154
    primary: true
    says: "Original https://x.com/DarcyAri/status/2136702285522895154, December 26 05:54:57 UTC. Full text read and public-copy mosaic of three flow graphs inspected: six full deposit addresses, approximately 604,095 USDC across 17 transactions, coordinated-freeze claim and tentative earlier preparation. This is the investigator’s report, not a separate Bybit or Coinbase confirmation."
  - name: Coinbase December 29 postmortem, readable official locale page
    url: https://www.coinbase.com/es-es/blog/coinbase-has-acquired-one-river-digital-asset-management%C2%A0
    primary: true
    says: Official page dated December 29 provides the company loss estimate, custody-check failure, all four full transaction examples, prevented/reversed credits, historical testing and automatic safeguards. It gives two unreconciled Solana resumption times.
  - name: Coinbase postmortem canonical URL
    url: https://www.coinbase.com/blog/update-on-our-december-25-2026-incident
    says: Canonical article returned 403; the complete same-titled December 29 report was read on Coinbase’s public locale page above. These are the same company origin, not independent corroboration.
updated: 2026-12-30
---

Coinbase’s December 25 posts initially gave no loss figure and broadly denied operational impact. Its December 29 report now estimates **$87.5m of corporate funds lost** and acknowledges delayed Solana sends/receives during containment, while still denying unauthorized systems access and customer-fund/account impact. These remain attributed company findings, not proof of a broader intrusion. This is separate from the [AU10TIX identity-records exposure](/incidents/coinbase-au10tix-identity-records/).

Salus investigator Darcy Niu subsequently reported that addresses linked in its investigation sent **approximately 604,095 USDC to six Bybit deposit addresses across 17 transactions**, and that Salus coordinated with Bybit to freeze the associated funds. The six listed subtotals sum to 604,094.88 USDC; the post uses a rounded total. Its suggestions of preparations more than two months earlier remain tentative, rather than a company-confirmed start date or proof that every earlier transfer used the same bug. The source’s three graphs show further abbreviated labels and distinguish some pre-incident deposit links as inferred. Exchange deposit, aggregation, hot-wallet and bridge nodes must not all be labelled attacker-controlled.

The postmortem describes a custody-accounting error: an account address could remain unchanged while its owner changed within a transaction. Balance-based matching then credited tokens outside Coinbase’s control. The corrective controls check ownership before crediting and automatically pause on significant discrepancies. **$16.2m never credited, approximately $11m reversed before withdrawal, a company-loss estimate and an exchange freeze are different categories**; none establishes a separately quantified post-withdrawal return.

Coinbase dates stand-in tests not involving Coinbase to May 28, 2025 and its earliest Coinbase-involved tests to June 2026. It links the test wallets to the December 25 activity, but says onchain tests at other exchange deposit addresses do not reveal whether those exchanges credited them. Keep this company account distinct from Salus’s earlier preparation hypothesis. The report also leaves its 10:24 versus 10:49 UTC resumption times unreconciled.
