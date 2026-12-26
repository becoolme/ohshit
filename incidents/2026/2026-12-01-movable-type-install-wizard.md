---
title: "Movable Type wizard under attack; PowerCMS adds correction files for the same RCE"
updated: 2026-12-26
level: 4
date: 2026-12-01
tags: [Movable Type, PowerCMS, RCE, active exploitation]
summary: "Six Apart confirms CVE-2026-125615 attacks. Update Movable Type to 9.3.2, 9.0.12 or 8.8.8, or matching Premium fixes; delete the wizard if upgrading must wait. EOL versions from 3.3 are affected. PowerCMS is also affected: delete mt-wizard.cgi, or obtain the December 9 vendor correction file if deletion is not possible."
splash: "Unpatched Movable Type 3.3+ or affected PowerCMS with reachable mt-wizard.cgi; no login required."
wipe: "Install the matching fixed release or delete mt-wizard.cgi immediately; investigate wizard requests and possible compromise."
inTheWild: 'yes'
inTheWildNote: "Six Apart confirms observed attacks; JVN and JPCERT/CC relay the confirmation."
cves:
  - id: CVE-2026-125615
    score: 9.3
    name: "OS command injection through the installation wizard"
    description: "An unauthenticated remote request to mt-wizard.cgi can execute arbitrary OS commands. JVN rates CVSS 4.0 at 9.3 and CVSS 3.0 at 9.8."
fixed:
  - {product: Movable Type / Advanced / AMI 9.3, branch: '9.3', version: 9.3.2}
  - {product: Movable Type / Advanced / AMI 9.0, branch: '9.0', version: 9.0.12}
  - {product: Movable Type / Advanced / AMI 8.8, branch: '8.8', version: 8.8.8}
  - {product: Movable Type Premium / Advanced Edition 9.3, version: 9.3.2}
  - {product: Movable Type Premium / Advanced Edition 9.0, version: 9.0.12}
  - {product: Movable Type Premium / Advanced Edition MT8, version: '2.20', status: Based on Movable Type 8.8.8}
  - {product: Movable Type / Premium Cloud, version: managed update, status: "Vendor says all customer environments updated December 1, including those with automatic updates disabled"}
  - {product: EOL Movable Type from 3.3 and Premium 1.x / 2.0–2.19, version: none, status: Remove wizard now and migrate; 8.0.14 is not a fix for this issue}
  - {product: PowerCMS 7.2 / 6.84 / 5.44 / 4.74 correction files, version: vendor correction file, status: "Affected version labels, not fixed releases; obtain licensed instructions or delete the wizard"}
  - {product: PowerCMS Cloud, version: managed mitigation, status: Vendor says wizard disabled in all environments by December 4; no customer action}
timeline:
  - date: Dec 1, 2026
    title: "Six Apart ships fixes and confirms attacks"
    body: "JVN and JPCERT/CC publish the unauthenticated wizard command-injection issue. Fixed software releases are 9.3.2, 9.0.12 and 8.8.8; Premium releases are 9.3.2, 9.0.12 and 2.20. The vendor says cloud maintenance is complete."
  - date: Dec 1, 2026
    title: "Vendor revises cloud builds after a separate configuration regression"
    body: "The Japanese notice says only the additional cloud application-configuration change was withdrawn because of malfunction, and cloud builds were reissued with build number 1. It does not announce withdrawal of the wizard vulnerability fix. Displayed clocks have no explicit timezone, so dates only are used."
  - date: Dec 1, 2026
    title: PowerCMS confirms the same vulnerability applies
    body: Alfasado confirms PowerCMS 7.2, 6.84, 5.44 and earlier, including unsupported versions, are affected; remove mt-wizard.cgi after installation, including PSGI deployments.
  - date: Dec 3, 2026
    title: Six Apart emphasizes deleting the file rather than changing execute permissions
    body: The vendor adds that server differences, such as Windows file associations, can change execution-permission behavior, so it recommends deletion of mt-wizard.cgi itself.
  - date: Dec 4, 2026
    title: PowerCMS Cloud mitigation completed across all environments
    body: The vendor updates its notice to say mt-wizard.cgi functionality is disabled in every cloud environment. This is separate from Six Apart’s December 1 cloud maintenance.
  - date: Dec 9, 2026
    title: PowerCMS releases correction files and adds coordinated disclosure
    body: The public correction-file title lists 7.2, 6.84, 5.44 and 4.74 for customers unable to remove the wizard. Files and detailed instructions require licensed support login. Customers who deleted the wizard and cloud customers need no action. JVN#47533099 uses the same CVE, not a new vulnerability; these notices do not separately confirm attacks against PowerCMS.
  - date: Dec 23, 2026
    title: CISA adds the known exploited vulnerability to KEV
    body: "CISA lists CVE-2026-125615 with a December 26 catalog due date. It flags forensic triage for the wizard entry."
