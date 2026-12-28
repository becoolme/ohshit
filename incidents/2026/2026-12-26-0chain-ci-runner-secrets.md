---
title: 0chain CI jobs delivered secrets to new self-hosted runners; compromise remains unconfirmed
level: 3
date: 2026-12-26
tags: [0chain, GitHub Actions, CI, credentials]
summary: StepSecurity found 17 successful jobs across 13 0chain repositories that loaded 73 distinct secret names and wrote values to runner-local files. Account takeover, runner ownership and third-party access remain unproved. Two later SSH-persistence attempts did not run. Maintainers should rotate secrets and audit runners and accounts.
splash: CI secrets in the 13 named repositories, reachable through internal workflow pushes and self-hosted runners; downstream compromise unverified.
wipe: Rotate affected CI secrets, secure involved accounts, remove unknown runners and rebuild any affected machines you own.
inTheWild: disputed
inTheWildNote: Secret-dumping jobs ran; takeover and unauthorized access remain unconfirmed.
timeline:
  - date: Dec 21, 2026
    title: Secret-dumping jobs run across 13 repositories
    body: StepSecurity identifies 17 successful jobs between 08:42 and 15:47 UTC, loading 73 distinct secret names and writing values under /root/zz_*.b64 on new self-hosted runners.
  - date: Dec 22, 2026
    title: First later SSH-key attempt is closed without running
    body: system_test pull request 1172 opens at 15:52:29 UTC and closes at 15:52:43 UTC. StepSecurity says its job was not approved and never started.
  - date: Dec 26, 2026
    title: Public security warning precedes closure of a second pending attempt
    body: s3-migration pull request 157 opens at 12:16:47 UTC. StepSecurity's public issue 158 at 15:12:58 UTC asks maintainers not to approve it. It closes at 20:39:11 UTC; the researcher reports no job started.
  - date: Dec 28, 2026
    title: Researcher publishes the complete analysis and exposure scope
    body: StepSecurity describes the successful local secret writes, blocked later attempts and unresolved attribution. It has not confirmed secret rotation or removal of the new runners.
checklist:
  - title: Inventory and rotate secrets from the affected repositories
    hint: Maintainers should review system_test, zs3server, zboxcli, 0dns, gosdk, HelloWorld-iOS, 0chain, zwalletcli, rclone_zus, dex_subgraph, s3-migration, HelloWorld-Android and blobber. Treat delivered values as exposed and replace/revoke cloud credentials, GIT_TOKEN, signing keys, SSH keys, server passwords, registry/API tokens and wallet/config material through their issuers. Update legitimate consumers and verify old credentials fail. The 73 figure counts distinct names, not unique credential values. gosdk, zboxcli, zwalletcli and rclone_zus also had contents-write GITHUB_TOKEN permissions during a job; those temporary tokens expire when the job ends, but review repository changes made while they worked. No compromised release or customer-wallet loss is established.
  - title: Audit the accounts and registration of new runners
    hint: Review organization/repository audit records for runner registration, permissions and activity from guruhubb, service-0chain and aslamovyura. The researcher considers takeover likely but unproved, and linkage to the third account weakest. Revoke suspicious sessions, tokens and SSH keys, reset affected passwords and require strong MFA for administrators. Determine who registered the zz runners and who controls blobber6, blobber7 and blobber10; labels or hostnames alone do not prove machine ownership.
  - title: Correlate the complete published markers with authorized activity
    hint: 'The report publishes account, workflow, runner, file, log, SSH and commit markers, not an external exfiltration destination. Check .github/workflows/zz_*_exfil.yml, zz_w104_066.yml, w168-015.yml; /root/zz_*.b64; runner names zz-w70-* through zz-w80-*; labels zz*, including zzw75a and zzw80a; machines blobber6, blobber7 and blobber10; log markers W104_066_JOB_START, W168_015_KEY_INSTALLED and W168_015_MARKER_20261226; SSH comments zz-bulk-2026-12-19 and w168-015-20261226. Fingerprints are SHA256:6ipFcVySPPEZjzMev55DRNp1WhoLXLIiBXuDhiAHI9I (1172) and SHA256:BNQnEwXko/1aDyXLyWtbUsORACtbCHuqd1V5hXp3wos (157). Commit markers are gosdk eb44b2e3f17d, 0chain 9b6de8684ec2, system_test 630325953b5e and s3-migration a505b29cb85c. Use the original report for its full evidence table. Correlate timestamps, account authorization and server records; a marker match alone does not prove compromise. Do not download public secret-bearing logs or artifacts to investigate.'
  - title: Remove unknown runners and investigate machines you own
    hint: Disable unrecognized runner registrations and preserve authorized audit evidence. Treat a runner that executed unknown code as compromised and rebuild owned machines from a trusted baseline. Review /root/.ssh/authorized_keys, runner program files, .credentials, .credentials_rsaparams, Runner.Worker.orig and *w99* traces. The two reported SSH-key workflows did not run; a key comment or pending job does not prove persistence was installed. Check for other entry routes and resulting credential use. A green job and absent outbound upload do not make local secret writes safe.
  - title: Gate future workflow and runner access
    hint: Restrict administrator privileges and runner groups to approved repositories/workflows. Put deployment and signing secrets behind environments with branch rules and required reviewers. Require approval for all outside contributors and read workflow changes before approving. Remove self-hosted runners from public repositories where feasible. Set default GITHUB_TOKEN permissions to read-only and alert on new self-hosted runner registrations. External-PR approval blocked the two later attempts, but did not protect secrets requested by workflows pushed inside repositories.
