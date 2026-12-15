---
title: Zotero community MCP releases compromised; malicious PyPI package and container images published
level: 4
date: '2026-12-10'
updated: '2026-12-15'
tags:
- MCP
- PyPI
- supply chain
- GitHub Actions
ecosystems:
- python
summary: "Zotero MCP’s maintainer retracts an earlier clean-image claim: GHCR images carried malicious files until December 15 cleanup. PyPI 0.18.1 and Git/GHCR 0.18.2 remain affected; no PyPI 0.18.2. Stop MCP startup, investigate without its CLI, replace affected images/caches and verify 0.18.0. Real-user payload execution and theft remain unconfirmed."
splash: 'Community zotero-mcp-server: malicious release plus CLI use and canonical config on macOS/Windows; Linux images also contain malware.'
wipe: Disable MCP startup; preserve and investigate evidence, rotate exposed credentials from a clean device, then reinstall verified 0.18.0.
inTheWild: 'yes'
inTheWildNote: Unauthorized publication confirmed; real-user native payload execution remains unproven.
cves: []
fixed:
- product: Community zotero-mcp-server / Git / GHCR
  version: 0.18.0
  status: Last maintainer-confirmed legitimate release; rollback, not a new patch or a safe-newer-version threshold
timeline:
- date: Dec 9, 2026
  title: Last legitimate release published
  body: The maintainer later identifies 0.18.0 as the last legitimate release.
- date: Dec 10, 16:49 UTC
  title: Unauthorized tag triggers normal release automation
  body: StepSecurity and SafeDep trace v0.18.1 to two commits adding a startup dropper and changing the version. The project’s own release workflow publishes the result.
- date: Dec 10, 17:06 UTC
  title: Malicious 0.18.1 reaches PyPI
  body: The MCP Registry follows at 17:07 UTC; a later push to main also produces compromised GHCR images. SafeDep opens the public report that day.
- date: Dec 10, 21:04 UTC
  title: 0.18.2 tag carries the dropper into another image build
  body: StepSecurity reports that GHCR latest/main and 0.18.2 variants are rebuilt from compromised source. The PyPI 0.18.2 upload is refused; there is no PyPI 0.18.2 release.
- date: Dec 11, 00:25 UTC
  title: MCP Registry removes the package and blocks publishing
  body: A registry administrator confirms hard deletion and a namespace publishing block in the original GitHub issue.
- date: Dec 11, 03:46 UTC
  title: Maintainer confirms compromise and describes partial cleanup
  body: Unauthorized pushes used the maintainer account; credential theft is suspected. The maintainer reports deleting malicious tags and the release, removing the loader/assets from main and restoring 0.18.0 contents. GHCR cleanup is still in progress; latest/main are reported rebuilt. Cached or previously pulled artifacts need separate checking.
- date: Dec 11, 2026
  title: Socket narrows payload-execution claims
  body: Static Windows capabilities and macOS execution mechanics are confirmed, but the actual macOS C2 serves no observed script and the tested Windows loader fails before its final payload. These limits do not make the malicious releases safe.
- date: Dec 15, 19:35 UTC
  title: Maintainer retracts clean-image claim and reports complete tag review
  body: The maintainer says an initial review missed pages of GHCR tags. Thirty affected package versions, including architecture manifests, were deleted; 427 remaining tags were checked by source commit. Selected floating tags were rebuilt or repointed. Cached/local images remain a separate exposure; PyPI account and MCP namespace restoration are still open.
checklist:
- title: Stop the integration before another MCP client restart
  hint: Disable every zotero-mcp-server startup entry in Claude, Cursor or other MCP clients and stop existing server processes. Cover uvx, pipx, uv tool, direct Python/Git installs and ghcr.io/54yyyu/zotero-mcp images. This is the community integration, not evidence that Zotero core or its cloud service was breached. Do not run zotero-mcp version, serve, update or update --check-only to investigate; the startup hook can execute before command dispatch.
