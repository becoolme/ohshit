---
title: ARTEX 0.7.3 fixes shared-browser sandbox escapes in a 69-advisory release
level: 3
date: '2026-12-30'
tags: [ARTEX, MCP, sandbox, prompt injection]
ecosystems: [go]
summary: ARTEX 0.7.3 resolves a 69-advisory batch including shared-browser paths outside task isolation; the lead needs an enabled shared browser and browser MCP tools exposed to an agent. Upgrade the panel and matching sandbox images, preserving and assessing potentially exposed task data and browser sessions.
splash: BaaRai ARTEX shared-browser deployments before 0.7.3; the lead path requires opt-in browser/MCP access and target gating or a proxy.
wipe: Install 0.7.3 with matching panel, runner, worker and proxy images; stop old workers and browser sessions, then verify isolation.
inTheWild: unknown
inTheWildNote: Public tests/code review; no confirmed campaign exploiting the ARTEX-specific findings.
cves:
- id: CVE-2026-162819
  score: 9.3
  name: Shared-browser execution outside the task sandbox
  description: The CNA assigns 9.3 in CVSS 4.0 and 3.1 and lists 0.7.2 before 0.7.3. The vendor-linked GHSA scores the same issue 8.2, requires additional configuration and distinguishes unreleased main from unaffected 0.7.1.
- id: GHSA-gm49-hfpg-94jq
  score: 8.2
  name: Vendor report for the same shared-browser finding
  description: Unfiltered Playwright MCP execution and file tools run in a panel-side process as uid/gid 10001. Wrapper tests use a fake upstream; the target-content-to-execution chain is code-traced, not an end-to-end exploitation test.
fixed:
- product: BaaRai ARTEX 0.7.x security batch
  branch: '0.7'
  version: 0.7.3
  status: Update matching panel, runner, worker and egress-proxy images and deployment configuration
timeline:
- date: Dec 12, 2026
  title: A shared-browser exception reintroduces a panel-side MCP path
  body: The lead advisory dates PR 1338 to December 12, after 0.7.1. Its detailed version discussion concerns main at fcfeb8a83e0d7b925c7d6d27c9a99d9b799e5848, while its package metadata broadly says through 0.7.2; retain that distinction.
- date: Dec 30, 2026
  title: Version 0.7.3 and a 69-advisory batch become public
  body: The release lists execution, browser, egress, approval, credential, filesystem and dependency fixes. The lead report documents wrapper regression tests and code-reviewed downstream impact. The batch includes older fixes and distinct prerequisites, not 69 demonstrated unauthenticated RCEs.
- date: Dec 31, 2026
  title: CNA publishes the shared-browser CVE
  body: CVE-2026-162819 maps to the existing GHSA. Its 9.3 scoring and affected-version metadata differ from the vendor report's 8.2 assessment and detailed version caveat; the CVE date is not the first public disclosure day.
checklist:
- title: Pause affected shared-browser work and preserve evidence
  hint: Before resuming untrusted target scans, check whether -shared-browser or ARTEX_SHARED_BROWSER=true was enabled, the seeded browser MCP row was enabled and granted to an agent, and required-mode target gating or an explicit egress/browser proxy was active. Until the complete upgrade is verified, disable the shared-browser setting/flag, revoke its browser MCP grant and end existing browser/MCP sessions; this closes the described shared-browser path, not every issue in the batch. Preserve task activity, tool calls, relevant /app/data workspaces, browser-profile and egress-audit evidence securely. The shared browser is opt-in; the lead report does not establish default exposure for every installation.
- title: Upgrade the complete deployment to 0.7.3
  hint: First follow the pinned OPS guide to back up the database and data with restricted permissions and preserve the keys separately under equivalent access controls. Migrations are forward-only; rolling back requires the pre-upgrade database backup rather than starting an older binary on the migrated database. Use the pinned release README and merge its docker-compose.ghcr.yml changes while preserving .env and local overrides. Update or remove an old ARTEX_IMAGE_TAG override. Pull or rebuild artex, artex-runner, artex-worker and artex-egress-proxy together; the build-only profile includes worker and proxy images that a plain pull misses. Keep ARTEX_SANDBOX=required. On Kubernetes, upgrade Helm chart 0.1.1 with the matching runner for sandbox.landlock and sandbox.selinuxLevel fields. A panel-only upgrade is insufficient. On Docker Desktop for Windows/macOS, use the pinned docker-compose.desktop.yml named-volume overlay; migrate an existing deployment by seeding its keys and data volumes before the first start, or use the documented ARTEX_SECRET_KEY option. Keep the same base/desktop Compose file pair for subsequent commands. Do not bypass the isolation self-test with -dev-insecure-no-isolation.
- title: Replace old execution sessions and verify filesystem enforcement
  hint: Stop and remove affected old workers during the upgrade for immediate policy enforcement; otherwise background processes and interactive sessions retain their previous policy until replacement. End old shared-browser sessions too. The pinned README describes ARTEX_LANDLOCK=enforce and degraded-enforcement warnings; use ARTEX_LANDLOCK=required when workers must refuse to run without Landlock. Check runner startup mode and interactive landlock_warning results rather than assuming an environment variable proves enforcement.
- title: Check browser tools, task boundaries and audit integrity
  hint: The lead report names browser_run_code_unsafe, browser_file_upload and browser_drop as panel-side execution/file paths. Related batch reports cover filename-based writes, browser_evaluate navigation, redirect/DNS checks, Chromium loopback proxy bypass and CDP sessions surviving revocation or operator takeover. Review the release's linked reports and verify the deployed fixed controls, including task-scoped browser proxy routing. Suspicious calls, paths or missing audit records warrant investigation; no genuine campaign IoC list or victim total is published, and a match alone does not prove compromise.
