---
title: Compromised GitHub accounts targeted Redis CI across nine repositories
level: 4
date: 2026-12-16
tags: [Redis, GitHub Actions, supply chain]
ecosystems: [redis]
summary: Researchers found unauthorized CI changes in nine Redis-related repositories on December 14. StepSecurity found a surviving workflow-run record, but public evidence does not establish which credentials were retrieved. Neither investigation identified a tampered release.
splash: Redis maintainers and consumers of Redis-related packages, images, modules and Terraform providers should verify recent release artifacts.
wipe: Review recent Redis artifact changes and pin verified digests or checksums. Maintainers should investigate and rotate potentially exposed CI credentials.
inTheWild: "yes"
inTheWildNote: Unauthorized CI changes observed; downstream compromise unconfirmed.
timeline:
  - date: Dec 14, 2026
    title: Compromised accounts target Redis repositories
    body: Researchers observed unauthorized workflow changes in nine repositories and branch activity without those workflow changes in the Redis Cloud Terraform provider repository.
  - date: Dec 16, 2026
    title: Researchers disclose the CI incident
    body: Aikido reports notifying Redis. StepSecurity identifies a surviving workflow-run record and finds no evidence that examined release artifacts were tampered with.
checklist:
  - title: Inventory deployments and verify recent upgrades
    hint: Record installed versions, installation dates, image digests, package checksums and Terraform provider lockfile hashes. Flag Redis-related artifacts installed or rebuilt since December 14. Review release notes and verified source revisions and compare artifacts against known-good hashes from before the incident. Preserve suspect artifacts and deployment logs.
  - title: Pause unverified upgrades
    hint: Pause automated Redis-related upgrades while verifying provenance, using approved images pinned by digest and approved packages pinned by checksum or served from an internal mirror. Review upstream security fixes separately and use your normal change process to approve verified updates. For packages.redis.io, verify any signing-key change through an official Redis channel before trusting a new key.
  - title: Maintainers should preserve CI evidence and rotate at-risk credentials
    hint: Preserve repository audit logs and workflow-specific run history. Compare write access and workflow-environment controls with the affected repositories listed in StepSecurity’s report, audit registry and cloud access, and revoke and replace potentially exposed publishing, signing and automation credentials. Validate artifacts and tags before resuming publication.
sources:
  - name: Aikido original investigation
    url: https://www.aikido.dev/blog/redis-github-accounts-compromised
    primary: true
    says: Documents unauthorized repository activity, potential exposure and the release comparison, and reports notifying Redis.
  - name: StepSecurity independent CI and release review
    url: https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline
    primary: true
    says: Identifies a surviving Redis workflow-run record and checks distribution channels and release artifacts.
---

Two compromised Redis engineers’ GitHub accounts were used in unauthorized repository activity on December 14. One account pushed unauthorized workflows intended to expose CI credentials to nine repositories, including repositories for RediSearch, RedisJSON and RedisTimeSeries. The other account briefly created branches in the Redis Cloud Terraform provider repository. The researchers did not observe the malicious workflow being pushed there. The observed activity depended on access to GitHub accounts with repository write access. The evidence concerns the build and release systems.

Aikido could not confirm a workflow run from the history it examined. StepSecurity subsequently found a surviving run record in RediSearch’s workflow-specific history. That record does not establish whether jobs completed successfully or which credentials were retrieved. StepSecurity identified package signing and artifact publication credentials among those potentially exposed. The public investigations did not establish credential rotation or downstream compromise.

Redis Cloud Terraform provider **v2.21.0** was published during the incident. Aikido traced its source to a merge before the observed unauthorized activity and found no malicious changes in that release. StepSecurity found no tampering in the examined release channels. The confirmed CI compromise and potential exposure of distribution credentials justify L4. The researchers identify no fixed version for this account and CI incident.
