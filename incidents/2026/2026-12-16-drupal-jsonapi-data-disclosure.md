---
title: Drupal patches exploited JSON:API information disclosure
summary: Drupal reports exploitation of CVE-2026-154269, an access-control flaw in core JSON:API. The affected module must be installed. CISA added the flaw to KEV on December 17.
splash: Drupal sites with the core JSON:API module installed on affected versions.
wipe: Patch to 10.6.24, 11.4.15, 11.5.1 or 12.0.1. Uninstall JSON:API temporarily if you cannot update.
inTheWildNote: Drupal confirms in-the-wild exploitation. CISA added the flaw to KEV.
level: 4
date: '2026-12-16'
tags:
- Drupal
- JSON:API
- data exposure
inTheWild: 'yes'
cves:
- name: Drupal patches exploited JSON:API information disclosure
  description: Drupal sites with the core JSON:API module installed on affected versions.
  id: CVE-2026-154269
fixed:
- product: Drupal 10.6
  version: 10.6.24
  branch: '10.6'
- product: Drupal 11.4
  version: 11.4.15
  branch: '11.4'
- product: Drupal 11.5
  version: 11.5.1
  branch: '11.5'
- product: Drupal 12.0
  version: 12.0.1
  branch: '12.0'
timeline:
- date: '2026-12-16'
  title: Drupal publishes its advisory
  body: The Drupal Security Team publishes fixes and confirms exploitation.
- date: '2026-12-17'
  title: CISA adds the flaw to KEV
  body: The catalog sets a December 20 deadline under applicable federal guidance.
checklist:
- title: Check affected sites and patch
  hint: Inventory core versions and check installed modules for JSON:API. Deploy the fixed release for your branch and check access to restricted content and expected integrations after rollout.
- title: Reduce exposure while arranging updates
  hint: Temporarily uninstall JSON:API if you cannot update now. Account for dependent integrations and test the change. Drupal Steward covers only some attack paths. Update other web-service modules independently.
- title: Move off unsupported branches
  hint: Drupal 10.6.24 is an exceptional fix for Drupal 10. Plan migration to Drupal 11.4 or later. Drupal 11.3 and earlier Drupal 11 branches are no longer covered.
sources:
- name: Drupal Security Team advisory SA-CORE-2026-020
  says: Confirms module requirements, fixed releases, exploitation and temporary mitigation.
  url: https://www.drupal.org/sa-core-2026-020
  primary: true
- name: CISA Known Exploited Vulnerabilities Catalog
  says: Lists CVE-2026-154269 with a December 20 federal deadline.
  url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  primary: true
---

Drupal’s core JSON:API module can expose restricted data or values because it does not apply all required access checks in affected versions. Drupal confirms exploitation and says the issue requires the module to be installed. This is a separate issue from the [November installer vulnerability](/incidents/drupal-installer-incomplete-fix/).

Drupal lists affected ranges below 10.6.24, 11.0.0 to below 11.4.15, 11.5.0 to below 11.5.1, and 12.0.0 to below 12.0.1. It released fixes in 10.6.24, 11.4.15, 11.5.1 and 12.0.1. The Drupal 10 fix is exceptional because that major version is out of support. Sites should move to Drupal 11.4 or higher as soon as feasible. If patching must wait, Drupal gives temporary uninstallation of JSON:API as a mitigation. Drupal Steward does not cover every known path.

Review relevant HTTP and application logs for unexpected access to restricted information. Investigate suspicious requests against the site's access policy. CISA lists a December 20 deadline for covered US federal agencies.
