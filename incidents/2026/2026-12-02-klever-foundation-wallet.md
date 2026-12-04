---
title: Klever cloud breach exposes one Foundation wallet key and transfers 67.76 million KLV
level: 4
date: '2026-12-02'
tags:
- Klever
- cloud breach
- wallet key
- crypto
summary: Klever confirms a cloud intrusion exposed the signing key of one Foundation operational wallet. About 67.76 million KLV was transferred and sold. It closed the entry point and disabled cloud credentials; forensics, rotation and wallet re-keying continue. User keys and protocol exploitation are not implicated by its current findings.
splash: One operational Klever Foundation wallet and part of the project’s cloud environment; user private keys were not involved, Klever says.
wipe: Use official updates; operators should isolate exposed cloud access and wallet signing authority, rotate credentials and reconcile transfers.
inTheWild: 'yes'
inTheWildNote: Klever confirms cloud access, a stolen wallet signing key and unauthorized transfers.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026
  title: Cloud intrusion and Foundation wallet transfer confirmed
  body: Klever says it identified and contained the incident that day. One operational wallet key was obtained; approximately 67.76 million KLV was transferred and sold.
- date: Dec 2, 2026
  title: Entry point closed; further recovery and hardening continue
  body: The project reports the involved cloud credentials disabled. Forensics, credential rotation, operational-wallet re-keying and fund tracing remain ongoing; exchange and law-enforcement contact are among its next steps.
- date: Dec 3, 2026
  title: KuCoin announces a KLV deposit and withdrawal suspension
  body: KuCoin cites essential maintenance without explicitly linking it to this security incident. It gives no reopening date and says no further restoration announcement will follow. The displayed time has no timezone, so only the date is used.
checklist:
- title: Verify incident instructions through official Klever channels
  hint: Read the full @klever_org statement and subsequent official notices. It reports no evidence of a protocol/consensus exploit or direct impact to user funds/accounts, and says user private keys were not involved. Do not give a seed phrase or signing key to a purported recovery agent; the notice does not call for an emergency user-wallet migration or client upgrade.
- title: Check live exchange transfer status before sending KLV
  hint: KuCoin’s December 3 English notice suspends KLV deposits and withdrawals and says it will not issue a separate restoration announcement. Check the live status in its official account or deposit/withdrawal interface before a transfer; do not rely only on a later announcement. This does not establish an all-exchange halt or KuCoin compromise; the notice cites maintenance without an explicit incident link.
- title: Contain affected operational signing and cloud access
  hint: For operators of the affected infrastructure, verify the entry path is closed, disable exposed cloud access and complete credential rotation and wallet re-keying before restoring signing operations. Inventory where the operational key was stored and who could access it; preserve access and signing logs. Klever says this work is ongoing, not completed across every credential.
- title: Reconcile transfers separately from price moves and recovery
  hint: Track the reported approximately 67.76 million KLV transfer and any later returns, freezes or treasury replacements as separate amounts. Klever attributes the price decline to sales and says final loss accounting is still in progress; neither market-cap changes nor token price movements establish a reconciled dollar loss. Its statement publishes no wallet address or transaction hash; do not infer ownership from an unrelated transfer.
- title: Confirm isolation and monitoring before resuming affected workflows
  hint: Operators should review cloud access controls and monitoring and separate operational wallet signing authority from broadly accessible cloud credentials. The project lists stronger isolation, access controls, monitoring, forensics and recovery as next work. Await evidence of completion and later official accounting; tracing funds or planning exchange contact is not proof of return or reimbursement.
sources:
- name: Klever original December 2 security-incident statement
  url: https://x.com/klever_org/status/2128225655435260049
  primary: true
  says: 'Full project statement: cloud intrusion, one Foundation operational wallet key, approximately 67.76 million KLV transferred/sold, closed entry and disabled credentials, ongoing rotation/re-keying/forensics, current user/protocol findings and incomplete final loss accounting.'
- name: KuCoin KLV deposit and withdrawal suspension
  url: https://www.kucoin.com/announcement/en-kucoin-has-temporarily-closed-the-deposit-and-withdrawal-services-of-klever-klv
  primary: true
  says: December 3 English notice cites essential maintenance, suspends KLV deposits/withdrawals and says restoration will not receive a further announcement. No explicit causal link to Klever’s intrusion or reopening date.
updated: '2026-12-04'
---

Klever says an attacker accessed part of its cloud environment and obtained the signing key of one operational Klever Foundation wallet. About 67.76 million KLV was transferred from that wallet and sold. The project identified and contained the incident on December 2. This is a project-confirmed infrastructure and operational-wallet compromise, warranting L4, rather than a conclusion drawn from suspicious transfers alone.

Klever attributes the sharp KLV price decline to those sales, but final loss accounting is still in progress. The token amount is not a reconciled dollar loss, and the statement does not identify a wallet address, transaction hash, affected cloud provider, entry vulnerability or CVE. It also does not confirm returned funds or completed reimbursement.

The project says it has closed the entry point and disabled the cloud credentials involved. Forensics, credential rotation, re-keying the affected operational wallet and further hardening continue. It lists recovery work, fund tracing, possible next steps with exchanges and law enforcement, and stronger isolation, access controls and monitoring. These ongoing actions should not be described as completed key rotation or recovered assets.

According to Klever's current findings, there is no evidence of exploitation of the blockchain protocol or consensus, or direct impact to user funds and accounts. Users' private keys were not involved. These statements describe the investigated scope, not a guarantee about every environment or a reason to trust unsolicited recovery instructions. Ordinary holders should follow official updates; the disclosure does not prescribe a user seed-phrase migration or a client-side patch.


Separately, KuCoin’s December 3 notice suspends KLV deposits and withdrawals for essential maintenance and says restoration will not receive a further announcement. The exchange does not explicitly attribute this to the Klever intrusion. It is not evidence of a KuCoin compromise or an all-network KLV transfer halt. Anyone using KuCoin for a transfer should verify the current official deposit/withdrawal interface, rather than rely solely on this historical notice.
