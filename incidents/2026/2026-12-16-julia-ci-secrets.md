---
title: Julia revokes exposed CI credentials and warns about signatures on older releases
summary: Julia confirmed misuse of a repository deploy key and theft of a Codecov upload token. It revoked exposed credentials and found no evidence that the checked package artifacts had changed.
splash: Julia project and related CI credentials were affected. Users of older Julia releases may see signature or launch failures, depending on OS trust settings.
wipe: Routine users need no incident-specific action. If signature verification fails on an older build, install the latest supported point release from Julia’s official downloads.
inTheWildNote: Julia confirmed GitHub deploy-key misuse and theft of a Codecov upload token.
level: 4
date: '2026-12-16'
tags:
- Julia
- CI
- supply chain
- credential leak
inTheWild: 'yes'
timeline:
- date: Jun 11, 2026
  title: Julia pauses CI in an earlier incident
  body: The project suspended CI during its investigation. Its December advisory later linked the two investigations through a reused key.
- date: Dec 16, 2026, 02:15 UTC
  title: Julia discloses December credential compromise
  body: After an external alert, maintainers confirmed that live CI credentials were exposed. They revoked the credentials listed in the advisory, revoked an old GPG key and asked Apple to revoke an old signing certificate.
checklist:
- title: Keep signature checks enabled
  hint: If an older Julia build fails signature verification or will not launch because of its signature, install the latest supported point release from the official downloads page and check its published checksum or signature. Update pinned images or CI configurations that still require the retired signature.
- title: Audit affected CI and publishing access
  hint: For maintainers, preserve GitHub, cloud, registry and coverage logs. Confirm exposed CI and publishing credentials have been invalidated with each provider, replace still-needed credentials, review release artifacts against trusted copies and migrate jobs to scoped, short-lived credentials where supported.
sources:
- name: Julia security advisory
  says: Confirms credential exposure, review of package artifacts, signing response and the remaining log uncertainty.
  url: https://discourse.julialang.org/t/security-advisory-no-user-action-required-wide-scale-compromise-of-ci-secrets/143871
  primary: true
- name: Julia official downloads
  says: Lists the current stable and LTS releases and official install and verification information.
  url: https://julialang.org/downloads/
  primary: true
- name: Julia June CI notice
  says: Dates the earlier CI suspension.
  url: https://discourse.julialang.org/t/psa-all-ci-services-temporarily-halted/137559
  primary: true
---

Julia’s December investigation traced exposed secrets to its legacy CI infrastructure, including a key reused from the earlier incident. The advisory lists four AWS IAM access keys, two PyPI publishing tokens, one SSH deployment key, a Cloudflare R2 access key and a package analytics HLL key. The team said it revoked the listed secrets and was still assessing what to do about the exposure of the HLL key. It confirmed that an attacker used the SciMLBenchmarksOutput deploy key and obtained its Codecov upload token. Julia found no evidence of coverage manipulation or compromise of the deploy-key creator’s GitHub account.

PyPI logs showed no use of the revoked publishing tokens for `enzyme-ad` and `enzyme-jax`. A JuliaHub access attempt used an expired token. The team could not establish R2 use from logs, but the objects compared with upstream S3 matched, and Julia verifies downloaded artifact tree hashes before extraction. One AWS key could read package-server logs. Those logs contain request IP addresses and up to 30 days of statistical data. Julia found no evidence that they were taken, and its logs could not rule it out. The team also found no evidence that access to SciML documentation was used.

The advisory recommends the latest supported point release when older signatures fail. At the time of review, Julia’s downloads page listed stable **1.13.5** and LTS **1.10.14**. These are official download versions. The advisory does not supply a version-by-version signature exposure matrix. The confirmed misuse of a CI credential and theft of a second token support L4.
