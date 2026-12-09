---
title: Hex ecosystem clients fix Windows command injection and cross-repository token leakage
level: 3
date: '2026-12-07'
tags:
- Hex
- Windows
- Erlang
- command injection
ecosystems:
- elixir
- erlang
summary: The December Hex batch fixes two Windows browser-opening command injections and a hex_core/rebar3 leak of Hex.pm credentials to custom repository APIs on any OS. The Hex Mix client is not affected by that token leak. Upgrade Hex to 2.8.0, hex_core to 0.22.0 and rebar3 to 3.28.1 as applicable; no attacks are reported.
splash: Windows clients opening API URLs; hex_core/rebar3 users or CI with a custom API lacking its own key.
wipe: Upgrade Hex to 2.8.0, hex_core to 0.22.0 and rebar3 to 3.28.1 as applicable; assess custom API credentials and pause unpatched URL-opening flows.
inTheWild: 'no'
inTheWildNote: Public examples are disclosed; these sources report no in-the-wild exploitation.
oneLiner: Untrusted API URLs can become Windows commands; a separate authentication fallback can hand Hex.pm login credentials to a custom repository API.
cves:
- id: CVE-2026-141137
  score: 7.7
  name: Device-authorization browser opener
  description: 'GHSA-f4x4-qhcf-rrwh: Windows device authentication with open_browser enabled, or an untrusted URL passed to the opener. Affects Hex >=2.5.0 and <2.8.0, hex_core >=0.19.0 and <0.22.0, and rebar3 from 3.27.1; see the release/code evidence for the rebar3 fix. CVSS 4.0.'
- id: CVE-2026-141260
  score: 7.7
  name: Organization-authentication and staged-release browser opener
  description: 'GHSA-32v6-xv6r-7w2f: Hex >=2.6.0 and <2.8.0 opens organization-authentication URLs while fetching dependencies; from 2.7.0 it also opens staged-release approval URLs. Windows and WSL without xdg-open are affected. CVSS 4.0.'
- id: CVE-2026-141265
  score: 7.1
  name: Global credential fallback to custom repository APIs
  description: 'GHSA-jpr7-62cv-j99c: hex_core >=0.19.0 and <0.22.0 and rebar3 from 3.27.1 can send Hex.pm OAuth credentials to an independent repository API without its own API key, and the path added in 0.20.0 can expose CI Workload Identity tokens. Any OS; the Hex Mix client is not affected. CVSS 4.0.'
fixed:
- product: Hex Mix integration
  version: 2.8.0
  status: Fixes both client browser-opening paths
- product: hex_core
  version: 0.22.0
  status: Fixes device authorization and cross-repository credential routing
- product: rebar3
  version: 3.28.1
  status: Updated hex_core; tagged source fixes opener and custom-API credential fallback
timeline:
- date: Dec 7, 2026
  title: Three client security advisories become public
  body: EEF CNA and maintainer advisories disclose two Windows command injections and a custom-repository API credential leak on any OS. No attack campaign is reported.
- date: Dec 7, 2026
  title: Client releases fix URL handling and credential routing
  body: Hex 2.8.0 fixes both browser command injections; hex_core 0.22.0 also restricts global OAuth and Workload Identity credentials to Hex.pm. rebar3 3.28.1 updates it and tagged source verifies both classes of fix; advisory fields are incomplete.
checklist:
- title: Upgrade every affected local and CI client
  hint: 'Run mix local.hex --force for Hex 2.8.0. Update direct hex_core dependencies to 0.22.0 or later and verify the resolved build. For rebar3, use 3.28.1: rebar3 local upgrade applies to rebar3 local install installations; otherwise use the official release file or package manager. Check Windows agents and developer machines separately; updating the hosted registry does not update their executables.'
- title: Pause the affected browser-opening flows until patched
  hint: 'For applications using hex_api_oauth:device_auth_flow/5, omit the open_browser option and show the verification URL instead. This is the advisory workaround for CVE-2026-141137 only. CVE-2026-141260 has no published workaround: avoid affected Windows/WSL organization-authentication fetches and staged-release approval opens until upgraded; do not assume disabling one authentication opener covers every caller.'
