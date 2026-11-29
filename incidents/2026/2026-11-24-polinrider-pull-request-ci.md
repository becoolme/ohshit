---
title: PolinRider hidden in force-pushed pull requests ran in CircuitVerse CI; 40 installers withdrawn
level: 4
date: '2026-11-24'
updated: '2026-11-29'
tags:
- Supply chain
- GitHub Actions
- PolinRider
summary: CircuitVerse confirms PolinRider ran in desktop CI and deleted 40 artifacts. Jaeger later found poisoned historical PR heads, including a July–October branch; its CI and merged code were clean. Trusted editor checkouts remain a separate risk. Open Food Facts loader execution is unconfirmed despite failed CI runs.
splash: CI runners and developers that ran poisoned PR builds/configs or allowed their VS Code folder-open tasks; suspect CircuitVerse artifacts.
wipe: Stop using affected PR artifacts, investigate exposed runners/devices, rotate exposed credentials from a clean device and gate fork CI.
inTheWild: 'yes'
inTheWildNote: CircuitVerse confirms CI loader execution; downstream installer execution is unknown.
cves: []
fixed: []
timeline:
- date: Jul 12–Oct 10, 2026
  title: Jaeger audit records an earlier poisoned branch
  body: 'Later maintainer analysis finds the loader at every workflow-recorded head of PR #8525 in this period, not every possible push. It closed unmerged October 15; CI did not execute the payload.'
- date: Oct 19, 2026
  title: Malicious commits are briefly force-pushed into fork PRs
  body: The AsyncAPI windows were 01:39–02:08 and 05:31–06:12 UTC. Clean commits were restored, leaving clean final diffs. CircuitVerse and Open Food Facts received related commits.
- date: Nov 24, 2026
  title: AsyncAPI maintainer publishes static analysis and cross-project findings
  body: Public analysis gist metadata dates creation to November 24. This disclosure concerns the October PR wave, not the earlier July AsyncAPI npm incident or the first discovery of PolinRider.
- date: Nov 25, 2026
  title: Maintainers confirm response and artifact removal
  body: CircuitVerse confirms loader execution and deletion of 40 build artifacts; its workflow-hardening PR is open. Open Food Facts rotates a potentially relevant secret but does not confirm the failed builds reached the loader.
- date: Nov 25, 17:26 UTC
  title: Maintainer limits the upload guard’s security claim
  body: 'In PR #1591, the maintainer explains that a fork can change or add a workflow and bypass the upload condition. Repository-level workflow approval is being enabled separately; the discussion does not verify that control is active.'
- date: Nov 26, 2026
  title: StepSecurity publishes broader campaign analysis
  body: Reports decoding related loaders and five historical server IPs, with its wallet dataset cut off November 25 at 20:22 UTC. Its broader repository counts are not independently confirmed here.
- date: Nov 26, 11:45 UTC
  title: CircuitVerse merges desktop CI hardening
  body: 'PR #1591 merges as 43cf6b4c6fc71146d7bef824f218230975da7ff9. Fork PRs still build; the unchanged workflow skips their artifact upload and lowers permissions to contents:read. A PR can alter that workflow, so this is not an independent publication boundary. This does not establish end-user infection scope or clear old artifacts.'
- date: Nov 26, 22:04 UTC
  title: Jaeger reports three historical malicious PR branches
  body: 'Its maintainer identifies #8525, #9854 and #9873 in the organization audit log. The latter merged only after cleanup; main is clean and CI did not execute the payload. Trusted VS Code-family checkouts with Node available are the exposure concern.'
- date: Nov 27, 2026
  title: Research update adds Jaeger and fake-font indicators
  body: StepSecurity incorporates Jaeger’s findings and additional fake-font filenames. The original five-IP wallet table still has its November 25 cutoff; newer posting observations do not establish a new server or end-user loss.
