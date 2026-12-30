---
title: PaperCut releases NG/MF fixes for exploited chains and seven disclosed vulnerabilities
level: 4
date: '2026-12-24'
tags:
- PaperCut
- printing
- active exploitation
summary: PaperCut released 26.0.8 and 25.0.15 for seven CVEs after targeted NG/MF attacks. Linux/macOS should use 26.0.8 or later for earlier Print Provider fixes too. Keep public access blocked through upgrade and verification; check every server for compromise and prepare Release Station and custom-script changes.
splash: NG/MF on Windows, Linux or macOS; public servers first. Individual flaws need specific accounts, features or file access.
wipe: Install 26.0.8 or 25.0.15; use 26.0.8+ on Linux/macOS. Keep public access blocked until verified, and investigate existing compromise.
inTheWild: 'yes'
inTheWildNote: CISA confirms 160616, 160618 and 160619; not every December 29 issue is confirmed.
cves:
- id: CVE-2026-160619
  score: 9.2
  name: MF device-integration deserialization
  description: An unauthenticated attacker needs network access and the ability to write a crafted file into a sensitive location; execution runs as the Application Server account.
- id: CVE-2026-160620
  score: 9.2
  name: NG/MF username normalization privilege escalation
  description: An attacker able to register a user whose name normalizes to an administrator name can obtain that administrator’s access rights.
- id: CVE-2026-160621
  score: 7.5
  name: MF legacy card-converter script restrictions
  description: Deployments upgraded from before 22.1.1 may retain wildcard approval. An attacker able to supply and enable a script at an allowed location can run code; the update removes legacy wildcard configurations.
- id: CVE-2026-160616
  score: 7.1
  name: NG/MF external API authorization
  description: An authenticated non-privileged attacker with API network access can change restricted configuration and integration settings, including security controls.
- id: CVE-2026-160617
  score: 7.1
  name: MF sensitive configuration exposure
  description: An authenticated attacker reaching the API from an allowed address can retrieve sensitive values because its deny list is incomplete and applied before name normalization.
- id: CVE-2026-150054
  score: 6.3
  name: NG/MF Release Station authorization
  description: An unauthenticated remote attacker reaching Release Station initialization can obtain a token. With a valid token, station authorization can be bypassed to view, redirect or cancel held jobs; unauthorized internal-user registration additionally requires internal user management to be enabled.
- id: CVE-2026-160618
  score: 5.9
  name: MF scan destination validation
  description: With scan-to-folder configured, an attacker with privileged access and API network reachability can write attacker-controlled files to folders writable by the Application Server account.
fixed:
- product: PaperCut NG/MF 26.x
  version: 26.0.8
  status: Available; recommended on Linux/macOS for earlier Print Provider fixes too
- product: PaperCut NG/MF 25.x
  version: 25.0.15
  status: Available for this bulletin; lacks December 10 Linux/macOS Print Provider fixes
- product: PaperCut NG/MF 24 and earlier
  version: none
  status: No backport; migrate to 26.0.8 after checking upgrade requirements
timeline:
- date: Dec 24, 2026, 05:00 UTC
  title: PaperCut warns of targeted exploitation
  body: The vendor publishes advance notice at 16:00 AEDT, asks customers to cut public access, and withholds CVE IDs and technical details until release.
- date: Dec 28, 2026, 23:00 UTC
  title: NG/MF fixes and full bulletin released
  body: 'December 29 at 10:00 AEDT: 26.0.8 and 25.0.15 become available. The bulletin lists seven CVEs, additional hunting indicators and feature changes; it does not establish that every CVE was exploited.'
- date: Dec 30, 2026, 06:10 UTC
  title: PaperCut adds an early device indicator and recovery guidance
  body: The 17:10 AEDT revision asks every customer to recheck unrecognized devices, even after earlier checks or upgrades. No further release or confirmed subsequent wave is reported as of that review.
- date: Dec 30, 2026
  title: CISA lists three December 29 issues and an earlier Release Station flaw
  body: 160619 and earlier 94182 have January 2 FCEB deadlines and forensic triage; 160616 and 160618 are due January 13 and lack that flag. This does not establish exploitation of all seven December 29 CVEs.
checklist:
- title: Cut every route from the internet
  hint: Ask the network team to check firewall rules, port forwarding, reverse proxies, load balancers and published services. Block all inbound internet access to the server, including proxy paths, until upgraded, the version is confirmed and compromise indicators are checked. A reverse proxy alone, a hidden address or a different port is insufficient. Use VPN for required remote management; payment-gateway dependencies do not remove the recommendation.
