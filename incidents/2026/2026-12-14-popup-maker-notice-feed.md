---
title: Popup Maker’s poisoned notice feed installs WordPress backdoors through administrator sessions
level: 4
date: 2026-12-14
tags:
  - WordPress
  - Popup Maker
  - supply chain
  - JavaScript
ecosystems:
  - wordpress
summary: Wordfence confirms a poisoned Popup Maker notice feed executes JavaScript in administrators’ browsers on Core 1.17.1–1.24.0 and can install a backdoor. Update to Core 1.25.0 outside wp-admin, clear cached notices and investigate persistence; an update alone does not clean a compromised site.
splash: Popup Maker Core 1.17.1–1.24.0 sites where a manage_options user opens wp-admin; Pro does not protect vulnerable Core.
wipe: Close wp-admin; update or deactivate Core externally, remove cached notices, then investigate hidden users, plugins and persistence.
inTheWild: yes
inTheWildNote: Wordfence reports affected sites and authenticated backdoor-plugin uploads.
cves: []
fixed:
  - product: Popup Maker Core
    version: 1.25.0
    status: Removes remote community-notice request; requires WordPress 6.7 and PHP 7.4
timeline:
  - date: Dec 13, 23:02 UTC
    title: First reported malicious plugin upload
    body: This is the first reported upload, not the established start of feed compromise.
  - date: Dec 14, 03:58 UTC
    title: Official feed still serves the malicious notice
    body: Wordfence observes global notice 491648; the response is a Cloudflare cache hit with a 31-day max-age.
  - date: Dec 14, 2026
    title: Wordfence discloses the campaign and response guidance
    body: The public RSS dates publication to 04:38:25 UTC. Vendor and WordPress.org Plugins Team notified; full attack start and victim count remain unknown.
checklist:
  - title: Update without opening the affected dashboard
    hint: Close existing wp-admin tabs. Use hosting controls or wp --skip-plugins --skip-themes plugin update popup-maker --version=1.25.0. Core 1.25.0 requires WordPress 6.7 and PHP 7.4; if unavailable, deactivate Popup Maker outside wp-admin. Check Core even with Pro installed; Pro 1.2.2 does not mitigate affected Core. Core 1.17.0 strips this exact script but retains the obsolete feed path and should also be updated.
  - title: Remove the cached notice after updating
    hint: Run wp --skip-plugins --skip-themes transient delete pum_plugin_notices. Verify removal from persistent object caches and flush that cache if necessary; an external cache may hold it outside wp_options.
  - title: Inspect administrators and plugins through an external route
    hint: Use hosting controls or wp --skip-plugins --skip-themes user list --role=administrator; inspect the database or engage a responder if uncertain. The reported backdoor hides administrators and plugins in normal wp-admin views. Run a full Wordfence High Sensitivity scan and review administrator activity, installations and server logs; a clean scan is not definitive.
  - title: Hunt the complete published indicators
    hint: "Network: wpopupmakerr[.]com/c-assets/loader.js; wpopupmakerr[.]com/07ca0686dde1/wp-cron-health.php; reported failed-login IPs 161.97.157.182 and 120.24.47.192. Notice/script markers: 491648, FZ_N10, pum-cache-repair-js. Inspect transient pum_plugin_notices (wp_options key _transient_pum_plugin_notices without external cache); the key name alone is benign. Paths/files: wp-content/plugins/wp-uploads-manager, xjox-*.php, wp-content/uploads/fz[0-9a-z]{6}.php. Cron: xjox_hb; option pattern: xjox_[0-9a-f]{6}_cfg. Loader SHA-256: b587b7d74b3d09e07f50fa413abdd6d16a73b3724bfac60cebc3cb80bc8f5589. The report lists 13 indicator entries/patterns plus the cache location; match alone does not prove compromise. Cached notice proves delivery, not execution or successful installation. Absence of these artifacts cannot rule out an attacker-selected alternative payload."
  - title: Remove persistence and invalidate access after suspected compromise
    hint: Escalate malicious persistence or unexplained administrator/plugin uploads. Preserve evidence, remove malicious users and files, rotate WordPress and hosting credentials, revoke active sessions and regenerate WordPress authentication keys and salts. Updating or deactivating blocks this delivery path but does not remove an existing backdoor.
sources:
  - name: Wordfence original Popup Maker report
    url: https://www.wordfence.com/blog/2026/12/popup-maker-supply-chain-compromise/
    primary: true
    says: Article endpoint returned empty HTTP202; complete article read from its publisher’s public RSS content:encoded field. Reports affected clients, prerequisites, version boundaries, full indicators and external remediation.
  - name: Wordfence public RSS with complete original article
    url: https://www.wordfence.com/blog/feed/
    primary: true
    says: Same publisher and evidentiary origin, not independent corroboration. Full embedded article and publication time December 14 04:38:25 UTC were read.
  - name: WordPress.org publisher plugin record
    url: https://api.wordpress.org/plugins/info/1.2/?action=plugin_information&request%5Bslug%5D=popup-maker
    primary: true
    says: Current Core version 1.25.0; requires WordPress 6.7/PHP 7.4. This release predates the December campaign; no December patch-release date inferred.
---

A compromised **vendor-controlled notification feed** delivered global notice **491648** to older Popup Maker installations. Its custom wp_kses allowlist preserves the campaign’s script in **Core 1.17.1–1.24.0**. A logged-in user with **manage_options** must open a wp-admin page displaying it. Further plugin installation also depends on plugin-management capabilities and the update configuration. The plugin’s **600,000-plus installations are not a confirmed victim count**.

Wordfence credits **Arne De Meulenaere of Blue Fox Marketing** with reporting affected client sites. On one Core 1.20.5 site, six authenticated plugin uploads followed admin page loads by three to eight seconds without manual uploads. The fake WP Uploads Manager reportedly creates hidden administrators and provides passwordless login, file management, PHP execution, self-repair and credential beacons. Core files on reported 1.20.5/1.21.5 sites matched official checksums: valid files do not clear a site exposed through its feed. Actual affected-site evidence supports L4.

Static analysis of the recovered loader shows admin-session token retrieval, attacker-selected ZIP upload/replacement and activation, credential/login-link transmission and an optional PHP probe. The exact command-and-control response delivered to the reported site was not retained, so do not equate every loader capability with a fully observed operation.

**Core 1.25.0 removes the remote-notice request**, rather than cleaning existing compromise. Core 1.17.0 strips this exact script but remains obsolete. Pro 1.2.2 lacks the reviewed feed code yet can coexist with vulnerable Core and supplies no protection. Update externally, clear the transient and check persistence before relying on the site. No CVE, total successful infections, final feed-compromise start or attribution linking this to ExtendThemes is established.
