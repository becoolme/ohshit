---
title: Anacron backdoor shipped in Debian-derived packages; local root execution requires a specific payload
level: 3
date: '2026-12-24'
tags:
- Anacron
- Debian
- Ubuntu
- supply chain
summary: Google Security found a root-execution backdoor in Anacron 2.3-46 through 2.3-53. Exploitation needs local file creation and a specific unknown payload. Upgrade Debian to 2.3-53.1 or Ubuntu 26.10 to 2.3-50ubuntu1.1; actual attacks remain unconfirmed.
splash: Affected Anacron packages running as root; attacker needs local /tmp file creation and the exact hash-matching 4 KB payload.
wipe: 'Install the distribution fix: Debian 2.3-53.1 or Ubuntu 26.10 2.3-50ubuntu1.1. Preserve and investigate suspicious files.'
inTheWild: unknown
inTheWildNote: Google demonstrated a modified test binary; use of the original backdoor is unconfirmed.
cves:
- id: CVE-2026-159651
  score: 7.0
  name: Embedded local root-execution backdoor
  description: 'The CNA rates CVSS 3.1 at 7.0: local access, low privileges and high complexity. Only a specific SHA-256-matching payload is accepted; the original payload is unknown.'
fixed:
- product: Debian affected Anacron packages
  version: 2.3-53.1
  status: Backdoor reverted; tracker lists forky and sid fixed
- product: Ubuntu 26.10 Anacron
  version: 2.3-50ubuntu1.1
  status: Released in USN-9926-1
timeline:
- date: Dec 23, 2026
  title: Google privately notifies Debian security
  body: The original disclosure records the private report date.
- date: Dec 24, 2026, 07:59 UTC
  title: Google Security discloses the backdoor
  body: The mail timestamp is December 23 at 23:59 -0800. The report identifies affected 2.3-46 through 2.3-53 and an unknown fixed-hash payload.
- date: Dec 24, 2026, 09:09 UTC
  title: Debian accepts the security-team rollback
  body: The package tracker records acceptance of 2.3-53.1 into unstable, reverting the script-checking change.
- date: Dec 25, 2026
  title: Ubuntu publishes the 26.10 security fix
  body: USN-9926-1 gives 2.3-50ubuntu1.1. Earlier Ubuntu LTS releases listed in its CVE tracker are unaffected.
checklist:
- title: Inventory the actual distribution package
  hint: Use dpkg-query -W anacron and apt-cache policy anacron on Debian-derived hosts to identify installed revision and repository candidate. The affected range is 2.3-46 through 2.3-53, including Ubuntu 26.10 2.3-50ubuntu1. Debian bookworm/trixie and Ubuntu 26.04 LTS and earlier listed LTS releases lack the backdoored change. Do not classify every Linux distribution as affected; check downstream advisories and installed packages.
- title: Apply the distribution security update
  hint: Refresh trusted distribution repositories and install their corrected anacron package. Verify the installed revision is Debian 2.3-53.1 or the appropriate downstream fix; Ubuntu 26.10 uses 2.3-50ubuntu1.1, not the Debian version string. For a downstream without a verified update, restrict low-trust access and coordinate temporary Anacron suspension with the system owner while preserving required scheduled maintenance.
- title: Preserve and investigate the published indicators
  hint: Preserve /tmp/anacron-XXXXXXX candidates (seven-character suffix, exactly 4096 bytes), the deployed /usr/sbin/anacron binary, package metadata and execution evidence before cleanup when feasible. The original accepted payload SHA-256 is d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d. Google’s /tmp/backdoor is a lab-test output, not an attacker IoC. A pathname or hash match needs investigation and does not alone establish the full compromise scope. The backdoor suppresses its job from normal log messages; missing logs do not prove safety.
- title: Treat possible root execution as an incident
  hint: If evidence suggests execution, isolate the host, preserve evidence, investigate persistence and credentials reachable as root, and rebuild or recover through incident response. A package update removes this mechanism but cannot undo prior access. Do not execute the published trigger or attempt to recover the unknown payload as a routine detection step.
sources:
- name: Google Security original oss-security disclosure
  url: https://www.openwall.com/lists/oss-security/2026/12/24/12
  primary: true
  says: Affected revisions, hash-gated 4 KB root execution, concealed logging, unknown original payload and modified-binary laboratory demonstration.
- name: Debian security tracker
  url: https://security-tracker.debian.org/tracker/CVE-2026-159651
  primary: true
  says: CVE identity, fixed 2.3-53.1 and unaffected bookworm/trixie; links the introduced and reverted change.
- name: Debian security-team package acceptance
  url: https://tracker.debian.org/news/1842524/accepted-anacron-23-531-source-into-unstable/
  primary: true
  says: December 24 09:09:50 +0000 acceptance of the rollback into unstable.
- name: Ubuntu USN-9926-1
  url: https://ubuntu.com/security/notices/USN-9926-1
  primary: true
  says: December 25 security notice and Ubuntu 26.10 fix 2.3-50ubuntu1.1; standard system update guidance.
- name: Ubuntu CVE tracker
  url: https://ubuntu.com/security/CVE-2026-159651
  primary: true
  says: Ubuntu 26.10 affected/fixed status and unaffected earlier LTS releases.
- name: MITRE CNA record
  url: https://cveawg.mitre.org/api/cve/CVE-2026-159651
  primary: true
  says: CVE-2026-159651, affected range, local/high-complexity prerequisite and CVSS 3.1 7.0.
---

Google Security found malicious code added under the guise of script-integrity checking in December 2025. The accepted original payload has not been recovered. Its demonstration changed the embedded hash to accept a test payload; it does not show that any local user can run an arbitrary file against the unmodified backdoor. Local file creation, the exact accepted content and the trigger timing while vulnerable Anacron runs as root are material prerequisites.

The published sources do not establish real-world use, victim totals or attacker identity. This is rated L3 because a widely distributed system utility shipped malicious code and a working mechanism was demonstrated, while active exploitation remains unknown. Distribution revisions differ: use the appropriate vendor fix, not an upstream semantic-version checker.
