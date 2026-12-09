---
title: Exchange OWA zero-day exploited; Microsoft re-enables emergency mitigation
level: 4
date: '2026-12-06'
tags:
- Exchange
- Microsoft
- OWA
- zero-day
ecosystems:
- exchange
summary: Microsoft confirms Exchange OWA exploitation; CISA lists a Dec 10 federal due date and forensic triage. All on-premises SE update levels are affected, Exchange Online is not. EEMS metadata has propagated worldwide; verify protection or use updated EOMT. Browser limits and side effects remain; a permanent SE update is pending.
splash: On-premises Exchange SE OWA users who open a crafted email and meet interaction conditions; unsupported 2016/2019 also remain vulnerable.
wipe: Apply and verify Microsoft’s emergency mitigation on every affected server; avoid IE/IE mode and track the pending Exchange SE update.
inTheWild: 'yes'
inTheWildNote: Microsoft confirms exploitation; CISA added CVE-2026-145693 to KEV on December 7.
cves:
- id: CVE-2026-145693
  name: Exchange OWA script execution through a crafted message
  description: A crafted email opened in OWA can execute JavaScript in the browser context when additional interaction conditions are met.
fixed:
- product: Exchange Server Subscription Edition — all update levels
  version: none
  status: Permanent security update pending; emergency mitigation available
- product: Exchange Server 2016 and 2019
  version: none
  status: Unsupported; Microsoft says to consider permanently vulnerable
timeline:
- date: Dec 6, 2026
  title: Microsoft discloses detected exploitation and re-enables a prior mitigation
  body: The Exchange Team identifies CVE-2026-145693, reuses the CVE-2026-42897 mitigation and says a permanent Exchange SE security update will follow. The disclosure gives no release date for that update.
- date: Dec 7, 2026
  title: Microsoft staff explains that mitigation metadata is still rolling out
  body: In replies on the disclosure, Microsoft staff member Bhalchandra_Atre-MSFT says the mitigation XML is still deploying. EOCS version 1.0.21 is old; version 1.0.23 should allow mitigation application. This is a rollout check, not proof that any individual server has applied protection.
- date: Dec 7, 2026
  title: Microsoft updates EOMT and the recommended CVE parameter
  body: The Exchange Team says EOMT has been updated for Exchange SE and now instructs administrators to use CVE-2026-145693 directly. EEMS XML is still propagating, with full availability estimated within several hours rather than confirmed complete. EOMT documentation explains the shared May/December IIS rules and original-CVE backup requirement for rollback; no permanent SE fix is announced.
- date: Dec 7, 2026
  title: CISA adds the vulnerability to KEV with forensic triage and a December 10 due date
  body: The KEV entry requires immediate application and verification of Microsoft mitigations, followed by the permanent update when available. It lists December 10 as the federal remediation due date and forensic triage as required, subject to BOD 26-04 scope and asset prioritization. This adds independent exploitation confirmation, not a released Exchange fix or proof that a particular organization was compromised.
- date: Dec 7, 2026
  title: Microsoft reports worldwide mitigation-metadata propagation complete
  body: Revision 8 of the Exchange Team post says the updated EEMS XML definition has propagated through the worldwide service. This supersedes the earlier several-hour propagation estimate. EM-enabled servers should apply it automatically, but each target still needs effective-mitigation verification; no permanent SE security update is announced.
- date: Dec 8, 2026
  title: December security update still does not fix the OWA zero-day
  body: The Exchange Team explicitly says the December Exchange SE SU does not contain the permanent CVE-2026-145693 fix and mitigation remains required. Install other security updates normally and recheck this mitigation; the future permanent fix has no announced delivery date.
checklist:
- title: Scope the CISA deadline and investigate possible prior compromise
  hint: CISA KEV lists December 10, 2026 and Forensic Triage Yes for this CVE. Governed FCEB agencies must follow BOD 26-04, including asset exposure and the linked triage requirements; the directive is not a universal legal deadline for private organizations. CISA encourages all organizations to prioritize KEV remediation. Apply and verify the vendor mitigation immediately; do not wait for December 10 or infer a permanent patch is already available. If vendor mitigation is unavailable, the KEV action is to discontinue use of the affected product; coordinate that decision with your response and service owners.
