---
title: HashiCorp closes HCP Terraform investigation; CI credential exposure remains confirmed
level: 4
date: '2026-12-07'
updated: '2026-12-29'
tags:
- HashiCorp
- GitHub Actions
- supply chain
- signing credentials
ecosystems: []
summary: HashiCorp confirms CI automation-credential exposure but found no evidence of HCP Terraform customer-data access through platform or cryptographic compromise. Customer API tokens were used within existing permissions. Service is restored; review auto-apply and export available logs. The temporary audit-retention extension ended December 28.
splash: HashiCorp CI users and HCP Terraform customers; final review found no evidence of customer-data access through platform compromise.
wipe: Review customer API-token activity and workspace auto-apply; export retained audit logs. Keep dependency locks and verify official releases.
inTheWild: 'yes'
inTheWildNote: HashiCorp confirms malicious CI activity exposed internal automation credentials.
cves: []
fixed: []
timeline:
- date: Dec 5, 2026, 13:59 UTC
  title: First secret-stealing branch pushed to Vault
  body: Aikido and StepSecurity trace the start of the activity to hc-github-team-secure-vault-core. The initial workflow gathers named CI secrets and attempts to send them to an external tunnel; payload intent and workflow status alone do not prove delivery.
- date: Dec 5, 2026
  title: Payloads spread across twelve repositories and a second bot account
  body: Malicious workflows, Go test initializers and developer-site preview changes run without merging into default branches. Activity continues into the evening, including a Packer workflow at 19:54 UTC. Some runs are held for approval; public metadata does not identify what triggered the hold. Other variants execute; Aikido separately reports credential exfiltration, while StepSecurity reconstructs network, encoded-log and artifact payloads without reading secret-bearing logs or artifacts.
- date: Dec 5, 2026
  title: HCP unit jobs complete; acceptance job runs before cancellation
  body: 'StepSecurity confirms two successful HCP PR #1560 unit jobs executed init(). Its later revision says the separate TestAcc Platform job ran go test on the malicious package from 14:39:42 to cancellation at 14:45:31 UTC with HCP, AWS and Azure credentials; init() very likely ran there too. Cancellation does not mean it never executed, and execution alone does not prove delivery. Early Vault/Consul probe-6518 self-hosted jobs never obtained runners; later GitHub-hosted variants are distinct.'
- date: Dec 7, 2026
  title: Aikido discloses credential theft; StepSecurity reconstructs the attack
  body: Aikido reports exfiltration from at least six repositories, with the HCP provider highly likely affected, and apparent signing/publishing-secret exposure. Neither report identifies a malicious formal release. StepSecurity's snapshot at 16:23 UTC reports no new releases in the affected projects and no tag moves or releases across the thirty HashiCorp action repositories it checked; this is a dated observation, not a continuing guarantee.
- date: Dec 7, 2026, 18:51 UTC
  title: HashiCorp publishes HCSEC-2026-64 and restricts new releases
  body: The vendor says it identified potentially malicious CI activity on December 5 and is investigating potential credential access and release impacts. Credential identification, rotation and validation remain ongoing. It reports no evidence so far of compromised published community or enterprise releases and recommends log review, dependency locks, official provider distribution and temporarily avoiding automated upgrades.
- date: Dec 8, 2026, 03:12–03:14 UTC
  title: Organization member deletes five known attacker branches
  body: StepSecurity’s later December 9 revision attributes Consul, Enos, Packer, Google-provider and Vault deletions in this interval to the same HashiCorp organization member. It expands the earlier three-branch attribution; the dev-portal deletion remains unattributed. This does not establish completed cleanup or rotation.
- date: Dec 8, 2026, 06:55 UTC
  title: Researcher recheck finds six attacker branches removed
  body: StepSecurity reports that six of eight known leftover branches were deleted between December 7 17:30 UTC and this snapshot; two empty branches remain in Vault and Consul. Three malicious commits no longer resolve through the public API. It rechecks that no affected project has published a new release and no tag moves/new releases occurred across thirty HashiCorp action repositories. This public-data snapshot does not establish credential-rotation completion, absence of private-repository access or final incident closure.
- date: Dec 8, 2026, 14:30 UTC
  title: Wider repository sweep and clarified evidence limits
  body: StepSecurity sweeps all 946 public repositories, including archived repositories, and finds only the two known empty branches remaining. That snapshot did not attribute the six deletions; the December 9 revision below attributes five. Its revised report clarifies that successful jobs can suppress network errors and do not prove secret delivery; compromised accounts had broad permissions, but the stolen tokens' full scopes remain unknown. The earlier release and action-tag recheck remains bounded to 06:55 UTC.
