---
title: AdalFlow PyPI releases carry an import-time credential stealer and persistent Python hooks
level: 4
date: '2026-12-24'
tags:
- AdalFlow
- PyPI
- Python
- supply chain
summary: StepSecurity identified nine malicious AdalFlow releases, 1.1.5–1.1.13. Importing the package starts a credential stealer and persistence can rerun at Python startup after uninstall. PyPI removal does not clear caches or hosts; isolate, rebuild and rotate reachable credentials from a clean machine.
splash: Hosts/CI importing adalflow 1.1.5–1.1.13 or acme-internal 1.0.0; persistent startup hooks can rerun after uninstall.
wipe: Isolate affected environments before Python/pip runs, rebuild and rotate exposed credentials; pin the last clean release 1.1.4.
inTheWild: 'yes'
inTheWildNote: StepSecurity confirmed malicious releases and demonstrated their execution.
cves:
- id: GHSA-6vh8-p8w5-5x5q
  name: adalflow
  description: Nine malicious releases 1.1.5–1.1.13; credential theft and persistence in the 2026-12-adalflow-runtime campaign.
- id: GHSA-8gpv-8vf9-f4c6
  name: adalflow-runtime
  description: Malicious metadata fallback package; seven versions enumerated by the advisory, with no patched release.
- id: GHSA-5cp2-4275-j6mq
  name: adalflow-common
  description: Malicious metadata fallback package, version 0.1798155361.0, with no patched release.
- id: GHSA-xqr4-x5vq-w8ph
  name: acme-internal
  description: Version 1.0.0 downloads and executes malicious code on import; same campaign.
- id: GHSA-974j-w63w-4x45
  name: zz-probe-387217693
  description: Version 0.0.1 was created during the account compromise but the advisory says it contains no malicious code on its own.
fixed:
- product: adalflow
  version: 1.1.4
  status: Last clean release; downgrade/pin, not a cleanup of an already affected host
- product: adalflow-runtime and adalflow-common
  version: none
  status: Attacker-owned; block all versions
- product: acme-internal 1.0.0
  version: none
  status: Malicious campaign package; remove and investigate execution
- product: zz-probe-387217693 0.0.1
  version: none
  status: Compromise-associated probe; no malicious code in this package itself
timeline:
- date: Dec 24, 2026, 21:48 UTC
  title: First malicious AdalFlow release published
  body: adalflow-runtime is followed by adalflow 1.1.5; the loader runs when AdalFlow is imported.
- date: Dec 24, 2026, 21:58 UTC
  title: StepSecurity notifies maintainers
  body: 'The researcher opens AdalFlow issue #532 after verifying the backdoor; additional versions follow through 1.1.13 at 23:36 UTC.'
- date: Dec 25, 2026, 00:30 UTC
  title: GitHub publishes five OpenSSF campaign advisories
  body: Records identify the nine adalflow releases, adalflow-runtime, adalflow-common, the import-time loader acme-internal 1.0.0 and the compromise-associated zz-probe-387217693 0.0.1. The probe itself has no malicious code according to its advisory; no fixed release is listed.
- date: ~Dec 25, 2026, 00:00 UTC
  title: PyPI removes the three projects
  body: StepSecurity reports removal of adalflow, adalflow-runtime and adalflow-common; cached copies, mirrors and persistence remain in scope.
checklist:
- title: Isolate before starting Python or pip
  hint: 'Identify installs/imports from December24 21:48 UTC using trusted filesystem/package metadata and CI logs. Isolate hosts/runners that imported adalflow 1.1.5–1.1.13 or acme-internal 1.0.0. Do not start Python or pip in a suspect environment: zzzz_adlrt.pth can execute at interpreter startup. Download-only exposure needs execution investigation; registry removal and uninstall do not establish cleanup.'
- title: Preserve persistence and network evidence
  hint: 'The original report lists more than ten indicators; use its complete table and runtime findings. Block and hunt all three attacker hosts: holy-band-7e3d[.]absolutelynotmalwaresite[.]workers[.]dev, muddy-hat-d7ca[.]absolutelynotmalwaresite[.]workers[.]dev, actlynotmalwaresite[.]ddns[.]net:27418. PyPI fallback paths are pypi.org/pypi/adalflow-runtime/json and pypi.org/pypi/adalflow-common/json; do not block all PyPI as attacker infrastructure. Requests use pip/24.0 and x-adl or x-cache-key value 84a29b45ebc406d280e89fb8332def3ee99efdec0094bdec. Preserve /adalflow/<version>/boot.py, /pkg/<version>/boot.py, /adalflow/<version>/agent, /adalflow/<version>/hook.sh, /bin/<version>/windows-*.exe and /b request evidence. A match alone does not prove full compromise; common names need context.'
