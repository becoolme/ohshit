---
title: "Movable Type installation wizard enables unauthenticated command execution under active attack"
level: 4
date: 2026-12-01
tags: [Movable Type, RCE, active exploitation]
summary: "Six Apart confirms attacks exploiting CVE-2026-125615 in mt-wizard.cgi. Update Movable Type to 9.3.2, 9.0.12 or 8.8.8, or the matching Premium release; delete the wizard immediately if upgrading must wait. Unsupported versions from 3.3 onward are also affected."
splash: "Unpatched Movable Type installations from 3.3 onward with reachable mt-wizard.cgi; no login or Dynamic Publishing required."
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
timeline:
  - date: Dec 1, 2026
    title: "Six Apart ships fixes and confirms attacks"
    body: "JVN and JPCERT/CC publish the unauthenticated wizard command-injection issue. Fixed software releases are 9.3.2, 9.0.12 and 8.8.8; Premium releases are 9.3.2, 9.0.12 and 2.20. The vendor says cloud maintenance is complete."
  - date: Dec 1, 2026
    title: "Vendor revises cloud builds after a separate configuration regression"
    body: "The Japanese notice says only the additional cloud application-configuration change was withdrawn because of malfunction, and cloud builds were reissued with build number 1. It does not announce withdrawal of the wizard vulnerability fix. Displayed clocks have no explicit timezone, so dates only are used."
checklist:
  - title: "Remove the vulnerable wizard while arranging the correct update"
    hint: "Locate every Movable Type installation, including old copies and EOL versions, and delete mt-wizard.cgi if an immediate upgrade is not possible. Six Apart says it is needed only for initial installation. Check the actual deployed CGI directory and confirm the script is no longer publicly reachable; do not assume an already-installed site is safe or rely on Dynamic Publishing settings."
  - title: "Upgrade the correct product and maintenance line"
    hint: "Use 9.3.2, 9.0.12 or 8.8.8 for Movable Type, Advanced and AMI; Premium and Advanced Edition use 9.3.2, 9.0.12 or MT8-based 2.20. Back up the database first; the vendor strongly recommends installing the software update in a separate directory instead of overwriting the old installation. Follow the edition-specific upgrade guide and test the migrated site. AMI marketplace publication follows AWS review, so verify availability rather than assuming every listing is already updated. EOL 8.0, including 8.0.14, requires migration."
  - title: "Investigate possible exploitation before declaring recovery"
    hint: "Six Apart directs administrators to inspect access logs for suspicious requests to mt-wizard.cgi, the only concrete attack-path indicator published in these notices. A matching request alone does not prove compromise, and absence from retained logs does not prove safety. Preserve relevant web, CGI and system logs and suspicious files; if compromise is suspected, isolate the host and investigate unauthorized processes, files and exposed credentials before rebuilding and rotating affected secrets. The notices publish no attacker IPs, hashes, victim count or completed forensic conclusion."
  - title: "Verify cloud maintenance separately from the configuration rollback"
    hint: "Six Apart says every managed cloud customer was updated, even where automatic updates were disabled, and customers need take no update action. Its Japanese correction rolls back only the additional application-configuration adjustment and reissues cloud builds as build 1; do not interpret that as an unfixed wizard. Check the applicable provider notice and report continuing malfunction through established support. Upgrading or deleting the wizard does not undo an earlier intrusion."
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
---

A remote unauthenticated attacker can send a crafted request to the remaining installation wizard, `mt-wizard.cgi`, and execute operating-system commands. Six Apart confirms it has observed attacks, supporting L4. This affects unpatched installations from Movable Type 3.3 onward, including unsupported lines; an installed site remains exposed if the wizard is reachable. It does not depend on Dynamic Publishing or an authenticated administrator.

This is a separate December 1 advisory from the [November Dynamic Publishing PHP issue](/incidents/movable-type-dynamic-publishing/). Its earlier 8.8.7, 8.0.14 and Premium 2.19 fixes do not resolve this wizard vulnerability. Supported software and AMI lines need the matching new release; the Premium MT8 fix is 2.20 based on 8.8.8. No universal checker is offered across different edition numbering and managed cloud builds.

Six Apart says all managed cloud environments have been updated, including customers who disabled automatic updates. Its same-day Japanese correction says a separate cloud application-configuration adjustment caused malfunction and was withdrawn, with cloud releases reissued as build 1. It does not retract the command-injection fix. No clock is inferred from the notice's unzoned timestamps. The published material provides no affected-customer total, attack start date, attacker attribution or proof that upgrading cleans an already compromised system.