- title: Hunt for every published warning sign
  hint: 'Check every installation, including internal-only and already upgraded servers. Preserve evidence and inspect unfamiliar or administrator-lookalike accounts; creation then deletion or unexpected administrator-right changes; unapproved scan actions, Site Servers or settings; unexpected *.jar/plugin files in [install dir]/server/lib-ext/; missing, truncated or edited server.log; unexplained restarts; and endpoint/WAF/SIEM/IDS/IPS alerts. Review unfamiliar outbound Application Server traffic, including 89.124.117.240. Search logs for created a new scan action: "Scan to Archive", server "pcsite" (pcsite.local), and New internal user account created via card self-registration. Recheck devices your team did not add: random-looking names such as device\devxtfuzd, shown as "Development/Beta Generic Device", or an unexpected exceeded-device-limit message. PaperCut marks this device sign as an early indicator still being verified. Keep monitoring updated and staffed. A match alone does not prove compromise; no match does not establish safety.'
- title: Install the correct release across the whole deployment
  hint: 'Review the linked upgrade guide and keep a current backup. Obtain vendor installation files or use About > Version info > Check for updates. Upgrade the Application Server and all Site Servers together, update secondary print servers, keep the same release branch, and verify each About page. Install 26.0.8 even after 26.0.7, or 25.0.15 even after 25.0.14. On Linux/macOS use 26.0.8 or later: 25.0.15 lacks the December 10 Print Provider fixes. Version 24 and earlier has no backport; check upgrade requirements and move to 26.0.8. Keep public access blocked until verification.'
- title: Rebuild when compromise is suspected
  hint: Activate incident response and secure current backups and investigation evidence. PaperCut recommends wiping and rebuilding the Application Server and restoring a clean backup from before suspicious activity. Investigate the wider environment and exposed credentials through incident response; installing the update will not establish cleanup. Restore the Application Server and database from a clean pre-compromise backup, then upgrade. To recover only newer balances, use an offline staging machine for the latest database, export the User list report as CSV and follow the vendor batch-import guide to import balances into the restored system; this does not restore reporting data or all later changes.
- title: Check internal exposure too
  hint: Verify non-public status with the network team, restrict which internal systems can reach NG/MF, and prioritize networks shared with students, guests or unmanaged devices. Not using a feature is not protection. PaperCut explicitly excludes Hive, Pocket, Mobility Print and Print Deploy from this notice. If upgrade is delayed, review Options > Advanced > Security and Options > General > Hold/Release Queues > Allowed release station IP addresses, limit internal access to trusted users/devices and maintain staffed monitoring.
- title: Prepare Release Stations for mandatory shared-secret authentication
  hint: Follow the linked hardening guide for PC/kiosk Release Stations; copier release and Mobile Print Release are unaffected. Stations not already hardened will stop connecting. On 26.0.7/25.0.14 prepare before upgrading; otherwise do it immediately afterward. Copy [app path]/server/data/release-station-secret.dat securely to each station, restrict access to its running account, and point shared-secret-file in config.properties to that local file. The shared distribution model needs the same local folder on every PC. Remove temporary distribution copies. If security.release-station.legacy-authentication-enabled is Y in [app path]/server/security.properties, set it to N and restart the Application Server; keep legacy mode off. Allow actual station addresses under Allowed release station IP addresses; upgrades replace wildcard addresses with localhost unless a custom list exists. Restart each station and test sign-in, release and cancel.
- title: Check Config Editor access and custom card-converter scripts
  hint: 'After upgrade, other administrators can view Config Editor settings but cannot save unless specifically authorized in security.properties; the built-in admin retains access. Review the linked checklist and Config Editor guide before delegating. For card converters, the upgrade clears legacy wildcard approval. Only approve scripts your team recognizes: set the exact path in server/security.properties using security.card-no-converter-script.path-allow-list, omit any javascript: prefix from the log warning, restart the Application Server and test a swipe. The warning in Logs > Application Log names a blocked script. Converters using class: no longer run and cannot be allowlisted; contact the partner or PaperCut Support before upgrading. Do not restore wildcard approval.'
sources:
- name: PaperCut original advance notice and FAQ
  url: https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/
  primary: true
  says: December 24 advance warning and FAQ retain isolation, VPN and rebuild guidance; December 28 update confirms release at 23:00 UTC and points to the full bulletin.
