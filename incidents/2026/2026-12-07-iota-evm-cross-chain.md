---
title: IOTA pauses EVM and cross-chain messaging after a USDT incident
level: 3
date: '2026-12-07'
tags:
- IOTA
- USDT
- bridge
summary: IOTA says a December 6 cross-chain USDT incident had approximately $300,000 of impact and that no user funds on IOTA L1 or EVM were affected. It paused IOTA EVM and messaging to and from IOTA with bridge partners. The cause and accounting behind those statements remain undisclosed; wait for official restoration guidance.
splash: Integrations and users relying on IOTA EVM or cross-chain messaging to and from IOTA; the project has paused those paths.
wipe: Pause dependent transfer automation, preserve pending-transfer records and verify restoration with IOTA and the relevant bridge through known channels.
inTheWild: unknown
inTheWildNote: IOTA confirms an incident and pause but has not published an exploitation mechanism.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026
  title: Cross-chain USDT incident occurs
  body: IOTA later identifies this as the incident date. The notice provides no exact incident time or public transaction indicators.
- date: Dec 7, 2026 · 11:32 UTC
  title: IOTA discloses the incident and pauses
  body: IOTA reports approximately $300,000 of impact, says user funds on L1 and EVM were unaffected, and confirms EVM and cross-chain messaging pauses while it investigates with partners.
checklist:
- title: Stop dependent transfers until the precise route is cleared
  hint: Before sending USDT or retrying an automated job, check IOTA’s official updates and the specific bridge provider for the source chain, destination chain and route. The notice pauses IOTA EVM and messaging to/from IOTA; an online RPC, working wallet or unrelated route does not establish restoration.
- title: Preserve pending-transfer evidence
  hint: Keep chain names, transaction hashes, amounts, timestamps and the intended recipient. Ask the known bridge provider about a pending transfer through its established support route. A delayed transfer is not by itself proof of permanent loss, and the announced impact figure does not identify whose balance it describes.
- title: Keep the impact and network-scope qualifications intact
  hint: IOTA states approximately $300,000 impact and no user funds affected on either IOTA L1 or EVM. Do not relabel this as $300,000 of stolen user money. The project says the issue is EVM-specific and its L1 review is precautionary; that is not confirmation of an L1 compromise. Operators should await the partner investigation and explicit restart guidance.
- title: Reject unsolicited recovery or migration offers
  hint: Use IOTA and bridge channels you already know. The notice warns about recovery/migration approaches and publishes no required wallet migration, claim transaction, seed-phrase collection, patch version or restart deadline. Never provide secret recovery material or sign a transaction because an unsolicited contact cites this incident.
sources:
- name: IOTA original EVM incident notice
  url: https://x.com/iota/status/2129901967719751717
  says: Project statement gives the December 6 incident, approximately $300,000 impact, no-user-funds qualification, EVM/messaging pauses and ongoing investigation; read via public embed and full public copy.
  primary: true
- name: Full public copy of IOTA’s notice
  url: https://teapawt.org/iota/status/2129901967719751717
  says: Preserves the complete project statement. It is the same origin, not independent loss verification or a technical postmortem.
  primary: false
---

IOTA disclosed on December 7 that a **cross-chain USDT transfer incident on December 6** led it to pause IOTA EVM and temporarily suspend cross-chain messaging to and from IOTA with bridge partners. The integration disruption and unresolved investigation support L3.

The project describes approximately **$300,000 of impact** and separately says **no user funds on IOTA L1 or IOTA EVM were affected**. Both qualifications matter. The statement does not explain the ownership or accounting of the impact, so it cannot establish $300,000 of stolen user funds or a reconciled loss total. It publishes no transaction indicators, exploited component, attacker identity or CVE.

IOTA says the issue is specific to EVM. Its review of IOTA L1 is an additional precaution, not confirmation that L1 was compromised. Messaging to and from IOTA is paused with partners; that scope should not be reduced to an EVM wallet-interface outage. EVM will remain paused until the issue is resolved, with no verified restart time or fixed release in this notice.

Stop dependent transfer automation, retain pending-transfer evidence and obtain route-specific restoration guidance through known IOTA and bridge channels. IOTA warns about unsolicited offers to recover or migrate funds. The notice establishes no mandatory migration, compensation process or reason to expose wallet recovery material.
