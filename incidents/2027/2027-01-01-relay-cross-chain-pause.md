---
title: Relay pauses swaps and bridges across all chains while investigating an incident
level: 3
date: 2027-01-01
tags: [Relay, bridge, investigation]
summary: Relay has paused new swaps and bridges across all supported chains and says user funds are not at risk. ZachXBT reports a possible EVM exploit with an estimated $10.9 million involved; the cause, ownership and final loss remain unconfirmed.
splash: Users and integrators relying on Relay swaps or bridges across supported chains; pending-transaction scope is not quantified.
wipe: Pause new Relay-dependent transfers, preserve pending transaction details and use official status/support channels for restoration guidance.
inTheWild: disputed
inTheWildNote: Researcher reports a possible exploit; Relay confirms a pause, not a final cause or loss.
timeline:
  - date: Jan 1, 2027
    title: Relay pauses service and adds precautionary measures
    body: The official incident history says new swaps and bridges are unavailable across all supported chains while the team investigates and assesses impact.
  - date: Jan 1, 08:25 UTC
    title: ZachXBT publishes a preliminary EVM alert
    body: The researcher describes a potential exploit of about $10.9 million and supplies two suspected theft addresses; this remains a preliminary attribution and estimate.
  - date: Jan 1, 2027
    title: Relay says user funds are not at risk
    body: The latest status update maintains the service pause and gives no confirmed restoration timeline. Its displayed clock has no timezone, so no exact UTC ordering against the research alert is inferred.
checklist:
  - title: Pause new dependent transfers and check pending ones
    hint: "Open status.relay.link and its Relay service paused incident directly. New swaps and bridges are unavailable; avoid repeated submissions as a workaround. Preserve transaction hashes, source/destination chains, wallet addresses, amounts and timestamps. Ask official support about your specific pending transfer; a global pause does not establish that every transaction lost funds or that each chain was compromised."
  - title: Use the addresses for investigation, not definitive attribution
    hint: "ZachXBT's suspected addresses are 0x04dEa25b8661F1e88b769CF75BD3d33e776D811D and 0xF12f96d0F31614b8Da5853D8Ab8Bf80B2B8d6436. Compare your own transaction records and preserve any relevant hashes for incident response. A transfer or address match alone does not prove an exploit, ownership or total loss; do not treat the approximate $10.9 million as a confirmed customer-loss figure."
  - title: Verify recovery through official channels and reject impostors
    hint: "Use relay.link, status.relay.link and support.relay.link rather than unsolicited recovery links. Relay's safety guidance says it has no official Telegram group and will not DM you or ask for a seed phrase. Do not approve new transactions or disclose recovery words to someone promising refunds. Resume integration traffic only after a verified service-restoration update and reconcile affected transactions with support. The general guide also lists relaybridge[.]app, relayprotocols[.]xyz, relay-nft[.]org, relaly[.]link, relayprotocol[.]link and rpcdappfix[.]pages[.]dev; these are earlier phishing examples, not confirmed indicators of this incident, and a match alone does not establish compromise."
sources:
  - name: Relay original incident history
    url: https://status.relay.link/incidents/01MB841C0G61KF82DE936YAMB6
    primary: true
    says: Confirms an all-supported-chain pause, new swaps/bridges unavailable, additional precautionary measures, company claim that user funds are not at risk and no confirmed restoration time.
  - name: ZachXBT original community alert
    url: https://t.me/investigations/382
    primary: true
    says: Preliminary potential exploit estimate and two suspected addresses; full message read through the public embed at the same URL with ?embed=1, timestamped 08:25:14 UTC.
  - name: Relay official anti-impersonation guidance
    url: https://support.relay.link/articles/6781964235-don-t-get-phished-how-to-spot-fake-relay-websites-ads-scams
    primary: true
    says: Lists trusted channels and says no official Telegram group, no unsolicited DMs or seed-phrase requests; general guidance, not incident-specific recovery completion.
---

Relay confirms an incident investigation and a pause affecting its cross-chain service. Its status page lists 67 affected components, which measures service availability rather than 67 breached networks or a victim count. This is L3 for disruption of a widely used cross-chain integration; neither an exploited vulnerability nor final loss is established in the vendor notice.

ZachXBT's separate alert says Relay **appears potentially exploited** on EVM chains, with roughly **$10.9 million** involved. Relay's statement that user funds are not at risk must remain attributed to the team. These statements do not determine whether any affected assets belonged to a solver, the protocol or end users, nor establish a root cause, confirmed loss, compensation or completed recovery. No CVE, software-version fix or universal wallet-revocation step is published in the sources read.

The date-only service updates reflect clocks without an explicit timezone. The research alert's public embed provides an explicit UTC timestamp. Restoration and pending-transfer handling remain followup questions; a service resumption alone would not settle the investigation or loss attribution.
