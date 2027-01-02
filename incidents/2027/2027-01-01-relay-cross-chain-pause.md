---
title: Relay estimates $12 million loss; all but TON, XRP and Zero operational
level: 4
date: 2027-01-01
tags:
  - Relay
  - bridge
  - investigation
summary: "Relay estimates about $12 million lost, mostly solver capital, and says completed pre-pause swaps and bridges were unaffected. All chains except TON, XRP and Zero are operational. Old deposit addresses still need replacement when new ones are available. Relay says no revocation is needed; Binance Wallet and Revoke.cash recommend precautions."
splash: Users and integrators relying on Relay swaps or bridges across supported chains; pending-transaction scope is not quantified.
wipe: Do not reuse old deposit addresses; get new ones when available. Check routes/provider approval advice; send missing-transfer hashes to support.relay.link.
inTheWild: yes
inTheWildNote: Revoke.cash reports a hack; Relay now estimates losses from the security incident.
timeline:
  - date: Jan 1, 2027
    title: Relay pauses service and adds precautionary measures
    body: The official incident history says new swaps and bridges are unavailable across all supported chains while the team investigates and assesses impact.
  - date: Jan 1, 08:25 UTC
    title: ZachXBT publishes a preliminary EVM alert
    body: The researcher describes a potential exploit of about $10.9 million and supplies two suspected theft addresses; this remains a preliminary attribution and estimate.
  - date: Jan 1, 10:45 UTC
    title: Binance Wallet suspends its Relay route and recommends revocation
    body: Binance Wallet says it blocked new approvals to affected contracts, attributes lost funds to Relay custodial contracts and has identified no losses among users of its bridge service. As a precaution, it asks prior approvers to review and revoke relevant approvals through Approval Management. This is the wallet provider’s assessment, not a final Relay loss report.
  - date: Jan 1, 13:48 UTC
    title: Revoke.cash reports no approval-based user-wallet drain
    body: Revoke.cash attributes an approximately $10.9 million hack to Relay’s deposit contract and solver wallet, says its chain review found no user-wallet drain or approval exploitation, and recommends revoking approvals no longer needed. These are its research findings and estimate, not Relay-confirmed final scope.
  - date: Jan 1, 20:01 UTC
    title: Relay estimates losses, mostly solver capital
    body: Relay estimates around $12 million lost, mostly funds used to fill swaps. It says user swaps and bridges completed before the pause were unaffected, repeats that revocation is unnecessary and promises a detailed postmortem without a publication date. Pending transfers and the remaining loss ownership are not resolved by this statement.
  - date: Jan 1, 22:16 UTC
    title: Relay identifies the three chains still awaiting restoration
    body: Its original post confirms Hyperliquid, Bitcoin and Lighter are live again and all chains except TON, XRP and Zero are operational. It is working on those three; this does not establish all-chain recovery, reopened wallet-provider routes or safe reuse of old deposit addresses.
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
  - date: Jan 1, 2027
    title: Relay expands the recovery statement to most chains
    body: The incident title and latest Monitoring text now say most chains have recovered, while remaining chains are still being restored. The overall Full outage label, old-deposit-address prohibition and no-revocation guidance remain. The displayed source clock is unchanged and unzoned; the exact amendment time is not supplied.
