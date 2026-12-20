---
title: Redis confirms CI credential exposure, theft of some cloud backups and package-key rotation
level: 4
date: 2026-12-16
updated: 2026-12-17
tags: [Redis, GitHub Actions, supply chain, cloud]
ecosystems: [redis]
summary: Redis confirms credentials leaked from internal CI jobs and 8.4 MB of backups were taken from 26 entry-level Redis Cloud databases purchased through third-party services. Redis replaced the APT and RPM signing keys. Redis completed its release review and confirmed its software releases were not altered.
splash: Redis notified owners of affected Cloud backups. Users of packages.redis.io need the replacement signing key.
wipe: Replace the signing key before the next install or update from packages.redis.io. Verify any Cloud backup exposure with Redis Support.
inTheWild: 'yes'
inTheWildNote: Redis confirms CI credential exposure and retrieval of some Redis Cloud backups.
timeline:
  - date: Dec 13, 2026
    title: Attacker accesses a Redis development service
    body: Redis says an attacker entered its test-results service and later used a compromised access key to read stored credentials.
  - date: Dec 14, 2026
    title: Compromised tokens are used in repository activity
    body: Researchers observed malicious workflow changes in nine public repositories and temporary branches in the Redis Cloud Terraform provider repository. Redis confirms execution in internal repositories and says it revoked the compromised GitHub tokens that day.
  - date: Dec 15, 2026
    title: Redis confirms CI suspension across its incident inventory
    body: Redis says it had disabled GitHub Actions across 208 repositories. The count describes containment scope.
  - date: Dec 16, 2026
    title: Researchers disclose the CI incident
    body: Aikido reports notifying Redis. StepSecurity identifies a surviving workflow-run record and finds no evidence that examined release artifacts were tampered with.
  - date: Dec 16, 2026, 16:14 UTC
    title: Redis confirms internal credential and customer backup exposure
    body: Redis confirms retrieval of 8.4 MB of backup data from 26 Redis Cloud databases on its entry-level tier purchased through third-party services. It says the affected database owners were notified.
  - date: Dec 16, 2026, 18:00 UTC
    title: Redis confirms replacement package signing keys
    body: Redis created separate APT and RPM keys and re-signed the currently available APT metadata and RPM packages. It says its official client libraries were unaffected.
  - date: Dec 17, 2026, 23:26 UTC
    title: Redis completes release verification
    body: Redis says its software releases, including Cloud Terraform provider v2.21.0, were not modified. No rollback, pin or reinstall is required for the incident.
checklist:
  - title: Replace the retired Redis package signing key
    hint: Before the next install or update from packages.redis.io, use the Debian/Ubuntu APT or Rocky Linux/AlmaLinux RPM instructions linked in the Redis incident notice. Remove the old Redis key from active trust, configure the new key for the appropriate package format and test that repository or package verification succeeds. Update CI build environments and mirrors that still trust the old key. Verify the replacement fingerprint for your format. APT is 7D18B3118601AE8E7164060C1DAFBC586C45B649 and RPM is 5DAA5A7FCE7450B903D32E3729433865E9392AB4. The retired shared key fingerprint is 54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C. Preserve keys for other repositories and keep package signature verification enabled.
  - title: Resume normal use of verified releases
    hint: Redis says verified releases, including Terraform provider v2.21.0, can stay in service. Resume any incident-specific upgrade holds through your normal process after completing the signing-key change where applicable. Preserve and investigate artifacts that fail signature or checksum verification.
  - title: Check whether Redis Cloud backups were affected
    hint: Verify any notice in your established Redis account or contact Redis Support with your subscription and database IDs. If affected, assess what the retrieved backups contained. Revoke and replace any stored secrets and use your incident response and notification process for exposed data.
  - title: Maintainers should review CI and publishing credentials
    hint: Preserve repository and CI run history. Review the affected repositories listed by StepSecurity and audit cloud, registry and release access. Revoke and replace credentials you confirm or reasonably suspect were exposed. Validate release artifacts and tags before resuming publication.
sources:
  - name: Aikido original investigation
    url: https://www.aikido.dev/blog/redis-github-accounts-compromised
    primary: true
    says: Documents unauthorized repository activity, potential exposure and its release comparison, and links the vendor’s response.
  - name: StepSecurity independent CI and release review
    url: https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline
    primary: true
    says: Identifies a surviving Redis workflow-run record and checks distribution channels and release artifacts.
  - name: Redis incident notice and package-signing update
    url: https://redis.io/blog/security-incident-redis-development-systems-122026/
    primary: true
    says: Confirms internal CI credential exposure, backup retrieval, containment, release review and the two replacement signing keys. Links official APT and RPM migration instructions.
  - name: Redis APT package signing guidance
    url: https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/
    primary: true
    says: Lists old and replacement fingerprints and Debian/Ubuntu key migration guidance.
  - name: Redis RPM package signing guidance
    url: https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/rpm/
    primary: true
    says: Lists old and replacement fingerprints and Rocky Linux/AlmaLinux key migration guidance.
---
Redis traces the incident to December 13 access to its software test-results service and use of a compromised access key to read stored credentials. The next day an attacker used compromised GitHub tokens to modify public and internal repositories. Redis confirms that malicious workflows in internal repositories exposed credentials in job output or files. StepSecurity found a surviving public RediSearch workflow record, which does not establish which public-repository secrets were retrieved. Redis reviewed records for deleted runs and rotated at-risk credentials. It reports replacing the release GitHub App keys for Redis JSON, Redis Time Series and Redis Bloom and reviewing additional cloud, AI service and crates.io credentials.

Redis says an attacker retrieved **8.4 MB** of backups from **26 entry-level Redis Cloud databases purchased through third-party services**. It disabled the storage access key and notified the database owners. It reported no exposure on other Redis Cloud tiers in this notice and did not publish which customer data fields the backups contained.

Redis found reads but no attacker writes or deletions in the December 14 software-distribution audit records it reviewed. It found no confirmed attacker activity in its Docker Hub review through December 15 at 04:55 UTC. Aikido and StepSecurity found no malicious change in the artifacts they examined. Redis’s GitHub audit found that the malicious workflow was never pushed to the Redis Cloud Terraform provider repository.

On December 17 at 23:26 UTC, Redis reported that its software-release review was complete. It found no attacker changes to Redis Open Source, Redis Software, Redis Cloud releases, modules, official container images, client libraries or the Redis Cloud Terraform provider. Redis validated the signature and signed checksums for provider **v2.21.0** and reproduced all 13 published binaries byte for byte from tagged source. Redis said new releases would resume as it restored each release pipeline. Affected database owners should still follow the backup response in the checklist.

At 18:00 UTC on December 16, Redis said it had replaced the previous signing key with separate APT and RPM keys and re-signed the available repository metadata and RPM packages. It described moving signature generation into AWS KMS to keep private keys out of GitHub Actions. People using packages.redis.io should follow the vendor’s replacement instructions before installing or updating again. The confirmed CI credential exposure and customer backup retrieval support L4.
