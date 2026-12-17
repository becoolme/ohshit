---
title: Linux kTLS flaw Dirty Wrap can let unprivileged local users escalate privileges
summary: CVE-2026-145930 lets an unprivileged local user modify cached contents of read-only files on affected Linux kernels with kTLS available. Debian lists fixed packages. Ubuntu and SUSE track status separately by release and kernel package.
splash: Linux hosts with an affected kernel and kTLS available to untrusted local workloads or users.
wipe: Install your distribution’s fixed kernel, reboot and verify the running kernel. Restrict untrusted workloads until a fix is in place.
inTheWildNote: The flaw is publicly documented. The reviewed vendor notices cite no in-the-wild use.
level: 3
date: '2026-12-16'
tags:
- Linux
- kernel
- privilege escalation
inTheWild: 'no'
timeline:
- date: Dec 14, 2026
  title: Linux stable maintainers release kernel fixes
  body: The correction is included upstream in 6.1.195, 6.6.165, 6.12.122, 6.18.68 and 7.3.9.
- date: Dec 16, 2026
  title: Linux kTLS flaw becomes public
  body: Distribution advisories describe the local privilege risk and begin tracking affected packages.
- date: Dec 17, 2026
  title: Distribution trackers show different package states
  body: Ubuntu’s advisory lists a module-blocking mitigation and tracks its kernel packages separately. Debian’s tracker shows fixed package revisions for bookworm security, trixie security and sid.
checklist:
- title: Identify the running kernel and distribution package
  hint: Use uname -r and the distribution’s installed-package inventory. Match release, kernel flavour and package revision to the vendor tracker. Prioritize multi-user, CI and container hosts with untrusted workloads. On containers, check and update the host kernel.
- title: Install the vendor fix and verify after reboot
  hint: Use the distribution’s supported update channel. Debian’s tracker lists linux source package versions 6.1.195-1 for bookworm security, 6.12.122-1 for trixie security and 7.3.9-1 for sid. Update the corresponding installed image, reboot, and compare the running image and package with the advisory.
- title: Temporarily restrict kTLS on hosts that can run without it
  hint: On Ubuntu hosts that can operate without kTLS, first check module dependencies and arrange a maintenance window. Put `install tls /bin/false` in `/etc/modprobe.d/dirtywrap.conf`. If dependencies allow safe removal, unload it with `sudo modprobe -r tls`. Otherwise use a planned reboot with the control in place. Confirm `lsmod | grep -w tls` has no output. A simple blacklist can still allow dependency-driven loading. If TLS support is built in, required, or cannot be disabled, restrict untrusted workloads until a patched kernel can boot.
sources:
- name: Red Hat CVE-2026-145930 advisory
  says: Confirms local access, page-cache integrity impact and CVSS 3.1 score of 7.8.
  url: https://access.redhat.com/security/cve/CVE-2026-145930
  primary: true
- name: Debian security tracker for CVE-2026-145930
  says: Lists release-specific fixed and vulnerable linux source package revisions.
  url: https://security-tracker.debian.org/tracker/CVE-2026-145930
  primary: true
- name: Ubuntu CVE-2026-145930 advisory
  says: Dates initial publication, lists the module control and tracks package status.
  url: https://ubuntu.com/security/CVE-2026-145930
  primary: true
- name: SUSE CVE-2026-145930 advisory
  says: Rates the flaw Important and tracks affected kernels, with overall status pending.
  url: https://www.suse.com/security/cve/CVE-2026-145930.html
  primary: true
- name: Debian LTS advisory DLA-4991-1
  says: Lists CVE-2026-145930 and verifies that linux 6.1.195-1 is fixed for bookworm security.
  url: https://security-tracker.debian.org/tracker/DLA-4991-1
  primary: true
- name: Linux 6.1.195 stable changelog
  says: Records the kTLS correction in the upstream stable release.
  url: https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.1.195
  primary: true
- name: Linux 6.6.165 stable changelog
  says: Records the kTLS correction in the upstream stable release.
  url: https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.6.165
  primary: true
- name: Linux 6.12.122 stable changelog
  says: Records the kTLS correction in the upstream stable release.
  url: https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.12.122
  primary: true
- name: Linux 6.18.68 stable changelog
  says: Records the kTLS correction in the upstream stable release.
  url: https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.68
  primary: true
- name: Linux 7.3.9 stable changelog
  says: Records the kTLS correction in the upstream stable release.
  url: https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.9
  primary: true
cves:
- id: CVE-2026-145930
  score: 7.8
  name: Linux kTLS local privilege escalation
  description: Unprivileged local code can modify the page cache of read-only files when the affected kTLS implementation is available.
fixed:
- product: Linux upstream 6.1.x
  branch: '6.1'
  version: 6.1.195
- product: Linux upstream 6.6.x
  branch: '6.6'
  version: 6.6.165
- product: Linux upstream 6.12.x
  branch: '6.12'
  version: 6.12.122
- product: Linux upstream 6.18.x
  branch: '6.18'
  version: 6.18.68
- product: Linux upstream 7.3.x
  branch: '7.3'
  version: 7.3.9
- product: Debian bookworm security linux source
  version: 6.1.195-1
- product: Debian trixie security linux source
  version: 6.12.122-1
- product: Debian sid linux source
  version: 7.3.9-1
---

The Linux kernel’s TLS implementation can let a local user alter cached content for files they cannot write. On an affected kernel with kTLS available to the user, this can undermine file integrity and lead to local privilege escalation. Red Hat and SUSE rate it 7.8 using CVSS 3.1. SUSE separately reports 8.5 using CVSS 4.0.

The upstream release numbers apply to kernels obtained from the upstream stable branches. Distribution package status matters because vendors backport fixes. Debian’s tracker lists fixed revisions for three release tracks and still lists other package rows as vulnerable, including forky at the time of review. Ubuntu’s tracker leaves several standard Linux packages under evaluation and publishes a temporary module control. SUSE reports an overall pending state with affected packages listed. Check your exact package before declaring a host remediated. L3 reflects a publicly documented flaw in a widely deployed kernel affecting reachable local workloads.