checklist:
  - title: Pause new dependent transfers and check pending ones
    hint: Open status.relay.link and its current Relay incident directly. Relay’s January 1 at 22:16 UTC post says all chains except TON, XRP and Zero are operational, including restored Hyperliquid, Bitcoin and Lighter. Check each required chain’s current status and avoid repeated submissions as a workaround. Preserve transaction hashes, source/destination chains, wallet addresses, amounts and timestamps. Its unaffected-transaction statement covers swaps and bridges completed before the pause, not every pending transfer; ask official support about yours. Relay says revocation is unnecessary; see provider precautions below. Do not send to existing Relay deposit addresses; obtain a new address once available through the official service. A reopened chain does not clear the old address. This is deposit-address replacement, not blanket wallet-seed migration. Send missing-transfer hashes to support.relay.link. The earlier one-to-two-hour estimate is superseded by staged restoration, not all-chain completion.
  - title: Use the addresses for investigation, not definitive attribution
    hint: ZachXBT's suspected addresses are 0x04dEa25b8661F1e88b769CF75BD3d33e776D811D and 0xF12f96d0F31614b8Da5853D8Ab8Bf80B2B8d6436. Compare your own transaction records and preserve any relevant hashes for incident response. A transfer or address match alone does not prove an exploit, ownership or total loss; do not treat the approximate $10.9 million as a confirmed customer-loss figure.
  - title: Verify recovery through official channels and reject impostors
    hint: Use relay.link, status.relay.link and support.relay.link rather than unsolicited recovery links. Relay's safety guidance says it has no official Telegram group and will not DM you or ask for a seed phrase. Do not approve new transactions or disclose recovery words to someone promising refunds. Resume integration traffic only after a verified service-restoration update and reconcile affected transactions with support. The general guide also lists relaybridge[.]app, relayprotocols[.]xyz, relay-nft[.]org, relaly[.]link, relayprotocol[.]link and rpcdappfix[.]pages[.]dev; these are earlier phishing examples, not confirmed indicators of this incident, and a match alone does not establish compromise.
  - title: Check your wallet provider’s separate route and approval guidance
    hint: Relay says revocation is unnecessary. Binance Wallet nevertheless asks previous Relay approvers to open Binance Wallet → Approval Management and review/revoke relevant approvals as a precaution; it says its Relay route is suspended and its blacklist prevents new approvals to affected contracts within Binance Wallet. This does not revoke existing approvals or block approvals made through other wallets. Relay chain recovery does not establish that Binance Wallet has reopened that route. Revoke.cash says it found no approval exploitation and recommends revoking approvals no longer needed. These are distinct, attributed recommendations, not proof that every wallet was drained or that revocation completes Relay’s recovery. Use independently verified provider channels, not recovery DMs, and never disclose a seed phrase.