checklist:
- title: Remove trust in the affected build artifacts and preserve evidence
  hint: 'Review CircuitVerse issue #1586 for the ten malicious PRs and ten workflow-run IDs; maintainers deleted all 40 artifacts. Stop using retained or redistributed copies from those runs, preserve hashes/download history and investigate any device that executed them. The reports do not establish which end users downloaded them or that each installer binary was independently analyzed.'
- title: Inspect every historical PR head and local checkout
  hint: 'Use the maintainer’s complete commit/run tables, including force-pushed-away commits, rather than only merged code or the final diff. Check package.json for node api.js && prefixes, api.js, jest.config.js, postcss.config.js, .vscode/tasks.json and settings.json, eslint-check / folderOpen tasks, public/fonts/fa-solid.lkf, fa-solid.lfk, fa-solid-700.fml and fa-solid-400.woff2 (also hunt .orc/.llf fake fonts), public/fonts/README.md, branch_structure.json and temp_auto_push.bat. For Jaeger, check #8525 from July 12–October 10, #9854 on October 19 at 01:40–02:03 UTC and #9873 that day at 05:32–07:27 UTC. The local trigger requires the poisoned checkout, a trusted VS Code-family workspace and Node on PATH; fetching or Go builds alone do not trigger this variant. Do not run suspicious code to test it; a marker or unsigned commit alone is not proof of compromise.'
- title: Hunt the complete network and loader indicators
  hint: 'More than ten indicators are published; use the full linked analysis and StepSecurity tables with their roles. Server IPs: 95.135.181.84, 95.135.181.151, 103.179.143.219, 23.27.13.72, 166.88.134.75; plain HTTP on TCP443 paths /0x/cls and /0x/ls. Lookup wallet: 0x1eef0849eda15d87f64e51c73c8442cf3c8bcef3. StepSecurity also decoded 12 other repository copies using the related AccuraSoftHire wallet 0xa322e5f3d311d3080e6f0121063e9adc2490ef1a; this is not a claim that Jaeger used it. Legitimate lookup services: 1rpc.io/eth, eth.drpc.org, ethereum-rpc.publicnode.com, eth-mainnet.public.blastapi.io, eth.blockscout.com/api; ETH_RPC_URL can override RPC. Headers: Sec-V: A8-&&, Sec-V: A8-8113, X-Payload-B64; Chrome131/Windows User-Agent; decoded transaction marker helloipbot!!. Inspect background node -e and globals _V, _H, _H2, _t_s, _t_u, global.r/global.m and global[''!''] variant tags 8-&& / 8-8113. Hashes and other roles are listed below. A match alone does not prove compromise; legitimate RPC services are not attacker infrastructure.'
- title: Contain executed payloads and replace exposed credentials
  hint: If execution is confirmed, isolate the runner or developer device, preserve process command lines and logs, and use a clean device to revoke/replace exposed GitHub tokens, OAuth grants, SSH keys, npm and cloud credentials. Check the account security log and other reachable repositories for forced history rewrites. Removing the visible hook or one process does not rule out downloaded background stages or editor persistence; rebuild a confirmed infected environment before trusting it. Fork-token restrictions do not prevent code execution.
- title: Gate untrusted CI and prevent artifact publication
  hint: 'Require approval for all external contributors’ fork workflows, not only first-time contributors. Never run PR-head code with privileged pull_request_target secrets. Publish installers only from trusted branches/releases, reduce token permissions and re-review the latest push after a force-push. CircuitVerse merged PR #1591 on November 26: the upload gate compares head.repo.full_name with github.repository, including deleted-fork safety, and permissions are contents:read. The upload condition is PR-controlled: a malicious fork can change or add a workflow to bypass it. Verify repository-level approval is actually enabled for all external contributors and inspect workflow changes before approving each run; the maintainer’s stated plan is not confirmation that the setting is active. Fork builds still execute, so the upload gate alone prevents neither malicious execution nor publication through an altered workflow. Keep VS Code Restricted Mode for unreviewed workspaces. Blocking npm lifecycle scripts alone does not stop build/dev/Jest/PostCSS or folder-open execution.'
