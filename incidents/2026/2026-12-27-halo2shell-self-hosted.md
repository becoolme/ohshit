---
title: Halo2Shell is exploited on self-hosted HaloPSA; patching alone does not clear prior compromise
level: 4
date: '2026-12-27'
updated: '2027-01-01'
tags:
- HaloPSA
- Halo2Shell
- MSP
- active exploitation
summary: Halo confirms exploitation of unpatched self-hosted instances. Upgrade to stable 2.250.115 or beta 2.264.9 and check for earlier compromise; hosted instances are patched with no compromise evidence found by Halo. Publicly exposed unpatched servers need isolation, evidence preservation and investigation before reconnection.
splash: Self-hosted Halo/HaloPSA before stable 2.250.115 or beta 2.264.9; exposed MSP integration credentials can put clients at risk.
wipe: Take exposed instances offline, preserve evidence, install the fixed release and complete compromise checks before reconnecting.
inTheWild: 'yes'
inTheWildNote: Halo confirms exploitation; Huntress observed and contained one affected organization.
cves:
- id: CVE-2026-160777
  name: Unauthenticated HaloPSA ticket-import authentication bypass
  description: CISA identifies an alternate-path authentication bypass in /api/Tickets that permits trusted import operations and SQL actions using the application database login, including creation of administrator API access.
fixed:
- product: Halo stable
  version: 2.250.115
  status: Fixed stable release; investigate earlier exposure
- product: Halo beta
  version: 2.264.9
  status: Fixed beta-channel release; investigate earlier exposure
timeline:
- date: Dec 27, 2026, about 20:35 UTC
  title: Public unauthenticated exploit chain disclosed
  body: Huntress dates the Halo2Shell disclosure to this time. No CVE is assigned in its report.
- date: Dec 27, 2026, 21:39 UTC
  title: Halo confirms an API security issue
  body: The vendor applies hosted firewall restrictions, later takes instances offline and assesses additional findings.
- date: Dec 28, 2026, 06:25 UTC
  title: Hosted instances restored with patches; self-hosted files available
  body: Halo includes trials and non-production hosted instances. Anonymous and unauthenticated functions remain disabled as a precaution; restoration is not a declaration that self-hosted servers are clean.
- date: Dec 28, 2026
  title: Exploitation observed and containment guidance expanded
  body: Huntress first observes exploitation at 08:47 UTC and reports one impacted organization. Halo confirms exploitation at 15:58 UTC; at 18:50 UTC it requires checks even after patching and warns about public unpatched exposure beyond 08:00 UTC that day.
- date: Dec 29, 2026, 12:18 UTC
  title: Trial instances taken offline again for security work
  body: Halo temporarily pauses trial instances until at least January 5 while additional security work continues. It remains confident in production patches; the earlier hosted restoration does not establish that trials remain available.
- date: Dec 31, 2026, 14:56 UTC
  title: Vendor distinguishes earlier probing and adds agent-access guidance
  body: Halo says December 2–4 anonymous test-ticket activity on one hosted instance did not use the published vulnerability and showed no working token, administrator access or customer-data access evidence. It treats that activity separately and is investigating. Anonymous functions remain disabled; it recommends SSO or MFA for agents and API-application review.
- date: Dec 31, 2026
  title: CISA adds the authentication bypass to KEV
  body: CISA lists CVE-2026-160777 as exploited and sets January 3, 2027 as the FCEB remediation deadline, with forensic triage required. The entry identifies the ticket-import authentication bypass; it does not separately identify every later code-execution stage in the public chain.
checklist:
- title: Isolate exposure and preserve evidence before upgrading
  hint: Take unpatched self-hosted instances offline, including test/UAT. Halo also flags instances publicly accessible while unpatched beyond December 28 08:00 UTC. Copy IIS logs and SentItems folders, proxy/firewall logs, Windows/endpoint logs and a database backup before patching; preserve older backups. If compromise is suspected, disconnect both internet and internal-network access and contact Halo Support before deleting evidence.
- title: Install the correct channel release and retain precautions
  hint: 'Obtain stable 2.250.115 or beta 2.264.9 through Halo’s standard channels. Earlier releases in each channel are affected. Keep anonymous/unauthenticated functions disabled pending vendor guidance. Huntress lists portal settings requiring login for portal access, knowledge-base access and approvals/quotations. Review the SQL login used by Halo: remove sysadmin and disable xp_cmdshell as Halo recommends. A patch does not invalidate attacker-created access.'
- title: Hunt using the complete vendor and responder indicator lists
  hint: 'More than ten indicators/artifacts are published; use both linked originals for the full file/database checks. Network indicators: 213.218.161.200, 95.139.171.96, 69.8.133.250, 103.77.192.145; outbound TCP 4444; User-Agents Halo2Shell/1.0, Halo2Shell-probe/1.0, python-requests/2.28.1 and curl/7.88.1, Mozilla/5.0 (halo-fp); the synthetic address pattern raven-<hex>@halopsa-lab.invalid is a record clue. Search all retained IIS logs, normally C:\inetpub\logs\LogFiles, for /Attachments/SentItems/ and correlated POST /api/Tickets, /api/EmailStore and /api/EmailTemplate/preview. Review /api/kbarticle/vote and bulkresponse=true too. Huntress also suggests correlating POST /api/Tickets followed within seconds by POST /api/Tickets?includeallwarnings=true from the same IP with a 201 response. Inspect both reports and API-site Attachments\SentItems\<number> folders for web.config (X-Raven-Child-Config), t-<hex>.rxt, p-<hex>.rxt, w-<hex>.js, h-<hex>.exe and r-<hex>.ps1. Review all API applications, not just HALOPSA-OP-* / HALOPSA operator temporary API key; also HALOPSA_OP_SQL, RAVEN-WKHTML- and ===OUTER_PRIVESC_DONE=== records, password resets and changed settings. Check w3wp.exe → wkhtmltoimage.exe → cmd.exe → powershell.exe, new accounts/services/tasks and unfamiliar egress. A match is a lead, not proof; renamed/deleted artifacts and missing logs mean clean results cannot clear a host.'
