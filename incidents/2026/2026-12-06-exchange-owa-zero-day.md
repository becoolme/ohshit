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
summary: Microsoft confirms exploitation of CVE-2026-145693 in on-premises Exchange OWA. Exchange SE at every update level is affected; Exchange Online is not. An emergency mitigation is available, with browser limitations and known side effects; a permanent SE security update is still pending.
splash: On-premises Exchange SE OWA users who open a crafted email and meet interaction conditions; unsupported 2016/2019 also remain vulnerable.
wipe: Apply and verify Microsoft’s emergency mitigation on every affected server; avoid IE/IE mode and track the pending Exchange SE update.
inTheWild: 'yes'
inTheWildNote: Microsoft’s December 6 Exchange Team disclosure says exploitation has been detected.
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
checklist:
- title: Check every affected server and its mitigation state
  hint: Inventory on-premises Exchange SE and unsupported 2016/2019. In Exchange Management Shell, use Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked, then inspect the current Exchange Health Checker HTML report’s EEMS results at https://aka.ms/ExchangeHealthChecker. Check blocked entries as well as applied ones; Microsoft Learn maps this protection to M2. A June or later build alone is not proof of mitigation for the December flaw.
- title: Apply the emergency protection and verify it actually took effect
  hint: Microsoft recommends enabled Exchange EM Service on Exchange SE updated to June 2026 or later; older builds cannot fetch new mitigations through that service. Check organization/server MitigationsEnabled settings and Office Config Service connectivity. If M2 is blocked, remove only that relevant entry while preserving other blocked mitigations, then let EM reapply it. For disconnected or otherwise unable-to-use-EM servers, obtain the latest EOMT through https://aka.ms/UnifiedEOMT and run .\EOMT.ps1 -CVE "CVE-2026-42897" in elevated Exchange Management Shell on each target. The May CVE parameter is intentional. Recheck the effective rule and Health Checker result afterward; a skipped server or a “code fix” result for the May CVE is not proof that the December mitigation is applied. If the current tool cannot apply it, seek Microsoft support rather than assuming protection.
- title: Inspect failures using the documented service checks
  hint: 'Microsoft Learn provides Test-MitigationServiceConnectivity.ps1 in the Exchange V15\Scripts directory and Get-Mitigations.ps1 for applied, blocked or failed mitigations. Run them on Mailbox servers, not management-tools-only systems. Review Windows Application events from MSExchange Mitigation Service, especially error 1008, and the Exchange V15\Logging\MitigationService log directory. These are mitigation diagnostics, not published attack indicators. In a December 7 reply, Microsoft staff directs administrators to open https://officeclient.microsoft.com/getexchangemitigations from the affected Exchange server: EOCS version 1.0.21 means old metadata still being rolled out; 1.0.23 should allow application. Recheck the applied rule afterward; a feed version or successful connectivity test alone is not proof of protection. Escalate persistent application failures.'
- title: Move OWA access out of IE mode and plan for known side effects
  hint: Microsoft says the CSP-based mitigation does not protect Internet Explorer or Edge in Internet Explorer mode. Use a supported browser. Expect OWA calendar printing failures, inline-image display problems, OWACalendar.Proxy health alerts and possible HTTP 500 errors for published calendars. Microsoft suggests Outlook Desktop for calendar printing or inline-image problems, or sending images as attachments. Assess only the documented health alert in context; do not suppress unrelated security alerts.
- title: Keep the mitigation until a permanent fix is verified
  hint: Follow the Exchange Team for the pending Exchange SE security update; no fixed build or delivery date is provided. Microsoft says unsupported Exchange 2016/2019 should be considered permanently vulnerable. Servers with the May mitigation still in place are already mitigated, but a past patch, service-running state or an old mitigation removal instruction does not prove current coverage. Follow new vendor guidance before removing protection.
sources:
- name: Microsoft Exchange Team December 6 disclosure and mitigation instructions
  url: https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
  primary: true
  says: Confirms exploitation, all Exchange SE update levels affected, Exchange Online excluded, unsupported older releases, EM/EOMT options, IE limitation, known issues and pending permanent update. December 7 Microsoft staff replies describe still-deploying EOCS metadata and the 1.0.21/1.0.23 distinction, separate from community reports.
- name: Microsoft Learn Exchange Emergency Mitigation service documentation
  url: https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service?view=exchserver-2019
  primary: true
  says: Maps M2 to both CVEs; documents applied/blocked state, settings, connectivity, reapplication, scripts and service logs. Its mitigation table is not a permanent fixed-version list.
- name: Microsoft CSS-Exchange EOMT documentation
  url: https://microsoft.github.io/CSS-Exchange/Security/EOMT/
  primary: true
  says: Documents EOMT usage and prerequisite checks, including skipping servers where a code fix or mitigation is found, plus status, disabled-rule and name-conflict handling. Does not establish that a May code-fix result repairs the December vulnerability.
updated: '2026-12-07'
---

Microsoft disclosed **CVE-2026-145693** on December 6 and says exploitation has been detected, supporting L4. A user must open a crafted message in Outlook Web Access and meet additional interaction conditions; the Exchange Team does not specify those conditions further. The reported result is browser-context JavaScript execution, not established unauthenticated server code execution.

Every update level of on-premises Exchange Server Subscription Edition is affected. Exchange Online is excluded. Microsoft treats unsupported Exchange 2016 and 2019 as permanently vulnerable. There is no permanent SE security update yet; the published response is an interim mitigation identical to the one for **CVE-2026-42897**. This is a separate December disclosure, not a new count of the May bug.

Apply protection and verify the result on each server. The current EOMT documentation describes skipping targets with a code fix or existing mitigation. Because the vendor instructs administrators to reuse a May-CVE tool path for this new flaw, a May “code fix” result alone cannot establish December protection. Check the effective mitigation, including disabled or blocked state, and escalate application failures to Microsoft. The disclosure’s comment thread contains administrator reports of skips; those reports do not establish the state of every installation.

The CSP protection does not work in IE or Edge IE mode. It also affects OWA calendar printing, inline images, the OWACalendar.Proxy healthset and published calendars. These operational limits do not change Microsoft’s confirmed exploitation finding. No victim count, campaign attribution or attack IoCs are published in the cited vendor instructions.

On December 7, Microsoft staff member Bhalchandra_Atre-MSFT explains in the vendor’s disclosure thread that mitigation XML deployment is still in progress. Check the feed from the affected Exchange server: the reply identifies EOCS 1.0.21 as old metadata and 1.0.23 as the version that should permit application. Neither that version check nor a running EM service replaces verification that the effective mitigation is present.

