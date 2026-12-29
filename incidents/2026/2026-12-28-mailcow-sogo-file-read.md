---
title: mailcow patches exploited SOGo file read that can expose every mailbox
level: 4
date: '2026-12-28'
tags: [mailcow, SOGo, email, credential exposure]
summary: mailcow reports exploitation of an unauthenticated SOGo file-read flaw that can give access to every mailbox. SOGo is enabled by default. Release 2026-12b includes upstream source fixes and restricts the internal Dovecot master login; earlier December releases still need updating. Rotate a manually configured DOVECOT_MASTER_PASS after upgrading.
splash: mailcow installations with SOGo enabled, which is the default, and reachable by an attacker; no initial login is required.
wipe: Update to mailcow 2026-12b, verify both patched container images, rotate a configured master password and investigate prior exposure.
inTheWild: 'yes'
inTheWildNote: mailcow says it has reports that the SOGo flaw is already being exploited.
cves: []
fixed:
- product: mailcow suite
  version: 2026-12b
  status: Security release; earlier December releases do not contain this fix
- product: mailcow SOGo container
  version: 5.12.14-2
  status: Patched image; the SOGo application version alone is insufficient
- product: mailcow Dovecot container
  version: 2.3.21.1-7
  status: Restricts the internal master login; update alongside SOGo
mitigation:
  file: data/conf/nginx/site.sogo-workaround.custom
  code: |
    if ($request_uri ~* "^[^?]*(\x5c|%5c|%255c|%00)") { return 403; }
    if ($request_uri ~* "^[^?]*(/|%2f|%252f)(\.|%2e|%252e){2}(/|%2f|%252f|;|\?|$)") { return 403; }
    if ($request_uri ~* "^/*[^/?]*(%2f|%252f)") { return 403; }
  note: Vendor's alternative request-filter workaround. After creating the file, run docker compose restart. It does not replace the update or incident assessment.
timeline:
- date: Dec 28, 2026
  title: mailcow merges its SOGo and Dovecot response
  body: PR 7866 cherry-picks two SOPE fixes and restricts the internal master login to localhost and SOGo. A separately configured master user retains its existing behavior.
- date: Dec 28, 15:11 UTC
  title: Release 2026-12b publishes the critical update and exploitation warning
  body: The project says all installations with SOGo enabled are affected and gives two workarounds. At disclosure, upstream SOGo has no release containing the source fixes.
checklist:
- title: Back up and update the complete mailcow installation
  hint: From the mailcow-dockerized directory, follow the official update guide and run ./update.sh to install 2026-12b. Back up first and review customizations. If you previously selected another update branch, use the guide's ./update.sh --stable route; the legacy branch is unsupported. Use docker compose images to verify ghcr.io/mailcow/sogo:5.12.14-2 and ghcr.io/mailcow/dovecot:2.3.21.1-7; a SOGo 5.12.14 string alone does not show patch status.
- title: Rotate a manually configured master password after updating
  hint: If DOVECOT_MASTER_PASS is set in mailcow.conf, replace it after the update as the release instructs. Apply the changed environment with docker compose up -d and verify legitimate consumers. The new restriction applies to the generated internal login; PR 7866 says a separately configured master user works as before. Do not assume the patch revokes a copied custom master password.
- title: Disable SOGo or apply the vendor filter if patching must wait
  hint: Set SKIP_SOGO=y in mailcow.conf and run docker compose up -d, then docker compose restart. This disables webmail, CalDAV/CardDAV and ActiveSync. Alternatively, create the custom nginx file shown above with all three vendor rules, then run docker compose restart. These are interim controls, not proof that earlier access did not occur.
- title: Preserve logs and investigate historical mailbox access
  hint: As an incident-response precaution, preserve reverse-proxy, SOGo and Dovecot authentication/activity logs and correlate unexpected web requests, logins and mailbox access. Escalate suspicious activity to your responders and review exposed credentials and mail contents. The cited originals publish no attack-specific IoCs or confirmed victim count; lack of an indicator match cannot clear a server.
- title: Review upgrade side effects before changing domains or automation
  hint: The release warns that deleting a domain now removes its DKIM key, BCC maps and alias domains. Recreating it generates a new key requiring a DNS update. Check backup_and_restore.sh exit status because failures now return 1 and retain old backups; JSON API requests require Content-Type application/json.
- title: Confirm the database update and service health
  hint: The update guide says php-fpm updates the database on first start. Dovecot, SOGo and the watchdog wait, but Dovecot and the watchdog start after five minutes even if it is unfinished. If Dovecot reports a schema-version mismatch, inspect docker compose logs php-fpm-mailcow and keep the release's DB_VERSION when maintaining a custom compose file. Do not treat running containers alone as successful recovery.
sources:
- name: mailcow original 2026-12b release
  url: https://github.com/mailcow/mailcow-dockerized/releases/tag/2026-12b
  primary: true
  says: Confirms exploitation reports, default-enabled SOGo exposure, source-fix backport, custom master-password rotation, both temporary workarounds and operational caveats.
- name: mailcow PR 7866 and complete defensive patch
  url: https://github.com/mailcow/mailcow-dockerized/pull/7866
  primary: true
  says: Identifies the two SOPE source fixes, exact SOGo/Dovecot images, internal-master network restriction and unchanged custom-master behavior.
- name: mailcow 2026-12b tagged compose manifest
  url: https://raw.githubusercontent.com/mailcow/mailcow-dockerized/2026-12b/docker-compose.yml
  primary: true
  says: Pins sogo:5.12.14-2 and dovecot:2.3.21.1-7 in the actual release.
- name: mailcow original December release article
  url: https://mailcow.email/posts/2026/release-2026-12/
  primary: true
  says: Separates December 16, December 17 and December 28 releases; repeats the exploitation warning, backup advice and workaround instructions.
- name: mailcow official update guide
  url: https://docs.mailcow.email/maintenance/update/
  primary: true
  says: Documents updating an existing installation with update.sh and handling customizations.
---

The mailcow team reports attacks exploiting a SOGo flaw that permits reading files inside its container without authentication. Information in those files can provide access to every mailbox on the installation. SOGo is enabled by default. The confirmed vendor exploitation report supports L4; it does not establish how many servers were attacked or that every exposed mailbox was read.

The December 28 security release is **2026-12b**. Earlier December feature/PHP updates are separate releases. mailcow says it backported fixes already present in upstream source because SOGo had not yet shipped a release containing them. Its Dockerfile still names SOGo 5.12.14 while adding SOPE patches, so verify the suite release and container image tags rather than trusting that application version alone. No CVE or CVSS score is supplied for this flaw in the cited release.

PR 7866 also restricts the generated internal master login used by SOGo and sync jobs to localhost and SOGo. It expressly preserves the behavior of a separately configured master user. Follow the release's instruction to change a manually configured master password after upgrading; closing the file-read path is not a substitute for replacing a credential already copied.

The log review and historical-access investigation above are defensive precautions. These originals do not publish attack-specific indicators, a final impact report or compensation outcome. Standalone SOGo operators should follow upstream remediation for their deployment; mailcow's patched image tags are not a universal fixed SOGo release.