- title: Coordinate evidence preservation, mitigation and containment
  hint: Follow the linked CISA implementation guidance with your response team. Scope affected systems/services and establish out-of-band communications. Where possible, collect volatile evidence such as RAM and relevant persistent records before changing systems, recording the item, source system, collection time and collector. Coordinate critical mitigation and system stabilization with containment so evidence is preserved; document isolation actions. Analyze unauthorized access, attacker presence, lateral movement, persistence and data staging/exfiltration, verifying any indicators and checking elsewhere in your environment. Document findings, timeline, containment and next steps in a triage report. Escalate confirmed compromise to full incident response and the applicable reporting channel; continue investigation when suspected, or heightened monitoring when no evidence is found. CISA’s example step timings are recommendations, not separate mandatory deadlines. A successful mitigation check does not rule out earlier compromise; no CVE-specific attack indicators are supplied in this KEV entry.
- title: Check every affected server and its mitigation state
  hint: Inventory on-premises Exchange SE and unsupported 2016/2019. In Exchange Management Shell, use Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked, then inspect the current Exchange Health Checker HTML report’s EEMS results at https://aka.ms/ExchangeHealthChecker. Check blocked entries as well as applied ones; Microsoft Learn maps this protection to M2. A June or later build alone is not proof of mitigation for the December flaw. Microsoft now reports worldwide EEMS metadata propagation complete; availability through the service still does not prove this server has applied the rule.
- title: Apply the emergency protection and verify it actually took effect
  hint: Microsoft recommends enabled Exchange EM Service on Exchange SE updated to June 2026 or later; older builds cannot fetch new mitigations through that service. Check organization/server MitigationsEnabled settings and Office Config Service connectivity. Review M2/M2.1.0 applied and blocked entries; remove only relevant blocks while preserving unrelated ones, then let EM reapply protection. On Exchange SE where EM cannot be used, download the latest EOMT through https://aka.ms/UnifiedEOMT and run .\EOMT.ps1 -CVE "CVE-2026-145693" in elevated Exchange Management Shell. For the fleet, Microsoft gives Get-ExchangeServer | Where-Object { $_.ServerRole -ne "Edge" } | .\EOMT.ps1 -CVE "CVE-2026-145693". This December 7 instruction supersedes its earlier May-CVE command. On each target, verify with .\EOMT.ps1 -ShowMitigationStatus -CVE "CVE-2026-145693" and Health Checker; a skipped target or May-only code-fix result is not proof of December protection. Escalate persistent failures.
- title: Check prerequisites and preserve the shared-rule backup
  hint: "EOMT requires administrator rights, PowerShell 3 or later, IIS and its URL Rewrite Module; remote targeting also needs Exchange Management Shell and WinRM. Missing prerequisites or unreachable targets can be skipped. Preview with .\\EOMT.ps1 -WhatIf -CVE \"CVE-2026-145693\". On disconnected systems install URL Rewrite beforehand and use -SkipAutoUpdate; MSERT downloads require internet. Preserve EOMT's per-CVE JSON backup under %WINDIR%\\System32\\inetsrv\\config\\. May and December use identical IIS rules: if one is already enabled, applying the other skips changes and creates no second backup. Rollback must use the CVE that originally applied the rule; the other ID can fail for lack of a backup. Removing the shared rule removes mitigation for both CVEs, whose permanent fixes must be checked separately; legacy scripts require their own rollback mechanism. For DISABLED or CONFLICT results, follow the documented rollback/reapply repair using the original backup, then verify the newly enabled rule. Do not roll back current protection merely because May was patched."
- title: Inspect failures using the documented service checks
  hint: 'Microsoft Learn provides Test-MitigationServiceConnectivity.ps1 in the Exchange V15\Scripts directory and Get-Mitigations.ps1 for applied, blocked or failed mitigations. Run them on Mailbox servers, not management-tools-only systems. Review Windows Application events from MSExchange Mitigation Service, especially error 1008, and the Exchange V15\Logging\MitigationService log directory. These are mitigation diagnostics, not published attack indicators. In a December 7 reply, Microsoft staff directs administrators to open https://officeclient.microsoft.com/getexchangemitigations from the affected Exchange server: EOCS version 1.0.21 means old metadata still being rolled out; 1.0.23 should allow application. Recheck the applied rule afterward; a feed version or successful connectivity test alone is not proof of protection. Escalate persistent application failures.'
