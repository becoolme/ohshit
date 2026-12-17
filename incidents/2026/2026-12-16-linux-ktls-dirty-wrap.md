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
inTheWild: 'yes'
timeline:
- date: Dec 16, 2026
  title: Linux kTLS flaw becomes public
  body: Distribution advisories describe the local privilege risk and begin tracking affected packages.
- date: Dec 17, 2026
  title: Ubuntu updates its advisory and mitigation guidance
  body: Ubuntu’s advisory lists a module-blocking mitigation and tracks its kernel packages separately. Debian’s tracker shows fixed package revisions for bookworm security, trixie security and sid.
checklist:
- title: Identify the running kernel and distribution package
  hint: Use uname -r and the distribution’s installed-package inventory. Match release, kernel flavour and package revision to the vendor tracker. Prioritize multi-user, CI and container hosts with untrusted workloads. On containers, check and update the host kernel.
- title: Install the vendor fix and verify after reboot
  hint: Use the distribution’s supported update channel. Debian’s tracker lists linux source package versions 6.1.195-1 for bookworm security, 6.12.122-1 for trixie security and 7.3.9-1 for sid. Update the corresponding installed image, reboot, and compare the running image and package with the advisory.
- title: Temporarily restrict kTLS on hosts that can run without it
  hint: On Ubuntu systems where the tls module can be unloaded and is unnecessary, review dependencies and use the vendor’s modprobe mitigation to block future loads. Verify the module is absent and the control persists after reboot. If kTLS is built in, required, or cannot be disabled, restrict untrusted workloads until you can boot a patched kernel.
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
cves:
- id: CVE-2026-145930
  score: 7.8
  name: Linux kTLS local privilege escalation
  description: Unprivileged local code can modify the page cache of read-only files when the affected kTLS implementation is available.
fixed:
- product: Debian bookworm security linux source
  version: 6.1.195-1
- product: Debian trixie security linux source
  version: 6.12.122-1
- product: Debian sid linux source
  version: 7.3.9-1
---

The Linux kernel’s TLS implementation can let a local user alter cached content for files they cannot write. On an affected kernel with kTLS available to the user, this can undermine file integrity and lead to local privilege escalation. Red Hat and SUSE rate it 7.8 using CVSS 3.1. SUSE separately reports 8.5 using CVSS 4.0.

Distribution package status matters because vendors backport fixes. Debian’s tracker lists fixed revisions for three release tracks and still lists other package rows as vulnerable, including forky at the time of review. Ubuntu’s tracker leaves several standard Linux packages under evaluation and publishes a temporary module control. SUSE reports an overall pending state with affected packages listed. Check your exact package before declaring a host remediated. L3 reflects a publicly documented flaw in a widely deployed kernel affecting reachable local workloads.
