---
title: PHP ships December security updates for the Apache module
summary: PHP’s December releases backport fixes for two critical memory safety vulnerabilities in the Apache module. PHP 8.6.1 already included the fixes. Check the runtime that Apache actually loads.
splash: Prioritise Apache deployments that embed PHP through mod_php.
wipe: Upgrade to PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, or 8.6.1 or later in your branch. Reload Apache and verify the module version.
inTheWildNote: PHP’s advisories do not report exploitation in production.
level: 3
date: '2026-12-17'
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
- date: '2026-12-03'
  title: PHP 8.6.1 includes the fixes
  body: The PHP changelog dates the fixes in the 8.6 branch to this release.
- date: '2026-12-17'
  title: PHP backports the fixes and publishes advisories
  body: PHP lists corrected releases for 8.2 through 8.5 in its changelog.
checklist:
- title: Identify the PHP runtime serving production traffic
  hint: Check loaded modules and handler configuration on each Apache instance and inventory deployed container or distribution builds. A command-line PHP version may differ from the web runtime.
- title: Install the corrected runtime and reload Apache
  hint: Use the fixed version for your PHP branch or a vendor package that explicitly backports both CVEs. Redeploy rebuilt images where applicable, reload or restart Apache, and check the served version and application health.
- title: Reduce exposure until you can patch
  hint: Use static or built-in Apache error pages and check inherited configuration. Avoid nested in-process PHP includes where feasible. Moving PHP execution to PHP-FPM avoids the affected module. The configuration changes cover only some paths, so complete the upgrade.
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
---

PHP’s December 17 updates backport two fixes for its Apache module: CVE-2026-151113, a use-after-free during internal redirects, and CVE-2026-150630, memory corruption after an included script aborts. The PHP team rates both critical at 9.2 under CVSS 4.0. The advisories apply to the Apache module. PHP-FPM does not load that module, and the December releases also include separate fixes for other components.

The corrected releases are 8.2.37, 8.3.38, 8.4.29 and 8.5.14. PHP’s changelog shows that 8.6.1 included both fixes on December 3. As of the public advisories, the PHP team has not reported exploitation in production.

Confirm which runtime handles requests on each Apache instance. Install the fixed version or a distribution update that explicitly includes both fixes. Rebuild affected container images and replace existing instances. Reload or restart Apache as your packaging requires, then verify the runtime actually serving requests and check application health.