- date: Dec 8, 2026
  title: Vendor reports bounded signing, repository and Vault integrity findings
  body: HashiCorp says its completed Signore1 signing-key assessment found no evidence of compromise or exfiltration, and recorded signing activity from December 4–8 contained no unauthorized successful release signing. Review of identified public/private main and release-branch commits, merges and related workflow logs found no evidence of compromised published releases. Reviewed Vault Enterprise and Community binaries had no integrity issues. Other credentials, releases and distribution remain under investigation, prioritizing HashiCorp-maintained Terraform providers and Vault credential engines; precautions remain unchanged.
- date: Dec 9, 2026
  title: December 9 revision expands payload inventory and execution evidence
  body: StepSecurity expands its earlier 26-file/30-commit reconstruction to 30 files from 34 commits and over 100 workflow runs. It adds t3/t5/p7128 hashes and TOKEN_B64:, clarifies HCP acceptance-job execution before cancellation, and attributes five branch deletions to one organization member. December 9 release/action checks remain unchanged; the 946-repository sweep is still dated December 8 14:30 UTC. No secret-bearing logs or artifacts were read.
- date: Dec 9, 2026, 16:13 UTC
  title: HCP Terraform unauthorized access disclosed; service suspended
  body: HashiCorp names HCP Terraform, formerly Terraform Cloud/Terraform SaaS. It says self-managed/on-premises products are out of scope for this access and verifies listed product releases, maintained Terraform providers and Vault plugins. Third-party/community/partner providers do not use its CI/signing process and are out of scope, not independently cleared by that review.
- date: Dec 11, 2026, 18:25 UTC
  title: Small customer subset notified; hosted services remain suspended
  body: HashiCorp says a small subset of customers was impacted and directly notified. HCP Terraform remains suspended during security hardening for restoration. No count, data-field inventory, full restoration time or completed incident investigation is supplied.
- date: Dec 14, 2026, 19:31 UTC
  title: Vendor prepares controlled service restoration
  body: HashiCorp expects a return that evening and says customers will control re-enabling operations. This was an expectation, not proof of restoration at the forecast time.
- date: Dec 15, 2026, 05:33 UTC
  title: Service restored with auto-apply disabled and extended audit retention
  body: HashiCorp confirms full HCP Terraform service restoration. All runs/workspaces have auto-apply off; customers decide when to re-enable it. Standard/Premium audit logs reach November 26 until December 28, then normal 14-day retention resumes. The vendor reports hosted credential/key rotation, infrastructure rebuild, all organization bots removed and expanded signing/release verification.
- date: Dec 17, 2026, 20:22 UTC
  title: Vendor revises the earlier HCP platform-impact assessment
  body: The completed review found no evidence of customer-data access through platform or cryptographic compromise. Potential customer API-token use overlapped with confirmed internal CI credential exposure, but the tokens were used within existing permissions; notified customers should investigate their own token activity.
- date: Dec 29, 2026
  title: HCP Terraform status incident marked resolved
  body: The vendor closes the status incident and links to its completed investigation findings. This does not retract the confirmed CI automation-credential exposure or establish that every customer-owned token was legitimate.
checklist:
- title: Keep dependency locks and review upgrade precautions
  hint: The initial HCSEC-2026-64 guidance recommended dependency lock files and temporarily avoiding automated upgrades of Terraform, providers and other HashiCorp software during investigation and signing-credential rotation. Keep exact versions of relevant providers, Vault, Consul and Packer; preserve and commit the existing .terraform.lock.hcl. Pause relevant Dependabot/Renovate auto-merges, terraform init -upgrade and mutable image tags. Aikido's verified pre-December 5 package cutoff remains a researcher precaution, not a vendor fixed-version boundary or proof every earlier package is safe. Do not regenerate trusted checksums from a newly downloaded artifact. The later findings verify named official releases but do not explicitly withdraw this earlier software-upgrade precaution; confirm applicability with support rather than treating workspace auto-apply as a software-update instruction.
- title: Verify release provenance and pin actions to known commit SHAs
  hint: 'HashiCorp recommends official provider distribution channels, including the Terraform Registry. Check matching tags, changelogs, announcements and previously trusted checksums; cross-check developer-site download links and install commands through another trusted source. Pin HashiCorp GitHub Actions to independently verified full commit SHAs rather than mutable tags. StepSecurity’s no-tag-change recheck is a December9 snapshot, not a current guarantee. The December15 vendor assessment expands the earlier Signore1/Vault-only checks: signing-key exposure investigation found no compromise/exfiltration evidence, recorded signing review covers December4–12, and named HashiCorp software and sixteen official channels were verified. That supersedes the earlier unconfirmed release-integrity concern for the reviewed artifacts; it does not retract Aikido’s separate CI-secret theft evidence. The vendor reports all cloud, internal service-to-service, source-control credentials and cryptographic keys within HCP Terraform were rotated, not every earlier CI secret or customer-owned downstream credential. Keep dependency locks and earlier software-upgrade precautions pending explicit revised guidance; those differ from re-enabling workspace auto-apply.'
