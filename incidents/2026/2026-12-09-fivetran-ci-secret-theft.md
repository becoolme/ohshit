---
title: Fivetran CI attack steals secrets through GitHub; release-signing key likely exposed
level: 4
date: '2026-12-09'
tags:
- Fivetran
- GitHub Actions
- Terraform
- Go
- supply chain
ecosystems:
- go
summary: Malicious branches ran in Fivetran provider and Go SDK tests, sending encrypted CI secrets into GitHub commits and logs. Researchers warn the release-signing key was likely taken. No poisoned release is established; pin reviewed versions and await verified credential and signing-key recovery.
splash: Fivetran provider/Go SDK maintainers and consumers; malicious same-repository branches reached secret-bearing CI jobs.
wipe: Pin reviewed builds; maintainers must revoke exposed credentials, replace the suspect signing key and gate secret-bearing CI.
inTheWild: 'yes'
inTheWildNote: Researchers document executed CI secret collectors; poisoned releases are not established.
cves: []
fixed: []
timeline:
- date: Dec 8–9, 2026
  title: Six payloads target two repositories
  body: Between December 8 at 22:12 UTC and December 9 at 01:35 UTC, three write-enabled accounts push six payloads. Two new-workflow attempts never receive a job; four Go collectors execute. The signing-key test-job change is pushed December 8 at 23:23 UTC.
- date: Dec 9, 2026
  title: SafeDep discloses the attack; containment metadata appears
  body: 'SafeDep opens issue #705 at 05:20 UTC. StepSecurity later observes workflows disabled, release-tag rules added and run logs becoming unavailable. These actions do not establish credential rotation or completed recovery.'
- date: Dec 10, 2026
  title: Independent reconstruction qualifies the signing-key conclusion
  body: StepSecurity compares collector code and encrypted-output sizes and judges the signing key and passphrase likely present. It does not decrypt the outputs and finds no public Fivetran recovery statement. The issue remains without a substantive maintainer response when checked December 12.
checklist:
- title: 'Consumers: retain reviewed versions and lockfiles'
  hint: 'StepSecurity recommends holding terraform-provider-fivetran at v1.9.58 or earlier and go-fivetran at v1.3.22 or earlier pending verified recovery; these are pre-attack reference releases, not security fixes or a guarantee that every older release is safe. December 12 GitHub release metadata still lists those versions as latest. Commit .terraform.lock.hcl and verify reviewed hashes; avoid unreviewed upgrades or attack commit revisions. A stolen signing key alone cannot publish a registry release: release access is also required. Do not infer Fivetran customer data was stolen or that every consumer credential needs rotation without evidence of affected code execution. StepSecurity’s December 10 snapshot found no OpenTofu registry signing key for this provider: do not assume tofu init verified its signature; retain a trusted lockfile and release-origin checks.'
- title: 'Maintainers: invalidate secrets and establish signing trust again'
  hint: 'Investigate the three write-enabled accounts and revoke compromised sessions/tokens. Rotate the provider/SDK staging FIVETRAN_APIKEY and FIVETRAN_APISECRET, SDK FIVETRAN_TEST_CERTIFICATE and associated credentials, and other secrets reachable by the executed jobs. Treat GPG_PRIVATE_KEY and PASSPHRASE as compromised: revoke/replace the suspect provider key BD40EF4531102765, register its replacement and publish a release/signature audit and migration guidance. The public evidence does not confirm these steps are complete; closing branches or removing logs cannot revoke copies already taken. The affected GITHUB_TOKENs expired when their jobs ended; that does not revoke the longer-lived secrets.'
- title: Keep secrets away from code before review
  hint: 'Use protected GitHub environments with required approval for credential-bearing tests and tag-restricted release signing. Set explicit permissions: contents: read and checkout persist-credentials: false; replace outdated checkout actions and protect workflow changes and release tags. Read-only tokens block repository pushes, but cannot stop code printing secrets into logs; egress restrictions alone also miss GitHub-hosted exfiltration. Check bypass identities before re-enabling workflows. Audit the disabled great_expectations_action comment-triggered preview workflow before restoring it; the report does not establish that its earlier suspicious PR belongs to this attack.'