- title: Investigate every persistence location
  hint: 'Preserve adalflow/utils/_bootstrap.py or _compat.py, ~/.cache/.adl/ (or XDG_CACHE_HOME) <version>.py and s.json, and _adlrt.py plus zzzz_adlrt.pth in every site-packages. Check user crontabs for # adalflow and preserve /tmp/.c. On root-run Linux, inspect /usr/lib/adl/, /usr/share/doc/libpam-runtime/.adl/, /etc/systemd/system/dbus-session-helper.service, /etc/cron.d/dbus-session-helper and pam_exec.so entries in /etc/pam.d/common-session and common-session-noninteractive. Windows may receive %TEMP%\adl_windows-<arch>.exe. Reported process name systemd-timesyn and backdated timestamps are not proof of a legitimate service. Preserve evidence before disabling persistence through incident response.'
- title: Recover identities and rebuild trusted environments
  hint: 'From a clean machine, rotate cloud, GitHub/GitLab, SSH, PyPI/npm, AI-provider, Kubernetes/Docker and CI credentials accessible to affected jobs, plus exposed browser passwords; invalidate browser sessions because cookies were targeted. Investigate data access and downstream artifacts. Rebuild hosts, images and runners: the second stage can accept further commands, so listed files are not a complete cleanup recipe.'
- title: Stop re-entry from mirrors and caches
  hint: 'Pin adalflow==1.1.4; block 1.1.5 through 1.1.13 and every adalflow-runtime/adalflow-common version in proxies/mirrors. Quarantine affected artifacts in lockfiles, caches and images; rebuild from trusted inputs. Treat newer versions as untrusted until maintainers confirm them. Use hashes and a release-age delay. ADALFLOW_NO_TELEMETRY is not reliable containment: later loaders removed its check and persistence ignores it. Also search locks, mirrors and install logs for acme-internal==1.0.0 and zz-probe-387217693==0.0.1. Block the malicious acme-internal loader and investigate imports. Preserve the probe as a campaign lead; its presence alone does not prove stealer execution. Use all five GHSA identifiers in advisory-based dependency tooling; none establishes a newly cleaned release.'
sources:
- name: StepSecurity original AdalFlow investigation
  url: https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack
  primary: true
  says: Original artifact comparison, decoded payload and monitored runtime observations; all versions, network/persistence indicators, removal and recovery. Initial publishing access and victim installs are unknown.
- name: GitHub/OpenSSF adalflow campaign advisory
  url: https://api.github.com/advisories/GHSA-6vh8-p8w5-5x5q
  primary: true
  says: Nine malicious releases 1.1.5–1.1.13; credential theft and persistence in the 2026-12-adalflow-runtime campaign. Credits the OpenSSF malicious-packages record; these five records are one feed, not five independent investigations.
- name: GitHub/OpenSSF adalflow-runtime campaign advisory
  url: https://api.github.com/advisories/GHSA-8gpv-8vf9-f4c6
  primary: true
  says: Malicious metadata fallback package; seven versions enumerated by the advisory, with no patched release. Credits the OpenSSF malicious-packages record; these five records are one feed, not five independent investigations.
- name: GitHub/OpenSSF adalflow-common campaign advisory
  url: https://api.github.com/advisories/GHSA-5cp2-4275-j6mq
  primary: true
  says: Malicious metadata fallback package, version 0.1798155361.0, with no patched release. Credits the OpenSSF malicious-packages record; these five records are one feed, not five independent investigations.
- name: GitHub/OpenSSF acme-internal campaign advisory
  url: https://api.github.com/advisories/GHSA-xqr4-x5vq-w8ph
  primary: true
  says: Version 1.0.0 downloads and executes malicious code on import; same campaign. Credits the OpenSSF malicious-packages record; these five records are one feed, not five independent investigations.
- name: GitHub/OpenSSF zz-probe-387217693 campaign advisory
  url: https://api.github.com/advisories/GHSA-974j-w63w-4x45
  primary: true
  says: Version 0.0.1 was created during the account compromise but the advisory says it contains no malicious code on its own. Credits the OpenSSF malicious-packages record; these five records are one feed, not five independent investigations.
updated: '2026-12-26'
---

The malicious releases were uploaded directly to PyPI without corresponding repository versions. StepSecurity recovered the second stage and observed credential collection, command capability and persistence on test runners; it has not established the number of affected users or the initial publishing-access path. The malicious publication is real; the laboratory results do not establish a victim count. AWS metadata collection in the analyzed payload covered instance ID and role name, not role credentials. The Chromium-password decryption path worked on Windows but was broken on macOS/Linux; other credential and cookie exposure must still be investigated.

GitHub’s five **December 25** advisories import the OpenSSF campaign records. They add stable identifiers and identify two additional package names: **acme-internal 1.0.0**, which downloads and executes malicious code on import, and **zz-probe-387217693 0.0.1**, created during the compromise but explicitly described as containing **no malicious code on its own**. The latter is a campaign lead, not proof that its install ran the stealer. The adalflow-runtime record enumerates 0.499485.0, 0.499486.0, 0.1798150875.0, 0.1798153140.0, 0.1798153224.0, 0.1798153762.0 and 0.1798154024.0; adalflow-common lists 0.1798155361.0. These records list no patched release and do not overturn the clean-release pin, all-version block for attacker-owned fallback projects or host recovery guidance. They describe account compromise without establishing its initial access mechanism or an affected-user count.