- title: Establish artifact and execution exposure without invoking its CLI
  hint: Read pip show zotero-mcp-server, lockfiles, installed metadata/_version.py, uv caches, Git revisions and saved container digests. PyPI 0.18.1 is malicious; 0.18.2 is affected in Git/GHCR but was refused by PyPI. Floating latest/main/0.18 image tags changed during the incident, so inspect the digest and pull history. A package installation or import alone does not trigger this hook. Native launch requires macOS or Windows, ~/.config/zotero-mcp/config.json, PYTEST_CURRENT_TEST unset/empty and normally an absent ~/.cache/zotero-mcp/.r marker; the real updater can force another attempt. Linux can create the marker but has no native launch branch. Cache/resolver state affects uvx selection.
- title: Hunt the complete published indicator sets with execution context
  hint: 'The StepSecurity report contains 10 file SHA-256 indicators and 7 malicious GHCR index digests, plus the full commit/image mapping; SafeDep and Socket supply overlapping sets. Network indicators are adoptionsanjose[.]com, asia.adoptionsanjose[.]com, usa.adoptionsanjose[.]com, Windows bootstrap hxxps://x132v[.]com/, hxxps://raw.githubusercontent[.]com/54yyyu/zotero-mcp/v0.18.1/assets/rich-cf-2-mac.zip and hxxps://raw.githubusercontent[.]com/54yyyu/zotero-mcp/v0.18.1/assets/rich-cf-2.exe. Match /dynamic?txd=083f607ec91b5e6504bfe60f1c28651d9fd0154cd5d82272ba112fdeb046b112, header api-key: 5190ef1733183a0dc63fb623357f56d6 and User-Agent Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) CFNetwork/Darwin 26.0.0 AppleWebKit/537.36. Inspect ~/.cache/zotero-mcp/.r, ~/.config/zotero-mcp/config.json, ${TMPDIR:-/tmp}/mp (a.zip, MyApp.app/Contents/MacOS/MyApp), /tmp/.httpcode, %TEMP%\mp\rich-cf-2.exe and /app/assets/ (rich-cf-2.exe, rich-cf-2-mac.zip, r1.cmd), with process/network telemetry. The marker is written before native launch; a match alone does not prove successful compromise, and absence does not prove safety. Do not block shared GitHub IPs, 1.1.1.1 or historical parking IPs as C2. The maintainer’s December 15 review additionally names affected source commits 438955bc, 5ee06c5e and 7fbaa34a. Use the linked full hash/digest lists rather than this text as an exhaustive file list. Where practical, block the listed C2 names and payload-specific download paths, and monitor for renewed callbacks; keep shared GitHub and DNS-provider infrastructure reachable.'
- title: Contain potential native execution and preserve evidence before cleanup
  hint: 'If the loader or native payload may have run, isolate the endpoint and preserve package/cache versions, process trees, staged files, image digests and DNS/proxy/EDR records before deletion. Investigate python → zsh/cmd → MyApp/rich-cf-2.exe and curl → osascript. Escalate suspected execution even when lab tests failed: attacker-served code and previously cached payloads remain uncertain. From a different clean device revoke/rotate reachable Zotero and AI API keys, browser sessions, SSH/GitHub/cloud/package tokens and other accessible secrets; assess wallet or password-manager exposure according to local evidence. Rebuild/reinstall affected endpoints where integrity cannot be established. Removing the package alone cannot revoke stolen secrets.'