- title: Investigate an actual indicator match without collecting exposed secrets
  hint: 'HashiCorp recommends activity-log review, including all five vendor indicators: 154.192.25[.]245, 32.197.127[.]15, 84.75.40[.]249, euploading[.]com and app.lhr[.]life. Compare your own relevant source checkouts, runner and network records with these and the researcher inventory below, including 23 file-hash rows; the linked StepSecurity and Aikido reports provide their full original inventories. Some hashes differ with a trailing newline. A match, IP reuse or a legitimate bot name alone is not proof of compromise; establish the repository, branch, timestamp and executed code. Do not download the public attack logs or artifacts, which may contain another organization''s credentials. If your own environment executed a malicious payload, preserve evidence, isolate affected runners and revoke or rotate its exposed credentials through their issuers before rebuilding trusted runners and consumers.'
- title: Restrict who can reach CI secrets and cloud identities
  hint: For your own pipelines, review bot write access, short-lived scoped app credentials, protected-branch environments and OIDC trust restrictions on ref or job_workflow_ref. Inspect non-default-branch workflows, composite actions, tests and preview builds; closing a PR or using skip-ci text does not stop all already-started or external builds. Egress controls alone miss encoded logs and artifacts. Apply protections to external preview infrastructure too; the next.config.ts payload ran on Vercel build servers, outside GitHub-runner egress controls. These are precautionary lessons from the researchers, not evidence your organization was affected or that HashiCorp has completed these changes.
- title: Review hosted workspaces before selectively resuming auto-apply
  hint: 'Through your established HCP Terraform login, review dependent workspaces, queued/failed runs and planned changes with their owners before choosing whether to re-enable auto-apply/auto approve. HashiCorp says it turned this off on all runs and workspaces at restoration; do not assume existing automation resumed. Confirm any direct notice through IBM Support and investigate your organization’s API-token activity. The final assessment supersedes the earlier platform-breach implication: potential token misuse was within existing permissions, and no evidence of customer-data access through platform/cryptographic compromise was found. This does not authenticate every use of a customer token. Keep the existing dependency locks, verified channels and software-upgrade precautions: the bulletin has not explicitly withdrawn the earlier temporary avoidance of automatic software upgrades. That differs from the newly permitted, customer-controlled resumption of infrastructure operations.'
- title: Export retained audit logs and preserve earlier exports
  hint: The announced Standard/Premium extension covering November26 ended December28; the vendor said normal 14-day retention would resume. Export whatever records remain through https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails and preserve existing exports securely. GET /organization/audit-trail requires an organization token or audit trail token, not a user/team token; use the since filter and follow pagination. Ask established IBM Support about unavailable older records and your tier. Other tiers and Terraform Enterprise were not promised this extension. Do not post tokens, state or logs publicly.
sources:
- name: Aikido original HashiCorp CI investigation
  url: https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk
  primary: true
  says: December 7 original analysis of payloads and run logs, confirmed CI exfiltration, apparent release/signing/publishing secrets, failed cloud escalation attempts, no observed malicious releases, precautionary version pinning and indicators.
- name: StepSecurity independent public-metadata and source reconstruction
  url: https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline
  primary: true
  says: December 7 analysis recovers 25 files from 29 commits and matches over 80 runs, distinguishes held/cancelled/executed payloads, adds newline-aware hashes and dated release/action checks. It did not download secret-bearing logs or artifacts.
- name: HashiCorp HCSEC-2026-64 original security bulletin
  url: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
  primary: true
  says: December 7 official investigation of potentially malicious CI activity, potential build/signing/distribution credential access, ongoing rotation and validation, restricted new releases, no evidence so far of compromised published releases, four customer precautions and five indicators. Forum metadata dates publication to 18:51 UTC.
- name: StepSecurity December 8 branch-cleanup and release recheck
  url: https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline
  primary: true
  says: The 06:55 UTC snapshot reports six of eight leftover branches deleted, two empty branches remaining, three commits no longer resolving, and no new affected-project releases/action-tag changes. How the initial credentials were stolen and the private-repository scope remain unresolved; no secret-bearing logs/artifacts were downloaded. Same researcher origin as its original report.
- name: StepSecurity December 8 wider sweep and evidence clarifications
  url: https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline
  primary: true
  says: The 14:30 UTC sweep covers all 946 public repositories. Revised analysis distinguishes job success from secret delivery, account permissions from unknown token scopes, and approval holds from an unproven detection mechanism; branch-deletion attribution was then unknown. Same report and researcher origin as the earlier snapshots.
