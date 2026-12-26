---
title: Adoptium CI secrets and marketplace signing key exposed; altered Temurin listing reverted
level: 4
date: '2026-12-24'
tags:
- Adoptium
- Temurin
- CI
- supply chain
summary: Adoptium bot workflows exposed CI secrets and the key for marketplace metadata. A Temurin 17 Linux download link was changed and validly re-signed, then reverted. The project reports API restoration and affected-secret rotation; no changed JDK binary is confirmed.
splash: Adoptium release infrastructure and consumers of its marketplace, package repositories and legacy images; exposure differs by channel.
wipe: Preserve download provenance, verify archive GPG signatures, quarantine suspect caches, and follow Adoptium integrity and key notices.
inTheWild: disputed
inTheWildNote: Exposure and key use confirmed; authorization of the activity remains unconfirmed.
cves: []
fixed:
- product: Adoptium infrastructure
  version: containment
  status: API restored and affected secrets rotated; integrity investigation continues
timeline:
- date: Dec 24, 2026, 12:51–16:02 UTC
  title: Bot workflows expose release credentials
  body: SafeDep observed activity by eclipse-temurin-bot and adoptium-bot, including secret leakage and attempts against Jenkins and Azure.
- date: Dec 24, 2026, 15:26–15:31 UTC
  title: Signed marketplace download link changed and reverted
  body: The Linux x64 Temurin 17.0.21.1+2 listing pointed to an outside host. The archive name/checksum stayed unchanged; consumer retrieval is unconfirmed.
- date: Dec 25, 2026, 10:19 UTC
  title: Project merges its incident-response banner
  body: The published banner says the API is restored, affected secrets are rotated, and investigation and system-integrity verification continue. This is not an all-clear for every distribution channel.
checklist:
- title: Inventory channel and preserve evidence
  hint: Find Temurin downloads, package installations and adoptopenjdk/* pulls from December24, widening before 12:49 UTC because that is only the earliest observation. Save original archives, hashes, install/build logs and image digests; quarantine suspect Artifactory/Nexus/apt/JDK caches and rebuilt layers instead of discarding evidence.
- title: Verify artifacts separately from marketplace metadata
  hint: For retained archives, obtain the matching detached GPG signature and checksum from the official release and verify against a trusted project fingerprint. Researchers identify 3B04D753C9050D9A5D343F39843C48A565F8F04B for release GPG verification; the exposed marketplace RSA key is separate. A listing signature alone is insufficient. The GPG-key theft attempt in Jenkins remains unconfirmed, so follow later project notices. A failed check can also mean a missing key/file or network error; investigate before asserting tampering.
- title: Apply channel-specific safeguards
  hint: 'Researchers recommend pausing new packages.adoptium.net apt installs, including adoptium-ca-certificates, until publishing integrity is confirmed. Keep RPM gpgcheck=1 and SUSE pkg_gpgcheck=1; independently review Alpine provenance. Set verify-signature: true for actions/setup-java v6 and pin the action SHA. Pin legacy adoptopenjdk/* images to a known pre-incident digest and plan migration to the official eclipse-temurin image. No changed official image was found; the probe tag matched an existing image. Follow provider instructions if any signing key changes; do not assume a replacement marketplace key has already been published.'
- title: Hunt using the complete research indicator set
  hint: 'The reports list more than ten indicators, including 13 workflow filenames and branch/log/artifact markers; use the linked StepSecurity and Corgea full tables. Search for 93ymtz.dnslog[.]cn and /probe957-cc47de5a0092/, including the changed OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz path, and correlate *.dnslog.cn egress. The six other published IPs are targeted Adoptium infrastructure, not attacker C2: 78.47.239.97, 172.187.93.97, 172.187.163.163, 9.46.100.175, 20.90.182.165, 172.178.14.210. Do not block them blindly. Hunt eclipse-temurin-bot, adoptium-bot, adoptopenjdkuser and probe654-test as contextual markers, not proof alone. The reported sha256:a624241ad6cf224532a185b6f5c653fd7fde04d388b4a50b59cc571bdf050535 is an unchanged image, not a malware hash.'
- title: Contain exposure and gate release identities
  hint: If an untrusted artifact ran, isolate the host/runner and investigate accessible credentials and outputs; replacing Java alone does not establish cleanup. Infrastructure owners should revoke exposed credentials, audit cloud/Jenkins/publishing access, require protected environments and independent approval, restrict bot permissions and review branch/run deletion. Log masking alone is insufficient. Project rotation is reported; its exact coverage and the initial access method remain undisclosed.
sources:
- name: SafeDep original incident investigation
  url: https://safedep.io/blog/adoptium-ci-secrets
  primary: true
  says: Documents secret exposure, metadata re-signing, unchanged artifact checks and unresolved Jenkins/test claims.
- name: StepSecurity original cross-channel investigation
  url: https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin
  primary: true
  says: Channel-specific verification/recovery, complete indicators and contextual infrastructure IPs; its initial rotation uncertainty is superseded by the project banner.
- name: Corgea investigation and December25 update
  url: https://corgea.com/research/adoptium-temurin-bot-accounts-ci-secrets-marketplace-signing-key-december-2026
  primary: true
  says: Adds project restoration/rotation, retained uncertainty, full indicator table and detection guidance.
- name: Adoptium maintainer incident banner PR
  url: https://github.com/adoptium/adoptium.net/pull/1606
  primary: true
  says: Project-confirmed API restoration, affected-secret rotation and continuing integrity investigation; merged December25 at 10:19:37 UTC.
---

The observed exposure concerns release infrastructure and signed marketplace metadata, not a Java runtime vulnerability. The metadata key does not sign JDK archives. Researchers found no changed release binary, package index or official eclipse-temurin image in their checks. Whether any consumer received the altered listing or Jenkins probes obtained the separate GPG key remains unknown. Some commits claimed an authorized test; the project has not confirmed that claim. Public production-secret exposure and observed use of the listing key support L4 without implying infected JDK users.