sources:
  - name: StepSecurity original December 28 analysis
    url: https://www.stepsecurity.io/blog/0chain-ci-incident-self-hosted-runner-secrets
    primary: true
    says: Reports successful runner-local secret writes, all 13 repositories, 73 distinct names, indicators, blocked later attempts and defensive actions, while explicitly leaving takeover, ownership and theft unproved.
  - name: StepSecurity public security warning in issue 158
    url: https://github.com/0chain/s3-migration/issues/158
    primary: true
    says: Public security warning created December 26 at 15:12:58 UTC; asks maintainers not to approve pull request 157 and says details were emailed privately. Supports the first public disclosure date, not proof of successful theft.
  - name: s3-migration pull request 157 public metadata
    url: https://github.com/0chain/s3-migration/pull/157
    primary: true
    says: Confirms the external-fork pull request's creation and closure on December 26 and that it was not merged. Execution outcome comes from the researcher's analysis, not closure alone.
  - name: system_test pull request 1172 public metadata
    url: https://github.com/0chain/system_test/pull/1172
    primary: true
    says: Confirms the December 22 creation/closure times and fork origin; does not independently establish whether a job executed.
---

StepSecurity's December 28 analysis finds **17 successful CI jobs in 13 0chain repositories**, loading values for **73 distinct secret names** on December 21. These counts are the researcher’s observations and remain independently unverified. The workflows wrote base64-encoded values to local files on newly introduced self-hosted runners; the report describes no upload step or public secret dump for this wave. Whoever controls a runner's disk can read those files, so an outbound-network rule alone would not contain that exposure.

The researcher suspects an account takeover and newly registered attacker-controlled runners, but explicitly cannot prove either. The repository owner might have authorized the December 21 runs, although the researcher considers that explanation unsafe. Hostnames do not establish whether the machines belonged to 0chain. No third-party reading of the files, compromised release, customer-wallet theft or downstream loss is confirmed. This remains L3 for a significant, documented CI-secret exposure with disputed malicious attribution.

Two later fork pull requests tried to install SSH persistence or inspect runner secrets. The report says neither job started; they are attempts, not confirmed persistence. A **public security warning on December 26** establishes the disclosure date used here; the broader technical report followed December 28. Disclosure to maintainers is not proof of completed rotation, account recovery or runner cleanup. The observed first wave used branches inside the repositories, so outside-contributor approval did not apply. Its workflows requested secrets without naming an environment. Registering a runner requires repository or organization administrator rights; who actually registered these machines remains unknown. Base64 does not encrypt the written values. Operators must investigate both access rights and the machines receiving their CI secrets.