- title: Assess exposed task credentials and browser sessions before reuse
  hint: Code review places the lead MCP child at uid/gid 10001, able to reach executor-owned task workspaces, other engagements' browser profiles and writable audit material. Treat credentials and sessions reachable in a suspected incident according to that scope; revoke or replace affected service credentials and browser sessions at their issuers. The lead does not demonstrate access to root-only keys, configuration, transcripts or the traffic index. If a separate investigation finds server key exposure, follow the pinned OPS key-rotation procedure, which re-encrypts stored values and invalidates sessions; preserve database, data and keys separately and never discard keys from a database that still needs them.
- title: Recheck the other release changes before restarting scans
  hint: Read the 69-advisory release list against the features your instance uses. Recording-proxy authentication on port 8788 is now required by default; legitimate callers need the matching credentials. Traffic capture/binding defaults change, so review retention and access to collected credentials. Stored ScopeSentry and LLM API keys must be re-entered when endpoint or route settings change. Per-tool deny rules and model instructions alone do not replace the updated isolation boundary.
sources:
- name: BaaRai ARTEX 0.7.3 release and complete 69-advisory list
  url: https://github.com/BaaRai/ARTEX/releases/tag/v0.7.3
  primary: true
  says: Gives the release date, batch count, security fixes, matching-image and Helm requirements, and changed capture, proxy-authentication and credential-routing behavior.
- name: Vendor-linked shared-browser execution advisory
  url: https://github.com/BaaRai/ARTEX/security/advisories/GHSA-gm49-hfpg-94jq
  primary: true
  says: Scores the issue 8.2, details opt-in prerequisites, uid 10001 impact and exclusions, main-versus-release caveats, fake-upstream wrapper tests and code-traced downstream execution.
- name: CVE Program CNA record for CVE-2026-162819
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162819.json
  primary: true
  says: Published December 31, maps the finding to the GHSA, lists 0.7.2 before 0.7.3 and assigns 9.3 under CVSS 4.0 and 3.1. This differs from the report's scoring and detailed version narrative.
- name: BaaRai complete public advisory records
  url: https://api.github.com/repos/BaaRai/ARTEX/security-advisories?per_page=100
  primary: true
  says: Contains all 69 identifiers named by the release, including shared-browser filename, navigation, proxy and CDP findings. Metadata ranges do not replace each report's configuration and tested-version qualifications.
- name: Pinned ARTEX 0.7.3 installation and upgrade README
  url: https://raw.githubusercontent.com/BaaRai/ARTEX/v0.7.3/README.md
  primary: true
  says: Explains matching Compose/images, preserving local settings, image-tag overrides, worker replacement and Landlock enforcement checks.
- name: Pinned ARTEX 0.7.3 operations guide
  url: https://raw.githubusercontent.com/BaaRai/ARTEX/v0.7.3/docs/OPS.md
  primary: true
  says: Describes protected database/data/key backups, key rotation that preserves encrypted values and invalidates sessions, and restart requirements.
---

BaaRai released ARTEX 0.7.3 on December 30 with a list of 69 resolved security advisories. A prominent finding, GHSA-gm49-hfpg-94jq, concerns an opt-in shared browser whose Playwright MCP process runs alongside the panel rather than inside a task worker. A target-controlled page can influence an agent into choosing tools that operate outside the intended per-task boundary. This is a new release batch after the [December 1 ARTEX 0.7.1 fixes](/incidents/artex-execution-boundaries/), not evidence that all of those earlier fixes failed.

The lead path requires the operator to enable the shared browser, enable its initially disabled browser MCP row and expose its tools to an agent. In required sandbox mode, target gating or an explicit egress/browser proxy must also be active. The attacker needs control of content returned to an agent, not an ARTEX account, and the operator must start the task. The advisory's detailed narrative targets an unreleased main revision after the December 12 shared-browser exception and says 0.7.1 is unaffected by this particular path. Its package metadata is broader, while the CNA lists 0.7.2 before 0.7.3. Other batch findings have their own version and configuration prerequisites.

The report describes execution and file tools running as uid/gid 10001, not root, with potential access to other engagements' executor-owned workspaces and browser profiles and the ability to alter egress-audit material. It explicitly excludes root-only keys, configuration, transcripts and the traffic index from this lead's demonstrated reach. Its regression tests exercise the wrapper with a fake in-process upstream tool: they show calls passing through before the fix and being refused afterward. Agent wiring and the full path from hostile target content to panel-side execution were code-traced rather than run end to end. No ARTEX-specific exploitation campaign or victim total is established.

The CVE published on December 31 is another identifier for the same finding. VulnCheck's CNA assigns 9.3 under both CVSS 4.0 and 3.1; the vendor-linked report assigns 8.2 in CVSS 3.1 with higher attack complexity and specific opt-in steps. Preserve these differences rather than interpreting the score as proof that a default deployment was remotely compromised. The wider 69-item list includes older fixes, dependency reports and different approval, egress and credential risks; it is not a count of 69 independently demonstrated unauthenticated execution chains.

Related shared-browser reports describe filename-based panel writes, out-of-scope navigation and browser-control connections surviving revocation or human takeover. Upgrade the whole 0.7.3 deployment and replace old sessions. A patch does not establish that earlier task data, browser sessions or audit history are clean. Preserve evidence and revoke credentials according to what a suspected compromise could actually reach; use the documented rotation process only when the corresponding server key material is at risk.
