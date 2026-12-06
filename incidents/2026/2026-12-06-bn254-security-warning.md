---
title: Ethereum Foundation warns BN254 is insecure and advises Tornado Cash withdrawals
level: 3
date: '2026-12-06'
tags: [Ethereum, BN254, cryptography, Tornado Cash]
ecosystems: []
summary: >-
  Ethereum Foundation researchers say BN254 must be treated as insecure even against classical attackers. They recommend orderly Tornado Cash withdrawals in the coming weeks and application-specific guidance for other BN254 systems. Ethereum L1 and ordinary-wallet ETH or tokens are unaffected; the warning reports no exploit or loss.
splash: Tornado Cash depositors and systems relying on BN254 SNARK proofs, including privacy apps, rollups and bridges on any chain.
wipe: Tornado Cash users should withdraw calmly over the coming weeks; keep notes private and follow verified application guidance elsewhere.
inTheWild: unknown
inTheWildNote: The warning does not disclose an exploit, attacker, affected-user count or confirmed loss.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026
  title: Foundation researchers publish BN254 warning and withdrawal guidance
  body: Justin Drake and Antonio Sanso say BN254 should be treated as insecure against classical attackers. Ethereum L1 and ordinary wallets need no action; application-dependent exposure must be assessed separately.
checklist:
- title: Plan orderly Tornado Cash withdrawals
  hint: Follow the original Foundation warning. Withdraw in the coming weeks, without rushing; each deposit needs one withdrawal transaction. Send funds to a wallet you control and, for better privacy, use a fresh address for each withdrawal. The notice does not provide a fixed calendar deadline or patched version.
- title: Keep deposit notes private and verify the interface
  hint: A Tornado Cash note controls the deposit. Never share it with support impersonators or recovery services; only enter it into a Tornado Cash interface you already trust. Expect fake sites and fake recovery offers. Do not follow unsolicited withdrawal links or send a note to someone offering help.
- title: Check application-specific exposure before changing other assets
  hint: RAILGUN and Privacy Pools also depend on BN254; consult those applications for their own guidance. Operators of rollups, bridges and other BN254-proof systems on any chain should review their defence in depth. Do not assume the same withdrawal procedure or a replacement curve is ready for every application. The Foundation says Ethereum L1 and ETH/tokens in ordinary wallets are unaffected and require no action.
sources:
- name: Ethereum Foundation original BN254 security warning
  url: https://blog.ethereum.org/en/2026/12/06/bn254-security-warning
  primary: true
  says: December 6 warning by Justin Drake and Antonio Sanso, classical-attacker scope, Tornado Cash withdrawal/note/interface precautions, other BN254 dependencies and Ethereum L1/ordinary-wallet exclusions. Full article read via ordinary public HTTP after the web reader failed.
---

The Ethereum Foundation's December 6 warning says **BN254 should be treated as insecure, including against classical, non-quantum attackers**. This affects the assumptions of systems relying on BN254 SNARK proofs. The warning names Tornado Cash, RAILGUN and Privacy Pools and calls for defence-in-depth review by affected rollups, bridges and applications on any chain.

This is rated L3 because a widely used cryptographic dependency has an explicit security warning and user-action guidance. The notice does not describe a concrete exploit, technical attack method, stolen amount, affected-user count, CVE or replacement release. It does not establish that every dependent application has been exploited.

Tornado Cash users are advised to withdraw calmly over the coming weeks, with one transaction per deposit, to wallets they control. Notes must stay private. Other applications need their own guidance; the notice does not prescribe the Tornado Cash procedure for them. **Ethereum L1 and ETH or tokens held in ordinary wallets are not affected and need no action**, according to the Foundation; most Ethereum applications remain unaffected.
