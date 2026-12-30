---
title: UI-TARS MCP ships partial HTTP fix; filesystem escape persists even over stdio
level: 4
date: '2026-12-28'
updated: 2026-12-30
tags:
- UI-TARS
- MCP
- npm
- remote execution
ecosystems:
- node
summary: December 30 npm releases default HTTP to loopback, but DNS rebinding remains. StepSecurity also finds directory escapes in filesystem 1.2.30, including over stdio. Remove or replace that server; use stdio for updated command/browser servers. Investigate exposed hosts and secrets.
splash: Self-run UI-TARS MCP HTTP servers, plus filesystem-server users processing untrusted repositories even over stdio.
wipe: Remove or replace the filesystem server; remove others or update to 1.2.30 with stdio. Restart, investigate escapes and rotate exposed secrets.
inTheWild: 'yes'
inTheWildNote: Only CVE-2026-81735 is confirmed exploited; newer filesystem/rebinding flaws are lab-tested.
cves:
- id: CVE-2026-81735
  score: 10.0
  name: Unauthenticated HTTP command execution and file access
  description: Network-reachable clients act with the server user’s rights without authentication. Source fix c2ad42e3eb9b27830db41a3e6f51ca7179d9b168 defaults to loopback; it finally ships in mcp-http-server 1.2.5 and command/filesystem/browser 1.2.30. This does not fix DNS rebinding or filesystem escapes.
- id: GHSA-h392-jwjc-v348
  score: 9.6
  name: Unpatched DNS rebinding to command execution
  description: Identifier and CVSS3.1 score are reported by Pluto for its private report. Missing Host validation leaves HTTP servers, including loopback-bound patched source, reachable through browser attack paths. No public CVE or released fix is established.
- id: CVE-2026-150238
  score: 6.7
  name: Filesystem allowed-directory prefix bypass
  description: CNA CVSS3.1 score; its affected range ends at 1.2.29. StepSecurity's December 30 tests find the same prefix flaw plus a separate symlink escape in 1.2.30, including stdio. No ByteDance CVE for the symlink flaw is established by the researcher; do not treat 1.2.30 as a sandbox fix.
fixed:
- product: UI-TARS MCP HTTP server packages on npm
  version: none
  status: No complete HTTP fix. Library 1.2.5 and servers 1.2.30 default to loopback but retain DNS rebinding; remove or use stdio.
- product: ByteDance @agent-infra/mcp-server-filesystem
  version: none
  status: Directory escapes persist in 1.2.30 even over stdio; remove or replace the package.
timeline:
- date: Jun 8, 2026
  title: Pluto privately reports unauthenticated access
  body: The separate DNS-rebinding report follows June 22; private reporting is not this disclosure’s public date.
- date: Jul 1, 2026
  title: Loopback-default source fix merges
  body: PR1918 changes the default to 127.0.0.1; the library remains version 1.2.4 and the fix is not published to npm.
- date: Aug 27, 2026
  title: VulnCheck publishes the older CVE
  body: CVE-2026-81735 predates this December disclosure; no claim that the original flaw was newly discovered in December.
- date: Nov 9, 2026
  title: Repository archived
  body: GitHub marks the repository read-only.
- date: Dec 17, 2026
  title: Filesystem prefix-bypass CVE published
  body: CVE-2026-150238 covers versions through 1.2.29. Its publication date is distinct from the December 30 research confirming continued exposure in 1.2.30.
- date: Dec 28, 2026
  title: New DNS-rebinding disclosure and exploitation warning
  body: Pluto publishes the previously private GHSA report and npm/source verification. VulnCheck’s original advisory now links its KEV listing for the older CVE; this does not establish exploitation of the second flaw.
- date: Dec 30, 2026
  title: npm loopback defaults ship, but filesystem escape survives
  body: Library 1.2.5 and command/filesystem/browser 1.2.30 ship the default-binding change. StepSecurity reports both DNS-rebinding exposure and filesystem prefix/symlink escapes, the latter also over stdio. Its lab results do not establish real-world exploitation of the filesystem flaws.
