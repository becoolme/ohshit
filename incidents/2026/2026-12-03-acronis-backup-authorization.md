---
title: "Acronis Backup authorization flaw exploited against cPanel deployments; 1.9.4 needs rollback"
level: 4
date: '2026-12-03'
tags: [Acronis, cPanel, Plesk, exploited, backup]
ecosystems: [linux]
summary: "Acronis confirms limited targeted exploitation of CVE-2026-87887 against its cPanel & WHM backup plugin. Fix cPanel 1.9.3 with build 1.9.3.1031; 1.9.4 has no fixed build yet and must downgrade to that hotfixed 1.9.3 build. Plesk is also affected and needs 1.8.12.659. CISA added the information-disclosure flaw to KEV."
splash: "Network-reachable vulnerable Acronis Backup integrations for cPanel & WHM or Plesk on Linux; no privileges required in the CVSS vector."
wipe: "cPanel 1.9.3: install 1.9.3.1031; cPanel 1.9.4: downgrade to that hotfixed build. Plesk: install 1.8.12.659. Review backup plans and commands."
inTheWild: 'yes'
inTheWildNote: "Acronis confirms targeted cPanel attacks; CISA added the flaw to KEV on December 3."
oneLiner: "An authorization failure in hosting-panel backup integrations lets a remote attacker obtain sensitive information."
cves:
- id: CVE-2026-87887
  score: 7.5
  name: "Incorrect authorization in Acronis Backup hosting-panel integrations"
  description: "Sensitive information disclosure on Linux; the vendor's CVSS 3.0 vector requires neither privileges nor user interaction. Exploitation is confirmed for cPanel & WHM deployments, not separately for Plesk."
fixed:
- product: Acronis Backup plugin for cPanel & WHM 1.9.3
  version: 1.9.3.1031
  status: "Hotfixed build"
- product: Acronis Backup plugin for cPanel & WHM 1.9.4
  version: none
  status: "Fix pending; downgrade to hotfixed 1.9.3.1031"
- product: Acronis Backup extension for Plesk
  version: 1.8.12.659
  status: "Fixed build; also written 1.8.12-659"
timeline:
- date: Dec 3, 2026, 10:30 UTC
  title: "Vendor publishes SEC-12645 and branch-specific remediation"
  body: "The advisory describes limited targeted exploitation of cPanel & WHM deployments, a hotfix for 1.9.3, rollback for 1.9.4 and a Plesk update. Its publication time is exposed by the vendor API and Atom feed."
- date: Dec 3, 2026
  title: "CISA adds the flaw to KEV"
  body: "The catalog gives a December 17 remediation due date and directs users to vendor mitigations and applicable BOD 26-04 guidance. Ransomware-campaign use is unknown; the record does not require forensic triage."
checklist:
- title: Check the integration and full build on every Linux hosting server
  hint: "Inventory the Acronis Backup plugin in cPanel & WHM and the Acronis Backup extension in Plesk, rather than assuming the backup agent version proves safety. The CNA lists cPanel builds before 1.9.3.1031, the 1.9.4 line through 1.9.4.1022, and Plesk builds before 1.8.12.659 as affected. Treat cPanel 1.9.4 as requiring the vendor rollback until a fixed build is published."
- title: Patch cPanel 1.9.3 or roll back affected 1.9.4
  hint: "Update 1.9.3 to build 1.9.3.1031. For 1.9.4, the vendor provides this root-privileged downgrade command, using sudo where appropriate: rpm -Uvh --oldpackage 'https://dl.acronis.com/u/ci/cpanel/stable/rpm/acronis-backup-cpanel-1.9.3-1031.el7.x86_64.rpm'. Verify the resulting full plugin build; downgrading to an arbitrary older 1.9.3 package is insufficient."