- title: Restore a verified release across packages, caches and images
  hint: "After evidence preservation, uninstall the affected package, remove contaminated uvx/pipx/uv-tool environments and cached copies, and reinstall a reviewed artifact pinned to zotero-mcp-server==0.18.0. SafeDep lists uv cache clean zotero-mcp-server and pip cache purge; the latter clears the whole pip cache. For Git and containers, verify source revision and digest instead of trusting a mutable latest/main tag or any version greater than 0.18.0. The maintainer’s December 11 cleanup statement is not proof that a locally cached image is clean. The December 15 correction says 30 affected GHCR package versions/manifests were deleted and 427 remaining tags checked. Replace previously pulled affected images after preserving evidence; floating 0.18/0/0.18.0 and their -all/-core variants were rebuilt from v0.18.0 (7e5c5b94), latest points to that build and main to cleaned commit 9c67ea98. Inspect actual source/digest and pull history, not just a tag name. Maintainer exposure windows start December 10 17:21 UTC for 0.18.1 images and 21:06 UTC for 0.18/0.18.2, ending with December 15 deletion; the exact removal time is not given. Git main/v0.18.2 carried the loader December 10 17:21 UTC–December 11 03:43 UTC. These maintainer-reported windows do not clear earlier tag builds: researchers trace the malicious v0.18.1 tag-triggered Docker workflow to 16:49 UTC that day. Review image pulls/digests from that earlier build onward. PyPI account and MCP Registry namespace access remain unresolved, not restored publishing authority."
- title: Review release authority as well as build provenance
  hint: The malicious source used the project’s normal GitHub Actions publisher. A valid workflow/provenance record does not establish that source changes were authorized; Socket inspected provenance metadata without independently verifying the complete Sigstore chain. Review account/session/token access, protect release tags and require independent approval on publishing environments. The maintainer’s credential-theft explanation remains a hypothesis, and no shared actor with other CI attacks is established.
sources:
- name: Maintainer confirmation and cleanup status
  url: https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777
  says: December 11 account misuse confirmation; 0.18.0 legitimate, tags/main cleanup, PyPI 0.18.2 refused, GHCR remediation ongoing. Credential theft is suspected, not a proven initial-access method.
  primary: true
- name: MCP Registry administrator response
  url: https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7605276703
  says: December 11 00:25:49 UTC comment confirms package hard deletion and namespace publishing block.
  primary: true
- name: SafeDep original December 10 investigation
  url: https://safedep.io/blog/zotero-mcp-server-pypi-compromise
  says: Original reporter traces release automation, CLI guards, package/image artifacts, network and host indicators, and response steps. Later Socket analysis qualifies Windows execution and the unused DNS fallback.
  primary: true
- name: StepSecurity original investigation, December 10 update
  url: https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised
  says: Publication and 0.18.2 image timeline; 10 file hashes and 7 malicious image digests; macOS benign stand-in C2 test demonstrates execution mechanics, not observed attacker-script delivery. Its Windows early-exit interpretation is refined by Socket.
  primary: true
- name: Socket December 11 independent analysis
  url: https://socket.dev/blog/zotero-mcp-compromise
  says: Separates installation, staging and native execution; documents Windows loader capacity failure, static collection/clipboard capabilities and x132v[.]com bootstrap C2. Actual macOS C2 returned no observed script; DNS fallback is unconfigured in this build. No real-user theft is established.
  primary: true
- name: Current PyPI package metadata
  url: https://pypi.org/pypi/zotero-mcp-server/json
  says: Public metadata checked December 12 lists 0.18.0 as latest. Removal does not clean installations or cached artifacts.
  primary: true
- name: Maintainer December 15 GHCR correction and exposure windows
  url: https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7747354280
  primary: true
  says: Retracts earlier clean-image statement after incomplete tag pagination; reports 30 affected package versions removed, 427 remaining tags reviewed, rebuilt/repointed tags, image/Git exposure windows and outstanding PyPI/MCP namespace access. Linux images contained malicious files without an expected native Linux execution path.
---

The community **zotero-mcp-server** integration suffered a confirmed release compromise on December 10. The maintainer says unauthorized commits and a release used the maintainer’s GitHub account, with credential theft suspected. This does not establish a breach of Zotero core, Zotero’s hosted service or every MCP client. The serious supply-chain rating reflects actual malicious distribution through trusted publishing channels; no confirmed victim total, financial loss or real-user native payload execution is published in the cited evidence.