checklist:
- title: Remove or replace ByteDance's filesystem server and stop old processes
  hint: Remove @agent-infra/mcp-server-filesystem from MCP configurations, including stdio configurations. StepSecurity tested the upstream @modelcontextprotocol/server-filesystem 2.6.0 and found it blocked these escapes; its registry requires Node.js 24 or later and accepts allowed folders as positional arguments, not --allowed-directories. Review replacement permissions, pin the selected release and restart the AI client. Confirm the running package path, since both packages use the same process name. For command/browser servers, remove them or explicitly install 1.2.30, remove --port and --host for stdio, and restart. Verify with lsof -nP -iTCP -sTCP:LISTEN that old listeners have stopped.
- title: Inspect installed copies and npx caches, not only version labels
  hint: 'Find node_modules/mcp-http-server/package.json and @agent-infra/mcp-server-* copies, including npx caches, containers, CI images and shared hosts. Old HTTP defaults affect library 1.2.0–1.2.4 and servers through 1.2.29; December 30 latest is library 1.2.5 and command/filesystem/browser 1.2.30. Inspect dist/startServer.js: :: exposes all interfaces; 127.0.0.1 is only network containment. Old pins and lockfiles need updating; a clean npm audit report does not clear these flaws, and npm audit fix --force may downgrade to another vulnerable version. Agent TARS CLI 0.3.1 fixes a separate component, not these filesystem escapes.'
- title: Treat loopback as partial containment when HTTP is unavoidable
  hint: Explicitly set --host 127.0.0.1, isolate access, reject unrecognized Host headers, reject requests carrying Origin unless an exact approved browser origin is required, and require an authentication token through custom middleware or a wrapper. These servers have no built-in token flag; this is an engineering mitigation, not an existing switch. Pluto found Host checking alone did not block a permitted malicious extension. Updating the MCP SDK alone, including 1.24.0 or 1.32.3, does not enable the missing checks in this server. No released complete fix is established.
- title: Account for browser and extension access to local servers
  hint: Pluto’s tested Chrome 159 and Firefox 162/153 ESR blocked rebinding from public pages but allowed it from private-network pages. Firefox 152 and WebKitGTK 2.52 allowed both. An extension permitted to access loopback also succeeded in Chrome 159. Treat this as a laboratory matrix, not universal browser clearance; loopback binding does not resolve the private-network or extension cases.
- title: Investigate prior HTTP exposure and untrusted filesystem activity
  hint: Preserve launch configuration, package/source copies, listening ports, process trees and available MCP logs before cleanup. Inspect untrusted repositories for symlinks outside allowed folders and sibling directories sharing the allowed prefix; inspect ~/.zshrc, ~/.bashrc and ~/.ssh/authorized_keys for unauthorized changes and logs for symlink target outside allowed directories. That error can accompany a successful escape, not a blocked request. Investigate unexpected child processes of the MCP server. Filesystem escapes reach files its OS user can read or write, beyond configured folders. Rotate readable SSH keys, cloud credentials and tokens through their issuing services from a clean machine. No attacker IP/domain/hash set or victim count is published. A match alone is not proof; clean snapshots do not clear past exposure.
sources:
- name: Pluto original December 28 research disclosure
  url: https://pluto.security/blog/cvss-10-in-bytedance/
  primary: true
  says: Original research introduces the previously private DNS-rebinding report, tests browser/extension paths, documents npm/source divergence and gives stdio, HTTP-isolation/checking and incident-response guidance. Download/star counts are not victims.
- name: VulnCheck original CVE advisory and KEV status
  url: https://www.vulncheck.com/advisories/ui-tars-desktop-agent-infra-mcp-servers-bind-every-interface-without-authentication-exposing-arbitrary-command-execution
  primary: true
  says: August 27 advisory confirms CVE scope, CVSS4.0 10.0, source-commit boundary and unchanged 1.2.4 version. Its current page links the VulnCheck KEV database; this is not the CISA KEV list.
- name: ByteDance source-fix PR1918
  url: https://github.com/bytedance/UI-TARS-desktop/pull/1918
  primary: true
  says: Merged July 1; repository archived November 9. A source merge is not evidence that npm received a fixed release.
