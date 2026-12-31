---
title: WebARENA confirms SuiteX customer-content access and suspends all SuiteX/SuiteS servers
level: 4
date: 2026-12-30
tags: [NTTPC, WebARENA, hosting, outage]
summary: NTTPC confirms unauthorized access to some customer content on SuiteX server dc37.etius.jp. It stopped that server and then every SuiteX/SuiteS server on December 30, disabling web, mail and management functions. Wider impact, exfiltration and cause remain under investigation; password leakage is not confirmed.
splash: Confirmed content access concerns some dc37.etius.jp customers; the preventive outage affects all SuiteX/SuiteS customers.
wipe: Verify individual scope and restoration through NTTPC; change passwords reused elsewhere and plan for web, mail and management unavailability.
inTheWild: 'yes'
inTheWildNote: NTTPC confirms unauthorized access to some customers' content on dc37.etius.jp.
cves: []
fixed: []
timeline:
  - date: Dec 30, 2026
    title: SuiteX intrusion confirmed, followed by all-server suspension
    body: NTTPC says it detected unauthorized access on dc37.etius.jp, stopped that server and later stopped every SuiteX/SuiteS server to investigate. Its clock times carry no explicit timezone here; no UTC times are inferred.
  - date: Dec 30, 2026
    title: Public notice distinguishes intrusion scope from outage scope
    body: Some customer content on dc37.etius.jp was accessed. All SuiteX/SuiteS customers lose web, mail and management access during containment; wider intrusion scope and information leakage are still being investigated.
checklist:
  - title: Ask whether your content was on the affected server
    hint: Check your server details and individual NTTPC notice for dc37.etius.jp. Use the incident form linked from the original notice at https://help.arena.ne.jp/hc/ja/requests/new?ticket_form_id=46198809810967. The listed handling hours exclude weekends, public holidays and January 1–3. That host identifies affected infrastructure, not an attacker domain; a matching hostname alone does not prove your content was accessed.
  - title: Change matching passwords on other services
    hint: NTTPC says password leakage has not been confirmed but recommends changing other services' passwords if reused from SuiteX/SuiteS. Use those services' normal settings and distinct replacements; do not describe this precaution as confirmed password theft.
  - title: Account for all three unavailable service groups
    hint: Plan around unavailable websites, email sending/receiving and management tools. Follow https://support.nttpc.co.jp/csm?id=services_status through the vendor's official link and ask the incident desk about your service's restart decision. Do not assume another server or functioning public homepage means your hosted service is restored.
  - title: Keep individual evidence and follow the investigation
    hint: Preserve your contract/server identifiers, notices and existing records for support. Ask about your actual content scope and any later credential instructions. NTTPC says it is preserving logs and investigating entry, broader impact and leakage; no final cause, public patch or confirmed restart date appears in the December 30 notice.
sources:
  - name: NTTPC December 30 SuiteX/SuiteS intrusion and suspension notice
    url: https://www.nttpc.co.jp/press/important/2026/12/202612302101.html
    primary: true
    says: Confirms some content access on dc37.etius.jp, subsequent all-server outage, incomplete wider-scope/leakage investigation, precautionary reused-password guidance and dedicated incident contact.
  - name: NTTPC earlier December 11 contract-management log exposure notice
    url: https://www.nttpc.co.jp/press/info/2026/12/202612111001.html
    primary: true
    says: Describes externally viewable contract-management logs found November 25, not the December 30 content-server intrusion. Used to distinguish disclosure histories; no shared cause is established.
---

The December 30 notice confirms an intrusion affecting some customer content on **dc37.etius.jp**. NTTPC then suspended the entire SuiteX/SuiteS service for safety and scope investigation. Confirmed customer-content access at a hosting provider supports L4. An all-customer outage does not establish an all-customer breach.

NTTPC has not established the wider intrusion scope, whether information was exfiltrated or the entry route. It has not confirmed password leakage. The reused-password change is precautionary. No affected-customer count, final investigation outcome or restart date is supplied in the notice; the separately linked status page should be checked for operational updates.

The earlier December 11 notice concerns contract-management logs found exposed in November. The [December 29 VPS Cloud notice](/incidents/webarena-vps-management-intrusion/) concerns another management system. These notices do not establish that all three have one cause, attacker or victim population; their figures and exclusions must not be combined.