- name: PaperCut full December 29 security bulletin
  url: https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/
  primary: true
  says: Seven CVEs and vendor CVSS4.0 scores, conditional prerequisites, released versions, platform caveat, all added indicators, server-wide upgrade and post-upgrade investigation guidance. Exploitation of every listed issue is not established.
- name: PaperCut 26.0.8 / 25.0.15 upgrade checklist
  url: https://www.papercut.com/kb/Main/26-0-8-upgrade-checklist/
  primary: true
  says: 'Release Station hardening becomes mandatory, Config Editor editing restrictions, cleared wildcard converter approval, exact script allowlisting and unsupported class: converters.'
- name: PaperCut Release Station hardening guide
  url: https://www.papercut.com/help/manuals/ng-mf/releasestation/securing-your-release-station-setup/
  primary: true
  says: Shared-secret file distribution/configuration, legacy mode off, allowed addresses, retained custom lists, testing, file protection and secret replacement; copier/mobile release exclusions.
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: December 30 PaperCut additions; 160619/94182 due January 2 with forensic triage, 160616/160618 due January 13 without that flag.
- name: PaperCut December 10 bulletin
  url: https://www.papercut.com/kb/Main/security-bulletin-dec-2026/
  primary: true
  says: Earlier 94182 needs a reachable server and default Release Station allowed addresses; 26.0.7/25.0.14 and authentication changes address it. Its earlier no-exploitation statement is superseded by KEV for this CVE.
updated: '2026-12-30'
---

PaperCut released **26.0.8 and 25.0.15 at December 28, 23:00 UTC**, equivalent to December 29 at 10:00 AEDT. NG/MF 26.x through 26.0.7, 25.x through 25.0.14, and 24.x or earlier on Windows, Linux and macOS need the relevant update, including internal-only deployments. Hive, Pocket, Mobility Print and Print Deploy are excluded. Version 24 and earlier has no backport.

The vendor confirms remote code execution through multi-step chains using up to four vulnerabilities in a small number of attacks on public-facing servers. The bulletin lists seven issues with **CVSS 4.0** scores, spanning MF device deserialization and scan actions, NG/MF username normalization, external API settings, Release Station authorization and legacy card-converter configuration. Each has its own prerequisites as described above; the bulletin does **not** establish that all seven were exploited. The attacker identity and victim total remain undisclosed. Vendor-confirmed targeted exploitation keeps this event at L4.

The December 10 releases do not substitute for this update. Conversely, **25.0.15 fixes this bulletin’s issues but lacks December 10 Linux/macOS Print Provider fixes**; PaperCut recommends 26.0.8 or later on those platforms. Upgrade all related servers and prepare the documented Release Station, Config Editor and card-converter changes. Keep internet access blocked through version verification and indicator checks; prioritize servers that are or were public. Installing the update cannot remove an existing compromise. Preserve evidence and activate incident response, with rebuild and a clean pre-intrusion backup when compromise is suspected. The August attacks remain separate background, without a demonstrated common actor or shared victim count.

**December 30 follow-up.** At **06:10 UTC** (17:10 AEDT), PaperCut added the early unrecognized-device indicator above and explicitly asked customers to check it even after prior checks or patching. It had not confirmed a subsequent attack wave as of that review and had no further release scheduled; that is a dated observation, not a claim that attacks have ended. Prefer keeping the Application Server off the internet. If access is necessary, reconnect only after upgrade, version confirmation and indicator checks; use Mobility Print remote printing for off-network printing and VPN for remote administration.

CISA’s December 30 KEV additions confirm exploitation of **CVE-2026-160616, CVE-2026-160618 and CVE-2026-160619**. They also include the **earlier CVE-2026-94182**, which is not an eighth new CVE in the December 29 bulletin. The older Release Station XML-RPC issue needs a reachable Application Server with `auth.release-station.allowed-addresses` at its default `*`, even if Release Stations are unused. The December 10 fix was 26.0.7/25.0.14 with Release Station changes; the current 26.0.8/25.0.15 update and hardening above remain necessary for the later issues. Its older bulletin’s no-known-exploitation statement no longer describes 94182 after the KEV addition. Do not infer that all four were chained in every attack. FCEB deadlines differ: **January 2, 2027** with forensic triage for 160619/94182, **January 13** for 160616/160618, which have no triage flag. The vendor’s investigation and compromise-response guidance remains applicable.