- title: Update Plesk to build 1.8.12-659 even if the catalog lags
  hint: "As a Plesk administrator, open Extensions > Updates and check/install the Acronis Backup update. If the Extension Catalog does not yet offer it, the linked vendor guide describes downloading the matching ZIP to the server and running plesk bin extension -g <package-file-name> as system administrator/root. The matching package is https://download.acronis.com/plesk-extension/acronis-backup-1.8.12-659.zip. Verify build 1.8.12.659 after installation; a catalog message saying no updates are available does not prove this hotfix is installed."
- title: Inspect protection plans and pre/post commands
  hint: "Follow SEC-12645's additional checks for unexpected changes to protection plans and unknown pre/post commands in Backup Options. Preserve relevant panel, authentication and backup-task records and escalate unexplained changes to Acronis support or your incident-response team. No specific attack IPs, domains, hashes or victim counts are published in the advisory; an unexpected entry alone is not proof of compromise, and updating does not resolve evidence of earlier abuse."
sources:
- name: Acronis SEC-12645 original advisory data
  url: https://security-advisory.acronis.com/api/v1/advisories/SEC-12645
  primary: true
  says: "Public data used by the vendor advisory page confirms CVE-2026-87887, CVSS 3.0 7.5, targeted cPanel exploitation, cPanel 1.9.3 hotfix and 1.9.4 rollback, Plesk build 1.8.12-659 and the two backup-configuration checks."
- name: Acronis-authored CVE record and CISA enrichment
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/87xxx/CVE-2026-87887.json
  primary: true
  says: "The CNA supplies Linux affected-build ranges and the unauthenticated network CVSS vector; CISA enrichment records active exploitation. This is CVE-2026-87887, distinct from the older CVE-2026-87886 permissions flaw."
- name: CISA live Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: "December 3 catalog entry confirms known exploitation, a December 17 due date, unknown ransomware use and no forensic-triage requirement; directs readers to SEC-12645 and applicable BOD 26-04 guidance."
- name: Acronis Plesk extension installation and update guide
  url: https://www.acronis.com/en/support/documentation/Plesk/installation-update-uninstallation.html
  primary: true
  says: "Documents the Extensions Catalog update path and administrator/root CLI installation using the vendor ZIP naming pattern and plesk bin extension -g <package-file-name>."
---

Acronis published [SEC-12645](https://security-advisory.acronis.com/advisories/SEC-12645) on December 3 for **CVE-2026-87887**, an incorrect-authorization vulnerability in its Linux hosting-panel backup integrations. The vendor confirms limited, targeted attacks against **Acronis Backup plugin for cPanel & WHM**. The Plesk extension is vulnerable too, but the advisory does not separately confirm attacks on Plesk. CISA added the flaw to KEV the same day, supporting an L4 rating.

The stated impact is **sensitive information disclosure**. Acronis scores it 7.5 under CVSS 3.0, with network access, low complexity, no required privileges and no user interaction. It does not publish the request path, the particular information exposed, a victim count or a technical exploit chain. Its advice to inspect backup pre/post commands does not itself establish remote code execution through this CVE. Do not confuse this authorization issue with the September **CVE-2026-87886** insecure-permissions vulnerability.

The branch split matters. **cPanel 1.9.3 must reach full build 1.9.3.1031**. The CNA also lists **1.9.4 through 1.9.4.1022** as affected; Acronis says a fixed 1.9.4 build is still being prepared and instructs those customers to downgrade to the hotfixed 1.9.3 build. Merely choosing a higher version number is unsafe here. For **Plesk, install 1.8.12.659**, written as **1.8.12-659** in the update instructions. The vendor provides a manual installation route if the Plesk Extension Catalog has not caught up.

After installing the correct build, inspect protection-plan changes and unknown pre/post commands under **Backup Options**. Investigate suspicious configuration or activity separately from patch verification. The KEV entry lists **December 17** as its remediation due date and refers to applicable BOD 26-04 guidance; that catalog date is not a universal deadline for every organization. No published indicators or loss totals allow a clean-bill-of-health claim based on a single log search.
