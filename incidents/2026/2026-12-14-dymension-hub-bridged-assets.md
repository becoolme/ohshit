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
  - date: Dec 15, 2026
    title: Independent tracing estimates 786 affected accounts
    body: Anceta counts $381,059 from 786 Hub accounts, including 780 ordinary accounts, three pools and three other program accounts. It attributes the flow to failed transfers whose forwarding step still ran; these are research findings, not the final vendor postmortem or a count of unique people.
checklist:
  - title: Check affected Hub holdings and preserve records
    hint: Use your existing Dymension Hub account and transaction explorer to compare bridged USDC, USDT and WETH balances, pool positions and outgoing transactions with your own records. Save public addresses, transaction hashes, times and screenshots before changing positions; the notice does not identify every affected pool or account.
  - title: Compare the complete published tracing set with account records
    hint: "Anceta publishes 11 distinct addresses and 11 transaction references across its report and CSV, plus rollapp srpoc_2020-1. Addresses and roles: Hub operator dym1zmuycn5694yvx6c3kp0u8u5yx7zw9pny6s2mgw; funding wallet dym14utn0tll6unl6alncg4aagd042dgksyy7xhvmt; earlier rollapp creator dym14v0pjchck9ss8lewf2dfn6txdu7hztxsf33mkh (not attributed to the attacker); Noble noble1c5rnd9lnnhedexv84e6dfr0ejkv5dx27092ejg; Injective inj1yprswz6h6g94g2etk65zt3j48upu9cxtwhetlq; Kava kava1yprswz6h6g94g2etk65zt3j48upu9cxtct6jml; Axelar axelar1c5rnd9lnnhedexv84e6dfr0ejkv5dx27rgfep8; Ethereum 0x57513c5706058b150ce98d61ba97791bb7aaa135; onward Ethereum recipients 0x2503cd6b316717abda3845078fc65539c7a61650, 0xdd76705caadfd8510454896ee9c36504662beca6, 0x5940a3382745e93e7b4be452761ef46858f347a2. Full transaction hashes are in the linked data CSV (8 transfer batches, operator change and containment); the report also links Ethereum transfer 0xa89f437f7229fb0a128e3d5a6ed294583982450fa0f2ee1ed211726a9269d3d8. These are trace context, not a blacklist: a match alone cannot establish compromise, address ownership, attacker identity or your loss."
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
  - name: Anceta original Dymension Hub tracing report
    says: "December 15 analysis: 786 accounts/$381,059, 780 ordinary accounts, three pools and three other program accounts; failed-transfer forwarding mechanism; on-chain containment at December 14,21:32:13UTC. Tracing cutoff December15,01:21:23UTC; no named actor or completed compensation."
    url: https://anceta.com/research/dymension-hub-exploit-786-accounts-traced
    primary: true
  - name: Anceta original tracing data CSV
    says: Underlying eight transaction batches, assets, account-size groups, cross-chain recipients, onward Ethereum recipients, operator change and breaker transaction. Addresses are investigation context; creator/funder/recipient roles do not establish a person’s identity or guilt.
    url: https://anceta.com/research/dymension-hub-exploit-786-accounts-traced/data.csv
    primary: true
---

Dymension reports an exploit of the Hub at approximately **18:13 UTC on December 14**, with about **$379,000 in bridged USDC, USDT and WETH** drained from selected liquidity pools and Hub accounts. This is a project-confirmed protocol exploit, rather than a loss inferred solely from blockchain transfers. The disclosure does not enumerate affected users or pools, establish a wallet private-key compromise, or identify a CVE.

The project says it identified the attack path and executed an **eIBC circuit-breaker transaction**, after which the vulnerability could no longer be exercised. This is the project’s containment claim; a complete postmortem and remediation plan are still promised. The notice supplies no fixed software version, technical root cause, attacker address, recovery amount or completed compensation. Do not infer a connection to an earlier Dymension security release without that report.

**DYM, staking and RollApp funds were unaffected**, according to Dymension. The exposed population is selected Hub pools and accounts holding the named bridged assets. Preserve balance and transaction evidence and follow the official plan before increasing exposure again. The confirmed theft supports L4; the disclosure does not establish an internet-wide or chain-wide loss.

Anceta’s **December 15** original tracing study estimates **$381,059 across 786 Hub accounts**: **780 ordinary accounts ($310,883), three pools ($62,874), and three other program accounts ($7,302)**. Its higher dollar estimate uses the attacker’s observed ether sale price; Dymension’s approximately $379,000 remains the vendor figure. The research counts accounts, not unique people. It says the attacker took over the idle rollapp **srpoc_2020-1**, submitted **1,523 fake transfers** that failed, and nevertheless triggered forwarding from the named Hub accounts’ existing balances. The eight batches include four initial real transfers as well. These findings remain an independent research reconstruction, pending the vendor’s full technical report.

The study dates disabling the forwarding step to **December 14, 21:32:13 UTC**. It traces the proceeds to approximately **379,398 DAI** on Ethereum, with approximately **319,398 DAI** still there at its **December 15, 01:21:23 UTC** cutoff after onward transfers. Those are historical traced balances, not frozen, recovered or compensated funds and not current balances. The researcher does not identify a person behind the wallets or establish that the earlier rollapp creator participated in the attack.
