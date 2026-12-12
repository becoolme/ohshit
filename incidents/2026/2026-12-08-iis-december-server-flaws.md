---
title: IIS December flaws enable unauthenticated RCE and secret leaks; NemesIIS exploitation reported
level: 4
date: '2026-12-08'
tags:
- IIS
- ASP.NET
- HTTP.sys
- RCE
- secret exposure
summary: NemesIIS allows pre-authentication RCE on IIS with ASP.NET Framework; Searchlight reports GreyNoise exploitation. Separately, iis2bleed leaks HTTP.sys memory and can expose web.config keys or crash hosts. Install both December .NET Framework and Windows updates, investigate compromise, then rotate exposed secrets.
splash: IIS with ASP.NET Framework; HTTP.sys HTTP/2 or HTTP/3 services, with additional conditions for web.config theft and RCE.
wipe: Install both matching .NET Framework and Windows updates; reboot, investigate compromise, then replace exposed keys and credentials.
inTheWild: 'yes'
inTheWildNote: NemesIIS exploitation reported by Searchlight citing GreyNoise; HTTP.sys not confirmed.
cves:
- id: CVE-2026-142748
  score: 9.8
  name: NemesIIS ASP.NET runtime-compilation code injection
  description: An unauthenticated request can inject code into ASP.NET Framework dynamic compilation. Researchers demonstrate RCE on stock IIS with ASP.NET enabled, without a custom ASP.NET site. .NET Core and .NET 5+ are not affected.
- id: CVE-2026-145705
  score: 7.5
  name: iis2bleed HTTP.sys range-response over-read
  description: HTTP/2 or HTTP/3 range handling can disclose serving-process memory. The web.config route requires an 8.3 short name and runAllManagedModulesForAllRequests not true; RCE additionally needs an explicit machineKey. Crashes and other cached-file leaks do not require that key.
fixed:
- product: .NET Framework 3.5 and 4.6.2–4.8.1 on supported Windows
  version: December 2026 .NET Framework security update
  status: Match both OS and installed Framework branch; full Microsoft KB/build mapping below; restart
- product: Affected Windows HTTP.sys, including Server Core
  version: December 2026 Windows security update
  status: Separate OS update required; standard and listed hotpatch KB/build mappings below
- product: Windows Server 2012 / 2012 R2 IIS with ASP.NET Framework
  version: none
  status: Researcher-affected; no fix listed in these vendor advisories; isolate or decommission
timeline:
- date: Dec 2, 2026
  title: Searchlight and OpenAI report NemesIIS to Microsoft
  body: The researchers jointly report the runtime-compilation chain; the December 8 initial disclosure withholds full details while defenders patch.
- date: Dec 8, 2026
  title: Microsoft releases separate .NET Framework and Windows fixes
  body: NemesIIS and iis2bleed become public. Microsoft initially marks both as not exploited; the researchers publish the HTTP.sys leak, RCE prerequisites and crash findings.
- date: Dec 9, 2026
  title: NemesIIS technical chain and exploitation report published
  body: Searchlight releases the full chain after a VulnCheck PoC and reports GreyNoise-recorded in-the-wild exploitation. CERT-EU issues advisory 2026-024 and recommends both patch families, compromise investigation and secret rotation. The cited material does not establish iis2bleed exploitation or a victim count.
- date: Dec 9, 2026
  title: CISA adds NemesIIS to KEV
  body: CVE-2026-142748 is added with a December12 federal remediation deadline and required forensic triage. This does not establish exploitation of CVE-2026-145705 or a victim count.
- date: Dec 11, 2026
  title: Microsoft distinguishes the additional IIS OOB fix and full reboot
  body: Microsoft confirms active NemesIIS exploitation and directly observed ARTEX in many attacks; predicted ARTEX use against the separate IIS flaw is an assessment, not observed attribution. Its guidance distinguishes NemesIIS from CVE-2026-105519, fixed by the December10 Windows OOB update. Install the applicable .NET Framework update as well; the cumulative OOB Windows package supersedes the December8 Windows package, not the .NET fix. Restarting IIS or recycling pools is insufficient for the server update path.