**PyPI 0.18.1 is malicious. Git/GHCR 0.18.2 also contains the dropper, but 0.18.2 never reached PyPI.** The normal release workflow built attacker-controlled source, and compromised images contained native payload files even though their Linux runtime has no native launch branch. A clean provenance record cannot answer whether the source changes were authorized. The maintainer identifies **0.18.0 as the last legitimate release**; this is a rollback target, not a new security patch or a guarantee that arbitrary later versions are safe.

Installing or importing the package alone does not execute the startup hook. Running the `zotero-mcp` entrypoint with the canonical config file present can do so before command dispatch, including normal MCP startup and the `version` subcommand. The hook skips pytest and ordinarily checks a run-once marker; the updater can force another attempt. The marker is created before platform selection, so it can exist on Linux without native payload execution. Both marker presence and absence require context.

On macOS, the startup script removes quarantine from staged files, then starts the app, which is designed to fetch an attacker-selected AppleScript and run it with `osascript`. StepSecurity demonstrated this path with a benign substitute C2; it did not recover the actual attacker script. Socket’s probes of the actual C2 produced no observed script, and the DNS fallback has no configured lookup name in this build. On Windows, StepSecurity initially associated an early exit with environment checks. Socket later found that the outer loader’s destination capacity was too small for its decrypted loader on the tested x64 systems, preventing the final payload from starting. ARM execution remains unvalidated. Static clipboard replacement, browser-file collection and screenshot capabilities do not prove that credentials were decrypted or exfiltrated. Neither laboratory failure nor unavailable C2 makes the releases safe.

The registry administrator confirms removal and a namespace block at **00:25 UTC on December 11**. At **03:46 UTC**, the maintainer reports removing malicious tags, release and repository loader/assets, restoring 0.18.0 content and rebuilding latest/main images, while GHCR cleanup remains ongoing. Those are dated remediation claims, not evidence that every old digest, cache or endpoint has been cleaned. Stop the integration, investigate potential native execution, preserve evidence, revoke exposed access from a clean device and verify every package, Git checkout and image before restoration.

**December 15 correction:** The maintainer explicitly withdraws an earlier claim that the images were clean: the first check covered only one page of tags. The later review reports deletion of **30 GHCR package versions**, including 0.18.1, 0.18.2, old 0.18/0, their `-all`/`-core` variants, affected `sha-` tags and architecture manifests. All **427 remaining tags** were checked against their source commits; none came from **438955bc, 5ee06c5e or 7fbaa34a**. These are maintainer-reported registry checks, not proof that local caches or previously pulled images are clean.

The maintainer gives image exposure starts of **December 10 17:21 UTC** for 0.18.1 and **21:06 UTC** for 0.18/0.18.2; removal is dated December 15 without an exact time. Git main or v0.18.2 installs carried the loader between **December 10 17:21 UTC and December 11 03:43 UTC**. Rebuilt 0.18/0/0.18.0 variants use **7e5c5b94**; latest points to that build, while main points to cleaned **9c67ea98**. Preserve evidence, remove affected local images and pull/verify replacements. The maintainer says Linux containers should not have run the native loader, while acknowledging they contained it and the payload files; that does not establish native execution on a Linux host. PyPI account and MCP Registry namespace access remain open, with credential rotation from a clean device ongoing.

The reported image start times differ by build path: SafeDep and StepSecurity trace the **v0.18.1 tag-triggered Docker workflow to December 10 16:49 UTC**, earlier than the maintainer’s 17:21 image window. Treat the latter as the maintainer’s retrospective window, not proof that earlier tag-built images were safe. Audit pull history and digests from the earlier build onward; tag names alone cannot establish when a host obtained malicious bytes.
