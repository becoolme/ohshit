---
title: "Unlock warns Base users to revoke Lock approvals after malicious governance takeover"
level: 4
date: 2026-11-29
tags: [Unlock Protocol, Base, governance, token approvals]
ecosystems: [crypto]
summary: "A malicious Unlock DAO proposal on Base transfers control of three upgrade administrators to its proposer. The governance page now shows execution on December 1. Members should revoke Lock token approvals and managers withdraw available funds; a verified total loss is not established by the cited primary sources."
splash: "Unlock users on Base with token approvals to Locks, Lock managers with funds, and the DAO treasury"
wipe: "Revoke affected Base token allowances and verify zero; Lock managers should withdraw available funds to a controlled wallet"
inTheWild: 'yes'
inTheWildNote: "Unlock confirms a malicious proposal; its governance page now records execution"
cves: []
fixed: []
timeline:
  - date: Nov 19, 2026
    title: "The proposal is submitted as an AI and automation initiative"
    body: "The proposal's text describes AI projects, but its calls transfer ownership. This is not the public security-warning date."
  - date: Nov 29, 2026
    title: "The vote passes and Unlock publishes protective instructions"
    body: "Unlock Labs identifies three ProxyAdmin ownership transfers and says the queued proposal cannot be cancelled on-chain. The team asks Base members to revoke payment approvals and Lock managers to withdraw funds, originally by November 30."
  - date: Nov 30, 2026
    title: "Revoke.cash confirms its approval checker is live"
    body: "The maintainer replies to Unlock Labs' request. Its incident entry reports about 130 wallets with active approvals to 64 Locks as of this date, not 130 confirmed victims or a loss figure."
  - date: Dec 1, 2026
    title: "The governance page records execution"
    body: "The proposal is marked Executed. This confirms a governance action, not the owner, cause or final value of every later transfer. The earlier no-funds-taken statement belongs to the pre-execution warning."
checklist:
  - title: "Revoke allowances to affected Locks on Base"
    hint: "Open https://revoke.cash/exploits/unlock-protocol yourself and check every wallet used for Unlock memberships, subscriptions, tickets or certifications on Base (chain 8453). Match both token and Lock spender, revoke the applicable token allowance and verify it reads zero on-chain. Disconnecting a wallet or payment method alone does not change that allowance. Revoke even if the wallet currently holds none of the token; later deposits can be exposed. The original November 30 action deadline has passed; do not treat it as the end of the risk."
  - title: "Lock managers should withdraw available funds through verified controls"
    hint: "Follow Unlock's instruction to move withdrawable Lock funds on Base to a wallet you fully control. Verify the network, destination and transaction effect before signing. The instruction is not a promise that funds are still available after execution; do not fund an affected Lock to test it or use an unsolicited recovery helper. Members should revoke their payment allowances rather than attempt to withdraw someone else's Lock funds."
  - title: "Check the full affected-contract list and preserve transaction evidence"
    hint: "Unlock Labs' original request at https://github.com/RevokeCash/revoke.cash/issues/326 lists all 57 initially identified Lock addresses with nonzero USDC allowances (34 approvals were unlimited); Revoke.cash later lists 64 Locks and additional tokens. Use the full current checker and original list, not a sample. Context addresses: proposer 0xbFb24cC7fF41b42C371f42e299bFa7Ba0394Bc18; Timelock 0xB34567C4cA697b39F72e1a8478f285329A98ed1b; Base USDC 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913. The latter two are protocol/token addresses, not attacker-owned indicators. An address match alone does not prove a wallet lost funds. Save approval, revocation and suspect-transfer hashes without sharing seed phrases."
  - title: "Do not mistake app restrictions for a protocol repair"
    hint: "Unlock merged a dashboard warning, purchase-price-only approvals for new Base crypto checkout, and a block on new Base Lock deployments through its app. Existing allowances and Locks are not revoked or repaired by these changes. The checkout restriction excludes card recurring purchases and the separate Keychain Extend flow; the deployment block does not stop direct contract calls or unlock-js users. Avoid new Base approvals while the upgrade path is disputed, and check official recovery updates. Merge timestamps alone do not establish production rollout or restored governance."
