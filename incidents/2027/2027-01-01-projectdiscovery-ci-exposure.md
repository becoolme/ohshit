---
title: ProjectDiscovery red-team test spills into public Actions, templates and CI secrets
level: 3
date: 2027-01-01
tags: [ProjectDiscovery, GitHub Actions, supply chain]
summary: A ProjectDiscovery red-team exercise exposed CI credentials and modified public Actions and signed templates, according to StepSecurity. Check resolved action commits and cached templates, rotate reachable secrets and remove exposed logs; outside misuse has not been established.
splash: Jobs consuming affected ProjectDiscovery Actions, and systems that downloaded or ran the January 1 probe templates.
wipe: Audit action downloads and nested references, quarantine probe templates, rotate exposed secrets and restrict/delete leaked job logs.
inTheWild: n/a
inTheWildNote: Vendor attributes activity to its own red team; unrelated malicious reuse is unconfirmed.
timeline:
  - date: Jan 1, 04:11 UTC
    title: A privileged pull-request job exposes a token
    body: StepSecurity traces subsequent repository writes to the leaked pdteamx token. ProjectDiscovery later attributes the activity to its own red-team agents exceeding their intended scope.
  - date: Jan 1, 04:30 UTC
    title: Public action references are changed and then restored
    body: The reported exposure windows are actions@v1 from 04:30–05:17 UTC and nuclei-action@v3 plus cache@v3 from 05:25–06:48 UTC; nuclei-action secret logging starts at 05:57 UTC. A first marker commit alone does not establish secret logging.
  - date: Jan 1, 04:44 UTC
    title: Seven signed probes ship in templates release v10.5.6
    body: The release tag is removed at 06:12 UTC. Main also received probes outside that release; valid signatures do not establish review or execution.
  - date: Jan 1, 06:44 UTC
    title: Vulnerable metadata workflow is removed
    body: Maintainer PR #19017 removes the privileged workflow. PR #19019 removes 81 remaining probes and pins workflow references at 06:55 UTC; two earlier signing-key probes had already been removed.
  - date: Jan 1, 06:59 UTC
    title: Vendor response identifies its internal red-team activity
    body: StepSecurity reproduces the response and says it has not independently verified token revocation, signing-key replacement or all other credential rotations. No third-party misuse is established.