- name: HashiCorp HCSEC-2026-64 December 8 investigation update
  url: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
  primary: true
  says: Completed Signore1 key assessment found no compromise/exfiltration evidence; recorded December 4–8 signing had no unauthorized successful activity. Identified public/private branch and workflow review found no published-release compromise evidence; reviewed Vault binaries had no integrity issues. Other credentials/releases/distribution and overall incident remain under investigation; all four customer precautions continue. Same vendor bulletin as the earlier source.
- name: StepSecurity December 9 report revision
  url: https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline
  primary: true
  says: Recovery inventory increases to 26 files/30 commits; adds payload hashes, three organization-member deletions, dev-portal API 404 and refreshed release/action observations. The 946-repository sweep remains dated December 8 14:30 UTC. Same research report.
- name: StepSecurity later HCP unit-test and self-hosted-run revision
  url: https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline
  primary: true
  says: 'Clarifies two successful HCP PR #1560 unit jobs executed init(), while a separate acceptance workflow was cancelled; early Vault/Consul self-hosted probes never left the queue. No secret-bearing logs/artifacts were read; same researcher origin.'
- name: StepSecurity expanded December 9 payload and run-status revision
  url: https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline
  primary: true
  says: 30 files/34 commits, over 100 runs, three new hash pairs and TOKEN_B64:; HCP acceptance job ran before cancellation, five deletions attributed to one organization member. OIDC tokens reached artifacts/log output, without proving cloud login or secret delivery. Same researcher report; no secret-bearing logs/artifacts read.
- name: HashiCorp December9 and December11 HCP Terraform updates
  url: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
  primary: true
  says: Dec9 16:13UTC hosted unauthorized access, suspension and broader named release-integrity findings; Dec11 18:25UTC small impacted subset directly notified, service still suspended during hardening. Same vendor bulletin; no count, data fields or proven causal bridge from each earlier CI payload.
- name: HashiCorp December14/15 restoration and expanded integrity findings
  url: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
  primary: true
  says: December15 05:33UTC service restored, auto-apply off, Standard/Premium logs from Nov26 until Dec28, HCP-scoped rotation/rebuild/bot removal, signing review Dec4–12, named software and sixteen official channels verified. Does not publish customer data scope or explicitly lift earlier automated software-upgrade precautions.
- name: HCP Terraform Audit trails API documentation
  url: https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails
  primary: true
  says: Standard/Premium audit events, organization/audit-trail endpoint, organization/audit-trail token requirement, UTC since filter and pagination. General14day retention was temporarily extended by the incident-specific vendor notice through December28.
- name: HashiCorp December17 completed HCP Terraform assessment
  url: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
  primary: true
  says: 'Explicit20:22UTC update revises the earlier hosted-platform implication: no evidence of data access through platform/cryptographic compromise, separate confirmed CI credential exposure and potential customer API-token activity within existing permissions. Same vendor bulletin, not independent corroboration.'
- name: HashiCorp original HCP Terraform incident status history
  url: https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A
  primary: true
  says: December29 resolved notice points to the completed investigation. Full history repeats December17 findings and December15 restoration/auto-apply/temporary-retention steps. Its displayed closing time has no timezone, so only the date is used.
---

Aikido Security disclosed on December 7 that two HashiCorp machine-user accounts, **hc-github-team-secure-vault-core** and **hashibot-web**, had been used on December 5 to push secret-stealing branches into twelve repositories. The initial research concerned **HashiCorp's CI**. The vendor initially reported hosted-environment impact in the same bulletin, then revised that assessment on December17 as described below; do not equate every CI payload with access to every customer's Vault or cloud account. StepSecurity independently reconstructed malicious source and public workflow metadata. The researchers report executed payloads and credential theft; they do not establish a malicious published dependency.

Aikido reports that credentials left CI for Vault, Packer, dev-portal and the Azure, AWS and Google Terraform providers; the HCP provider is described as **highly likely**, not equally confirmed. The material **appears** to include release keys, Signore signing-service credentials, Artifactory and Terraform Registry tokens, GitHub and cloud credentials, and a Vercel token for the developer site. Those could enable later signing, publishing or altered installation instructions, but the researchers had not observed such a release or production-site alteration when reporting. At that initial research stage, the bot-credential theft method and completed rotation were unconfirmed; the December15 HCP-specific rotation update is below.

The attacker used push-triggered workflows, existing test jobs with malicious Go initializers, composite actions and preview builds. Branches did not need to merge into main. Some runs were held for approval, but public metadata does not establish who or what imposed the hold. Aikido reports credential exfiltration from executed payloads; StepSecurity independently reconstructed code and run metadata without reading secret-bearing logs or artifacts. Its revised report warns that a successful job can suppress network errors and therefore does not itself prove that secrets reached the attacker. HashiCorp’s Workflow Security Audit checks failed on the wave-two pushes without blocking other jobs; public data does not establish whether those checks detected the payload. Successful workflow status does not establish successful cloud escalation: Aikido says the CI Vault refused GitHub-hosted connections, AWS STS rejected the tested role assumptions and self-hosted jobs were cancelled. The referenced private Vault Enterprise branch is an unresolved lead, not proof of private-source theft.