checklist:
- title: Inventory the exposed runtime and HTTP.sys services
  hint: Check IIS Windows features for ASP.NET on .NET Framework, including Exchange and SharePoint hosts; a custom ASP.NET site is not required. Identify OS version/architecture and installed Framework branch, then match the vendor product rows below. For the HTTP.sys leak, check HTTP/2 and HTTP/3 at the origin, every site/application web.config and any configSource files, 8.3 names with dir /x, runAllManagedModulesForAllRequests and explicit machineKey settings. A CDN protocol test checks the CDN, not the origin. ASP.NET Core is outside NemesIIS and the machineKey route, but does not clear other HTTP.sys memory/crash exposure. The separate December10 OOB fix for CVE-2026-105519 is also required where applicable; see the linked companion incident for its nineteen Windows/Visual Studio mappings. These December8 thresholds do not prove protection against that later flaw.
- title: Install both applicable patch families and restart
  hint: Use the two Microsoft CVE advisories and the complete December CVRF KB/build mappings below. Install the .NET Framework update matching both Windows and the installed Framework line, plus the Windows HTTP.sys update; one does not fix the other. Follow third-party application update requirements and restart affected systems. Verify installed KBs and actual runtime/OS builds against the applicable Microsoft row, including eligibility for hotpatch alternatives. Do not use a single universal version threshold. Isolate or decommission affected unsupported systems with no listed fix.
- title: Use temporary controls only while arranging patching
  hint: For NemesIIS, use the linked Microsoft Azure WAF custom rule matching Front Door or Application Gateway/Containers and its CRS/DRS version; use the original JSON for deployment and JSON-decoded match values in the portal. Confirm blocking and origin coverage; known-pattern rules can miss variants. If ASP.NET Framework is unnecessary, remove that IIS component. For iis2bleed, record current registry values, then set DWORD EnableHttp2Tls, EnableHttp2Cleartext and EnableHttp3 to 0 under HKLM\SYSTEM\CurrentControlSet\Services\HTTP\Parameters and reboot. This is host-wide, forces HTTP/1.1 and breaks gRPC; verify origin fallback to 1.1. Restore only recorded settings after patching and reboot. Blocking ~ or stripping 8.3 names alone only closes the short-name route and leaves over-read/crash paths.
- title: Preserve logs and investigate before relying on key rotation
  hint: 'NemesIIS hunting leads include unusually long URL paths, /.../, backslash-dot-dot-backslash sequences, (X(A)), encoded Unicode quotes %E2%80%9C/%E2%80%9D and line separators such as %E2%80%A8; inspect IIS/HTTP.sys logs and EDR for unexpected children of w3wp.exe, new files and web shells. For iis2bleed, correlate WEB~1.CON or other 8.3-name 404s with subsequent 206 replies to the same client; a malformed multipart Content-Range ending N-(N-2) is another clue. These are research hunting patterns, not validated universal IoCs: a match alone does not prove compromise and absent matches do not clear a host. Preserve evidence and escalate suspicious execution to incident response.'
- title: Close the leak, then rotate keys and other exposed secrets
  hint: 'After patching or closing the leak, investigate and replace explicit ASP.NET machine keys, connection-string passwords and other secrets in web.config/configSource or readable by the application-pool identity. A stolen key remains usable after patching; rotating before closing the leak can expose the replacement. Back up and check application-specific consequences: old ViewState/forms-auth tickets stop validating and old-key encrypted data may become unreadable. Single-server deployments can consider supported auto-generated keys; web farms need the same new key on every node. Follow application-vendor procedures and recheck functionality; rotation alone does not remove an existing web shell. Removing explicit keys does not prove existing registry-backed auto-generated keys were replaced; verify effective replacement using Microsoft-supported procedures.'