sources:
  - name: Relay original incident history
    url: https://status.relay.link/incidents/01MB841C0G61KF82DE936YAMB6
    primary: true
    says: Confirms an all-supported-chain pause, new swaps/bridges unavailable, additional precautionary measures, company claim that user funds are not at risk and no confirmed restoration time. Later Identified update says the source is identified, a fix is in progress, restoration awaits testing, and users need no action including approval revocation. A later update adds a tentative one-to-two-hour start window, possible per-chain restoration, a saved-deposit-address warning and missing-transfer support instructions. Monitoring first confirms some chains restored, then the latest revision expands that to most chains; others are still being brought back. Check the chain status list. Existing deposit addresses must still be replaced with new ones when available; not all chains are restored.
  - name: ZachXBT original community alert
    url: https://t.me/investigations/382
    primary: true
    says: Preliminary potential exploit estimate and two suspected addresses; full message read through the public embed at the same URL with ?embed=1, timestamped 08:25:14 UTC.
  - name: Relay official anti-impersonation guidance
    url: https://support.relay.link/articles/6781964235-don-t-get-phished-how-to-spot-fake-relay-websites-ads-scams
    primary: true
    says: Lists trusted channels and says no official Telegram group, no unsolicited DMs or seed-phrase requests; general guidance, not incident-specific recovery completion.
  - name: Binance Wallet original Relay security advisory
    url: https://x.com/BinanceWallet/status/2138949817686696135
    says: January 1 at 10:45:50 UTC original post; direct X page returned only a JavaScript shell. Full author text was read through the public copy listed next, not treated as a separate independent source.
  - name: Public copy of Binance Wallet’s original advisory
    url: https://api.fxtwitter.com/BinanceWallet/status/2138949817686696135
    primary: true
    says: Preserves original author, timestamp and full text. Confirms provider route suspension, blocked new approvals, its custody/no-identified-loss assessment and precautionary Approval Management revocation. Mentions a general $1 million protection program for officially announced partners, without confirming Relay eligibility or completed payouts.
  - name: Revoke.cash original Relay findings
    url: https://x.com/RevokeCash/status/2138995798646100283
    says: January 1 at 13:48:33 UTC original post; direct X page returned only a JavaScript shell. Full author text was read through the following public copy, which is the same disclosure origin.
  - name: Public copy of Revoke.cash’s original findings
    url: https://api.fxtwitter.com/RevokeCash/status/2138995798646100283
    primary: true
    says: Preserves original author, timestamp and complete text reporting about $10.9 million, Relay deposit-contract/solver-wallet attribution, no observed user-wallet drain or approval exploitation, and advice to revoke unused approvals. Research assessment, not final Relay scope or technical cause.
  - name: Binance Wallet original December 25 protection-program article
    url: https://x.com/i/article/2136455417509326849
    says: Earlier general program announcement linked from the January 1 notice, not a Relay-specific eligibility or payout decision. Full article read in the next public copy.
  - name: Public copy containing the complete Binance Wallet program article
    url: https://api.fxtwitter.com/BinanceWallet/status/2136459572344738081
    primary: true
    says: Contains the complete December 25 article, initial $1 million budget, qualifying direct losses and officially announced partner condition, five exclusions, future criteria/allocation/vendor lists, voluntary nature and no guarantee of full reimbursement. Same Binance disclosure origin as the original article.
  - name: Relay original loss estimate
    url: https://x.com/RelayProtocol/status/2139089561355534772
    says: January 1 at 20:01:08 UTC; direct X page returned a JavaScript shell. Complete author text read through the following public copy, not independent corroboration.
  - name: Public copy of Relay’s loss estimate
    url: https://api.fxtwitter.com/RelayProtocol/status/2139089561355534772
    primary: true
    says: Preserves official author, UTC timestamp and full text estimating around $12 million lost, mostly solver capital; completed pre-pause swaps/bridges unaffected, no revocation needed, detailed postmortem pending.
  - name: Relay original chain-restoration update
    url: https://x.com/RelayProtocol/status/2139123579048566948
    says: January 1 at 22:16:18 UTC; direct X page unreadable. Complete author text read through the following public copy, the same disclosure origin.
  - name: Public copy of Relay’s chain-restoration update
    url: https://api.fxtwitter.com/RelayProtocol/status/2139123579048566948
    primary: true
    says: Confirms Hyperliquid, Bitcoin and Lighter live again and all chains except TON, XRP and Zero operational, with work continuing on those three.
updated: 2027-01-02
---

Relay confirms an incident investigation and a pause affecting its cross-chain service. Its status page lists 67 affected components, which measures service availability rather than 67 breached networks or a victim count. This is now L4: Revoke.cash reports a hack based on its chain review, and Relay's later statement corroborates a loss in the security incident, mostly solver capital. That evidence supersedes the earlier L3 disruption-only assessment without establishing the technical mechanism or a final loss accounting.

ZachXBT's separate early alert says Relay **appears potentially exploited** on EVM chains, with roughly **$10.9 million** involved. Relay's early statement that user funds are not at risk remains attributed to the team. These early statements did not establish ownership, root cause, final loss or compensation; the later company estimate below adds a preliminary loss and partial ownership assessment. No CVE, software-version fix or universal wallet-revocation step is published in the sources read.

The date-only service updates reflect clocks without an explicit timezone. The research alert's public embed provides an explicit UTC timestamp. Restoration and pending-transfer handling remain followup questions; a service resumption alone would not settle the investigation or loss attribution.

Relay later marks the incident **Identified**: it says the source has been found and a fix is being developed. Service remains paused until the fix is installed and tested, with no confirmed restoration time. Its explicit guidance is that no user action, including approval revocation, is needed. This is the vendor’s response guidance, not publication of the technical cause, a final asset-loss attribution or completed recovery.

