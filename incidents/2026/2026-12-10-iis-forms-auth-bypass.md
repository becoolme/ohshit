---
title: IIS Forms-authentication bypass is exploited; Microsoft ships out-of-band fixes
level: 4
date: '2026-12-10'
tags:
- IIS
- ASP.NET
- Windows
- authentication
ecosystems:
- dotnet
summary: Microsoft confirms CVE-2026-105519 exploitation and issues an out-of-band IIS fix. Exposure requires ASP.NET Forms authentication plus configuration-based endpoint restrictions. Install applicable Windows and .NET updates and reboot; Visual Studio fixes were added Dec 11. App Service Windows apps and slots need restart; custom images need rebuilding.
splash: IIS apps using ASP.NET Forms authentication and configuration-based protected-endpoint restrictions; applicable Windows/VS products.
wipe: Install the applicable IIS OOB and .NET security updates, complete restart guidance, investigate compromise and replace exposed machine keys.
inTheWild: 'yes'
inTheWildNote: Microsoft confirms active exploitation; CISA added the flaw December 10.
cves:
- id: CVE-2026-105519
  score: 8.1
  name: IIS path-equivalence authorization bypass
  description: Crafted network requests bypass application restrictions under specific Forms-authentication settings; impact can reach RCE.
fixed:
- product: Windows 10 Version 1607 for 32-bit Systems; Windows 10 Version 1607 for x64-based Systems; Windows Server 2016; Windows Server 2016 (Server Core installation)
  version: 10.0.14393.9784
  status: KB5143581; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 10 Version 1809 for 32-bit Systems; Windows 10 Version 1809 for x64-based Systems; Windows Server 2019; Windows Server 2019 (Server Core installation)
  version: 10.0.17763.9625
  status: KB5143582; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 10 Version 21H2 for 32-bit Systems; Windows 10 Version 21H2 for ARM64-based Systems; Windows 10 Version 21H2 for x64-based Systems
  version: 10.0.19044.7943
  status: KB5143583; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 10 Version 22H2 for 32-bit Systems; Windows 10 Version 22H2 for ARM64-based Systems; Windows 10 Version 22H2 for x64-based Systems
  version: 10.0.19045.7943
  status: KB5143583; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems
  version: 10.0.26100.10251
  status: KB5143579; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 24H2 for x64-based Systems
  version: 10.0.26100.10187
  status: KB5143587; Hotpatch; verify eligibility and applicable package instructions
- product: Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems
  version: 10.0.26200.10251
  status: KB5143579; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems
  version: 10.0.26200.10187
  status: KB5143587; Hotpatch; verify eligibility and applicable package instructions
- product: Windows 11 Version 26H1 for ARM64-based Systems; Windows 11 version 26H1 for x64-based Systems
  version: 10.0.28000.3782
  status: KB5143578; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems
  version: 10.0.26300.10251
  status: KB5143579; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows 11 Version 26H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems
  version: 10.0.26300.10187
  status: KB5143587; Hotpatch; verify eligibility and applicable package instructions
- product: Windows Server 2022; Windows Server 2022 (Server Core installation)
  version: 10.0.20348.6019
  status: KB5143584; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows Server 2025 (Server Core installation); Windows Server 2025
  version: 10.0.26100.34034
  status: KB5143580; Applicable vendor security update; follow package instructions and restart guidance
- product: Windows Server 2025 (Server Core installation); Windows Server 2025
  version: 10.0.26100.33922
  status: KB5143588; Hotpatch; verify eligibility and applicable package instructions
- product: Microsoft Visual Studio 2017 version 15.9
  version: 15.9.87
  status: Applicable vendor security update; follow package instructions and restart guidance
- product: Microsoft Visual Studio 2019 version 16.11
  version: 16.11.65
  status: Applicable vendor security update; follow package instructions and restart guidance
- product: Microsoft Visual Studio 2022 version 17.14
  version: 17.14.47
  status: Applicable vendor security update; follow package instructions and restart guidance
- product: Microsoft Visual Studio 2026 version 18.11
  version: 18.11.6
  status: Applicable vendor security update; follow package instructions and restart guidance
- product: Microsoft Visual Studio 2026 version 18.13
  version: 18.13.1
  status: Applicable vendor security update; follow package instructions and restart guidance
timeline:
- date: Dec 10, 2026, 16:00 UTC
  title: Microsoft publishes the separate IIS vulnerability and OOB update
  body: MSRC reports public disclosure and exploitation. The release timestamp is 08:00 at UTC−08:00. The cumulative Windows OOB update supersedes the December8 Windows update, not the separate .NET Framework fix.
- date: Dec 10, 2026
  title: CISA adds the flaw to KEV
  body: Federal remediation is due December13 and forensic triage is required; the deadline is not a compromise date or victim count.
- date: Dec 11, 2026
  title: Microsoft adds five Visual Studio release branches
  body: The revised CVE lists VS2017 15.9, VS2019 16.11, VS2022 17.14 and VS2026 18.11/18.13; their fixed builds are in the table.
- date: Dec 11, 2026
  title: App Service reports Windows platform patching complete
  body: Built-in platform workers are patched; apps retaining old loaded components and affected slots should be restarted. Custom Windows containers still need patched images, rebuild, testing and redeployment.