sources:
- name: AsyncAPI maintainer incident index
  url: https://gist.github.com/derberg/0b4b21fb0a33148c3a13ef3211414b33
  primary: true
  says: Original incident overview, removed PRs, approval protection and bounded merged-PR scan; public gists created November 24.
- name: Maintainer static payload analysis
  url: https://gist.github.com/derberg/1d438e1c3f08d43e41b25bb77aa3f0eb
  primary: true
  says: Static decoding, hashes, triggers, Ethereum lookup and background stages; did not contact servers or establish downloaded-stage behavior.
- name: CircuitVerse maintainer confirmation
  url: https://github.com/CircuitVerse/cv-frontend-vue/issues/1586
  primary: true
  says: Maintainer confirms loader ran, no affected malicious merge, deletion of 40 artifacts and no reported repository-secret exposure.
- name: CircuitVerse merged workflow hardening
  url: https://github.com/CircuitVerse/cv-frontend-vue/pull/1591
  primary: true
  says: 'Merged November 26 at 11:45:24 UTC; the unchanged workflow skips fork artifact uploads and lowers permissions while retaining builds. The maintainer separately identifies the PR-controlled guard’s bypass limitation.'
- name: Open Food Facts incident and response
  url: https://github.com/openfoodfacts/openfoodfacts-explorer/issues/2267
  primary: true
  says: Four failed CI runs on malicious commits; whether the loader step was reached is unknown. Maintainer reports rotating the only potentially relevant secret.
- name: StepSecurity original PolinRider research
  url: https://www.stepsecurity.io/blog/polinrider-malware-open-source-pull-requests
  primary: true
  says: November 26 analysis and November 27 Jaeger update, historical C2/complete indicators, fake-font filenames, wallet linkage and broader unverified repository measurements.
- name: CircuitVerse hardening merge commit
  url: https://github.com/CircuitVerse/cv-frontend-vue/commit/43cf6b4c6fc71146d7bef824f218230975da7ff9
  primary: true
  says: Merged workflow diff changes contents permissions to read and gates artifact upload by the PR head repository; it does not skip fork build jobs.
- name: Jaeger maintainer audit-log findings and reviewer follow-up
  url: https://github.com/jaegertracing/jaeger/issues/10279#issuecomment-7204326668
  primary: true
  says: November 26 at 22:04 UTC confirms three historical poisoned PR branches, clean merged code, no CI payload execution, local editor prerequisites and remaining purge request; November 27 reviewer response is limited to that reviewer’s checks.
- name: CircuitVerse maintainer on the upload guard’s limits
  url: https://github.com/CircuitVerse/cv-frontend-vue/pull/1591#discussion_r4698455824
  primary: true
  says: November 25 at 17:26 UTC; a fork can alter or add workflows and bypass this condition. Repository-level approval is a separate planned control, not verified enabled here.
- name: GitHub workflow-approval documentation
  url: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks
  primary: true
  says: Approval requirements are configured above the workflow; maintainers should inspect PR changes, especially workflow files, before approving a run.
---

The November 24 maintainer disclosure covers an October 19 PR wave. The account Eternity0207 may itself have been compromised; unsigned commits and changed committer names do not establish who controlled it. This is distinct from July’s AsyncAPI npm-package compromise. The malicious commits reused legitimate messages/dates and hid long JavaScript lines after hundreds of tabs. A later clean final diff did not erase earlier local or CI execution.

