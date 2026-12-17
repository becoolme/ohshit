---
title: Initia halts its L1 after a MoveVM attack and reports about 3.5 million USDC stolen
summary: Initia says its L1 and several rollups halted after exploitation of an address impersonation flaw. About 3.5 million USDC was taken and converted to DAI on Ethereum.
splash: The project’s preliminary finding concerns its MoveVM and the affected USDC bridge route. Bithumb separately suspended INIT withdrawals because block production stopped.
wipe: Wait for verified recovery notices before using affected routes. Preserve transaction records and use official support channels for pending transfers.
inTheWildNote: Initia confirmed theft and attributed it to exploitation of its MoveVM in its preliminary notice.
level: 4
date: '2026-12-16'
tags:
- Initia
- MoveVM
- blockchain
- crypto
inTheWild: 'yes'
timeline:
- date: Dec 16, 2026, 12:56:45 UTC
  title: Initia L1 stops
  body: Initia says several rollups were halted after the L1.
- date: Dec 16, 2026, 13:40 UTC
  title: Coinone suspends INIT withdrawals
  body: Coinone attributed its withdrawal restriction to a network disruption.
- date: Dec 16, 2026
  title: Initia discloses theft and Bithumb issues a withdrawal notice
  body: Initia reports roughly 3.5 million USDC stolen. Bithumb announces a temporary INIT withdrawal suspension and says trading remains available.
checklist:
- title: Pause transfers on affected routes
  hint: Check Initia’s official announcements and your specific rollup, bridge and exchange before retrying. For a pending transfer, save the chain, transaction hash, asset, amount and time and open a ticket through the official service. Bithumb says incomplete pre-suspension withdrawals will be processed in order after its checks.
- title: Review activity through trusted channels
  hint: Confirm activity through the explorer and official support. Initia identified Ethereum address 0xf206d92e23036fd89a7afbf2e5534f98d2aa941a in its incident snapshot. An address match alone does not establish a loss. Ignore unofficial recovery links and requests for seed phrases or signatures.
sources:
- name: Initia preliminary disclosure
  says: Reports the halt, approximate USDC theft, preliminary attribution and response coordination.
  url: https://x.com/initia/status/2133209890445463918
  primary: true
- name: Bithumb INIT withdrawal notice
  says: Confirms its own withdrawal restriction and how it handles pending withdrawals.
  url: https://feed.bithumb.com/notice/1656252
  primary: true
- name: Coinone INIT withdrawal notice
  says: States the withdrawal restriction and ties resumption to network and system stability checks.
  url: https://coinone.co.kr/info/notice/6063
  primary: true
---

Initia reported that an attacker exploited a flaw in its MoveVM that could allow an unauthorized party to act as another on-chain address. Initia attributed the loss to abuse of its own on-chain controls on a USDC route. The estimated loss was approximately **3.5 million USDC**, which the project said was moved to Ethereum and exchanged for DAI. Its notice gave no affected-user count, recovery result or patched version.

The project is working with validators, security teams, exchanges and law enforcement. Bithumb cited stopped block production when it suspended INIT withdrawals and said it would announce resumption once the network was stable. Coinone separately announced a temporary suspension of INIT withdrawals. Both notices describe operational restrictions triggered by the network disruption. The confirmed theft and network pause support L4.

The earlier [Initia rollup escrow incident](/incidents/initia-rollup-escrow/) followed a compromise of credentials tied to interchain infrastructure. The initial findings in this case identify a separate MoveVM flaw.
