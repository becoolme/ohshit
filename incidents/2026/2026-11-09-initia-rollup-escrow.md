---
title: Initia postmortem revises November intrusion path and confirms restored escrow backing
summary: Initia traces its November incident to Celatone, old cloud snapshots, Anvil and CI credentials. Its December 15 report says the November 20 restart returned retained assets and the Foundation restored escrow backing. The $3.27M taken, $2.16M returned and $1.04M top-up are distinct; this does not establish recovery from the separate December 16 incident.
splash: The five Anvil-hosted rollups and their Initia L1 escrow; infrastructure credentials and some service databases were also exposed.
wipe: Check current notices before transfers; reconcile November escrow restoration separately. Operators must rebuild trust and replace exposed credentials.
inTheWildNote: Initia confirms forged November escrow transfers; later restoration does not undo theft.
level: 4
date: '2026-11-09'
tags:
- Initia
- IBC
- cloud credentials
inTheWild: 'yes'
timeline:
- date: Nov 8, 2026, 14:35 UTC
  title: Later report identifies the first successful entry
  body: The December 15 report places command execution in Celatone at Alles Labs before the previously described Anvil/cloud-key stage; this is not a new public-disclosure date.
- date: Nov 9, 19:30 UTC
  title: Initia discloses a rollup-infrastructure issue
  body: The team says rollups have paused. The L1 was still operating and the team had not identified a funds impact at that point.
- date: Nov 10, 06:18 UTC
  title: Validators halt the L1
  body: The halt follows discovery of unauthorized IBC escrow transfers.
- date: Nov 10, 16:43 UTC
  title: Initia publishes its preliminary attack chain and asset figures
  body: The team describes cloud and hosting credentials, five affected rollups, the retained L1 balance and restoration plans.
- date: Nov 20, 2026, 02:17:56 UTC
  title: November restart returns retained balances
  body: Initia L1 resumes under initiad v1.4.13. The restart returns balances retained at the attacker address, replaces two blocked LayerZero withdrawals and removes forged records. This is historical November recovery, not a current safe-version recommendation.
- date: Nov 20, 2026, 06:27–06:47 UTC
  title: Foundation funds the remaining escrow shortfalls
  body: Nine Foundation-funded transfers restore the five escrow accounts. Proposal 99 reopens their light clients at 07:40; transfers begin at 07:42 and all five routes are open by 09:53. A November 22 reconciliation finds no shortfall.
- date: Nov 26, 2026
  title: New Noble-route USDC.n transfers close
  body: Governance proposals 101/102 close new USDC.n transfers in both directions. Do not infer that every old bridge route remains available after restoration.
- date: Dec 15, 2026
  title: Full infrastructure postmortem corrects the preliminary account
  body: Initia publishes the Celatone/snapshot/Anvil/CI chain, completed November backing restoration, data-access limits and completed versus ongoing hardening. Its announced rebalance-profit claim deadline is December 24 23:59 UTC, not an open-ended compensation offer.
checklist:
- title: Check current notices before resuming any integration
  hint: Keep deposit, withdrawal and queued-transfer hashes; reconcile each rollup and channel against current Initia notices. The report establishes a November 20 restart, while the separate December 16 incident has later notices. Do not use the November recovery as clearance to resume today. New USDC.n transfers on Noble were closed in both directions on November 26.
- title: Rebuild the credential chain, including snapshots and residual access
  hint: Operators should preserve cloud IAM, snapshot, GitHub, Anvil, Cloudflare and IBC records. Inventory long-lived keys in old disks, snapshots and CI; revoke every exposed credential, deploy key, SSH key and derived service token. Rotating the first cloud key did not end access in this case. Initia reports a new cloud organization, short-lived CI identities separated for review/apply, isolated validator infrastructure, new repositories and disabled deploy keys; apply equivalent least-privilege controls to your own environment before restoring trust. Anvil API was deliberately not redeployed and Celatone verification was deprecated.
- title: Verify signing and state recovery rather than only restarting nodes
  hint: The November restart used initiad v1.4.13, new rollup/operator keys and two attestors per affected rollup, with light clients requiring more than two thirds voting power. That historical version is not a current security recommendation after later incidents. Preserve and compare rollup state against trusted L1 checkpoints. Pausing a sequencer or replacing cloud credentials alone does not remove the L1 trust granted to an already stolen signing key.
- title: Reconcile returned balances, replacement issuance and Foundation funding
  hint: Use the report’s per-token/per-escrow tables and Appendix B top-up transactions. About $2.16M retained on Initia was returned; about $0.07M of blocked LayerZero withdrawals was replaced; the Foundation funded about $1.04M at the report’s historical prices. These are separate from about $0.6M that left Initia. The report says full November backing was restored, not that law enforcement recovered every stolen asset. The announced LP rebalance-profit claim deadline, December 24 23:59 UTC, has passed; ask official support about any remaining eligibility rather than assuming claims are still open. Never share private keys or recovery phrases with compensation agents.
