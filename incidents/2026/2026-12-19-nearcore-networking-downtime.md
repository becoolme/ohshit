---
title: NEAR issues two urgent nearcore networking fixes for mainnet and testnet
level: 3
date: '2026-12-19'
tags: [NEAR, nearcore, validators, availability]
ecosystems: [crypto]
summary: NEAR maintainers issued urgent mainnet and testnet fixes for networking flaws that can interrupt node communications. A validator operator reported a traffic flood and slower block production. The project urges node operators to upgrade to nearcore 2.15.3.
splash: NEAR mainnet and testnet operators running nearcore nodes on the 2.15 release line.
wipe: Upgrade to nearcore 2.15.3 and verify peer connectivity, block height and validator duties after restart.
inTheWild: disputed
inTheWildNote: A validator reported a flood. Release notes do not link it to either patched flaw.
fixed:
- product: nearcore mainnet and testnet
  branch: '2.15'
  version: 2.15.3
  status: Urgent security update
timeline:
- date: 'Dec 19, 2026, 08:08 UTC'
  title: nearcore 2.15.2 fixes inbound networking failures
  body: The maintainers warn that a node may stop processing incoming messages and urge an immediate mainnet and testnet update.
- date: 'Dec 19, 2026, 11:18 UTC'
  title: A validator operator reports an overnight traffic flood
  body: Vadim reports disruption to validator peer traffic and says his pool stayed in the active set.
- date: 'Dec 20, 2026, 11:39 UTC'
  title: nearcore 2.15.3 fixes an outbound networking failure
  body: The maintainers mark the second release urgent for both networks and say a node may stop sending messages to peers.
- date: 'Dec 20, 2026, 14:07 UTC'
  title: Operator reports normal production at one upgraded pool
  body: Vadim says zavodil produced all 213 assigned blocks during a later 40-minute flood after applying both updates. The observation covers his pool.
checklist:
- title: Update the running nearcore node
  hint: Identify the neard binary or container your service actually runs. Install the official 2.15.3 release for the 2.15 line through the usual deployment process and restart the node. The maintainers list no protocol or database upgrade for this release. If you run a different release line, verify its support and upgrade path with the maintainers.
- title: Verify connectivity and assigned validator duties
  hint: Confirm the restarted service uses the updated binary or container. Check the version in the node status response or in startup logs. Compare its block height with a healthy peer or trusted RPC and watch peer connectivity, sync lag and missed blocks after restart. Keep network and node logs if disruptions recur and share relevant timestamps with the operator support channel.
sources:
- name: nearcore 2.15.2 original release notes
  url: https://github.com/near/nearcore/releases/tag/2.15.2
  primary: true
  says: Identifies the inbound networking issue and the urgent security release for mainnet and testnet.
- name: nearcore 2.15.3 original release notes
  url: https://github.com/near/nearcore/releases/tag/2.15.3
  primary: true
  says: Identifies the outbound networking issue, urgent update and lack of a protocol or database upgrade.
- name: Validator operator’s December 19 original report
  url: https://x.com/zacodil/status/2134246929508749347
  primary: true
  says: Describes a reported validator traffic flood and the operator’s own pool staying in the active set.
- name: Validator operator’s December 20 original follow-up
  url: https://x.com/zacodil/status/2134651948565463196
  primary: true
  says: Describes the later 40-minute flood and reports all 213 assigned blocks at one upgraded pool.
- name: NEAR node maintenance guide
  url: https://near-nodes.io/maintenance/maintenance
  primary: true
  says: Explains official release sourcing and how node security updates differ from protocol upgrades.
---

NEAR maintainers released two urgent networking fixes for nearcore. Version **2.15.2** addresses nodes failing to process incoming messages. Version **2.15.3** addresses nodes failing to send messages to peers and is the upgrade target for the 2.15 release line. Both releases apply to mainnet and testnet and require neither a protocol activation nor a database upgrade. The notes give no CVE, comprehensive affected-version list, public indicators or technical prerequisites beyond the node networking scope.

Vadim, the operator of the zavodil validator pool, reported slower block production during an overnight traffic flood and later said his upgraded pool produced all its assigned blocks during another flood. That account documents one operator’s observations. The maintainers do not attribute the disruption to either specific flaw in the release notes. The sources do not establish network-wide validator impact, confirmed theft or complete recovery. The operator’s [December 19 report](https://teapawt.net/zacodil/status/2134246929508749347) and [December 20 follow-up](https://teapawt.net/zacodil/status/2134651948565463196) are also available as public copies.
