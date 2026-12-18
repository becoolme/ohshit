---
title: Researchers trace about 540,096 USDC out of Drift v1’s legacy refund vault
level: 4
date: 2026-12-17
tags: [Drift, Solana, DeFi]
summary: Independent researchers traced about 540,096 USDC out of Drift v1’s legacy Solana refund vault. The funds were unclaimed refunds from the 2022 shutdown. Two wallet clusters received most of the outflow, with control and the number of affected users unverified.
splash: Former Drift v1 users with outstanding refunds in the legacy Solana vault.
wipe: Verify old claims through official Drift channels and avoid unsolicited recovery links or wallet signature requests.
inTheWild: "yes"
inTheWildNote: Independent investigations verified outflows and traced withdrawals to the legacy vault.
timeline:
  - date: May 2022
    title: Drift v1 shuts down
    body: Unclaimed user refunds stayed in the legacy Solana vault.
  - date: Dec 17, 2026
    title: Researchers report unauthorized withdrawals
    body: On-chain analysis found about 540,096 USDC left the vault, leaving about 162 USDC at the end of the measured withdrawals.
  - date: Dec 18, 2026
    title: Anceta records the status of traced funds
    body: Anceta identified two major recipient wallet clusters in its December 18 snapshot. It could not establish who controlled them or how many people were owed refunds.
checklist:
  - title: Check legacy refund records independently
    hint: Confirm whether you used Drift v1 before the 2022 shutdown and whether you already claimed the refund. Preserve transaction references and ask through known Drift channels about verified reports or claims processes.
  - title: Avoid unofficial recovery requests
    hint: Do not connect your wallet, sign a transaction, share a seed phrase or pay a fee in response to an unsolicited claim that your old refund can be recovered.
sources:
  - name: Anceta Research independent vault trace
    url: https://anceta.com/research/drift-v1-refund-vault-540k-traced
    says: Independently measures vault outflow, traces two major wallet clusters and documents limits on ownership and attribution.
    primary: true
  - name: PandaSecurity transaction analysis
    url: https://panda-security.vercel.app/blog/drift-v1-refund-claim-balance-drain/
    says: Checks public transactions and vault balances and identifies the legacy refund accounting issue.
    primary: true
---

The loss affected the refund vault left behind when **Drift v1** shut down in 2022. The old Solana program still held unclaimed refunds and permitted interactions. Researchers found that withdrawal accounting could leave a refund entitlement available after payout. They measured about **540,096 USDC** leaving the vault from a balance of about 540,259 USDC, with about 162 USDC remaining at the end of the observed withdrawals.

Anceta found two major recipient wallet clusters. The observations establish the movement out of the old vault. They do not establish who controlled the wallets, how many people had outstanding refunds or what each individual lost. This incident concerns the retired v1 program and is separate from the April 2026 Drift incident. The sources had found no official compensation or recovery process for the v1 refunds.