AsyncAPI required fork-workflow approval, so no payload jobs ran there. CircuitVerse’s maintainer confirms the loader ran in desktop-build CI across its affected fork PRs, and that all 40 artifacts were deleted. On November 26 at 11:45 UTC, PR #1591 was merged as `43cf6b4c6fc71146d7bef824f218230975da7ff9`. Its `.github/workflows/tauri-build.yml` lowers permissions to `contents: read` and skips artifact uploads for fork PRs in that unchanged workflow, including a deleted fork whose repository object is null. Earlier coverage described this too broadly as preventing fork artifact publication. The maintainer explicitly warns that a malicious fork can change or add a workflow and bypass the condition; independent repository-level workflow approval was being enabled separately, with activation unverified in the public discussion. Before approving a run, inspect workflow changes and verify that approval is required for all external contributors. Fork PR builds still run for all four matrix targets; the merged condition alone is not a boundary against malicious execution or publication through an altered workflow. It does not establish that anyone executed the earlier artifacts or that retained copies are safe. The maintainer says the main branch and reviewed branches, including the account’s previously merged PR, are clean. The original scan found no payload in 145 merged PRs across the account’s 217 PRs; this is a bounded scan, not a guarantee about every past file version. The installer artifacts were built on exposed runners; no independently verified end-user infection count or binary-by-binary payload finding is available.

Jaeger’s November 26 audit-log findings extend the historical exposure beyond that October wave. PR #8525 carried the editor loader from July 12 to October 10 at every head recorded when a workflow started; unrecorded short-lived pushes remain outside that evidence. PR #9854 carried it on October 19 at 01:40–02:03 UTC and #9873 at 05:32–07:27 UTC. #9873 was clean before its November 13 merge; Jaeger says main is clean and CI did not execute the loader. A local checkout becomes risky when opened as a trusted workspace in VS Code or a derivative with Node on PATH. Fetching, checkout alone and ordinary Go builds do not execute this variant. The fake font can be fa-solid-400.woff2 or fa-solid-700.fml as well as .lkf/.lfk. A reviewer’s November 27 clean-device report is not clearance for every reviewer or device; the maintainer still identified purging reachable malicious commits through GitHub Support as outstanding.

Open Food Facts ran CI on four malicious commits, but all four runs failed and the report could not establish whether pnpm build reached node api.js. Its maintainer rotated a potentially relevant secret that normally was not read. That precaution does not prove theft. Fork pull_request jobs’ read-only token and lack of repository secrets limited access, but did not make arbitrary build code safe. L4 reflects confirmed malicious execution in CircuitVerse CI, not a proven registry-wide or GitHub-platform compromise.

Static decoding shows an Ethereum transaction supplies two server addresses. The loader downloads code over plain HTTP on port 443 and starts detached Node processes that can outlive build/test completion. Subsequent stage behavior was not established by the maintainer’s static analysis; broader PolinRider victims’ credential theft and editor persistence reports should not be treated as observed outcomes for each project. StepSecurity associates the lookup wallet with HuntRole/AccuraSoftHire; a wallet relationship does not establish attribution to a named person or state. Its 576-repository/311-account measurement is an unverified research estimate, not an audited victim census.

The complete referenced records include all malicious commit SHAs and CI runs. Key SHA-256 hashes are:

| File | SHA-256 |
| --- | --- |
| api.js, AsyncAPI/CircuitVerse | `b02a81974810532fff8f76903e09b20431857bfaff00f2473421f4a4fb8162b5` |
| api.js, Open Food Facts variant | `41a69ba3946396d2d1c15f2e43be705f0793e8773dee0f3dda89a541d31c00d9` |
| CircuitVerse fake font | `3ae470cabb9412bf5f0e64e1f71b458e14eb10b19070845597d5b8230b27d552` |
| Malicious AsyncAPI package.json | `8d463b9511a97b3f73f00acdc2b5ea7ffea64546c93c6898fb70e97f4737b391` |

The original decoder also records XOR keys `q4FZkxX{!h,Sr3=@` and `y-p_>d$0B&@^1aQk` and obfuscated identifiers `y7`, `s8`, `rv$mIJCKYxZ`. Use these to correlate preserved files, not as a reason to execute a sample. Blocking one IP cannot contain a loader whose on-chain server changes. No universal fixed product version is supplied; response is execution- and workflow-specific.