The next update keeps services paused and gives only a tentative **one-to-two-hour window to start restoration**, which may change and proceed unevenly across chains. Do not turn that relative estimate into a UTC deadline or a completed-recovery claim. Relay asks users to wait before sending to a saved deposit address and to contact support.relay.link with the transaction hash if a transfer has not arrived. Its earlier funds-safety and no-revocation statements remain vendor claims; final cause and loss attribution are still unresolved.

Relay subsequently says **restoration is underway in stages**, with swaps and bridges not available on every chain yet. It changes the saved-address advice: users must not send to existing Relay deposit addresses and will need a new one once available. Reopening a chain does not clear an old deposit address for reuse. The team still says approval revocation is unnecessary and asks for transaction hashes through official support for missing transfers. This is partial service recovery, not a final technical report, completed all-chain restoration or a confirmed loss attribution.

The earlier **Monitoring** updates confirm that service has returned on **some chains**, with others still being restored. Check the individual chain statuses before using a route; the overall incident still carries a Full outage label and is not resolved. The old-deposit-address prohibition and new-address requirement remain in force. This confirms partial restoration beyond the earlier plan, without establishing all-chain recovery, final cause or asset-loss attribution.

Relay has since revised the incident title and latest Monitoring message to say **most chains are restored**, while work continues on the rest. Verify the particular source and destination chains before resuming; “most” does not identify a confirmed numerical count or mean every route is available. The page still shows Full outage, requires new deposit addresses when available and says no approval revocation is needed. The latest entry retains its earlier bare clock, so the date-only revision is not assigned a newly inferred UTC timestamp. No final technical report or loss attribution accompanies this recovery revision.

**Approval advice differs by source.** Binance Wallet says it suspended its Relay route and blocked new approvals to affected contracts; it asks previous approvers to use **Binance Wallet → Approval Management** to review and revoke relevant approvals as a precaution. Relay restoring most chains does not establish reopening of that provider route. Binance Wallet attributes the lost funds to Relay’s custodial contracts and says it has identified no losses among users of its own bridge service. Separately, Revoke.cash reports an approximately $10.9 million hack, attributes the funds to Relay’s deposit contract and solver wallet, says its chain review found no user-wallet drain or approval exploitation, and recommends revoking approvals no longer needed. Relay’s own no-revocation guidance remains distinct. These are attributed provider/research conclusions; they do not establish Relay’s final cause, ownership accounting, universal user impact or confirmed customer-loss total. Both original X URLs are retained alongside the publicly readable copies actually consulted; each copy is the same evidentiary origin as its original post.

Binance Wallet’s post also refers to a general **$1 million cross-chain protection program** for officially announced partners. It does not establish Relay’s eligibility, a per-user entitlement, a confirmed incident payout or completed compensation. Its linked December 25 announcement, read in full through a public copy, limits support to qualifying direct bridge-security losses on integrated, officially announced partners; detailed criteria, allocation and eligible vendors are to be announced. It excludes price losses, non-bridge events, independently accessed third-party DApps, user-caused seed exposure or mistaken approvals, and losses already fully compensated by the third party. The arrangement is voluntary, budget-limited and does not guarantee full reimbursement. This older program announcement is not evidence of a payout or eligibility decision for the January 1 Relay incident.

In its **January 1, 20:01 UTC** post, Relay estimates total losses of **around $12 million**, **mostly solver capital used to fill swaps**. This is the company's preliminary estimate, distinct from the earlier roughly $10.9 million research estimate, not an amount to add to it. Relay does not identify the ownership of the remainder or publish a final accounting. It says user swaps and bridges **completed before the pause** were unaffected and no approval revocation is needed; this does not clear all pending transfers or establish that every category of user funds was unaffected. A detailed postmortem is promised without a date; technical cause and compensation remain pending.

Its **22:16 UTC** post confirms **Hyperliquid, Bitcoin and Lighter** are live again and **all chains except TON, XRP and Zero** are operational. This narrows the earlier “most chains” statement, while the incident page still carries Monitoring/Full outage. Keep checking the specific route and wallet provider, and retain the prohibition on old deposit addresses until new ones are available. Neither this service update nor the loss estimate confirms completed compensation or all-chain recovery.
