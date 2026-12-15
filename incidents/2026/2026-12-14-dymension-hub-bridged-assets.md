---
title: Dymension Hub exploit drains about $379K in bridged assets; project activates circuit breaker
level: 4
date: 2026-12-14
tags:
  - Dymension
  - DeFi
  - Cross-chain
ecosystems:
  - cosmos
summary: Dymension confirms about $379,000 in bridged USDC, USDT and WETH was drained from selected Hub pools and accounts. The project says an eIBC circuit breaker blocked further exploitation; DYM, staking and RollApp funds were unaffected, with a postmortem and remediation plan still pending.
splash: Selected Dymension Hub pools and accounts holding bridged USDC, USDT or WETH; not all DYM holders.
wipe: Check Hub balances and transaction history; preserve evidence and await the official remediation plan before resuming affected activity.
inTheWild: yes
inTheWildNote: Dymension confirms an exploit and drained Hub assets.
cves: []
fixed: []
timeline:
  - date: Dec 14, 18:13 UTC
    title: Hub exploit drains bridged assets
    body: Dymension dates the attack to approximately this time and reports about $379,000 in USDC, USDT and WETH taken from selected pools and Hub accounts.
  - date: Dec 14, 2026
    title: Project discloses incident and emergency containment
    body: Dymension says it identified the attack path and triggered an eIBC circuit-breaker transaction, preventing further use of the flaw. It excludes DYM, staking and RollApp funds, and promises a postmortem and remediation plan.
checklist:
  - title: Check affected Hub holdings and preserve records
    hint: Use your existing Dymension Hub account and transaction explorer to compare bridged USDC, USDT and WETH balances, pool positions and outgoing transactions with your own records. Save public addresses, transaction hashes, times and screenshots before changing positions; the notice does not identify every affected pool or account.
  - title: Keep containment separate from a completed repair
    hint: Pause new exposure to affected Hub activity while the technical report and remediation plan are pending. Follow the project’s original announcement and independently opened official channels for specific pool or account instructions; the breaker claim does not establish a published fixed version, restored balances or completed compensation.
  - title: Apply the stated scope without assuming a wallet-wide theft
    hint: Dymension says DYM, staking and RollApp funds were unaffected. Check which network and asset a discrepancy concerns before taking action. A balance change or outgoing transfer alone cannot establish this exploit as its cause, ownership of the receiving address or a private-key leak.
  - title: Reject recovery requests for wallet secrets
    hint: Use the support route reached from the project’s established official site or account. Never disclose a recovery phrase or private key, sign an unexplained recovery transaction, or pay a claimed reimbursement fee. Retain access to the existing wallet while evidence and any official recovery procedure are being checked.
sources:
  - name: Dymension original Hub exploit disclosure
    url: https://x.com/dymension/status/2132611392121278973
    says: December 14 attack at approximately 18:13 UTC; about $379K in bridged USDC, USDT and WETH drained from selected pools/accounts. Project claims eIBC breaker containment and excludes DYM, staking and RollApp funds; postmortem and remediation plan pending.
    primary: true
---

Dymension reports an exploit of the Hub at approximately **18:13 UTC on December 14**, with about **$379,000 in bridged USDC, USDT and WETH** drained from selected liquidity pools and Hub accounts. This is a project-confirmed protocol exploit, rather than a loss inferred solely from blockchain transfers. The disclosure does not enumerate affected users or pools, establish a wallet private-key compromise, or identify a CVE.

The project says it identified the attack path and executed an **eIBC circuit-breaker transaction**, after which the vulnerability could no longer be exercised. This is the project’s containment claim; a complete postmortem and remediation plan are still promised. The notice supplies no fixed software version, technical root cause, attacker address, recovery amount or completed compensation. Do not infer a connection to an earlier Dymension security release without that report.

**DYM, staking and RollApp funds were unaffected**, according to Dymension. The exposed population is selected Hub pools and accounts holding the named bridged assets. Preserve balance and transaction evidence and follow the official plan before increasing exposure again. The confirmed theft supports L4; the disclosure does not establish an internet-wide or chain-wide loss.