- name: npm current mcp-http-server release metadata
  url: https://registry.npmjs.org/mcp-http-server/latest
  primary: true
  says: December 30 registry identifies latest library 1.2.5; its published dist/startServer.js defaults to 127.0.0.1. This is not a complete HTTP security boundary.
- name: npm current command-server release metadata
  url: https://registry.npmjs.org/@agent-infra%2fmcp-server-commands/latest
  primary: true
  says: December 30 metadata identifies command-server 1.2.30, depending on mcp-http-server 1.2.5.
- name: npm current filesystem-server release metadata
  url: https://registry.npmjs.org/@agent-infra%2fmcp-server-filesystem/latest
  primary: true
  says: December 30 metadata identifies filesystem-server 1.2.30, depending on mcp-http-server 1.2.5. Its published path checks retain the prefix and symlink problems described by StepSecurity.
- name: VulnCheck CNA record in CVEProject
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/81xxx/CVE-2026-81735.json
  primary: true
  says: CVE record publication is August 27; CNA datePublic is July 1. Defines the source-commit boundary and scores; neither date is the new DNS-rebinding disclosure date.
- name: CISA original Known Exploited Vulnerabilities feed
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: December28 catalog release contains1870entries and does not list CVE-2026-81735; VulnCheck listing is a separate source of exploitation intelligence.
- name: StepSecurity December 30 original filesystem escape research
  url: https://www.stepsecurity.io/blog/bytedance-ui-tars-cve-2026-81735-filesystem-server-escape
  primary: true
  says: Tests released 1.2.30, confirms stdio filesystem escapes and continuing HTTP Host exposure, and gives replacement, restart, inventory, hunting and credential-rotation guidance. Laboratory results are not a confirmed victim count.
- name: VulnCheck CNA record for CVE-2026-150238
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/150xxx/CVE-2026-150238.json
  primary: true
  says: Published December 17, CNA datePublic December 15; prefix-bypass affected range ends at 1.2.29. CVSS3.1 is 6.7, distinct from CVSS4.0 7.4. The newer researcher tests extend practical scope to 1.2.30.
- name: npm browser-server release metadata
  url: https://registry.npmjs.org/@agent-infra%2fmcp-server-browser/latest
  primary: true
  says: December 30 latest is 1.2.30, depending on mcp-http-server ^1.2.5.
- name: npm upstream filesystem replacement metadata
  url: https://registry.npmjs.org/@modelcontextprotocol%2fserver-filesystem/latest
  primary: true
  says: December 30 latest is 2.6.0, requiring Node.js >=24. Research tests this separate upstream package, not a fixed ByteDance release.
---

Pluto’s **December 28** report publicly describes the previously private **GHSA-h392-jwjc-v348** and warns that the older **CVE-2026-81735** is now listed in VulnCheck KEV. The CVE record was published on **August 27**; its CNA records July 1 as the earlier public date. This entry covers the new paired research disclosure and exploitation warning, not a newly discovered December CVE. The researcher attributes a December 26 KEV-addition date to public tracking; the original advisory directly confirms current listing, without supplying that date. The December 28 CISA feed does not contain this CVE.

The older exposure requires a **self-run HTTP MCP tool server**, not every UI-TARS user or every downloaded copy. Network-reachable clients can act with the server user's rights. The December 30 research adds another prerequisite: an untrusted repository in an allowed folder and an agent opening or editing its files. A symlink or directory-boundary failure can then expose files beyond that folder, even over stdio. The researcher called tools directly in a laboratory using planted secrets; that is not evidence that real SSH keys were stolen from customers. Neither the filesystem flaws nor DNS rebinding are confirmed exploited in the wild. The older HTTP flaw remains the reason for L4.

The original default-binding correction is **c2ad42e3eb9b27830db41a3e6f51ca7179d9b168**. It reached npm on **December 30** as library **1.2.5** and command/filesystem/browser **1.2.30**, superseding the December 28 publication gap. Registry metadata and the published library confirm loopback defaults, while the published filesystem server retains the problematic path checks. This is partial containment: DNS rebinding remains, and stdio does not contain filesystem escapes. Remove or replace ByteDance's filesystem package and investigate historical exposure. The repository remains archived; do not interpret these releases as a complete remediation or maintained security lifecycle.