- title: Move OWA access out of IE mode and plan for known side effects
  hint: Microsoft says the CSP-based mitigation does not protect Internet Explorer or Edge in Internet Explorer mode. Use a supported browser. Expect OWA calendar printing failures, inline-image display problems, OWACalendar.Proxy health alerts and possible HTTP 500 errors for published calendars. Microsoft suggests Outlook Desktop for calendar printing or inline-image problems, or sending images as attachments. Assess only the documented health alert in context; do not suppress unrelated security alerts.
- title: Keep the mitigation until a permanent fix is verified
  hint: Follow the Exchange Team for the pending Exchange SE security update; no fixed build or delivery date is provided. Microsoft says unsupported Exchange 2016/2019 should be considered permanently vulnerable; plan migration to a supported release rather than treating the SE-only tool instructions as restored support. Servers with the May mitigation still in place are already mitigated, but a past patch, service-running state or an old mitigation removal instruction does not prove current coverage. Follow new vendor guidance before removing protection. The Exchange Team explicitly states on December 8 that the December SU does not fix CVE-2026-145693. After normal security updating, verify and retain this mitigation.
sources:
- name: Microsoft Exchange Team December 6 disclosure and mitigation instructions
  url: https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
  primary: true
  says: Confirms exploitation, scope, EM/EOMT options, browser limitations, known issues and pending permanent update. December 7 revisions update EOMT for Exchange SE and the December-CVE command. Revision 8 reports EEMS XML propagated through the worldwide service, superseding the earlier several-hour estimate. Earlier staff EOCS 1.0.21/1.0.23 rollout checks are historical and do not prove per-server application.
- name: Microsoft Learn Exchange Emergency Mitigation service documentation
  url: https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service?view=exchserver-2019
  primary: true
  says: Maps M2 to both CVEs; documents applied/blocked state, settings, connectivity, reapplication, scripts and service logs. Its mitigation table is not a permanent fixed-version list.
- name: Microsoft CSS-Exchange EOMT documentation
  url: https://microsoft.github.io/CSS-Exchange/Security/EOMT/
  primary: true
  says: December 7 documentation lists CVE-2026-145693 as the default, direct apply/status commands, prerequisites and skipped targets, disabled-rule/name-conflict handling and shared-rule rollback. Applying the second CVE to an already mitigated server creates no second backup; rollback uses the originally applied CVE and removes shared protection.
- name: Microsoft published EOMT script
  url: https://github.com/microsoft/CSS-Exchange/releases/latest/download/EOMT.ps1
  primary: true
  says: Read-only inspection of version 26.12.07.1526 confirms a separate CVE-2026-145693 definition and December-CVE command support. Its internal code-fix threshold is not a published Exchange fixed-release announcement; no script was executed during verification.
- name: CERT-EU advisory 2026-023
  url: https://cert.europa.eu/publications/security-advisories/2026-023/
  primary: true
  says: December 7 advisory reinforces per-server mitigation verification, M2.1.0 applied/blocked checks, avoiding IE modes and migration from unsupported releases. Its May-CVE EOMT examples reflect the earlier Microsoft instructions; the newer vendor revision now specifies the December CVE.
- name: CISA official KEV catalog entry for CVE-2026-145693
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: Catalog version 2026.12.07 adds this CVE on December 7, with dueDate December 10 and forensicTriage Yes. Requires immediate verification of vendor mitigation and the permanent update when available; ransomware campaign use is unknown.
- name: CISA BOD 26-04 scope and prioritization requirements
  url: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk
  primary: true
  says: Defines governed FCEB systems, exposure-based prioritization and forensic-triage obligations; this is not a blanket private-sector deadline or an Exchange patch announcement.
- name: CISA BOD 26-04 implementation guidance and full forensic-triage process
  url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
  primary: true
  says: Scoping, evidence collection, critical patching/stabilization, containment, analysis and escalation/reporting. Preserves evidence before remediation when possible; example step timelines are recommended, while adequate triage is required for in-scope agencies.
- name: Microsoft Exchange Team December security-update announcement
  url: https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442
  primary: true
  says: 'December 8 clarification: this SE SU does not contain the permanent CVE-2026-145693 fix; mitigation remains required. Separately calls for Exchange, management-tool, Windows Server and .NET updates.'