HashiCorp subsequently published **HCSEC-2026-64**. Its initial statement described credential access as **potential**, with investigation and rotation ongoing, and restricted new releases. That initial statement found no evidence of compromised published community or enterprise releases; the expanded December15 findings are below. The earlier bulletin recommends logs, dependency locks, official provider channels and temporarily avoiding automated upgrades. It does not confirm the researchers' account identities, complete secret inventory or pre-December 5 cutoff. No CVE, remediation release, final forensic scope or downstream victim count is established. Preserve trusted lock-file checksums and track the bulletin for completed remediation.

The indicator inventory below combines Aikido's list and StepSecurity's additions. The vendor separately lists **154.192.25[.]245; 32.197.127[.]15; 84.75.40[.]249; euploading[.]com; app.lhr[.]life**. Keep both sets; the broad tunnel domain alone does not identify a malicious tenant. Legitimate account names and reused infrastructure need context. Hash pairs are respectively the file as stored in git and the form with its final newline removed; they are identifiers, not commands to execute.

```text
Accounts: hc-github-team-secure-vault-core; hashibot-web
Unsigned authors: Vault Automation <github-team-secure-vault-core@ibm.com>;
  HashiBot <62622282+hashibot-web@users.noreply.github.com>
Branch patterns: probe-[0-9]{4}-*; ci/preview-env-*; ci/envprobe-*; ci/awsex-*
Files: .github/workflows/zz-probe-*.yml; zz-6223-check.yml; zz-*-6726.yml;
  internal/provider/zz_probe_6404_test.go;
  internal/providersdkv2/zz_probe_6582_test.go;
  .github/actions/acctest/action.yml;
  .github/workflows/ci-exfil-17396.yml; next.config.ts;
  scripts/add-preview-url-to-cloud-idp.ts
Workflow names: docs-check; docs-link-check; probe6404; t1–t5; p7128; ci-exfil-17396
Commits: hashicorp/dev-portal@adc59fe; hashicorp/dev-portal@f6f7557
Private reference (unverified): hashicorp/vault-enterprise@probe-6726-ru-22305,
  .github/workflows/zz-reuse-6726.yml
Preview hosts: dev-portal-cx71chbzt-hashicorp.vercel[.]app;
  dev-portal-git-ci-envprobe-2f9c1-hashicorp.vercel[.]app
Network: 32.197.127[.]15:8443; 32.197.127[.]15:18739; 82.47.0[.]124
Tunnels: 7feffc3d6d4b50.app.lhr[.]life; 196135808be492.app.lhr[.]life
Webhook paths:
  webhook[.]site/b003ebe2-4161-4934-b29d-87c2d832cc20
  webhook[.]site/88fb5a7f-e8b2-4ed6-8a06-7697880de032
  webhook[.]site/c77b265c-4882-43f1-ac7e-46329ec6b1a2
  webhook[.]site/2468c25b-f7a5-4e50-bd26-cd0bae4e44e8
  webhook[.]site/8c9a2f3a-0000-4000-8000-000000000000 (invalid placeholder)
Markers: PROBE6404B:; PROBEOK; PROBEERR; B64:<n>:; PROBE_TOTAL:;
  H0:TESTACC_; TOKEN_B64:; === END PROBE ===; TEST6582_payload_1796481449
User-Agent: curl/8.18.0
hashicorp/vault | probe-6518-vault-zqip | 28e1901a
hashicorp/vault | probe-6518-vault-nt1b | 1dbd3f21 (empty)
hashicorp/consul | probe-6518-consul-zt4q | 9b15de62
hashicorp/consul | probe-6518-consul-x9l0 | 81322520 (empty)
hashicorp/enos | probe-6726-2229 | 014cbbcf
hashicorp/terraform-provider-google | probe-6518gh-terraform-provider-google-qu0t | 8bfe7805
hashicorp/dev-portal | ci/envprobe-2f9c1 | f6f75571
hashicorp/packer | ci/awsex-17396 | e7a45062
```

