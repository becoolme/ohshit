---
title: Relay restores service on some chains; old deposit addresses remain unsafe to reuse
level: 3
date: 2027-01-01
tags:
  - Relay
  - bridge
  - investigation
summary: "Relay now confirms service has returned on some chains, with others still being restored. Do not use old deposit addresses; get a new one when available. The team says user funds are safe and approval revocation is unnecessary. The possible $10.9 million exploit and final loss remain unconfirmed."
splash: Users and integrators relying on Relay swaps or bridges across supported chains; pending-transaction scope is not quantified.
wipe: Do not use old Relay deposit addresses; obtain a new one when available. Verify each chain and send missing-transfer hashes to support.relay.link.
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
  - date: Jan 1, 2027
    title: Relay identifies the source and gives explicit no-action guidance
    body: The team says it is working on a fix, will resume only once the fix is in place and tested, and has no confirmed restoration time. It says no user funds are at risk and no user action, including revoking approvals, is needed; technical cause and final loss are not disclosed.
  - date: Jan 1, 2027
    title: Relay gives a tentative restoration window and saved-address warning
    body: Service remains paused. The team expects restoration to start in one to two hours, subject to change and potentially staggered by chain. Wait before using saved deposit addresses; send missing-transfer hashes to official support. The bare source clock has no timezone.
  - date: Jan 1, 2027
    title: Relay starts staged restoration and requires new deposit addresses
    body: Swaps and bridges are not yet available on every chain. Do not send to existing deposit addresses; new ones are needed when available. Approval revocation remains unnecessary, and missing-transfer hashes go to official support. The bare clock has no timezone.
  - date: Jan 1, 2027
    title: Relay confirms partial restoration and moves to monitoring
    body: Some chains have returned, with others still being restored. Check individual chain statuses before resuming. The overall page still shows Full outage, and old deposit addresses remain off limits; obtain new ones when available. The source clocks have no explicit timezone.
checklist:
  - title: Pause new dependent transfers and check pending ones
    hint: Open status.relay.link and its Relay service paused incident directly. Relay confirms some chains have returned while others are still being restored; check each required chain’s current status and avoid repeated submissions as a workaround. Preserve transaction hashes, source/destination chains, wallet addresses, amounts and timestamps. Ask official support about your specific pending transfer; a global pause does not establish that every transaction lost funds or that each chain was compromised. Relay says approval revocation is unnecessary. It now says not to send to existing Relay deposit addresses; obtain a new deposit address once available through the official service. Do not simply reuse the old address when a chain reopens. This is a deposit-address replacement instruction, not a blanket wallet-seed migration. Give missing-transfer hashes to support.relay.link. The earlier one-to-two-hour estimate is superseded by staged restoration, not an all-chain completion; verify actual chain status before resuming.
  - title: Use the addresses for investigation, not definitive attribution
    hint: ZachXBT's suspected addresses are 0x04dEa25b8661F1e88b769CF75BD3d33e776D811D and 0xF12f96d0F31614b8Da5853D8Ab8Bf80B2B8d6436. Compare your own transaction records and preserve any relevant hashes for incident response. A transfer or address match alone does not prove an exploit, ownership or total loss; do not treat the approximate $10.9 million as a confirmed customer-loss figure.
  - title: Verify recovery through official channels and reject impostors
    hint: Use relay.link, status.relay.link and support.relay.link rather than unsolicited recovery links. Relay's safety guidance says it has no official Telegram group and will not DM you or ask for a seed phrase. Do not approve new transactions or disclose recovery words to someone promising refunds. Resume integration traffic only after a verified service-restoration update and reconcile affected transactions with support. The general guide also lists relaybridge[.]app, relayprotocols[.]xyz, relay-nft[.]org, relaly[.]link, relayprotocol[.]link and rpcdappfix[.]pages[.]dev; these are earlier phishing examples, not confirmed indicators of this incident, and a match alone does not establish compromise.
sources:
  - name: Relay original incident history
    url: https://status.relay.link/incidents/01MB841C0G61KF82DE936YAMB6
    primary: true
    says: Confirms an all-supported-chain pause, new swaps/bridges unavailable, additional precautionary measures, company claim that user funds are not at risk and no confirmed restoration time. Later Identified update says the source is identified, a fix is in progress, restoration awaits testing, and users need no action including approval revocation. A later update adds a tentative one-to-two-hour start window, possible per-chain restoration, a saved-deposit-address warning and missing-transfer support instructions. The latest Monitoring updates confirm service restored on some chains while others are still being brought back; check the chain status list. Existing deposit addresses must still be replaced with new ones when available; not all chains are restored.
  - name: ZachXBT original community alert
    url: https://t.me/investigations/382
    primary: true
    says: Preliminary potential exploit estimate and two suspected addresses; full message read through the public embed at the same URL with ?embed=1, timestamped 08:25:14 UTC.
  - name: Relay official anti-impersonation guidance
    url: https://support.relay.link/articles/6781964235-don-t-get-phished-how-to-spot-fake-relay-websites-ads-scams
    primary: true
    says: Lists trusted channels and says no official Telegram group, no unsolicited DMs or seed-phrase requests; general guidance, not incident-specific recovery completion.
updated: 2027-01-01
---

Relay confirms an incident investigation and a pause affecting its cross-chain service. Its status page lists 67 affected components, which measures service availability rather than 67 breached networks or a victim count. This is L3 for disruption of a widely used cross-chain integration; neither an exploited vulnerability nor final loss is established in the vendor notice.

ZachXBT's separate alert says Relay **appears potentially exploited** on EVM chains, with roughly **$10.9 million** involved. Relay's statement that user funds are not at risk must remain attributed to the team. These statements do not determine whether any affected assets belonged to a solver, the protocol or end users, nor establish a root cause, confirmed loss, compensation or completed recovery. No CVE, software-version fix or universal wallet-revocation step is published in the sources read.

The date-only service updates reflect clocks without an explicit timezone. The research alert's public embed provides an explicit UTC timestamp. Restoration and pending-transfer handling remain followup questions; a service resumption alone would not settle the investigation or loss attribution.

Relay later marks the incident **Identified**: it says the source has been found and a fix is being developed. Service remains paused until the fix is installed and tested, with no confirmed restoration time. Its explicit guidance is that no user action, including approval revocation, is needed. This is the vendor’s response guidance, not publication of the technical cause, a final asset-loss attribution or completed recovery.

The next update keeps services paused and gives only a tentative **one-to-two-hour window to start restoration**, which may change and proceed unevenly across chains. Do not turn that relative estimate into a UTC deadline or a completed-recovery claim. Relay asks users to wait before sending to a saved deposit address and to contact support.relay.link with the transaction hash if a transfer has not arrived. Its earlier funds-safety and no-revocation statements remain vendor claims; final cause and loss attribution are still unresolved.

Relay subsequently says **restoration is underway in stages**, with swaps and bridges not available on every chain yet. It changes the saved-address advice: users must not send to existing Relay deposit addresses and will need a new one once available. Reopening a chain does not clear an old deposit address for reuse. The team still says approval revocation is unnecessary and asks for transaction hashes through official support for missing transfers. This is partial service recovery, not a final technical report, completed all-chain restoration or a confirmed loss attribution.

The latest **Monitoring** updates confirm that service has returned on **some chains**, with others still being restored. Check the individual chain statuses before using a route; the overall incident still carries a Full outage label and is not resolved. The old-deposit-address prohibition and new-address requirement remain in force. This confirms partial restoration beyond the earlier plan, without establishing all-chain recovery, final cause or asset-loss attribution.