checklist:
  - title: "Remove the vulnerable wizard while arranging the correct update"
    hint: "Locate every Movable Type installation, including old copies and EOL versions, and delete mt-wizard.cgi if an immediate upgrade is not possible. Six Apart says it is needed only for initial installation. Check the actual deployed CGI directory and confirm the script is no longer publicly reachable; do not assume an already-installed site is safe or rely on Dynamic Publishing settings. Six Apart’s December 3 addition warns that server differences such as Windows file associations can defeat execution-permission assumptions; delete the file itself, rather than only changing permissions. Where feasible, preserve the deployed file and relevant evidence before deletion or patching, coordinated with urgent containment."
  - title: "Upgrade the correct product and maintenance line"
    hint: "Use 9.3.2, 9.0.12 or 8.8.8 for Movable Type, Advanced and AMI; Premium and Advanced Edition use 9.3.2, 9.0.12 or MT8-based 2.20. Back up the database first; the vendor strongly recommends installing the software update in a separate directory instead of overwriting the old installation. Follow the edition-specific upgrade guide and test the migrated site. AMI marketplace publication follows AWS review, so verify availability rather than assuming every listing is already updated. EOL 8.0, including 8.0.14, requires migration."
  - title: "Investigate possible exploitation before declaring recovery"
    hint: "Six Apart directs administrators to inspect access logs for suspicious requests to mt-wizard.cgi, the only concrete attack-path indicator published in these notices. A matching request alone does not prove compromise, and absence from retained logs does not prove safety. Preserve relevant web, CGI and system logs and suspicious files; if compromise is suspected, isolate the host and investigate unauthorized processes, files and exposed credentials before rebuilding and rotating affected secrets. The notices publish no attacker IPs, hashes, victim count or completed forensic conclusion."
  - title: "Verify cloud maintenance separately from the configuration rollback"
    hint: "Six Apart says every managed cloud customer was updated, even where automatic updates were disabled, and customers need take no update action. Its Japanese correction rolls back only the additional application-configuration adjustment and reissues cloud builds as build 1; do not interpret that as an unfixed wizard. Check the applicable provider notice and report continuing malfunction through established support. Upgrading or deleting the wizard does not undo an earlier intrusion."
  - title: Use PowerCMS-specific remediation for PowerCMS deployments
    hint: Inventory PowerCMS 7.2, 6.84, 5.44 and earlier, including unsupported versions; delete the deployed mt-wizard.cgi after setup, including on PSGI. Before a new installation, restrict the unauthenticated wizard to authorized installers with HTTP authentication or equivalent access control. If deletion is impossible, an authorized operator should obtain the December 9 correction file and exact instructions matching the deployed version from vendor support; the public title also lists 4.74. These are affected version labels, not fixed releases. Already-deleted wizards need no additional file. PowerCMS Cloud disabled the function everywhere by December 4; do not apply Movable Type version numbers to PowerCMS, and plan migration for unsupported deployments.
  - title: Check the KEV response and preserve investigation evidence
    hint: "CISA added CVE-2026-125615 on December 23 and records December 26, 2026 as the catalog due date. The entry flags forensic triage: identify exposed systems, preserve volatile evidence and logs before altering or patching when feasible, document findings and escalate suspected compromise to incident response. Coordinate this with urgent vendor remediation; do not treat a patch as proof of cleanup. Covered federal agencies should use the linked BOD 26-04 guidance to determine risk/exposure-based obligations; the catalog date is not a universal deadline for every reader."