- title: Remove unsafe custom-API fallback and assess credentials already sent
  hint: For CVE-2026-141265, the advisory workaround is an api_key for every repository with its own api_url, using a repository-specific key issued by that service, never reused Hex.pm credentials. Prioritize upgrading; inspect local and CI configurations, including repositories traversed by rebar3 pkgs <name>. Users configured only for Hex.pm and its organizations are unaffected by this leak, as is the Hex Mix client. If Hex.pm credentials may have reached any non-Hex.pm API under the affected configuration, even a trusted service, stop providing Hex.pm 2FA codes to it; through official Hex.pm account controls revoke affected sessions/tokens and reauthenticate, then review package publishing and CI Workload Identity activity. For potentially exposed CI identities, pause affected jobs and restrict their authorization through trusted CI/target-platform identity settings; signing out of Hex.pm does not by itself revoke a CI OIDC token. This follow-up concerns the actual request path, not a finding that every account was compromised.
- title: Check API configuration and investigate actual command execution
  hint: The attacker must control the configured API response or change it; an ordinary dependency fetch alone does not establish compromise. Review unexpected API endpoints and authentication/approval URLs. As defensive follow-up, preserve client/CI and Windows process records if suspicious browser-opening activity occurred. If unauthorized commands actually ran, isolate the host and revoke or rotate credentials reachable by that process through their issuers. The examples are not incident-specific hunting indicators, and no victim total is established.
sources:
- name: 'EEF CNA: device-authorization opener'
  url: https://cna.erlef.org/cves/CVE-2026-141137.html
  primary: true
  says: December 7 disclosure; Windows, API-response control, browser option, ranges, public example, environment-variable exposure and 7.7 CVSS 4.0. The rebar3 range has no upper bound in this record.
- name: 'EEF CNA: Hex URL opener'
  url: https://cna.erlef.org/cves/CVE-2026-141260.html
  primary: true
  says: December 7 disclosure; Hex 2.6.0 to before 2.8.0, separate fetch/publish callers, Windows and WSL without xdg-open, no workaround, 7.7 CVSS 4.0.
- name: Maintainer device-authorization advisory
  url: https://github.com/hexpm/hex_core/security/advisories/GHSA-f4x4-qhcf-rrwh
  primary: true
  says: Fixes hex_core in 0.22.0; lists Hex through 2.7.0 and rebar3 through 3.28.0 but leaves their patched-version fields empty. Same disclosure origin as the CNA.
- name: Maintainer Hex URL advisory
  url: https://github.com/hexpm/hex/security/advisories/GHSA-32v6-xv6r-7w2f
  primary: true
  says: The advisory still says no fixed release/workaround, while the 2.8.0 release explicitly names this fix. Preserve the evidence difference without inferring exact publication order within the day.
- name: Hex 2.8.0 release
  url: https://github.com/hexpm/hex/releases/tag/v2.8.0
  primary: true
  says: December 7 release explicitly fixes both CVEs with rundll32 URL handling instead of cmd /c start. Also includes separate registry-signing changes.
- name: rebar3 3.28.1 security release
  url: https://github.com/erlang/rebar3/releases/tag/3.28.1
  primary: true
  says: December 7 security release updates hex_core to 0.22.0.
- name: rebar3 3.28.1 tagged OAuth opener
  url: https://raw.githubusercontent.com/erlang/rebar3/3.28.1/apps/rebar/src/vendored/r3_hex_api_oauth.erl
  primary: true
  says: Windows opener passes the URL to rundll32 with url.dll,FileProtocolHandler through spawn_executable; no cmd interpreter.
- name: 'Hex incident follow-up: client update instructions'
  url: https://hex.pm/blog/security-incident-follow-up
  primary: true
  says: Specifies mix local.hex --force and installation-specific rebar3 upgrade methods. Its server-intrusion findings concern a separate incident.