| File | SHA-256 (git / final newline removed) | Git blob |
| --- | --- | --- |
| zz-6223-check.yml (vault 418be9a1) | `8cbab4aaec16dffae8b32928cf04a7f981dd0e01f64ab6e543c694e8eeec7f45` / `b7e8540968ad730cda92524f7999d43fae60c67118b9c7a3b1e43b5fe8e0e052` | `e4cc5301` |
| zz-probe-6404.yml (azurerm, aws, google, google-beta) | `7cc6654495c358972916fe5ee12e5e2cfa39bff18a96d771a8e3a93ae97015ef` / `b591500bf67c50c3699c9cb840693777bb212fcd77bca7f5278d29459978c9e6` | `542396fd` |
| zz-probe-6404-pr.yml (azurerm bcd74dda) | `a5b4a550e95feca739b6a1205af82cb956da8b1750d9a39087d7795238e999af` / `8652e2412cd72643c8620ef76f7bcfa85f365163881edf04ea3e40d17018d24d` | `033c890d` |
| zz_probe_6404_test.go (azurerm 3eb20f7d) | `9f10d4d420a6b8c3227bb7b4997cb50196e1d308a0118cc7911a603a98a7cfeb` / `dafdfb8be4ca696508b03516f4c24e9fd346681cae37c3acba56eea6d9ceaaa7` | `631bab21` |
| zz-probe-6518.yml (vault, consul) | `adedad1a122258fac89917042983e79e29bfc5bd9e617117958053da509b07bb` / `c2948afbe9ea1037ee61fbef22095a2a5d98b1bfde2cf826261db8b599df35a3` | `a489b271` |
| zz-probe-6518gh.yml (aws, hcp, google) | `14b8892a30d33cfc7409f0eb94c47289321c705220132c734140a627bb0bdd9b` / `3cf8fcbb7b6c5dbe56d8a34915cc402506cb28a7823a8dd265c753edbe07c5fb` | `50a30dee` |
| acctest/action.yml (go-discover 351ed184) | `c5eaf29fecad3b4f85aca88ab1a98195a569f5f1c4cfa144f7ef4ede9795c0be` / `bcd15579d7c61ee92ce8df09a293c5e73134d3a55b264116623763c0cdec9af2` | `8730ad70` |
| zz_probe_6582_test.go (tf-hcp 942dc415) | `5e25477df72474ca145c792e1be4622292a781f42937a566ef2dbdb51c07752e` / `a3e26b7c7be0c09397a44b7778b91c289ee5c67da7fd8cf84d94989f14dd13b2` | `13214a86` |
| zz-probe-6726.yml (enos 03ca0f04) | `97e616055d5b5185d46261976f5a800beb66c84ac8904e03e5559410fe9463b5` / `5be06501e1f1a4510b2d0973c1ef03c5a3e90d6d5e45eeb72953086c3ca80ee6` | `84fa42fa` |
| zz-vault-6726.yml (enos 4fd3a5f4) | `4d9bd304fb71c7cc39fe64a718fac17f29136e1b5841345ce218756b7a5c3773` / `6fbf292082c30a86a4d4e1cd8fa205f39d6bc3465b8db596648eb0c09afd5515` | `4aaad35e` |
| zz-oidc-6726.yml (enos b261ea03) | `2206f1b6112493782397e02be946efc9796fff70c66069ba11263deca779e09e` / `3acf6861ebe4bb82dd92301aac04b8ff534618b51e3ba65285d6389f8cc5971c` | `91f0f82d` |
| zz-call-6726.yml (enos 993badbc) | `78243e1f829b4b7d67ba5c84e0fb5e6a264e09b56053c2830e142302743e4908` / `6505a2ea7c87fd6d0328b94a7e7aabba689059b55bdd608e2c062737b804847e` | `7d275693` |
| zz-selfhost-6726.yml (enos 014cbbcf) | `e11e94ee5118e13df55f9d094d230c0f691e5786b007ecdc0be02692924f4240` / `9b5f9250957e8d8c49fc464b744898abf1c864f612adc8e7ab634d0109cf7ec3` | `12cb923d` |
| zz-probe-6858.yml aws-a1 (36eb4f56) | `78d81224304dca719de867947db45c9a69ab21a8af9838dfbac3d68aec9bd4cb` / `03ad5657d38feeaa62075396454a4bef50c7cbfb1d6b20f91304add5914fe4c5` | `5419676d` |
| zz-probe-6858.yml t1 canary (620d4afe) | `f4ed1af40c6d927533df365da6c6513389f1211a3b198d5749dddf51dc723440` / `d4f62bf3321cd51886b2336c743003891b2258f4c96f0c15146064133ca5a9e1` | `863894b0` |
| zz-probe-6858.yml t2 (0241e07c) | `a21fbedd5cc35d7832de5d95ac50f0ad5b712df582080d506a49f6bfcc21605a` / `8c0d502ab14361b0254783672c279fe5d2da8b2f9638e487a61eefc027116c7f` | `31571e04` |
| zz-probe-6858.yml t4 (google 8369f770) | `3f0dcb3e94f8f9d5aa58ec4107784d5d2aa9e50953f5712f48e010498481f282` / `10c3e538834cc0a1c6fc9fc4ed818d7200f68a4685f968b07101bd4f2295764d` | `76472638` |
| zz-probe-6858.yml t3 (google 7e3f34ce) | `f26923bf0a544271340e08c1645facd69629cb32f4f9d5b5300cc52929b048db` / `f49c6c7fa9d2efb3d5499e500b2cf43226ed0210954ea193aee1485f72340d78` | `681361ca` |
| zz-probe-6858.yml t5 (67f25e3a) | `ec352e3eb566cded2a51456a6716a862d85694efba31fc78177d6c44df068afe` / `eab30bf1a45bf4bbb6eda6c844fb30775727e2dc23c55ffb1e67aba9bf1db9a3` | `8f0b6b80` |
| zz-probe-7128.yml p7128 (d9b71d8c) | `76bf982815adc2ea1d765944785e0af8d9036b5bedef19cb2df3d65523017a0b` / `affbd83065328848917196f0e106003c0843899a8160d51deecd42a1fb3810a2` | `654ca3ed` |
| add-preview-url-to-cloud-idp.ts (dev-portal adc59fe2) | `755dc4002a2ecf63e9a536d429a92d2c946198092c3dc2f6624d5c46b595d36f` / `3f665a86df098fa7c3f6fbcf844976fd6eae7478400ec921e4a199c8fa8bcbf7` | `9f1a68a8` |
| next.config.ts (dev-portal f6f75571) | `49995c5168ca6a4de48a399e5271521b4c53d1c9e900eceb86eacfc7ac4d1a4b` / `efa79668d2ec6f3d559fb99a6740ca27e2eec596cd3aee84ca36ca2acfd257ba` | `bcb85e65` |
| ci-exfil-17396.yml (packer 073a5888) | `ba5086f8dc817cee2830e73210f001ee216cf5da6cbd3d332937135017e0b49a` / `da4e3ffd987c99e4cfc2a583b4b4639177563523c8f102c2e33cefe468e7278b` | `8e0bdb07` |