sources:
  - name: "Six Apart Japanese security release and cloud correction"
    url: https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html
    primary: true
    says: "Confirms attacks, full product scope, Premium fixes, log investigation, backup/separate-directory guidance, completed cloud maintenance and the separate cloud configuration rollback."
  - name: "Six Apart English release"
    url: https://movabletype.org/news/2026/12/mt-932-released.html
    primary: true
    says: "Describes mt-wizard.cgi command injection, deletion workaround, software/AMI fixes and 8.0 end of life; the wizard is needed only during initial installation."
  - name: "JVN coordinated disclosure"
    url: https://jvn.jp/en/jp/JVN73624238/
    primary: true
    says: "Confirms remote unauthenticated request prerequisite, CVSS 4.0 9.3 versus CVSS 3.0 9.8, CVE identity, supported fixes and EOL/cloud scope."
  - name: "JPCERT/CC alert JPCERT-AT-2026-0036"
    url: https://www.jpcert.or.jp/english/at/2026/at260036.html
    primary: true
    says: "December 1 alert relays observed exploitation and directs urgent updating, wizard deletion and compromise investigation."
  - name: PowerCMS impact and response notice, updated December 9
    url: https://www.powercms.jp/news/cve-2026-125615.html
    primary: true
    says: December 1 confirmation of the same PowerCMS risk, affected scope, PSGI deletion, pre-installation access restrictions and cloud mitigation completed by December 4.
  - name: PowerCMS December 9 correction-file announcement
    url: https://www.powercms.jp/news/release-fix-202612.html
    primary: true
    says: Correction files for customers unable to delete the wizard; title lists 7.2, 6.84, 5.44 and 4.74. No action for already-deleted wizards or cloud customers. Downloads and detailed steps need licensed login and were not read.
  - name: JVN#47533099 PowerCMS coordinated advisory
    url: https://jvn.jp/en/jp/JVN47533099/
    primary: true
    says: PowerCMS scope under the same CVE-2026-125615, unauthenticated remote command execution, deletion workaround and cloud disablement by December 4; no independent PowerCMS exploitation confirmation.
  - name: CISA original Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: "December 23 inclusion, December 26 catalog due date and the entry-specific forensic-triage designation for CVE-2026-125615."
  - name: CISA BOD 26-04 implementation guidance
    url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
    primary: true
    says: "Agency triage guidance: scope, preserve evidence before changes when feasible, patch, contain, analyze and escalate. Its step target times are recommendations, not separate mandatory deadlines."
---

A remote unauthenticated attacker can send a crafted request to the remaining installation wizard, `mt-wizard.cgi`, and execute operating-system commands. Six Apart confirms it has observed attacks, supporting L4. This affects unpatched installations from Movable Type 3.3 onward, including unsupported lines; an installed site remains exposed if the wizard is reachable. It does not depend on Dynamic Publishing or an authenticated administrator.

This is a separate December 1 advisory from the [November Dynamic Publishing PHP issue](/incidents/movable-type-dynamic-publishing/). Its earlier 8.8.7, 8.0.14 and Premium 2.19 fixes do not resolve this wizard vulnerability. Supported software and AMI lines need the matching new release; the Premium MT8 fix is 2.20 based on 8.8.8. No universal checker is offered across different edition numbering and managed cloud builds.

Six Apart says all managed cloud environments have been updated, including customers who disabled automatic updates. Its same-day Japanese correction says a separate cloud application-configuration adjustment caused malfunction and was withdrawn, with cloud releases reissued as build 1. It does not retract the command-injection fix. No clock is inferred from the notice's unzoned timestamps. The published material provides no affected-customer total, attack start date, attacker attribution or proof that upgrading cleans an already compromised system.

**PowerCMS update:** Alfasado confirmed the same risk on December 1 and released correction files on December 9 for customers unable to remove the wizard. Its affected versions, licensed files and cloud mitigation are separate from Six Apart’s releases. Do not apply Movable Type fixed-version numbers to PowerCMS. Public notices support deletion and access restriction; the detailed files require licensed login and were not inspected, so the listed PowerCMS versions are not presented as fixed builds. Six Apart’s exploitation confirmation does not establish confirmed PowerCMS attacks.