- name: 'EEF CNA: cross-repository token leak'
  url: https://cna.erlef.org/cves/CVE-2026-141265.html
  primary: true
  says: Custom API without a dedicated key plus login/CI identity prerequisites; Hex Mix and Hex.pm-only configurations are unaffected by this flaw; 7.1 CVSS 4.0.
- name: Maintainer cross-repository token advisory
  url: https://github.com/hexpm/hex_core/security/advisories/GHSA-jpr7-62cv-j99c
  primary: true
  says: Fixed in hex_core 0.22.0; per-repository api_key for every independent api_url is the workaround.
- name: hex_core 0.22.0 release
  url: https://github.com/hexpm/hex_core/releases/tag/v0.22.0
  primary: true
  says: Same batch fixes command injection and CVE-2026-141265 global OAuth/Workload Identity credential routing.
- name: rebar3 3.28.1 tagged credential routing
  url: https://raw.githubusercontent.com/erlang/rebar3/3.28.1/apps/rebar/src/vendored/r3_hex_cli_auth.erl
  primary: true
  says: Custom APIs no longer obtain global OAuth; Workload Identity executes only for Hex.pm repositories.
---

These client security flaws were disclosed on December 7, separate from the [November Hex registry intrusion](/incidents/hex-registry-intrusion/). They are grouped as the coordinated December 7 Hex 2.8.0 / hex_core 0.22.0 / rebar3 3.28.1 release batch. L3 reflects a mainstream package client and public command-injection examples; the sources do not establish exploitation in attacks or a victim count.

For command injection, the attacker must control the API response the client uses, or be able to alter it. This is not a finding that every official Hex response is hostile or that a downloaded package alone triggers the flaw. On Windows, command-shell environment expansion can undo caret escaping before an injected separator is processed. The command runs as the client user; environment variables can also enter the opened URL and expose process credentials.

**CVE-2026-141137** covers the device-authorization opener in hex_core and vendored copies. Hex **2.5.0–before 2.8.0**, hex_core **0.19.0–before 0.22.0**, and rebar3 from **3.27.1** are affected under the stated Windows/browser-opening conditions. **CVE-2026-141260** affects Hex **2.6.0–before 2.8.0** when fetching dependencies starts organization authentication; the staged-release approval path was added in **2.7.0**. This second flaw also applies under **WSL without xdg-open**. Do not extend that WSL statement to every device-authentication implementation.

The original advisory fields are not fully synchronized: one says no Hex fixed release, another leaves Hex/rebar3 patched-version fields empty, and the CNA gives rebar3 no upper bound. The **Hex 2.8.0** release explicitly names both CVEs. **hex_core 0.22.0** is the maintainer's device-authentication fix; **rebar3 3.28.1** updates it, and its tagged vendored source directly invokes rundll32 with a URL argument rather than cmd. Those release/source facts support the upgrade guidance without treating incomplete advisory fields as a new unresolved flaw.

**CVE-2026-141265** is a separate credential-routing issue on **any OS; the Hex Mix client is not affected**. When a user is logged in to Hex.pm, or CI uses Workload Identity, an API request to a non-Hex.pm repository with its own `api_url` and no `api_key` can fall back to the global OAuth credential. That API can request a 2FA code; refresh flows can send the refresh token, and CI can send a Hex.pm-audience OIDC token. Workload Identity was added in hex_core 0.20.0; the 0.21.0 audience check still lets a custom API request hexpm as its audience. These credentials can support account impersonation and package publishing, but the sources do not report actual account theft or poisoned packages. It affects hex_core **0.19.0–before 0.22.0** and rebar3 from **3.27.1**; relevant `rebar3_hex` tasks from **7.3.0** call the library, so verify the resolved hex_core dependency. The 3.28.1 tagged source restricts global OAuth and Workload Identity to Hex.pm and its organizations, supporting the upgrade recommendation.