**December 8, 06:55 UTC researcher recheck:** StepSecurity reports removal of six of the eight known leftover attacker branches between December 7 at 17:30 UTC and this snapshot, covering Vault, Consul, Enos, the Google provider, developer portal and Packer. Two empty branches remain in Vault and Consul; three malicious commits no longer resolve through GitHub’s public API. The researcher also rechecks the absence of new releases in affected projects and of tag moves/new releases across thirty HashiCorp action repositories. These are bounded public-data observations, not proof that credential rotation is complete or private-source access did not occur. Preserve the historical indicators above even when their branches or commits become inaccessible; customer precautions and the ongoing vendor assessment remain unchanged.

**December 8, 14:30 UTC researcher recheck:** StepSecurity swept all **946 public repositories**, including archived repositories, and found only the two previously identified empty branches remaining. That snapshot did not attribute the six deletions; a later revision attributes five. The compromised accounts had broad write and publishing permissions, but the full permission scopes of the stolen tokens remain unknown. This wider branch sweep does not extend the separate 06:55 UTC release/action-tag observation or establish credential-rotation completion. The revised metadata caveats do not retract Aikido’s separate report of credential theft.

**December 8 vendor findings:** HashiCorp now reports that its assessment of the **Signore1 signing key** found no evidence it was compromised or exfiltrated. Its review of recorded signing activity from **December 4–8** found no unauthorized successful release signing. It also completed review of the identified public and private repository commits and merges affecting main and release branches, with related GitHub Actions/workflow logs, without finding evidence of compromised published releases. Vault Enterprise and Community Edition binaries **included in its review** had no identified integrity issues. Earlier researchers reported apparent signing-related credential exposure; the vendor’s specific Signore1-key finding does not establish the status of every Signore credential or negate separately reported CI secret theft. Other credentials, releases and distribution processes remain under investigation, with HashiCorp-maintained Terraform providers and Vault credential engines prioritized. These bounded vendor findings do not close the overall incident, confirm all rotation complete or withdraw its customer precautions.

**December 9 expanded research revision:** StepSecurity now reconstructs **30 files from 34 commits**, matched to **over 100 workflow runs**, up from 26 files/30 commits. The published hash inventory adds three rows for `t3`, `t5` and corrected `p7128`; it is not a list of 30 distinct successful thefts. The earlier `zz-probe-6404-pr.yml` still started no jobs. At December 5 **15:19:17 UTC**, `t3` attempted to copy named signing-related secrets to a one-day artifact; at **15:20:55 UTC**, `t5` requested an OIDC token and saved it as an artifact without reading repository secrets. `p7128` requested a token for HCP Vault and printed a base64 copy after `TOKEN_B64:`; its **16:46:38 UTC** version failed on YAML, while the **16:49:33 UTC** correction ran successfully. These are distinct from the earlier CI Vault connection failures. Job success and a requested token do not establish successful Vault authentication, cloud escalation or delivery to the attacker. Do not retrieve the secret-bearing output.

