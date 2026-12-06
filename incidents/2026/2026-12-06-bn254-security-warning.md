---
title: Ethereum Foundation warns BN254 is insecure and advises Tornado Cash withdrawals
level: 3
date: '2026-12-06'
updated: '2026-12-06'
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
- date: Dec 6, 2026
  title: Linea publishes its application-specific response
  body: Linea says it is unaware of an exploit and its users need no action. Although it uses BN254 for L1 proof verification, a forged proof alone cannot finalize its state. A proof-system roadmap and further safeguards are planned; the response does not announce completion of the transition.
checklist:
- title: Plan orderly Tornado Cash withdrawals
  hint: Follow the original Foundation warning. Withdraw in the coming weeks, without rushing; each deposit needs one withdrawal transaction. Send funds to a wallet you control and, for better privacy, use a fresh address for each withdrawal. The notice does not provide a fixed calendar deadline or patched version.
- title: Keep deposit notes private and verify the interface
  hint: A Tornado Cash note controls the deposit. Never share it with support impersonators or recovery services; only enter it into a Tornado Cash interface you already trust. Expect fake sites and fake recovery offers. Do not follow unsolicited withdrawal links or send a note to someone offering help.
- title: Check application-specific exposure before changing other assets
  hint: RAILGUN and Privacy Pools also depend on BN254; consult those applications for their own guidance. Operators of rollups, bridges and other BN254-proof systems on any chain should review their defence in depth. Do not assume the same withdrawal procedure or a replacement curve is ready for every application. Linea says its users need no action and a forged BN254 proof alone cannot finalize its state; follow its forthcoming proof-system roadmap rather than applying Tornado Cash withdrawal instructions to Linea. This is Linea’s current assessment, not a completed migration or a blanket assurance for all BN254 systems. The Foundation says Ethereum L1 and ETH/tokens in ordinary wallets are unaffected and require no action.
sources:
- name: Ethereum Foundation original BN254 security warning
  url: https://blog.ethereum.org/en/2026/12/06/bn254-security-warning
  primary: true
  says: December 6 warning by Justin Drake and Antonio Sanso, classical-attacker scope, Tornado Cash withdrawal/note/interface precautions, other BN254 dependencies and Ethereum L1/ordinary-wallet exclusions.
- name: Linea original BN254 response
  url: https://x.com/LineaBuild/status/2129588252923277581
  primary: true
  says: December 6 response says no known exploit or user action for Linea, forged proof alone insufficient for finalization, and a forthcoming proof-system roadmap and safeguards.
- name: Public copy of Linea’s complete response
  url: https://teapawt.org/LineaBuild/status/2129588252923277581
  says: Full text of the same Linea post, including its earlier RISC-V prover announcement and planned roadmap. A copy of the original, not independent corroboration.

---

The Ethereum Foundation's December 6 warning advises treating **BN254 as unsafe even when an attacker uses classical computing**. This affects the assumptions of systems relying on BN254 SNARK proofs. The warning names Tornado Cash, RAILGUN and Privacy Pools and calls for defence-in-depth review by affected rollups, bridges and applications on any chain.

This is rated L3 because a widely used cryptographic dependency has an explicit security warning and user-action guidance. The notice does not describe a concrete exploit, technical attack method, stolen amount, affected-user count, CVE or replacement release. It does not establish that every dependent application has been exploited.

Tornado Cash users are advised to withdraw calmly over the coming weeks, with one transaction per deposit, to wallets they control. Notes must stay private. Other applications need their own guidance; the notice does not prescribe the Tornado Cash procedure for them. The Foundation excludes **Ethereum's base layer and balances in ordinary wallets** from this warning, with no action required for those holders. Most Ethereum applications remain unaffected.

**Application-specific response, December 6:** Linea says it is not aware of an exploit and its users need not act. It acknowledges BN254 in its Ethereum L1 proof verification but says forging a proof is insufficient by itself to finalize state. It refers to its previously announced RISC-V prover transition, whose new architecture uses hash-based proofs internally, and plans to publish a proof-system roadmap and additional safeguards. This is Linea’s assessment of its own system, not evidence that its transition is complete, that BN254 is generally safe, or that other applications should ignore the Foundation warning. The Tornado Cash withdrawal advice remains unchanged.