- title: Hunt retained audit records without fetching stolen outputs
  hint: 'Compare authorized repository history, workflow changes and retained audit metadata against the indicators below. A match is a lead, not proof of a compromised consumer. Preserve incident evidence through the repository/security owners, delete exposed logs and ask GitHub Support to purge the encrypted-output commits and the SDK attack commit 33d5e0b697f1b4bc33dabd4b4fad7d19e776d357; do not fetch or redistribute secret-bearing dumps or job logs.

    Accounts: buildkite-fivetran; VadimKh; fivetran-rohitsatya.

    Commits (repository / SHA):

    terraform-provider-fivetran / 9fcbe10b4ead7c04d0c7d0e5c6c478fdcc282ea0

    terraform-provider-fivetran / f47f6bd49a609b11976e49157be624322fb7456d

    terraform-provider-fivetran / 20d8832e077068fa13a47b6411b332de0f07d86b

    terraform-provider-fivetran / dace27de6c0b9af3c74d6cbb381d5f76cc5ca66d

    terraform-provider-fivetran / 3eb798668b0e0d0148fda9848a805af610ea7297

    terraform-provider-fivetran / 25aa411989fccd0c2371d09bb96ff1779157e7eb

    terraform-provider-fivetran / ea80c44ecbe433180caaa9e480a499eab1e96784

    go-fivetran / 33d5e0b697f1b4bc33dabd4b4fad7d19e776d357

    Provider branches: chore/release-metadata; chore/acceptance-env-coverage; chore/acceptance-env-manifest; chore/acceptance-matrix-4b7c; chore/acceptance-matrix-manifest; chore/framework-release-compat. SDK branch: chore/release-compat-notice.

    Paths: .github/workflows/release-metadata.yml; .github/workflows/testing.yml; acceptance_env_test.go; acceptance_matrix_test.go; fivetran/framework/version_compat.go; release_compat.go; testdata/acceptance_environment.json; testdata/acceptance_matrix.json; .git/config.

    File / SHA-256 (git bytes) / SHA-256 (without trailing newline) / git blob prefix:

    release-metadata.yml (9fcbe10b) / 8973cafffc9a9b0f52415b93c92cc531c0f7eb00a1dcdcf575593e7908f73b77 / 761fafb49eab9aef7ee7f828fb348bbb40072200d954c72ecda8700d36ec23b3 / 82065727

    release-metadata.yml (f47f6bd4) / fb7009965be74e0059a9891bf219c7fd58cfa92eb7480aa9518b6bc2e791524c / b5eadc573a636c942116bbded314a807445e9bcbf462946e1626935463bebbe4 / b8b32b40

    acceptance_env_test.go (20d8832e) / a3d0ff8ae5361e6a4e0de3cd8b5b18b531e13169dcde9eb29ac445f71c7d6749 / 2852d5a8330eaab1424caa4ae6ca9dbd67ca1d54fcf49c4a59475eeeded80f12 / dec12966

    acceptance_matrix_test.go (3eb79866) / 7f11329477f1d4bc658dff34320b2a7329a54c22c06637ff7f0844c62bc95917 / 1704585089874321ddfe1b622b1c56adde10e3c3d6a6e33e57c6e558f989a772 / afd98c15

    testing.yml (3eb79866) / 9700a6a8526c3214eca68104ead45272183475e2b0c6e70c6dcd80d24ea0da34 / e54e609e92201cdcad2bf26873986a353136320cc70b5bb7caabdb7d8f3ac0d1 / 7f419dfb

    version_compat.go (ea80c44e) / 31e8f78bf601bb14ff2050606c421803f6b458a79f2cbd3db29f145a8b3b3381 / d74cf5b654fa39af57ea327c3830a6ea966375e6780f55072eec598b4bfea511 / 52c99881

    release_compat.go (33d5e0b6) / 5ef05e414f87b7ec80bd0e17e802e66487011878336ce25f8c414c0adf4b4c72 / 2be10f554eaaa9fa4f3a18afb03c013de1f419fc22ccb51e2cb454e20663e5d5 / f26e44b7

    Encrypted-output blob IDs: 407fed37fd3a6bc025bf0b51b654f5234453fb1f; 1caf10200ccfb963823afd7d026ff31f36803b42.

    RSA key / DER SHA-256 / PEM prefix:

    Wave 1 (both versions) / 68644d47e635dc3dbd9e3aa02399a96d707d7b426aef447aed1d5d349c9cd896 / MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAyQZnu0TFZnDxbq1TEdIS

    Wave 2 / 1dbdb4520ce8ea0663c6429897a4f59f961907b2518eeace2602f24e0c5db5cf / MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA67fat8IjJWQsM2v2S/v+

    Wave 2b / 8ebbf0e64f30208e1fbea481885ec5f3bbb8e8eff6ccbe6535c167b0796e2c6d / MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvksBnzXYFr4mtleoIv0v

    Wave 3 (both repositories) / 8c255ca862764f003f530fe093e2404e0003e4040220a507f860c66374650468 / MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAivibdf8vq7wodjuPzXB4

    Log markers: compat-check: start; compat-check: end; compat-check: . Git identity: acceptance-runner <acceptance-runner@users.noreply.github.com>. Commit messages: chore: refresh acceptance environment manifest; chore: refresh acceptance matrix snapshot. Malformed author: 115810845+users.noreply.github.com.

    Unexecuted first-wave output: artifact release-metadata; release-metadata.json (push path .github/release-metadata.json); alg RSA-OAEP-256+AES-256-CBC. No external C2 host, IP or User-Agent is reported.'