- title: Apply the scoped .NET configuration controls only while patching
  hint: 'Microsoft’s Dec11 guidance says to restrict access and apply the separate WAF rules for both CVEs. For NemesIIS on .NET Framework4.x, test disabling Switch.System.IO.UseLegacyPathHandling wherever enabled: runtime AppContextSwitchOverrides, appSettings AppContext.SetSwitch:Switch.System.IO.UseLegacyPathHandling, HKLM\SOFTWARE\Microsoft\.NETFramework\AppContext and startup AppContext.SetSwitch calls. If httpRuntime targetFramework is missing or ≤4.6.1, use an installed supported ≥4.6.2 target or an explicit false switch; compilation targetFramework alone does not disable it, and 4.8.1 is unavailable on Server2016/2019. Framework2.0–3.5 cannot disable legacy path handling. In all relevant apps, including site roots, turn off any compilation urlLinePragmas=true and Page/Control/Master LinePragmas=true. The default is false. These settings only address NemesIIS, can change app behavior and do not replace patch/reboot. Keep Defender cloud protection/EDR block mode and remove ASP.NET compilation-directory AV exclusions, checking both framework paths and tempDirectory overrides. For Exchange, install applicable updates, keep AMSI integration enabled and verify HttpRequestFilteringModule remains present. For SharePoint, install applicable updates and complete the Products Configuration Wizard; verify AMSI on every web application, activating the Antimalware Scanning feature on older configurable builds. Integration is mandatory from the September2025 Public Update. Keep Defender Antivirus active as the AMSI provider.'
sources:
- name: Searchlight initial NemesIIS disclosure
  url: https://www.slcyber.io/research/nemesiis
  primary: true
  says: 'December 8 disclosure: stock IIS with ASP.NET enabled is exploitable without a custom application; affected Server 2012–2025, joint December 2 report and delayed technical writeup.'
- name: Searchlight full NemesIIS research
  url: https://www.slcyber.io/research/nemesiis-writeup
  primary: true
  says: December 9 technical chain, existing Windows ASPX gadgets, public PoC and Searchlight report that GreyNoise recorded exploitation. The bare UTC clock is not assigned a guessed calendar day here.
- name: Microsoft CVE-2026-142748 advisory API
  url: https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2026-142748
  primary: true
  says: Critical 9.8 code injection, runtime-compilation prerequisites, restart requirement and .NET Core/.NET 5+ exclusion. Initial December 8 metadata says not exploited; later researcher reporting differs.
- name: Original iis2bleed research by the discoverers
  url: https://iis2bleed.com/
  primary: true
  says: December 8 original HTTP.sys over-read, conditions for cached web.config/explicit-key RCE, other cached-file exposure and crashes; full workaround, rotation, detection and KB/build tables. Lab demonstrations do not establish active attacks.
- name: Microsoft CVE-2026-145705 advisory API
  url: https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2026-145705
  primary: true
  says: Important 7.5 heap disclosure, initially not exploited. This CVE requires its own Windows update, separate from the .NET Framework update.
- name: Microsoft Azure WAF and upgrade guidance
  url: https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-142748-upgrade-guidance-and-azure-waf-mitigations/4580359
  primary: true
  says: December 8 upgrade/restart guidance and supplementary custom rules differentiated by Azure service and CRS/DRS generation; WAF complements patching.
- name: CERT-EU advisory 2026-024
  url: https://cert.europa.eu/publications/security-advisories/2026-024/
  primary: true
  says: December 9 public advisory corroborates the two distinct flaws, reports later NemesIIS exploitation, distinguishes prerequisites and requires patching, investigation and post-patch secret rotation. Read via ordinary public HTTP after web-reader failures.
- name: Microsoft December 2026 CVRF product/update inventory
  url: https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec
  primary: true
  says: Read-only CVRF inventory supplies every affected product mapping, standard update/hotpatch KB and fixed build reproduced below. No exploit or production-system change was executed.
- name: CISA KEV December9 NemesIIS entry
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: NemesIIS added December9, due December12, triage required; no confirmation of HTTP.sys exploitation.
- name: Microsoft December11 exploitation and response guidance
  url: https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
  primary: true
  says: Distinguishes the two exploited CVEs, both applicable update families, full server reboot and post-compromise key/persistence handling.