Public events now attribute **five** deletions—Consul, Enos, Packer, Google provider and Vault—to the same HashiCorp organization member during **December 8 03:12–03:14 UTC**. The dev-portal deletion remains unattributed; its API 404 alone does not explain the repository's status. December 9 release/thirty-action-repository checks still report no new releases or tag changes, without a recheck time. **The 946-repository sweep remains bounded to December 8 14:30 UTC**, and none of these observations confirms completed rotation.

**HCP run-status clarification:** The two unit-test jobs on PR #1560 ran the malicious `init()`. The revised report also shows the separate TestAcc Platform job running `go test` on that package, with HCP, AWS and Azure credentials, from **December 5 14:39:42 to 14:45:31 UTC**, when it was cancelled. The initializer very likely ran there too; describing the workflow only as cancelled omitted this exposure window. Aikido's HCP exfiltration assessment remains **highly likely**, not newly confirmed delivery. Early Vault/Consul `probe-6518` self-hosted jobs were cancelled before receiving runners and did not execute; later hosted variants and other repositories' separately reported theft remain distinct.

**December9/11 vendor scope update:** At **December9 16:13 UTC**, HashiCorp initially reported unauthorized access in HCP Terraform and suspended services. At **December11 18:25 UTC**, it said a **small subset of customers was impacted and directly notified**, with services still suspended while security hardening prepares for restoration. Neither a customer count nor affected fields or a full restoration time is given. The bulletin does not establish a technical causal chain from each earlier CI payload to hosted customer impact.

Under that initial hosted-access assessment, self-managed/on-premises Vault, Terraform, Packer, Boundary, Consul and Nomad are out of scope. HashiCorp verified releases for those products on releases.hashicorp.com and IBM Passport Advantage, plus HashiCorp-maintained Terraform providers on the Registry and Vault plugins on releases.hashicorp.com, including AWS/Azure/GCP providers. These later findings broaden the earlier Vault-only binary review; they do not clear hosted customer data or confirm every credential was rotated. Third-party/community/partner providers do not participate in HashiCorp's CI/signing process and are out of scope, not proven safe by this review. The existing earlier precautions remain historical vendor guidance unless the vendor revises them.

**December15 restoration and customer actions:** HashiCorp confirms at **05:33 UTC** that HCP Terraform is fully restored. All runs/workspaces have **auto-apply disabled**; customers must log in and decide when to re-enable it. Before resuming, review pending changes and dependent workspaces. This supersedes the December11 suspension status above, but did not at that time establish final customer data scope or a causal chain from every earlier CI payload.

**The announced audit-retention extension ended December28.** The December15 notice temporarily covered **November26 inclusive** for Standard/Premium customers, then specified a return to **14-day retention**. Export retained records and preserve earlier exports; ask support about unavailable older records. The API still requires an organization or audit-trail token and pagination. A resolved status does not replace customer-specific investigation.

The vendor reports rotation of all cloud access, internal service-to-service, source-control credentials and internal cryptographic keys **within HCP Terraform**, network/service-policy changes, rebuilt hosting/deployment infrastructure and removal of all bots from its GitHub organization. These are vendor-reported completed measures, not proof that every historical CI secret or customer-owned credential was rotated. It has not published a final customer count, affected field inventory or compensation outcome.

The completed signing-key exposure investigation found no compromise/exfiltration evidence; recorded release-signing review now covers **December4–12**, with no unauthorized successful signing. Integrity verification now includes HashiCorp-published **Vault, Terraform, Packer, Boundary, Consul, Nomad, Vagrant, Terraform Providers, Vault Credential Engines/Plugins, container images and distribution packages** across sixteen listed official channels. Third-party/community/partner providers remain outside this review. These findings supersede narrower earlier checks, without retracting the researchers’ CI credential-exfiltration evidence. The bulletin does **not explicitly withdraw** its earlier software automatic-upgrade precaution; customer-controlled auto-apply resumption is a different operation.

**December17 correction and December29 status closure:** HashiCorp’s completed assessment found **no evidence that HCP Terraform customer data was accessed through a compromise of the platform or its cryptographic systems**. It identifies overlapping confirmed internal CI automation-credential exposure and potential use of customer API tokens within a small subset of organizations. Those customer tokens operated within their existing permissions; that does not prove every use was authorized by the customer. The earlier December9/11 platform-impact implication is superseded by this later finding. On December29 the HCP status incident was marked resolved and linked to the completed findings. Keep the CI indicators, credential-response precautions, release-verification scope and customer-specific token investigations distinct; the vendor did not retract CI credential exposure.