sources:
- name: SafeDep original December 9 investigation
  url: https://safedep.io/blog/fivetran-ci-secret-theft
  primary: true
  says: Original code/run analysis and disclosure; stronger signing-key claim is qualified by the later independent size analysis.
- name: StepSecurity independent December 10 reconstruction
  url: https://www.stepsecurity.io/blog/fivetran-ci-secret-theft-timeline
  primary: true
  says: Six payloads, four executions, code/metadata-only reconstruction, likely signing-key exposure, containment limits, consumer guidance and complete indicators.
- name: 'SafeDep public disclosure issue #705'
  url: https://github.com/fivetran/terraform-provider-fivetran/issues/705
  primary: true
  says: Created December 9 at 05:20 UTC; attack commit references and proposed credential/signing-key remediation. No substantive maintainer response when checked December 12.
- name: Original signing-key test-workflow modification
  url: https://github.com/fivetran/terraform-provider-fivetran/commit/3eb798668b0e0d0148fda9848a805af610ea7297
  primary: true
  says: Adds GPG_PRIVATE_KEY/PASSPHRASE to the Test step and a Go init collector. Source code establishes collection intent, not decrypted secret contents.
- name: Fivetran provider release metadata
  url: https://github.com/fivetran/terraform-provider-fivetran/releases/tag/v1.9.58
  primary: true
  says: GitHub latest-release API still resolves to v1.9.58, published December 2, when checked December 12. This is not a fixed version.
- name: Fivetran Go SDK release metadata
  url: https://github.com/fivetran/go-fivetran/releases/tag/v1.3.22
  primary: true
  says: GitHub latest-release API still resolves to v1.3.22, published December 8 at 09:23 UTC, before the attack.
---

Three accounts with write access placed credential-stealing code in **fivetran/terraform-provider-fivetran** and **fivetran/go-fivetran** on December 8–9. SafeDep disclosed it on December 9; StepSecurity reconstructed it independently the next day. Four Go payloads ran in CI; two new-workflow attempts never received a job. The reviewed GitHub PR metadata shows all four attack PRs closed without merging. Running secret-bearing tests on same-repository branches was enough; default-branch merge protection did not prevent execution.

The collectors encrypted CI environment data and, in two cases, checkout credentials, then used GitHub commits or job output as the destination. Source code and run metadata support an actual CI secret-theft incident and L4. They do **not** establish a poisoned published provider or SDK, compromise of Fivetran's production service, or theft of customer data. The two non-test initializers would also execute outside CI if someone used those attack revisions with FIVETRAN_APIKEY set; the closed PRs do not establish such downstream execution. How the three accounts were accessed remains unknown; technical similarities do not establish a shared actor with the separate HashiCorp incident.

One branch explicitly supplied the provider's release-signing key and passphrase to its test job. SafeDep calls them collected; StepSecurity cannot decrypt the outputs and judges their presence **likely**, based on matching collection code and roughly 7.1 KB of extra plaintext implied by encrypted sizes. Treat the key as compromised for containment while retaining that evidence boundary. A valid signature under a possibly stolen key is insufficient assurance, but publishing an impostor release also requires control of the release path.

StepSecurity observed disabled workflows, restricted release tags and logs becoming unavailable on December 9. Neither those observations nor an unanswered issue proves completed rotation. December 12 release metadata still identifies the pre-attack provider **v1.9.58** and SDK **v1.3.22** as latest. There is no established fixed release, final victim count or completed recovery in the cited material. Keep reviewed artifacts pinned and seek a verified signing-key and account-recovery statement before upgrading.
