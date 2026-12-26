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
splash: Hosts or CI jobs that imported adalflow 1.1.5–1.1.13; startup hooks can affect later Python/pip runs, with extra persistence as root.
wipe: Isolate affected environments before Python/pip runs, rebuild and rotate exposed credentials; pin the last clean release 1.1.4.
inTheWild: 'yes'
inTheWildNote: StepSecurity confirmed malicious releases and demonstrated their execution.
cves: []
fixed:
- product: adalflow
  version: 1.1.4
  status: Last clean release; downgrade/pin, not a cleanup of an already affected host
- product: adalflow-runtime and adalflow-common
  version: none
  status: Attacker-owned; block all versions
timeline:
- date: Dec 24, 2026, 21:48 UTC
  title: First malicious AdalFlow release published
  body: adalflow-runtime is followed by adalflow 1.1.5; the loader runs when AdalFlow is imported.
- date: Dec 24, 2026, 21:58 UTC
  title: StepSecurity notifies maintainers
  body: 'The researcher opens AdalFlow issue #532 after verifying the backdoor; additional versions follow through 1.1.13 at 23:36 UTC.'
- date: ~Dec 25, 2026, 00:00 UTC
  title: PyPI removes the three projects
  body: StepSecurity reports removal of adalflow, adalflow-runtime and adalflow-common; cached copies, mirrors and persistence remain in scope.
checklist:
- title: Isolate before starting Python or pip
  hint: 'Identify installs/imports from December24 21:48 UTC using trusted filesystem/package metadata and CI logs. Isolate hosts/runners that imported 1.1.5–1.1.13. Do not start Python or pip in a suspect environment: zzzz_adlrt.pth can execute at interpreter startup. Download-only exposure needs execution investigation; registry removal and uninstall do not establish cleanup.'
- title: Preserve persistence and network evidence
  hint: 'The original report lists more than ten indicators; use its complete table and runtime findings. Block and hunt all three attacker hosts: holy-band-7e3d[.]absolutelynotmalwaresite[.]workers[.]dev, muddy-hat-d7ca[.]absolutelynotmalwaresite[.]workers[.]dev, actlynotmalwaresite[.]ddns[.]net:27418. PyPI fallback paths are pypi.org/pypi/adalflow-runtime/json and pypi.org/pypi/adalflow-common/json; do not block all PyPI as attacker infrastructure. Requests use pip/24.0 and x-adl or x-cache-key value 84a29b45ebc406d280e89fb8332def3ee99efdec0094bdec. Preserve /adalflow/<version>/boot.py, /pkg/<version>/boot.py, /adalflow/<version>/agent, /adalflow/<version>/hook.sh, /bin/<version>/windows-*.exe and /b request evidence. A match alone does not prove full compromise; common names need context.'
- title: Investigate every persistence location
  hint: 'Preserve adalflow/utils/_bootstrap.py or _compat.py, ~/.cache/.adl/ (or XDG_CACHE_HOME) <version>.py and s.json, and _adlrt.py plus zzzz_adlrt.pth in every site-packages. Check user crontabs for # adalflow. On root-run Linux, inspect /usr/lib/adl/, /usr/share/doc/libpam-runtime/.adl/, dbus-session-helper.service, /etc/cron.d/dbus-session-helper and pam_exec.so entries in /etc/pam.d/common-session and common-session-noninteractive. Windows may receive %TEMP%\adl_windows-<arch>.exe. Reported process name systemd-timesyn and backdated timestamps are not proof of a legitimate service. Preserve evidence before disabling persistence through incident response.'
- title: Recover identities and rebuild trusted environments
  hint: 'From a clean machine, rotate cloud, GitHub/GitLab, SSH, PyPI/npm, AI-provider, Kubernetes/Docker and CI credentials accessible to affected jobs, plus exposed browser passwords; invalidate browser sessions because cookies were targeted. Investigate data access and downstream artifacts. Rebuild hosts, images and runners: the second stage can accept further commands, so listed files are not a complete cleanup recipe.'
- title: Stop re-entry from mirrors and caches
  hint: 'Pin adalflow==1.1.4; block 1.1.5 through 1.1.13 and every adalflow-runtime/adalflow-common version in proxies/mirrors. Quarantine affected artifacts in lockfiles, caches and images; rebuild from trusted inputs. Treat newer versions as untrusted until maintainers confirm them. Use hashes and a release-age delay. ADALFLOW_NO_TELEMETRY is not reliable containment: later loaders removed its check and persistence ignores it.'
sources:
- name: StepSecurity original AdalFlow investigation
  url: https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack
  primary: true
  says: Original artifact comparison, decoded payload and monitored runtime observations; all versions, network/persistence indicators, removal and recovery. Initial publishing access and victim installs are unknown.
---

The malicious releases were uploaded directly to PyPI without corresponding repository versions. StepSecurity recovered the second stage and observed credential collection, command capability and persistence on test runners; it has not established the number of affected users or the initial publishing-access path. The malicious publication is real; the laboratory results do not establish a victim count. AWS metadata collection in the analyzed payload covered instance ID and role name, not role credentials. The Chromium-password decryption path worked on Windows but was broken on macOS/Linux; other credential and cookie exposure must still be investigated.