sources:
  - name: "Unlock Protocol original Base security warning"
    url: https://x.com/UnlockProtocol/status/2127171810395574642
    primary: true
    says: "November 29 warning: malicious treasury proposal, potential user-fund exposure, Base-only identified risk, revoke payment approvals and withdraw Lock funds. Full original post read over public HTTP."
  - name: "Unlock Labs request and Revoke.cash maintainer response"
    url: https://github.com/RevokeCash/revoke.cash/issues/326
    primary: true
    says: "Proposer/Timelock/USDC addresses, 57 initial Lock addresses, 34 unlimited approvals, no on-chain canceller, and November 30 checker deployment confirmation. No funds taken was a pre-execution statement."
  - name: "Unlock DAO original proposal and lifecycle"
    url: https://governance.unlock-protocol.com/proposals/73327386406264917599375958929634008537511006772266979341009601958533980137881
    primary: true
    says: "AI/automation description, three ownership calls, vote and lifecycle; now marks the proposal Executed on December 1. Clock times are shown without an explicit timezone."
  - name: "Revoke.cash's incident analysis and affected-approval checker"
    url: https://revoke.cash/exploits/unlock-protocol
    primary: true
    says: "Explains upgradeable Locks and persistent allowances; November 30 count of about 130 wallets/64 Locks and multiple tokens, continuing revocation requirement. Its no-loss text describes when the entry was added, not a current all-clear."
  - name: "Unlock dashboard warning change"
    url: https://github.com/unlock-protocol/unlock/pull/16648
    primary: true
    says: "Merged November 29; identifies the three ProxyAdmins as UP token, Timelock and governor, with warnings on DashboardLayout pages only."
  - name: "Unlock Base checkout approval restriction"
    url: https://github.com/unlock-protocol/unlock/pull/16649
    primary: true
    says: "Merged November 29; purchase-price-only new Base crypto approvals, no automatic renewals there, excludes Stripe recurring purchases and Keychain Extend."
  - name: "Unlock app block on new Base Lock deployments"
    url: https://github.com/unlock-protocol/unlock/pull/16651
    primary: true
    says: "Merged November 29; blocks creation through the app, leaves existing Locks and external direct-contract/unlock-js calls unchanged."
---

Unlock Protocol warned on **November 29** that a malicious DAO proposal on **Base** had passed. The public governance page describes an AI and automation initiative, but the core team's original code change identifies its three calls as transfers of the upgrade administrators for the UP token, Timelock and governor to the proposer. Unlock Labs says the Timelock had no canceller and anyone could execute the queued action once its delay elapsed. The page now marks it **Executed on December 1**. The incident is rated L4 for the vendor-confirmed malicious governance action and recorded execution, rather than an inferred dollar loss.

The danger extends beyond the DAO treasury. Unlock Labs explains that Timelock control gives access to the Base protocol upgrade path, allowing existing PublicLock proxies to be upgraded to code that spends tokens under members' existing approvals. An ordinary membership renewal allowance can therefore matter even without a new wallet signature. The identified risk in the official warning is limited to Base; do not generalize it to every chain or label every Lock address as attacker-owned.

The original developer request counted **57 Locks** with nonzero USDC allowances and **34 unlimited approvals**. Revoke.cash's November 30 entry instead describes about **130 wallets** with active approvals to **64 Locks**, mostly USDC but also UP, WETH, DEGEN and other tokens. These are dated approval snapshots, not confirmed victim counts or a final loss amount. The proposer, Timelock and token addresses have distinct roles. The proposal's three calls carry zero ETH: they transfer authority, not a measured treasury balance.

The official warning asked users to act by November 30. That deadline is now historical, while an unrevoked allowance can still expose future deposits. Use the checker, clear the relevant on-chain allowances and verify zero; merely disconnecting a wallet is insufficient. Lock managers should move any available funds to their own controlled wallet through verified controls. App changes that limit new checkout allowances or block new deployments do not revoke old approvals or recover governance control. The merged dashboard banner also does not cover every app flow.

Earlier primary warnings said no funds had yet been taken. That statement predates the now-recorded execution and must not be presented as a current safety claim. The cited primary materials do not establish a verified final loss, complete recovery, compensation or a repaired Base upgrade path. Media reports of transfers and dollar amounts remain separate from this verified warning and governance record; a transaction alone cannot establish attack cause, ownership or aggregate loss. No CVE or customer software patch threshold is supplied.
