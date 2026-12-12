---
title: Letta Cloud urges BYOK provider-key rotation after suspected encrypted-key access
level: 3
date: '2026-12-09'
tags:
- Letta
- cloud
- API keys
summary: Letta detected anomalous activity on its hosted BYOK systems and believes an unauthorized party may have accessed encrypted LLM-provider keys. Rotate provider connections and, as a precaution, agent secrets. Non-hosted Letta Code CLI and SDK users are outside the stated scope; decryption or abuse is not confirmed.
splash: Letta Cloud users storing BYOK LLM-provider keys or other secrets used or stored by hosted agents.
wipe: Revoke and replace LLM-provider keys stored in Letta Cloud; also rotate agent secrets as a precaution and verify replacement connections.
inTheWild: unknown
inTheWildNote: Letta suspects encrypted-key access; decryption and abuse are unconfirmed.
cves: []
fixed: []
timeline:
- date: Dec 9, 2026
  title: Letta detects anomalous BYOK-system activity and publishes guidance
  body: The company believes encrypted provider keys may have been accessed, notifies upstream LLM providers to invalidate affected keys and recommends customer rotation. No timezone or exact detection time is stated.
checklist:
- title: Inventory hosted provider connections
  hint: Independently open Letta Cloud and its provider-connections settings linked in the original notice. List each LLM provider/account and key stored there. Using the CLI or SDK alone is outside the notice only when it does not use the hosted cloud service.
- title: Revoke and replace provider keys at their issuer
  hint: Use each provider’s independently opened console to revoke the old credential and issue a replacement, then update the Letta Cloud connection and test it. Do not assume encrypted storage, a working connection or upstream notification proves the old key unusable. Letta says it notified providers to proactively invalidate affected keys; it does not announce completed invalidation for every user.
- title: Rotate other agent secrets as a precaution
  hint: Inventory secrets used or stored by hosted agents, revoke/replace them at their issuers and update dependent tools from a trusted environment. Letta says its investigation indicates access was limited to BYOK keys; broader rotation is precautionary, not confirmation every agent secret was stolen.
- title: Review issuer activity and follow the investigation
  hint: As defensive follow-up inspect provider usage/billing and credential activity for unfamiliar calls; preserve timestamps and report anomalies through official support. No victim count, entry flaw, technical IoCs, confirmed decryption or fraudulent charge total is published. An unusual bill alone does not establish the cause.
sources:
- name: Letta original December 9 incident notice
  url: https://www.letta.com/blog/december-2026-security-incident/
  primary: true
  says: Anomalous activity on BYOK systems; possible access to encrypted provider keys; provider and precautionary agent-secret rotation; upstream invalidation request; hosted-only scope. No confirmed plaintext theft or key-abuse count.
---

Letta’s December 9 notice describes **possible access to encrypted BYOK keys**, not established plaintext-key theft or confirmed misuse. The hosted-agent credential boundary and required issuer-side rotation support L3; the notice does not establish internet-wide impact. The suspected relationship to other infrastructure-provider attacks is Letta’s belief, not confirmed common attribution.

The stated scope is Letta Cloud. CLI or SDK users are excluded only if they are not using that hosted service. Rotate LLM-provider credentials and connections; broader agent-secret rotation is the company’s precaution. No final forensic report or software patch threshold is provided.