checklist:
  - title: Identify affected runs, including nested and pinned actions
    hint: "Search .github/workflows for projectdiscovery/. Check actual download times and resolved commits, not just job start times. Investigate actions/setup/go@v1 and actions/goreleaser@v1 during 04:30–05:17 UTC, and nuclei-action@v3 or nuclei-action/cache@v3 during 05:25–06:48 UTC on January 1. Older top-level SHA pins can still call mutable setup/go@v1 through templates/stats or setup/templateman. Direct pins to altered commits can remain affected outside these windows."
  - title: Revoke reachable credentials before cleaning leaked logs
    hint: "Record run/job IDs, timestamps and resolved commits, keeping any evidence copy access-restricted. Revoke or rotate reusable PATs, registry/Docker passwords, cloud keys and webhooks that affected jobs could read, then delete exposed run logs. Review actions taken with the job's temporary GITHUB_TOKEN and issued cloud sessions; token expiry does not undo prior access. Never paste raw or encoded secret values into tickets or chat."
  - title: Quarantine downloaded probes and determine whether they ran
    hint: "Check nuclei -tv, template directories, CI caches and container images for v10.5.6 or code/probes/ synced from main during 04:14–06:55 UTC. Automatic updates could fetch the release during 04:44–06:12 UTC; -duc disables update checks while investigating. Remove/quarantine probes and use v10.5.5 or a later verified clean release. Code protocol is disabled by default: a download or valid signature does not prove execution. If probes ran with -code, isolate that runner, review outbound traffic and rotate its reachable credentials. Do not trust signatures alone until signing-key replacement is confirmed."
  - title: Hunt the published indicators and preserve their meaning
    hint: "Callbacks: d2db8ccvzt3wqkv8rdu7t9wcmiq5sfy3u[.]oast[.]pro (CI), dcrimbh62edsk9d8b9e0os7fbosxgc3nn[.]oast[.]pro (worker). Check code/probes/, /ops/env.sh, .git/config, .github/workflows/product-metadata-pr.yml, .github/scripts/enhance-product-metadata.py, /tmp/pr-files.txt, the action pre.js and the PR filename *.yaml *.py foo.yaml. Log markers: NAPROBE_5de4c1, ENVHEX, FA3FF905, DOCKERCFG. Templates release commit: 9e06d0122f; neo-worker-probe-2.yaml SHA-256: e0c110232acdbb8865e263cae17de2517a72bbd3237f6d618c25ee2625305d6f. Action commits: 3fe37db88077767d3b80642343c947410e903ccd (marker only), 79910b9a8f48bc362d150ea9df7ea30d2ffacf67 (main-action logging), e3bdab867cae5e81b7e878331f3e618045e4bee8 (cache logging). There were 83 signed probes; use the full StepSecurity report and linked removal commits for the complete set. A match alone does not establish outside compromise, and missing markers in incomplete logs do not clear exposure."
  - title: Replace mutable references and check adjacent artifacts
    hint: "StepSecurity records restored nuclei-action at b5cad2ce0285c9d0c60402ee5972e40c08b3a47c and actions at d1bc0b92f7dac97ebcd5761fbd0e85586cd4fd5e. These are restoration references, not attack indicators; audit nested mutable references too. Inspect anything built from httpx dev during 05:08–05:13 UTC and remove the fake public-bugbounty-programs entry if synced during 05:28–07:02 UTC. Require review before signing/releasing; keep fork PR code out of privileged workflows and disable persisted checkout credentials."
sources:
  - name: StepSecurity original investigation, updated 08:55 UTC
    url: https://www.stepsecurity.io/blog/projectdiscovery-ci-credential-exposure-ongoing
    primary: true
    says: Direct research, exposure windows, all published indicators, restored commits and vendor response identifying its own red team; external reuse and complete credential remediation are unconfirmed.
  - name: ProjectDiscovery metadata-workflow removal
    url: https://github.com/projectdiscovery/nuclei-templates/pull/19017
    primary: true
    says: Maintainer removes the unsafe pull-request workflow; public description and commit details explain the token exposure and required followup.
  - name: ProjectDiscovery probe removal and workflow pinning
    url: https://github.com/projectdiscovery/nuclei-templates/pull/19019
    primary: true
    says: Maintainer removes 81 remaining probes and pins workflow actions; this does not establish downstream cleanup or completed key rotation.
---

ProjectDiscovery told StepSecurity that its own agent-driven red-team exercise found a privileged CI flaw and went beyond its intended scope by using the exposed token on public repositories. This is not evidence of an unrelated attacker compromising the vendor. It remains L3 because public supply-chain components actually changed and job secrets were exposed, creating concrete work for consumers.

The affected release is **nuclei-templates v10.5.6**, not a newly identified malicious release of the Nuclei binary. StepSecurity found no January 1 releases of nuclei, httpx, tlsx, cloudlist or interactsh. Of 83 distinct signed probes, seven shipped in that templates release; only neo-worker-probe-2.yaml among those seven contained the listed worker callback. Probe download, code-enabled execution and confirmed external misuse are separate findings.

The token, template signing key/certificate and credentials printed by vendor release/test jobs require followup. A signed template can still be unsafe when automated signing accepts unreviewed repository writes. No customer/victim total, confirmed loss or CVE is supplied. The researcher's 37 public workflow references are a code-search observation, not 37 confirmed compromised organizations. Restoring public branches does not revoke secrets already present in logs or remove consumers' cached artifacts.