- title: Use the complete published evidence without inferring guilt from a match
  hint: Preserve cloud/GitHub access records and escrow/signing history. Appendices A/B of https://raw.githubusercontent.com/initia-labs/audits/main/initia_infra_exploit_post_mortem_261215.pdf list 13 role/escrow addresses and 27 transaction references, including attack transfers, restoration and top-ups; use the complete lists and their stated roles. A match alone does not prove compromise or make a recipient an attacker. The report gives no network-IP/C2 list. Retain evidence securely and contact security@initia.xyz; do not fetch exposed credentials or private repository data.
sources:
- name: Initia November 9 notice, public copy
  says: Reproduces the rollup pause notice and initial assessment of user funds.
  url: https://teapawt.org/initia/status/2119875372183703612
  primary: true
- name: Initia L1 halt notice, public copy
  says: Reproduces the validator halt time and preliminary escrow findings.
  url: https://teapawt.org/initia?filter=posts
  primary: true
- name: Initia technical update, public copy
  says: Reproduces the preliminary intrusion chain, escrow movements, outbound assets and recovery intent.
  url: https://teapawt.org/initia/status/2120195620442910943
  primary: true
- name: Initia December 15 full November 9 infrastructure postmortem
  url: https://raw.githubusercontent.com/initia-labs/audits/main/initia_infra_exploit_post_mortem_261215.pdf
  primary: true
  says: Official audit-repository PDF, publication date and all times explicitly UTC. Replaces preliminary entry chain; reports completed November 20 escrow restoration, exact asset/outflow/funding distinctions, data-access limits, all 13 addresses/27 transaction references and completed versus ongoing hardening. Not the December 16 event.
updated: '2026-12-30'
---

Initia’s **December 15 postmortem replaces the preliminary November 10 entry story**. The first successful command ran in Celatone’s contract-verification service at acquired company Alles Labs on **November 8 at 14:35 UTC**. The report says the attacker reached its cloud environment and old disk snapshots, and believes an Anvil administrator credential came from those snapshots. Anvil then exposed rollup/operator keys and a GitHub token. Privileged CI checks exposed further credentials, including an organization-owner Google Cloud key. The earlier cloud-key/private-node description captured a later stage. The report does not establish a link to the October 23 incident.

The affected rollups were **cabal-1, civitia-1, echelon-1, strat-1 and yominet-1**. Their stolen signing keys enabled **21 forged transfers** from L1 escrow even after the rollups stopped. The report retains the approximately **$3.27M taken** and **$2.16M left on the halted L1** estimates. It records outbound 597,246 USDC.n through Noble, 8,012 USDC through Injective, 13,380 TIA and 71 milkTIA; two LayerZero withdrawals were blocked. The attacker sold INIT on Initia, but no INIT was created and its supply did not change. User accounts were not the source of the forged escrow transfers. Confirmed theft keeps this incident at L4.

**November recovery is completed in the report, rather than merely planned.** Initia L1 restarted on **November 20 at 02:17:56 UTC**. The restart returned retained balances and replaced two blocked LayerZero withdrawals, valued at about $0.07M. The report says both original LayerZero messages were burned and cannot be delivered again. Nine Foundation-funded transfers between 06:27 and 06:47 restored the remaining escrow shortfalls, about **$1.04M** at the report’s historical prices. That top-up exceeds the roughly $0.6M moved off Initia because INIT had been sold below the valuation basis. Dollar figures use the November 10 basis, including INIT at $0.2131 and no market value for xSLP. The November 22 per-token reconciliation found no shortfall. Foundation support was one-off and without admission of liability; it is distinct from recovery of stolen funds by law enforcement, which remained under investigation.

Initia reports rebuilding in a new cloud organization, replacing credentials and rollup keys, validating state before restart and adding attestors. Anvil’s API was not redeployed. External-review recommendations, endpoint/log monitoring, hardware sign-in keys and remaining old-organization closure were still in progress at publication. Five service databases were copied onto an attacker-controlled machine; the report cannot establish whether those copies left it. They contain wallet addresses and user-entered labels, without email/phone/password fields. Which private repositories were copied is also unknown.

The November 26 Noble-route restrictions and the announced **December 24 at 23:59 UTC** LP rebalance-profit deadline limit the recovery instructions; the deadline has passed and no extension is established here. This is historical recovery from the November 9 infrastructure incident. It does **not** resolve the [separate December 16 MoveVM incident](/incidents/initia-movevm-impersonation/) or establish the network’s current availability. Use later official notices before initiating transfers.
