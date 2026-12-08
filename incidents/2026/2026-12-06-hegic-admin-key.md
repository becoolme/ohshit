---
title: Hegic confirms operational key compromise after an estimated $1.88M drain
level: 4
date: '2026-12-06'
tags:
- Hegic
- Arbitrum
- private key
summary: Hegic confirms that manager.hegic.eth’s operational private key was compromised. Decurity’s Defimon Alerts estimates about $1.88M drained from protocol pools. Hegic says its separate main treasury is safe and promises compensation; payment and a recovery plan are not yet established. Follow its conditional HEGIC holding instructions.
splash: Hegic protocol pools on Arbitrum and affected Stake’n’Cover participants and token holders; a privileged operational key was compromised.
wipe: Follow Hegic’s conditional holding/contact instructions, preserve position records and await a verified recovery plan; compensation is still a promise.
inTheWild: 'yes'
inTheWildNote: Hegic confirms the compromised operational key; Decurity reports observed pool payouts.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026 · 16:18 UTC
  title: Decurity reports a privileged drain
  body: Defimon Alerts estimates about $1.88M from approximately 1.58M USDC.e and 300K USDC. It describes a long-standing admin granting a role to an attacker contract, followed by forced protocol-pool payouts on Arbitrum.
- date: Dec 7, 2026 · 09:26 UTC
  title: Hegic confirms operational key compromise
  body: The project identifies manager.hegic.eth as compromised, says the separate hegic.eth main treasury is safe, promises compensation and supplies conditional instructions for HEGIC holders.
- date: ~ This week, announced Dec 7
  title: Postmortem and recovery plan promised
  body: Hegic says it will publish both this week. This is a future commitment, not evidence that recovery or compensation has completed.
checklist:
- title: Follow the holder instructions that apply to your activity
  hint: Hegic asks anyone who has not bought, sold or transferred HEGIC on or after December 6, 2026 to leave HEGIC untouched while recovery is underway. Anyone who bought, sold or transferred after the incident should contact HegicOptions on Discord through the project’s established channels. Preserve transaction and position records; verify the channel independently before sharing information.
- title: Audit privileged access before restoring operations
  hint: Protocol operators should review DEFAULT_ADMIN_ROLE grants and the compromised operational authority. Decurity describes setBenchmark(), replenish() and withdraw() on OperationalTreasury and grantRole()/payOut() on CoverPool. Revoke unauthorised roles and replace compromised privileged credentials through an authorised recovery process. These are response steps, not confirmation that Hegic has completed them.
- title: Correlate all published transaction references
  hint: 'On Arbitrum: admin 0xf15968a096fc8f47650001585d23bee819b5affb; attacker 0x41ffa7d9cd039c3e13e9d1286939d81c399a6275; OperationalTreasury 0xec096ea6eb9aa5ea689b0cf00882366e92377371; transaction 0xe6e46bf88ed3f03d39a8848a2af4e976840ee35d778f7488eebb238cad48bd49. The report gives only the CoverPool prefix 0xd47ef934…, not a complete address. A match alone does not prove individual wallet compromise or quantify your loss.'
- title: Separate estimated loss, treasury assurances and compensation
  hint: The roughly $1.88M is Decurity’s estimate, not an independently reconciled final loss. Hegic’s safety statement concerns hegic.eth, distinct from the affected OperationalTreasury contract. Compensation includes a separate November 17 incident, but neither an aggregate combined loss nor completed payments is established here. Await official eligibility and recovery details; never provide a seed phrase to an unsolicited recovery contact.
sources:
- name: Decurity Defimon Alerts original analysis
  url: https://x.com/DefimonAlerts/status/2129611466630140270
  says: Researcher reports the Arbitrum role escalation and forced payouts, approximately $1.88M estimate and transaction references; read through the public embed and full public copy.
  primary: true
- name: Full public copy of Decurity’s analysis
  url: https://teapawt.org/DefimonAlerts/status/2129611466630140270
  says: Preserves the complete original research and expanded transaction links. Same evidentiary origin, not independent confirmation.
  primary: false
- name: Hegic original security-alert thread
  url: https://x.com/HegicOptions/status/2129870226003263576
  says: Project confirms manager.hegic.eth private-key compromise, distinguishes its main treasury and gives compensation, conditional holding/contact and future-plan statements.
  primary: true
- name: Full public copy of Hegic’s alert and replies
  url: https://teapawt.org/HegicOptions/status/2129870226003263576
  says: Full thread preserves the three project replies; compensation and a postmortem/recovery plan are commitments, not completed actions.
  primary: false
---

Hegic confirms that the private key for **manager.hegic.eth**, used for daily operations, was compromised. Decurity’s Defimon Alerts disclosed an Arbitrum drain on December 6, estimating approximately **$1.88M**, comprising about 1.58M USDC.e and 300K USDC. The observed privileged payouts and project confirmation support L4; the estimate is not an independently reconciled final loss.

Decurity describes an admin address holding `DEFAULT_ADMIN_ROLE` since 2022 granting that role to an attacker-deployed contract. The attacker then used privileged OperationalTreasury and CoverPool functions to force payouts from protocol pools. This is a protocol operational-key incident; the sources do not establish theft of each holder’s wallet key, the initial key-exposure method or an attacker identity.

Hegic says its separate **hegic.eth main treasury is safe**. That project assurance does not mean the affected OperationalTreasury contract was untouched. Hegic promises compensation to Stake’n’Cover participants and token holders, including people affected by the separate November 17 incident. Neither completed compensation nor a combined loss across both incidents is established by this thread.

The holder advice is conditional: people who have not bought, sold or transferred HEGIC on or after December 6 should leave it untouched during recovery; those who transacted after the incident should contact HegicOptions on Discord. The project promises a postmortem and recovery plan this week. No verified completed remediation, CVE, patched software version or payment process is supplied.