updated: '2026-12-12'
---

These are two distinct platform vulnerabilities in the December 8 Microsoft release, grouped under CERT-EU advisory 2026-024. **NemesIIS** is a pre-authentication code-execution chain in IIS and ASP.NET on .NET Framework. It can use ASPX files already present on Windows, so the absence of a custom ASP.NET application is not a safe boundary. ASP.NET must be enabled; this does not mean every Windows installation is exposed. **ASP.NET Core and .NET 5+ are outside that flaw.**

**iis2bleed** is a separate HTTP.sys over-read. HTTP/2 or HTTP/3 range processing can disclose cached serving-process data or crash the host. For the demonstrated web.config route, the file must have an 8.3 short name and the site must not send every request through ASP.NET. An explicit machineKey is additionally required to turn that leak into the demonstrated ViewState RCE. Auto-generated keys are not in web.config. Blocking the short-name route does not fix other file leaks or crashes; the issue can affect HTTP.sys services beyond IIS.

L4 reflects the later **NemesIIS exploitation report** from Searchlight citing GreyNoise, together with public exploitability of a mainstream server platform. Microsoft's December 8 metadata initially says neither vulnerability was exploited. That dated vendor flag does not erase the later report, and no active exploitation of iis2bleed or victim total is established here. The UTC clock in Searchlight's report lacks a separately stated calendar date, so no exact attack time is inferred.

For NemesIIS, Microsoft lists .NET Framework updates on supported Windows 10/11 and Server 2016–2025; researchers also identify Server 2012/2012 R2, for which these advisories list no fix. For iis2bleed, the vendor rows cover Windows 10 1809/21H2/22H2, Windows 11 24H2/25H2/26H1/26H2 and Server 2019/2022/2025, including Core. Server 2016 and Windows 11 23H2 are not listed for that second flaw; unexamined versions are not independently cleared by the researchers.

Install **both** applicable update families. The tables below reproduce all 12 current .NET update mappings and all 13 Windows standard/hotpatch mappings from Microsoft's December CVRF. Product/architecture eligibility and application-specific instructions must still be checked in the linked advisories. These mixed runtime and OS build numbers cannot share a version checker. An OS build sufficient for HTTP.sys does not establish that the matching .NET update is installed.

### CVE-2026-142748

| Microsoft product mapping | Update | Fixed build(s) |
| --- | --- | --- |
| Microsoft .NET Framework 3.5 on Windows 11 version 26H1 | KB5138063 | 2.0.50727.9192 |
| Microsoft .NET Framework 3.5 AND 4.6.2/4.7/4.7.1/4.7.2 on Windows 10 version 1607; Microsoft .NET Framework 3.5 AND 4.6.2/4.7/4.7.1/4.7.2 on Windows Server 2016 | KB5134786 | 2.0.50727.8990 AND 4.7.4152.0 |
| Microsoft .NET Framework 3.5 AND 4.6.2/4.7/4.7.1/4.7.2 on Windows Server 2019; Microsoft .NET Framework 3.5 AND 4.7.2 on Windows 10 version 1809 | KB5137290 | 2.0.50727.9077 AND 4.7.4152.0 |
| Microsoft .NET Framework 3.5 AND 4.8 on Windows 10 version 1809; Microsoft .NET Framework 3.5 AND 4.8 on Windows Server 2019 | KB5137289 | 2.0.50727.9077 AND 4.8.4813.0 |
| Microsoft .NET Framework 3.5 AND 4.8 on Windows 10 version 21H2; Microsoft .NET Framework 3.5 AND 4.8 on Windows 10 version 22H2 | KB5137288 | 2.0.50727.9192 AND 4.8.4813.0 |
| Microsoft .NET Framework 3.5 AND 4.8 on Windows Server 2022 | KB5137287 | 2.0.50727.9192 AND 4.8.4813.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 10 version 21H2; Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 10 version 22H2 | KB5137285 | 2.0.50727.9192 AND 4.8.9366.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 11 version 24H2; Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 11 version 25H2; Microsoft .NET Framework 3.5 AND 4.8.1 on Windows Server 2025 | KB5137282 | 2.0.50727.9192 AND 4.8.9366.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows 11 version 26H2 | KB5137299 | 2.0.50727.9192 AND 4.8.10011.0 |
| Microsoft .NET Framework 3.5 AND 4.8.1 on Windows Server 2022 | KB5137284 | 2.0.50727.9192 AND 4.8.9366.0 |
| Microsoft .NET Framework 4.8 on Windows 10 version 1607; Microsoft .NET Framework 4.8 on Windows Server 2016 | KB5137295 | 4.8.4813.0 |
| Microsoft .NET Framework 4.8.1 on Windows 11 version 26H1 | KB5137297 | 4.8.9366.0 |