updated: '2026-12-09'
---

Microsoft disclosed **CVE-2026-145693** on December 6 and says exploitation has been detected, supporting L4. A user must open a crafted message in Outlook Web Access and meet additional interaction conditions; the Exchange Team does not specify those conditions further. The reported result is browser-context JavaScript execution, not established unauthenticated server code execution.

Every update level of on-premises Exchange Server Subscription Edition is affected. Exchange Online is excluded. Microsoft treats unsupported Exchange 2016 and 2019 as permanently vulnerable. There is no permanent SE security update yet; the published response is an interim mitigation identical to the one for **CVE-2026-42897**. This is a separate December disclosure, not a new count of the May bug.

Apply protection and verify the result on each server. Earlier instructions reused the May-CVE tool path, and administrators reported targets being skipped. On December 7, Microsoft updated EOMT and its instructions to use **CVE-2026-145693 directly**. The updated vendor workflow is explicitly for Exchange SE; it does not restore support for Exchange 2016/2019. Obtain the latest script rather than modifying an older copy to bypass checks. The published script read during verification identifies itself as version 26.12.07.1526 and includes a separate December-CVE definition; this is a tool version, not an Exchange security update. A May-only code-fix result, skipped target or running service alone does not prove December protection. Check enabled, blocked and effective mitigation state and escalate failures to Microsoft.

The CSP protection does not work in IE or Edge IE mode. It also affects OWA calendar printing, inline images, the OWACalendar.Proxy healthset and published calendars. These operational limits do not change Microsoft’s confirmed exploitation finding. No victim count, campaign attribution or attack IoCs are published in the cited vendor instructions.

On December 7, Microsoft staff member Bhalchandra_Atre-MSFT explains in the vendor’s disclosure thread that mitigation XML deployment is still in progress. Check the feed from the affected Exchange server: the reply identifies EOCS 1.0.21 as old metadata and 1.0.23 as the version that should permit application. Neither that version check nor a running EM service replaces verification that the effective mitigation is present.

Earlier December 7 revisions described EEMS XML propagation as ongoing and estimated full availability within several hours. **Revision 8 now says the metadata has propagated through the worldwide service**, superseding that estimate without giving an exact completion time. EM-enabled servers should apply it automatically; this is a metadata-distribution milestone, not confirmation that every server has applied protection. CERT-EU's December 7 advisory still calls for per-server verification and checking that M2.1.0 is not blocked; its earlier May-CVE command examples should be read alongside Microsoft's newer December-CVE instructions.

EOMT's May and December mitigations share the same IIS rules. Applying the second CVE to a server already protected by those rules skips changes and creates no additional per-CVE backup. If vendor-directed repair of a disabled/conflicting rule, or a later permanent fix, makes rollback appropriate, use the CVE that originally applied the rule and its saved backup; rolling it back removes protection for **both** CVEs. A completed May patch does not authorize removal while the December security update remains pending. The tool documentation's generic rollback/status descriptions and internal version thresholds are not evidence that a permanent December fix has shipped.


**December 7 KEV update:** CISA independently confirms exploitation by adding **CVE-2026-145693** to its catalog. The entry lists **December 10, 2026** as its federal remediation due date and **forensic triage** as required. BOD 26-04 governs relevant FCEB systems and prioritizes according to asset exposure and risk; this is not a universal private-sector deadline. All organizations should act urgently. CISA specifically calls for immediate application and verification of Microsoft’s mitigations, with the permanent security update applied when available. The entry does not supply a fixed build, a victim count or CVE-specific attack indicators, and lists ransomware-campaign use as unknown. Preserve and assess evidence of possible earlier compromise as part of response; mitigation applied today does not establish that a mailbox or server was never affected.

**Later December 7 vendor revision:** Microsoft’s revision 8 confirms worldwide EEMS XML propagation. Continue checking enabled, applied, blocked and effective mitigation state on each server, including the browser limitations and side effects above. The rollout milestone does not announce a permanent update, remove the forensic-triage requirement or justify rolling back shared May/December IIS protection.

**December 8 security-update clarification:** Microsoft explicitly says the December Exchange SE SU **does not fix CVE-2026-145693**. Continue normal security updating, but retain the shared IIS mitigation and verify protection on each server afterward. The permanent fix remains pending a future SE update.
