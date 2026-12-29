---
title: UI-TARS MCP disclosure exposes unpatched DNS rebinding alongside exploited HTTP servers
level: 4
date: '2026-12-28'
tags:
- UI-TARS
- MCP
- npm
- remote execution
ecosystems:
- node
summary: Pluto discloses an unpatched UI-TARS MCP DNS-rebinding flaw as VulnCheck lists the older unauthenticated HTTP flaw as exploited. GitHub’s loopback-default fix never reached npm; stdio or removal avoids both network paths. A version number or localhost binding alone is insufficient.
splash: Self-run UI-TARS MCP servers in HTTP mode; even loopback-bound patched source retains the browser-mediated flaw.
wipe: Stop HTTP listeners; use stdio without --port/--host or remove the servers. Investigate previously reachable hosts and rotate secrets.
inTheWild: 'yes'
inTheWildNote: VulnCheck lists CVE-2026-81735 as exploited; rebinding attacks remain unconfirmed.
cves:
- id: CVE-2026-81735
  score: 10.0
  name: Unauthenticated HTTP command execution and file access
  description: Commands and filesystem entry points supply no authentication middleware; network-reachable clients act with the server user’s rights. Source boundary is commit c2ad42e3eb9b27830db41a3e6f51ca7179d9b168, not a package-version upgrade.
- id: GHSA-h392-jwjc-v348
  score: 9.6
  name: Unpatched DNS rebinding to command execution
  description: Identifier and CVSS3.1 score are reported by Pluto for its private report. Missing Host validation leaves HTTP servers, including loopback-bound patched source, reachable through browser attack paths. No public CVE or released fix is established.
fixed:
- product: UI-TARS MCP HTTP server packages on npm
  version: none
  status: No published npm fix verified; use stdio or remove. Source loopback change does not fix DNS rebinding.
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
- date: Dec 28, 2026
  title: New DNS-rebinding disclosure and exploitation warning
  body: Pluto publishes the previously private GHSA report and npm/source verification. VulnCheck’s original advisory now links its KEV listing for the older CVE; this does not establish exploitation of the second flaw.
checklist:
- title: Stop HTTP listeners and switch to stdio or remove the packages
  hint: Review your MCP client launch configuration and running processes for mcp-server-commands, mcp-server-filesystem and mcp-server-browser. Remove --port and --host for stdio; verify with lsof -nP -iTCP -sTCP:LISTEN that the old Node listener is gone. Deleting flags in a config does not stop an already-running server.
- title: Inspect installed copies and npx caches, not only version labels
  hint: 'Find node_modules/mcp-http-server/package.json, including cached npx copies. Inspect dist/startServer.js for the HOST default. Pluto identifies vulnerable npm mcp-http-server 1.2.0–1.2.4 and commands/filesystem 1.2.0–1.2.29; observed latest versions are 1.2.4/1.2.29/1.2.29. A default of :: exposes all interfaces in HTTP mode. Fixed source also says 1.2.4; verify the source commit. UI-TARS v0.3.1 fixes a different Agent TARS component, not these npm servers.'
- title: Treat loopback as partial containment when HTTP is unavoidable
  hint: Explicitly set --host 127.0.0.1, isolate access, reject unrecognized Host headers, reject requests carrying Origin unless an exact approved browser origin is required, and require an authentication token through custom middleware or a wrapper. These servers have no built-in token flag; this is an engineering mitigation, not an existing switch. Pluto found Host checking alone did not block a permitted malicious extension. Updating the MCP SDK alone, including 1.24.0 or 1.32.3, does not enable the missing checks in this server. No released complete fix is established.
- title: Account for browser and extension access to local servers
  hint: Pluto’s tested Chrome 159 and Firefox 162/153 ESR blocked rebinding from public pages but allowed it from private-network pages. Firefox 152 and WebKitGTK 2.52 allowed both. An extension permitted to access loopback also succeeded in Chrome 159. Treat this as a laboratory matrix, not universal browser clearance; loopback binding does not resolve the private-network or extension cases.
- title: Investigate hosts whose servers were reachable
  hint: Preserve the launch configuration, package/source copies, listening ports, process trees and available access logs before cleanup. Look for unexpected child processes of the MCP server; rotate SSH keys, cloud credentials and tokens readable by its user through their issuing services. Command execution has that user’s privileges; filesystem access is limited to configured allowed folders. The sources publish no attack IP/domain/hash set or victim count. A suspicious process alone is not proof, and a clean process snapshot cannot clear past exposure.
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
  says: Read-only registry metadata identifies latest library version 1.2.4; version alone cannot distinguish patched source from vulnerable published bytes.
- name: npm current command-server release metadata
  url: https://registry.npmjs.org/@agent-infra%2fmcp-server-commands/latest
  primary: true
  says: Registry metadata identifies command-server 1.2.29 and its dependency on mcp-http-server 1.2.4.
- name: npm current filesystem-server release metadata
  url: https://registry.npmjs.org/@agent-infra%2fmcp-server-filesystem/latest
  primary: true
  says: Registry metadata identifies filesystem-server 1.2.29 and its dependency on mcp-http-server 1.2.4.
- name: VulnCheck CNA record in CVEProject
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/81xxx/CVE-2026-81735.json
  primary: true
  says: CVE record publication is August 27; CNA datePublic is July 1. Defines the source-commit boundary and scores; neither date is the new DNS-rebinding disclosure date.
- name: CISA original Known Exploited Vulnerabilities feed
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: December28 catalog release contains1870entries and does not list CVE-2026-81735; VulnCheck listing is a separate source of exploitation intelligence.
---

Pluto’s **December 28** report publicly describes the previously private **GHSA-h392-jwjc-v348** and warns that the older **CVE-2026-81735** is now listed in VulnCheck KEV. The CVE record was published on **August 27**; its CNA records July 1 as the earlier public date. This entry covers the new paired research disclosure and exploitation warning, not a newly discovered December CVE. The researcher attributes a December 26 KEV-addition date to public tracking; the original advisory directly confirms current listing, without supplying that date. The December 28 CISA feed does not contain this CVE.

The affected deployment is a **self-run HTTP MCP tool server**, not every UI-TARS user or every downloaded copy. Network-reachable clients can execute commands as the server user, or use filesystem tools within allowed folders. The GitHub default-binding correction limits direct network reachability but leaves the new browser-mediated flaw. No exploitation of that second flaw is established. Active exploitation status for the older flaw supports L4; project popularity and download totals do not establish a victim population.

The original advisory defines the source correction by **c2ad42e3eb9b27830db41a3e6f51ca7179d9b168**. npm still serves library **1.2.4** and command/filesystem servers **1.2.29**, while corrected source keeps the same library version. There is no safe npm version threshold to present. The project is archived; use stdio or remove these listeners, and investigate prior exposure rather than assuming a source merge or localhost binding completed remediation.