- title: Respond to confirmed compromise and assess downstream access
  hint: Engage incident response and Halo Support. From a clean machine, revoke/replace passwords, API keys and secrets stored in the affected HaloPSA instance, including Microsoft 365 and RMM integrations; update legitimate consumers and examine those services’ sign-ins, grants and administrative activity. MSP clients should ask their provider about exposure and verify unexpected password resets, payment changes or installation requests through a known independent contact. Repeat compromise checks before restoring access; do not assume every connected customer was breached.
- title: Confirm trial availability and harden agent/API access
  hint: Trials were taken offline December 29 until at least January 5; verify an actual restart notice rather than assuming they returned with production on December 28 or that the earliest date guarantees reopening. Keep anonymous and unauthenticated functions disabled pending Halo guidance. Follow its December 31 recommendation to enforce single sign-on or multi-factor authentication for agents, remove unused API applications and restrict remaining applications to necessary privileges.
- title: Track the KEV deadline and forensic-triage requirement
  hint: CISA added CVE-2026-160777 on December 31 with a January 3, 2027 deadline for Federal Civilian Executive Branch agencies and a forensic-triage requirement under its linked BOD 26-04 guidance. Follow that guidance alongside Halo's isolation, evidence-preservation, patch and compromise-response steps. The federal deadline is not a reason for other exposed operators to delay. CISA lists ransomware campaign use as unknown, not absent.
sources:
- name: Halo original API security incident history
  url: https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306
  primary: true
  says: December 27–28 patch/restoration and exploitation chronology; December 29 trial shutdown until at least January 5; December 30–31 continued hardening and anonymous restrictions; December 31 assessment of separate December 2–4 probing, agent SSO/MFA and API-application least privilege. Includes evidence preservation, SQL precautions and isolation requirements.
- name: Halo original Halo2Shell compromise-checking guide
  url: https://www.usehalo.com/checking-for-a-halo2shell-exploit
  primary: true
  says: Guide explicitly says as of December 28; lists both fixed channel releases, full IIS/file/database/process checks, four source addresses and cleanup limits. Its unrelated Reviewed footer is not used as the incident date.
- name: Huntress original Halo2Shell investigation and December 28 updates
  url: https://www.huntress.com/blog/halo2shell-halopsa
  primary: true
  says: Public disclosure time, one observed/contained organization, 223 requests from three addresses, additional User-Agent, defensive checks, downstream credential response. Newer updates supersede stale earlier no-exploitation text; no confirmed SYSTEM-stage compromise in its observed case.
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: CVE-2026-160777 was added December 31, 2026 for the HaloPSA ticket-import authentication bypass, with January 3, 2027 remediation due, forensicTriage Yes and ransomware campaign use Unknown. The entry links Halo's status/checking guides and BOD 26-04 forensic guidance.

---

Halo’s December 28 updates confirm exploitation of unpatched self-hosted instances. The unauthenticated Halo2Shell chain can obtain application administrator access and reach Windows code execution. An MSP’s stored integration secrets and ticketing identity create downstream risk, supporting L4. This does not establish compromise of every MSP client.

Huntress reports one organization affected and 223 requests from three addresses, but says it contained the incident before escalation and found no current evidence of the code-execution stage or outbound connections there. Its older “not observed” paragraph is superseded by that update. These observations are not a global victim count or proof that SYSTEM execution occurred in that case.

Halo says all hosted instances, including trials, were patched and restored by December 28 06:25 UTC and that it has found no hosted compromise evidence. Self-hosted operators must install their channel’s fixed release and investigate prior exposure. The vendor keeps anonymous functionality disabled and expects further guidance; an expected update or RCA deadline is not a completed investigation.

CISA added **CVE-2026-160777** to KEV on **December 31**. Its entry identifies the unauthenticated ticket-import authentication bypass, which can grant administrator API access through the application's database permissions; it should not be read as a separate CVE assignment for every later file-write or code-execution stage. This updates the earlier report's lack of a CVE identifier without changing the vendor's fixed stable/beta versions. CISA sets **January 3, 2027** for FCEB remediation and requires forensic triage under its linked guidance. Its ransomware-use field is unknown. The KEV listing reinforces the existing compromise-response requirement; installing the patch does not establish that previous access has been removed.

**Later hosted-service updates.** Halo took trials offline again on **December 29 at 12:18 UTC**, until at least **January 5**, while retaining confidence in its production patches. That is an earliest availability boundary, not a completed restart. On **December 31 at 14:56 UTC**, Halo addressed a Lupovis report about anonymous test-ticket creation on one hosted instance during December 2–4. Halo says it found no working token, administrator access or customer-data access evidence, says the published vulnerability was not used and is investigating it as a separate event. This is the vendor's assessment, not proof of a confirmed hosted breach or final forensic clearance. Its hardening continues: anonymous functions stay disabled, agents should use SSO or MFA, and API applications should be reviewed for unused entries and excess privileges.
