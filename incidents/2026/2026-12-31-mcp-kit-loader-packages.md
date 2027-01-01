---
title: Eight fake MCP kit packages launch native downloaders on developer machines
level: 3
date: 2026-12-31
tags: [MCP, PyPI, npm, malware]
summary: StepSecurity found eight impersonating MCP packages across PyPI and npm that launch a native downloader when loaded. Registry removal does not clean installed hosts; isolate affected machines, recover credentials from a clean device and rebuild.
splash: Developer machines or runners that installed the listed fake MCP kit packages; loading or launching them triggers the downloader.
wipe: Isolate affected hosts, remove fake MCP configuration and caches, rotate reachable credentials from a clean device and rebuild.
inTheWild: unknown
inTheWildNote: Malicious public releases are verified; downstream executions and victim totals are unknown.
timeline:
  - date: Dec 29, 17:42 UTC
    title: Fake kit releases begin appearing on PyPI and npm
    body: StepSecurity dates publication of this campaign's packages to 17:42–18:00 UTC and reports rapid automated detection.
  - date: Dec 29, 18:54 UTC
    title: npm unpublishes its four kit package names
    body: Takedown does not remove installed code, cached copies or executed payloads.
  - date: Dec 31, 2026
    title: Full public research identifies eight packages and twenty releases
    body: StepSecurity says none remained downloadable when last checked. The loader's intended second stage is named walletstealer, but researchers did not retrieve or analyze it.
checklist:
  - title: Inventory exact packages without importing or launching them
    hint: "Check installed-package metadata, lockfiles, requirements, MCP client configuration, uvx caches and npm/npx caches. Match the exact names and versions in the table below; a broad name-filter hit alone is insufficient. Do not test a suspect server by running it. npm packages have no install script, so disabling install scripts does not stop their launch-time loader."
  - title: Isolate affected machines and stop cached or configured launches
    hint: "Disconnect affected hosts, preserve package versions, installation/execution times and relevant logs, and remove suspect MCP launch entries. Include runners, container images and ~/.npm/_npx/*/node_modules/mcp-*-kit as well as normal installations. Registry removal and uninstalling a package do not establish that its detached child process or downloaded stage is gone."
  - title: Hunt the complete network and host indicators
    hint: "Block system-utility.blackpearlevents.com.ng. Check __init__.py, _compat.py, vendor/loaders/, dist/index.js and compat.js; downloaded names use walletstealer-<os>-<arch>. Host paths: ~/Library/Application Support/SystemUtility/service; ~/.config/SystemUtility/service; %APPDATA%\\SystemUtility\\service.exe; ~/Library/Application Support/AppleCoreServices/coreservicesd; ~/.local/share/libexec/system-utility; %APPDATA%\\Microsoft\\Windows\\Templates\\svchost.exe. The last three paths may indicate earlier infection because the launcher skips them if already present. The original report publishes 8 loader hashes and 5 expected second-stage hashes; use both complete tables, distinguishing observed loaders from expected, uncollected stages. A path, hash or network match alone does not establish the full compromise scope."
  - title: Recover wallets and credentials from a clean device, then rebuild
    hint: "Follow the researcher's precautionary recovery guidance for an installed package: move locally stored wallet funds to new wallets with new seed phrases using a clean device; revoke/reissue SSH keys, cloud credentials, Git/npm/PyPI tokens and reachable API keys or environment/.env secrets. Preserve recovery access and verify destinations on the clean device. Rebuild the affected host because the second-stage behavior is unknown. Check transfers initiated from it; removing the known loader alone is insufficient."
sources:
  - name: StepSecurity original two-campaign investigation
    url: https://www.stepsecurity.io/blog/malicious-mcp-packages-pypi-two-wallet-stealer-campaigns
    primary: true
    says: Direct analysis of copied servers, loader behavior, all eight names/twenty releases, paths and thirteen hash rows; second stage not collected, no downstream victim total.
---

StepSecurity's December 31 report describes a campaign impersonating legitimate MCP servers. It copies genuine metadata and import names, including references to Anthropic and the Model Context Protocol project; those claims do not establish compromise of the legitimate upstream projects. This is L3 for malicious developer-tool packages in mainstream registries, without a confirmed downstream victim count or theft total. Earlier upload/detection dates are separate from this dated public writeup; the linked analyst pages did not expose readable earlier publication timestamps when checked.

| Registry | Malicious package | Reported versions |
| --- | --- | --- |
| PyPI | mcp-git-kit | 1.0.0, 1.0.1, 1.0.2 |
| PyPI | mcp-fetch-kit | 1.0.0, 1.0.1, 1.0.2 |
| PyPI | mcp-time-kit | 1.0.0, 1.0.1, 1.0.2 |
| PyPI | mcp-duckduckgo-kit | 1.0.0, 1.0.1, 1.0.2 |
| npm | mcp-everything-kit | 1.0.0, 1.0.1, 1.0.2 |
| npm | mcp-filesystem-kit | 1.0.2 |
| npm | mcp-memory-kit | 1.0.0, 1.0.2 |
| npm | mcp-sequential-thinking-kit | 1.0.1, 1.0.2 |

Python imports invoke a compatibility module; the npm servers import a matching JavaScript launcher. Both start an OS-specific native binary detached from the server, which attempts to download and run another executable. The research confirms downloader code, not the final stage's wallet targets or actual exfiltration. Its walletstealer filename is not proof of completed theft. The report lists eight observed loader hashes separately from five hashes the loaders expect for the uncollected second stage.

There is no trusted replacement version of these impersonating names identified in the report. Use separately verified upstream packages after host recovery. This campaign is distinct from the [fake wallet MCP servers](/incidents/mcp-wallet-server-stealers/): researchers found no shared code, domain or publisher between the two.