checklist:
- title: Inventory prerequisites and install both applicable update families
  hint: Check actual Windows/build, IIS application authentication and effective configuration-based endpoint authorization, plus installed Visual Studio products. Use the CVE/CVRF mapping below for architecture and standard/Hotpatch applicability; no universal version checker applies. Check lifecycle and ESU eligibility; isolate or migrate unsupported configurations if no applicable update is available. Install the December10 IIS OOB Windows update and latest applicable .NET Framework security update, including December8 NemesIIS fixes where relevant. The cumulative OOB update includes December8 Windows fixes, not a replacement for the separate .NET update. Reboot servers as Microsoft directs; restarting IIS or recycling a pool is insufficient. Verify installed packages/builds with your update manager.
- title: Restart managed apps and patch custom images separately
  hint: 'For built-in Azure App Service for Windows, Microsoft manages the OS patch: open each app in Azure portal > Overview > Restart, confirm and verify health; do the same for affected deployment slots, planning brief interruption. Azure CLI supports az webapp restart with --resource-group and --name, plus --slot for a slot. Platform patching does not update components inside custom Windows container images: apply applicable image updates, rebuild, test and redeploy.'
- title: Investigate host and request telemetry
  hint: Preserve IIS/WAF/SIEM, EDR and configuration evidence. Microsoft highlights cookieless (X( path markers, traversal /..? or %2e%2e, WebResource.axd, unexpected protected-page access, errors and crashes. Also inspect w3wp.exe child processes, vbc.exe compilation, App_Web_*.dll loads and web shells for related .NET exploitation. Microsoft says this IIS request-path exploit can leave no disk evidence, making request logs primary. Defender AV lists Exploit:Win32/IISMemLeak.BT and Exploit:Script/IISLeak.A; use the full linked Defender alert/query inventory. These are behavioral hunting clues, not a definitive campaign IoC set; a match alone does not prove compromise.
- title: Replace exposed machine keys and recover the compromised host
  hint: If exploitation is suspected on classic ASP.NET on .NET Framework, treat its machine keys as exposed and replace them. Check effective system.web/machineKey including inherited configuration and other exposed credentials. Use Microsoft’s supported key-generation/replacement guidance; fixed keys need newly generated validation/decryption values, consistently deployed across a web farm. Simply removing explicit keys does not prove registry-backed auto-generated keys rotated. Plan authentication/session invalidation and protected-data compatibility/recovery. Patch first to close the leak, replace exposed secrets and investigate/remove persistence; neither patching nor key rotation alone removes attacker access.
- title: Use the current WAF guidance only as a temporary layer
  hint: Enable managed rules 930100 and 930110 and apply Microsoft’s CVE-2026-105519 custom RequestUri rule for the actual Front Door, Application Gateway or Gateway for Containers service, using UrlDecode and Lowercase transforms as documented. Use the linked official service-specific configuration rather than assuming the earlier NemesIIS rule covers this flaw. Known and future variants may evade WAF; all affected servers, including those behind Front Door, still need updates and restart verification.
sources:
- name: MSRC original CVE entry and December11 revision
  url: https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2026-105519
  primary: true
  says: Active exploitation, CVSS3.1 8.1, Forms-authentication/configuration prerequisites, restart requirement, December10 release and five added Visual Studio branches.
- name: Microsoft original OOB customer guidance
  url: https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
  primary: true
  says: Applicable Windows/.NET updates, required restarts, standard/Hotpatch KB families, WAF limits and post-compromise machine-key handling.
- name: Microsoft December CVRF complete patch mapping
  url: https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec
  primary: true
  says: 'Nineteen vendor-fix rows for this CVE: fourteen Windows standard/Hotpatch product/build mappings and five Visual Studio branches.'
- name: Microsoft Azure WAF rule guidance
  url: https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166
  primary: true
  says: Managed930100/930110 and service-specific custom rule with UrlDecode/Lowercase; partial protection, not a patch substitute.
- name: Azure App Service original Windows servicing update
  url: https://azure.github.io/AppService/2026/12/11/iis-security-update-app-service-windows.html
  primary: true
  says: December11 platform patch completion; application/slot restarts and custom-Windows-container image responsibility.
- name: Microsoft original exploitation and Defender response guidance
  url: https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
  primary: true
  says: Separate IIS and .NET vulnerabilities; full server reboot, request/host behavioral hunts, key replacement caveats and full detection/query inventory.
- name: CISA KEV catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: Added December10, due December13; forensic triage required; no victim count.
---

Microsoft confirms active exploitation of **CVE-2026-105519**, a separate IIS path-equivalence flaw disclosed on December10. Its **8.1** score includes high attack complexity: the application must use **ASP.NET Forms authentication and configuration-based restrictions on a protected endpoint**. This is not every IIS deployment. Depending on configuration, bypass can expose information or protected functions, crash a process or reach code execution. No victim count is established.

This is distinct from [NemesIIS and the December8 HTTP.sys batch](/incidents/iis-december-server-flaws/). Install the separate applicable .NET Framework fix too. The December10 cumulative Windows OOB package includes the earlier Windows fixes, but the earlier .NET patch alone does not fix this IIS flaw. The table preserves all nineteen CVRF product/build mappings, including Hotpatch alternatives and the five Visual Studio branches added December11; those IDE listings do not mean every development installation is remotely exploitable.

Cloud platform patching is not application restart or custom-image patching. Likewise, a patched server may retain web shells or previously exposed machine keys. Follow the full compromise assessment and key-replacement guidance before declaring recovery.
