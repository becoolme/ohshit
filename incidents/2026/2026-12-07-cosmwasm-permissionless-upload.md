---
title: Cosmos Labs warns chains to restrict CosmWasm uploads after critical compiler reports
level: 3
date: '2026-12-07'
tags: [CosmWasm, Cosmos, Wasmer, configuration, sandbox escape]
ecosystems: []
summary: Cosmos Labs now recommends restricting CosmWasm contract uploads to governance or trusted accounts after critical Singlepass reports. Upload restrictions do not patch the compiler or neutralise stored malicious code. The December 7 guidance describes a deprecation effective November 30; the cited sandbox escape was disclosed in September.
splash: CosmWasm chains allowing arbitrary contract uploads, especially those still using compiler versions affected by CWA-2026-006.
wipe: Restrict uploads through chain governance, audit stored contracts and coordinate the matching wasmd/wasmvm patch upgrade.
inTheWild: 'no'
inTheWildNote: The cited advisory reports no production exploitation; this is preventive guidance.
oneLiner: An ordinary funded account can deliver a malicious contract to an exposed compiler when upload and instantiation permissions allow it.
cves: []
fixed:
- product: wasmd 0.70 with wasmvm 3.0.8
  version: 0.70.4
- product: wasmd 0.61 with wasmvm 3.0.8
  version: 0.61.15
- product: wasmd 0.60 with wasmvm 2.3.5
  version: 0.60.9
- product: wasmd 0.54 with wasmvm 2.2.9
  version: 0.54.10
- product: wasmvm 3.0 used without wasmd
  version: 3.0.8
- product: wasmvm 2.3 used without wasmd
  version: 2.3.5
- product: wasmvm 2.2 used without wasmd
  version: 2.2.9
timeline:
- date: Sep 28, 2026
  title: CWA-2026-006 patch and sandbox escape publicly disclosed
  body: The advisory describes native execution inside the node process and possible unauthorised token minting. It reports no production exploitation. These are existing patch thresholds, not new December releases.
- date: Nov 30, 2026
  title: Effective date of upload deprecation and bounty-scope change
  body: The later December 7 notice dates the deprecation to November 30. Reports exploitable only through permissionless uploads are no longer paid; earlier reports retain their prior scope, and bugs affecting permissioned chains remain in scope.
- date: Dec 7, 2026
  title: Cosmos Labs publishes operator guidance and a Hub governance draft
  body: The new notice recommends restricted uploads and continued compiler patching. A separate Hub draft proposes an upload allowlist while preserving instantiation of existing open code. It is a proposal, not a completed parameter change.
- date: Dec 14–21, 2026 (scheduled)
  title: Proposed Hub submission and voting window
  body: The forum draft plans on-chain submission on December 14 and voting ending December 21, with execution conditional on passage. Other chains require their own governance or authority process.
checklist:
- title: Restrict new uploads through your chain's authorised process
  hint: Review the on-chain code_upload_access parameter. The new guidance recommends ACCESS_TYPE_NOBODY for governance or the designated wasm authority only, or ACCESS_TYPE_ANY_OF_ADDRESSES for a short trusted list. ACCESS_TYPE_EVERYBODY permits arbitrary accounts. On most chains x/gov is the authority and validators must pass a proposal; changing a local file is not evidence the chain parameter changed. Verify the enacted on-chain value. The Hub draft is not an automatic change for your chain.
- title: Apply the existing matching compiler patch with validators
  hint: The table lists CWA-2026-006 patch pairs, not a fix for permissionless upload itself. Check go list -m github.com/CosmWasm/wasmd, update go.mod to the appropriate patched line, run go mod tidy and commit. Coordinate the consensus-breaking chain upgrade with validators. Match any libwasmvm_muslc.aarch64.a or libwasmvm_muslc.x86_64.a static library to wasmvm. After deployment, run <appd> query wasm libwasmvm-version and compare 3.0.8, 2.3.5 or 2.2.9 with the intended line and go.sum. Unsupported lines receive no patch; migrate to a maintained line rather than assuming a newer-looking binary is sufficient.
- title: Audit code already stored and addresses retaining upload rights
  hint: The upload gate only checks new uploads. Review stored contracts and revoke unneeded allowlist rights through governance. Restricting code_upload_access or instantiate_default_permission raises the delivery barrier but does not remove the compiler flaw or neutralise an existing malicious contract. The advisory also describes disabling MsgStoreCode, MsgInstantiateContract and MsgInstantiateContract2 to block new delivery; assess application dependencies before such a coordinated change. A restart alone cannot reverse maliciously minted balances. If compromise is suspected, preserve evidence and coordinate chain-specific remediation; no public attack IoCs are supplied.
- title: Separate Hub proposal planning from enacted protection
  hint: The draft keeps instantiate_default_permission at Everybody because existing applications need open instantiation; uploads and instantiation are different permissions. Its future-deployer criteria call for multisig or equivalent upload custody, a separate DAO/multisig contract-admin key and a named security contact/disclosure route. Track actual governance execution before relying on an allowlist. Report bugs affecting permissioned chains through the official bounty program; the November 30 scope change is not a statement that all compiler risks are fixed.
sources:
- name: Cosmos Labs December 7 operator guidance
  url: https://cosmos.network/blog/deprecating-permissionless-cosmwasm-contract-upload
  primary: true
  says: New guidance describes the November 30 deprecation and bounty change, two restricted-upload settings, critical Singlepass reports, existing patch thresholds, audit of stored code and continuing advisories. It does not announce exploitation or a new patched release.
- name: CosmWasm original CWA-2026-006 advisory
  url: https://github.com/CosmWasm/advisories/blob/main/CWAs/CWA-2026-006.md
  primary: true
  says: September 28 public disclosure; affected/patched wasmd and wasmvm lines, attacker upload/instantiation prerequisites, fund-minting risk, no reported production exploitation, configuration limits, exact patch pairs and runtime-library verification.
- name: Cosmos Labs Hub upload-permission governance draft
  url: https://forum.cosmos.network/t/proposal-make-cosmwasm-code-upload-on-the-cosmos-hub-permissioned-again/17702
  primary: true
  says: December 7 draft proposes an upload allowlist, preserves open instantiation for applications, gives future-deployer criteria and tentative December 14 submission/December 21 vote-end dates. Existing code and compiler patching remain relevant; no completed vote is claimed.
---

Cosmos Labs' **December 7 operator warning** changes the recommended deployment posture for CosmWasm chains. It says permissionless uploads were deprecated effective November 30 after numerous severe reports against Wasmer's Singlepass compiler. This is a preventive warning for a mainstream blockchain runtime, rated L3; it is **not a newly observed exploit or a new December compiler patch**.

The cited **CWA-2026-006** was publicly disclosed on September 28. A crafted contract can escape the WebAssembly boundary into the node process and enable unauthorised native-token minting. The attacker must store and instantiate controlled code. Open permissions make that possible for an ordinary funded account; restricted permissions raise the barrier, while code already stored can remain a path. The advisory reports no production exploitation.

Operators need both restricted delivery and a patched compiler. Governance gating does not repair Singlepass, and existing contracts still execute through it. The patch pairs above belong to the September advisory and require coordinated upgrades. The new notice also changes bounty eligibility for permissionless-only bugs, without excluding bugs that affect permissioned chains.

Cosmos Hub's separate December 7 draft is a governance proposal, with future dates and application compatibility constraints. It does not establish that the Hub or other chains have already restricted uploads. No theft total, victim count or public attack indicators are announced by these sources.