### CVE-2026-145705

| Microsoft product mapping | Update | Fixed build(s) |
| --- | --- | --- |
| Windows 10 Version 1809 for 32-bit Systems; Windows 10 Version 1809 for x64-based Systems; Windows Server 2019; Windows Server 2019 (Server Core installation) | KB5134640 | 10.0.17763.9623 |
| Windows 10 Version 21H2 for 32-bit Systems; Windows 10 Version 21H2 for ARM64-based Systems; Windows 10 Version 21H2 for x64-based Systems | KB5134642 | 10.0.19044.7940 |
| Windows 10 Version 22H2 for 32-bit Systems; Windows 10 Version 22H2 for ARM64-based Systems; Windows 10 Version 22H2 for x64-based Systems | KB5134642 | 10.0.19045.7940 |
| Windows Server 2022; Windows Server 2022 (Server Core installation) | KB5133464 | 10.0.20348.6016 |
| Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems | KB5135566 | 10.0.26100.10248 |
| Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems | KB5135659 (Hotpatch) | 10.0.26100.10185 |
| Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems | KB5135566 | 10.0.26200.10248 |
| Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems | KB5135659 (Hotpatch) | 10.0.26200.10185 |
| Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems | KB5135566 | 10.0.26300.10248 |
| Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems | KB5135659 (Hotpatch) | 10.0.26300.10185 |
| Windows Server 2025; Windows Server 2025 (Server Core installation) | KB5134635 | 10.0.26100.34029 |
| Windows Server 2025; Windows Server 2025 (Server Core installation) | KB5134633 (Hotpatch) | 10.0.26100.33917 |
| Windows 11 Version 26H1 for ARM64-based Systems; Windows 11 version 26H1 for x64-based Systems | KB5135564 | 10.0.28000.3779 |

The separate [Exchange OWA zero-day](/incidents/exchange-owa-zero-day/) still requires its own mitigation; these platform updates do not establish that CVE-2026-145693 is permanently fixed.

**December9–11 follow-up:** CISA added CVE-2026-142748 on December9, with a **December12** federal remediation deadline and required forensic triage; this does not confirm exploitation of the separate HTTP.sys flaw. Microsoft’s December11 guidance also distinguishes [CVE-2026-105519 and its December10 IIS OOB update](/incidents/iis-forms-auth-bypass/). The original December8 fixes above remain relevant to their own flaws, but do not alone clear the later IIS issue. Install the applicable .NET Framework update and the cumulative Windows OOB update; the latter includes December8 Windows fixes, not the independent .NET package. Follow full-server reboot instructions, not only an IIS restart or application-pool recycle, and investigate exposed secrets and persistence before declaring recovery.

Microsoft also directly observed ARTEX, an agentic offensive framework, in many NemesIIS attacks. Its later use against CVE-2026-105519 is a forecast, not a confirmed framework attribution. The observed post-compromise activity includes application-secret searches and attempted private-key export; correlate compilation, child processes and request evidence rather than treating a framework marker alone as proof.

Microsoft revised the NemesIIS update inventory on December9 to remove incorrectly listed rows. The current CVRF has twelve .NET mappings; the earlier Windows11 23H2 / KB5137286 row is removed here. That removal is not an independent finding that an unlisted configuration is safe; use the current advisory and lifecycle guidance for the actual host.
