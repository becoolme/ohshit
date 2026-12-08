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
  status: Historical CWA minimum; current supported pair is wasmd 0.70.6 / wasmvm 3.0.10.
- product: wasmd 0.61 with wasmvm 3.0.8
  version: 0.61.15
  status: Historical CWA minimum; current supported pair is wasmd 0.61.17 / wasmvm 3.0.10.
- product: wasmd 0.60 with wasmvm 2.3.5
  version: 0.60.9
  status: Historical CWA minimum; current supported pair is wasmd 0.60.11 / wasmvm 2.3.7.
- product: wasmd 0.54 with wasmvm 2.2.9
  version: 0.54.10
  status: Historical CWA fix; the current version guide lists 0.54.x as unsupported. Migrate to a supported line.
- product: wasmvm 3.0 used without wasmd
  version: 3.0.8
  status: Historical CWA minimum; current supported wasmd lines use wasmvm 3.0.10.
- product: wasmvm 2.3 used without wasmd
  version: 2.3.5
  status: Historical CWA minimum; current supported wasmd 0.60 uses wasmvm 2.3.7.
- product: wasmvm 2.2 used without wasmd
  version: 2.2.9
  status: Historical CWA fix; its wasmd 0.54 line is listed unsupported.
timeline:
- date: Sep 28, 2026
  title: CWA-2026-006 patch and sandbox escape publicly disclosed
  body: The advisory describes native execution inside the node process and possible unauthorised token minting. It reports no production exploitation. These are existing patch thresholds, not new December releases.
- date: Nov 30, 2026
  title: Effective date of upload deprecation and bounty-scope change
  body: The later December 7 notice dates the deprecation to November 30. Reports exploitable only through permissionless uploads are no longer paid; earlier reports retain their prior scope, and bugs affecting permissioned chains remain in scope.
- date: Dec 5, 2026
  title: Current maintained release pairs listed in the version guide
  body: The guide lists wasmd 0.70.6 / wasmvm 3.0.10, wasmd 0.61.17 / wasmvm 3.0.10 and wasmd 0.60.11 / wasmvm 2.3.7. It lists 0.54.x as unsupported despite its historical patches. These current pairs supersede the old minima as recommended deployment targets.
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
  hint: The table preserves historical CWA-2026-006 minima; use the current supported pairs in its status notes for deployment, not the old minima. Check go list -m github.com/CosmWasm/wasmd, update go.mod to the chosen supported release, run go mod tidy, commit and repeat the module-version check. Integrations without wasmd must update their wasmvm dependency on the applicable patched line and verify its current support status. Coordinate the consensus-breaking chain upgrade with validators. Match any libwasmvm_muslc.aarch64.a or libwasmvm_muslc.x86_64.a static library to wasmvm. After deployment, run <appd> query wasm libwasmvm-version and compare the loaded version with the chosen release and go.sum (currently 3.0.10 or 2.3.7 on the supported wasmd lines). A historical or backported release does not make a line currently maintained; migrate according to the current support guide rather than relying on a newer-looking binary.
- title: Audit code already stored and addresses retaining upload rights
  hint: The upload gate only checks new uploads. Review stored contracts and revoke unneeded allowlist rights through governance. Restricting code_upload_access or instantiate_default_permission raises the delivery barrier but does not remove the compiler flaw or neutralise an existing malicious contract. The advisory also describes disabling MsgStoreCode, MsgInstantiateContract and MsgInstantiateContract2 to block new delivery; assess application dependencies before such a coordinated change. A restart alone cannot reverse maliciously minted balances. If compromise is suspected, preserve evidence and coordinate chain-specific remediation; no public attack IoCs are supplied.
- title: Separate Hub proposal planning from enacted protection
  hint: The draft keeps instantiate_default_permission at Everybody because existing applications need open instantiation; uploads and instantiation are different permissions. Its future-deployer criteria call for multisig or equivalent upload custody, a separate DAO/multisig contract-admin key and a named security contact/disclosure route. Track actual governance execution before relying on an allowlist. Report bugs affecting permissioned chains through the official bounty program; the November 30 scope change is not a statement that all compiler risks are fixed. Production operators should use the contact listed in the new notice and provide their on-chain parameter, wasmd and wasmvm versions.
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
- name: CosmWasm current maintainer version guide
  url: https://cosmwasm.github.io/maintainers/versions
  primary: true
  says: Updated December 7; lists December 5 supported 0.70.6/3.0.10, 0.61.17/3.0.10 and 0.60.11/2.3.7 pairs, historical versions and unsupported 0.54.x. Supports distinguishing old CWA thresholds from current release/support policy.
---

Cosmos Labs' **December 7 operator warning** changes the recommended deployment posture for CosmWasm chains. It says permissionless uploads were deprecated effective November 30 after numerous severe reports against Wasmer's Singlepass compiler. This is a preventive warning for a mainstream blockchain runtime, rated L3; it is **not a newly observed exploit or a new December compiler patch**.

The cited **CWA-2026-006** was publicly disclosed on September 28. A crafted contract can escape the WebAssembly boundary into the node process and enable unauthorised native-token minting. The attacker must store and instantiate controlled code. Open permissions make that possible for an ordinary funded account; restricted permissions raise the barrier, while code already stored can remain a path. The advisory reports no production exploitation.

Operators need both restricted delivery and a patched compiler. Governance gating does not repair Singlepass, and existing contracts still execute through it. The patch minima above belong to the September advisory; current supported targets are listed separately and require coordinated upgrades. The new notice also changes bounty eligibility for permissionless-only bugs, without excluding bugs that affect permissioned chains.

Cosmos Hub's separate December 7 draft is a governance proposal, with future dates and application compatibility constraints. It does not establish that the Hub or other chains have already restricted uploads. No theft total, victim count or public attack indicators are announced by these sources.
