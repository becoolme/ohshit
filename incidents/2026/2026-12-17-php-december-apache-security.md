---
title: PHP December updates fix Apache module memory corruption and shell escaping
summary: PHP's December updates fix two Apache module memory safety flaws and a shell escaping flaw that can lead to command injection with legacy multibyte encodings. Patches are available for five branches.
splash: Prioritise mod_php deployments and apps that pass request data to a shell with legacy multibyte encodings.
wipe: Upgrade to PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, or 8.6.1 as appropriate. Restart the affected services and verify the runtime.
inTheWildNote: PHP’s advisories do not report exploitation in production.
level: 3
date: '2026-12-17'
updated: '2026-12-19'
tags:
- PHP
- Apache
- runtime
inTheWild: 'no'
cves:
- id: CVE-2026-151113
  score: 9.2
  name: Apache module use-after-free
  description: Affects PHP served through its Apache module during internal redirects.
- id: CVE-2026-150630
  score: 9.2
  name: Apache module memory corruption
  description: Affects PHP served through its Apache module when execution of an included script aborts.
- id: CVE-2026-128988
  score: 9.2
  name: Shell escaping bypass with legacy multibyte charsets
  description: Request-controlled input reaching affected shell calls can lead to command execution when PHP or the shell uses certain legacy multibyte encodings.
fixed:
- product: PHP 8.2
  version: 8.2.37
- product: PHP 8.3
  version: 8.3.38
- product: PHP 8.4
  version: 8.4.29
- product: PHP 8.5
  version: 8.5.14
- product: PHP 8.6
  version: 8.6.1
timeline:
- date: '2026-12-17'
  title: PHP releases security patches and corrects the 8.6.1 date
  body: PHP publishes updates for five branches and corrects the changelog date for 8.6.1 from December 3 to December 17.
checklist:
- title: Identify the PHP runtime serving production traffic
  hint: Check loaded modules and handler configuration on each Apache instance and inventory deployed container or distribution builds. A command-line PHP version may differ from the web runtime.
- title: Install the corrected runtime and reload Apache
  hint: Use the fixed version for your PHP branch or a vendor package that explicitly includes the applicable fixes. Redeploy rebuilt images where applicable, reload or restart Apache, and check the served version and application health.
- title: Reduce exposure until you can patch
  hint: Use static or built-in Apache error pages and check inherited configuration. Avoid nested in-process PHP includes where feasible. Moving PHP execution to PHP-FPM avoids the affected module. The configuration changes cover only some paths, so complete the upgrade.
- title: Review how request data reaches the shell
  hint: Check extra mail() parameters and other command calls. Align PHP and shell locales to C or UTF-8, keep request data out of shell commands, and prefer process APIs that take argument arrays without invoking a shell. On Windows with a double-byte ANSI code page, reject invalid UTF-8 request data before command use. A fixed, administrator-controlled mail.force_extra_parameters setting removes that input path.
sources:
- name: PHP 8 changelog
  says: Lists fixed branch releases and release dates.
  url: https://www.php.net/ChangeLog-8.php
  primary: true
- name: PHP advisory for CVE-2026-151113
  says: Identifies the affected Apache module and version ranges.
  url: https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q
  primary: true
- name: PHP advisory for CVE-2026-150630
  says: Identifies the second memory safety issue and patched releases.
  url: https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r
  primary: true
- name: PHP 8.6.1 release date correction
  url: https://news-web.php.net/php.webmaster/34431
  primary: true
  says: The maintainer corrects the 8.6.1 changelog date to December 17.
- name: PHP advisory for CVE-2026-128988
  url: https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp
  primary: true
  says: Documents encoding and input prerequisites, five patched versions and mitigations.
---

PHP’s December 17 updates fix two Apache module flaws, CVE-2026-151113, a use-after-free during internal redirects, and CVE-2026-150630, memory corruption after an included script aborts. The PHP team rates both critical at 9.2 under CVSS 4.0. The two flaws affect the Apache module. PHP-FPM does not load that module.

CVE-2026-128988 also affects applications outside mod_php. It requires request-controlled data to reach an affected shell call and PHP or the shell to use an affected legacy multibyte encoding. PHP warns that some mismatched PHP and shell charsets still need review after patching. All five patched releases shipped on December 17. The project corrected an earlier December 3 date shown for 8.6.1. The public advisories do not report exploitation.

Confirm which runtime handles requests on each Apache instance. Install the fixed version or a distribution update that explicitly includes the applicable fixes. Rebuild affected container images and replace existing instances. Reload or restart Apache as your packaging requires, then verify the runtime actually serving requests and check application health.
