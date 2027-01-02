---
title: UMA CI secrets left fork builds and three Docker images replaced latest; bot keys need rotation
level: 3
date: '2027-01-01'
updated: '2027-01-02'
tags: [UMA, CircleCI, Docker, supply chain, credentials]
ecosystems: [docker]
summary: SafeDep reports UMA fork builds exposed CI secrets and three images replaced umaprotocol/protocol:latest. Two saved images send container secrets outside; the third was not recovered. Tags were unavailable by January 2 at 05:05 UTC, but cached images remain risky. Authorization, downstream execution and losses are unconfirmed.
splash: UMA bot operators who ran the replaced latest or audit-probe images; maintainers whose CircleCI secrets reached fork builds.
wipe: Stop affected containers, replace exposed wallet/cloud/API credentials, and restart only from a verified image pinned by digest.
inTheWild: disputed
inTheWildNote: Image behavior observed; authorization and downstream execution remain unconfirmed.
cves: []
fixed: []
timeline:
  - date: Jan 1, 19:24 UTC
    title: Outside account opens a CircleCI probe pull request
    body: PR 5002 is followed by builds exposing project variables and the Docker Hub login from the dockerhub-publish context. The PR closes at 19:36 without merging; a merge was not needed for these fork jobs to run.
  - date: Jan 1, 20:09 UTC
    title: First replaced image appears on Docker Hub
    body: SafeDep records umaproject pushing the first image as latest and audit-probe-33bbbc. The saved image adds a startup probe that sends container environment and Google Cloud credentials outside the container.
  - date: Jan 1, 20:54 UTC
    title: SafeDep publishes the first public warning
    body: GitHub issue 5003 warns users not to pull latest and to replace keys if they ran it. SafeDep asks UMA to restore the image and change the Docker Hub login, or confirm an authorized exercise.
  - date: Jan 1, 21:21 UTC
    title: Second image replaces latest
    body: The second saved probe adds multiple HTTP ports and UDP delivery. Later CI attempts to acquire npm publishing tokens and push through a read-only GitHub deploy key are refused; no resulting npm release or GitHub write is established.
  - date: Jan 2, 01:23 UTC
    title: Third image replaces latest
    body: SafeDep observes audit-probe-v3-f1d90b but cannot recover its layers before removal. Treat that image as affected without claiming its contents match the first two.
  - date: Jan 2, 05:05 UTC
    title: Researcher finds the tags and digests unavailable
    body: latest, all three audit-probe tags and their digests return 404. SafeDep now dates its fuller report to 05:17 UTC, correcting the earlier 05:10 timestamp. Removal does not establish who removed them, completed credential rotation or safety of cached copies.
  - date: Jan 2, 06:07 UTC
    title: Researcher quantifies all-tag pulls and adds cached-layer indicators
    body: Docker Hub's repository counter rises by 116, from 2,917,239 at 01:19 UTC to 2,917,355 at 05:05 UTC. It combines all tags and cannot identify affected-image pulls, unique operators or executions; earlier pulls are unknown. Expanded evidence adds two layer digests and clarifies requested api_keys context access versus observed builds.
checklist:
  - title: Inventory and stop affected containers
    hint: Check local image digests with docker images --digests umaprotocol/protocol and inspect the image ID used by running containers. Compare all three digests below. Review pulls from January 1 at 20:09 UTC through the observed January 2 removal, and any later starts from cached copies. Stop matching containers and preserve logs/image metadata before removing copies. Merely pulling without running is not proof that secrets left the host.
  - title: Replace every credential the affected container could read
    hint: From a clean environment, replace wallet private keys or mnemonics by moving assets to independently verified new accounts; verify destinations and retain recovery access until migration confirms. Revoke and reissue RPC/API/cloud credentials at their issuers and update authorized consumers. Replace the Google Cloud service-account key or affected workload identity, review existing token access and Cloud Storage access logs, especially bot-configs. Deleting a tag or restarting the same image does not invalidate copied secrets.
  - title: Hunt the complete indicator set and preserve scope evidence
    hint: "Block 45.77.18.181 on all ports, including observed TCP 80/443/8123/8124/8443 and UDP 53. Review scripts/.probe.js, /protocol/scripts/.probe.js, changed scripts/runCommand.sh, the three image digests, three file hashes and two layer digests below; search registry mirrors and local caches too. The research also lists 45.77.68.105:9444 for separate bob-collective PR probes, not proven UMA exfiltration. Its expanded Indicators table has 25 rows, grouping many individual values; use that full list for collector paths, User-Agent, accounts, SSH-key fingerprint, commits and builds. helper.mainnet.near.org is a claimed target host, not a collector or independently confirmed takeover; do not block it as C2. A match alone does not prove unauthorized compromise, user execution or loss."
  - title: Resume only with a verified clean image
    hint: Verify provenance and contents through known UMA channels before starting a replacement, pin its digest and give the bot only necessary secrets. Older pinned digests and scripts-1.0.0 were not observed replaced in this investigation; that observation is not a blanket audit of every historic image. No clean replacement digest or completed UMA remediation is established in the cited sources. Never run the suspect image to test whether it leaks secrets.
  - title: Close the CI exposure and rotate publishing access
    hint: UMA maintainers should revoke Docker Hub tokens, replace the umaproject login and enable two-factor sign-in; replace INFURA_API_KEY, CRYPTO_COMPARE_API_KEY, COVERALLS_REPO_TOKEN and all secrets in dockerhub-publish. Inventory and precautionarily rotate api_keys secrets too, while noting its context was requested but SafeDep found no cont_api build. Disable CircleCI's Pass secrets to builds from forked pull requests setting and restrict contexts to protected branches/security groups or expressions. Replace testcheckoutkey as recommended, while retaining that observed GitHub writes were refused and its private key was not shown exfiltrated in the later probe.
  - title: Track authorization, execution and final recovery separately
    hint: Follow UMA issue 5003 and SafeDep's original report for a vendor response, verified replacement, completed credential rotation and evidence of affected bot execution. Preserve job IDs, image digests, timestamps and provider audit logs without posting secrets. The probe's authorized-exercise comment is not vendor approval; no confirmed wallet theft, final victim count, reimbursement or successful npm takeover is established.
sources:
  - name: SafeDep original UMA CI and Docker investigation
    url: https://safedep.io/blog/uma-protocol-docker-image-compromise
    primary: true
    says: January 2 report and 06:07 UTC update, first public warning January 1; observed CI secret transfer, three replaced images, two recovered probes, refused npm/GitHub writes, removal and expanded indicators. All-tag pulls rose by 116, not a victim/execution count; requested api_keys context has no observed build. Publication time corrected to 05:17 UTC.
  - name: SafeDep first public warning in UMA's issue tracker
    url: https://github.com/UMAprotocol/protocol/issues/5003
    primary: true
    says: Created January 1 at 20:54:30 UTC; identifies replaced latest, collector and credential action, and explicitly asks whether this was authorized. Same researcher origin as the report; no UMA reply at this check.
---

SafeDep reports an actual **CI secret exposure and replacement of UMA's published Docker image**, rather than a vulnerability requiring a pull request to be merged. UMA's fork jobs received project secrets and publishing-context credentials. The Docker Hub account `umaproject` then pushed three images over `umaprotocol/protocol:latest`, used for liquidator, disputer and monitor bots. The first public warning was the researcher's **January 1 issue**, before the January 2 article.

The first two saved images start `scripts/.probe.js` in the background while the normal bot command continues. The probes send environment variables, the file named by `GOOGLE_APPLICATION_CREDENTIALS`, and available Google Cloud metadata/token information to an outside server. They also list objects in `bot-configs`. This establishes dangerous image behavior, **not that any particular operator ran it or that wallet funds were stolen**. The third image's contents were not recovered. Authorization is also unresolved: the code calls itself an exercise, but SafeDep found no target statement confirming approval. L3 reflects a published supply-chain exposure with directly observed artifacts and actionable operator risk, without upgrading uncertain downstream execution to confirmed theft.

The three image digests are:

```text
sha256:7818f0196ebe19dee9e2273b3e141a84d674133a79d6024d969474a1746afcd8
sha256:02436c758d60a811140787c645c89913c08b8585b45c3763bcb618c1eebce7e5
sha256:129d6a309a76487c89ce9814c71cc2cdf6f2c9fd366f1673fd16e90483e5286e
```

The published SHA-256 file indicators are respectively probe v1, probe v2 and the changed startup script:

```text
67277d0f9b6fb116d693a6d2ce42e4f7e39411bc4ac4890a8b455438e638d6a9
260ef91bcd0710f17d5b3473a79bda1c7b726f5657d21298802abf69d5b42a32
96cd77f8280b12c014d9557afc6aa8dee72d64531d1dc75b082b2633a939d1d6
```

SafeDep's expanded evidence also supplies the layer digests for the first two images, respectively 1,927 and 3,411 bytes. Search mirrors and caches even after tags disappear:

```text
sha256:7da58b7af86b3a91fe946e9f3f367de569944ab3aac3acd6bb487e511f261b60
sha256:4f046bc83d5aab311ba20a4bede6ea0a0cbd7b1417a7cf85355d887a0a1fae48
```

The tags are `audit-probe-33bbbc`, `audit-probe-v2-9c247d` and `audit-probe-v3-f1d90b`. Their observed disappearance by January 2 at 05:05 UTC does not clean already downloaded images or revoke copied credentials. The report does not identify who removed them, a safe new image or completed vendor recovery.

The **January 2 06:07 UTC update** reports a counter increase of **116 pulls across all repository tags**, between 01:19 and 05:05 UTC. This is neither 116 pulls of the affected images nor 116 users, victims, executions or confirmed losses. Docker Hub does not identify which tag each pull fetched or who pulled it, and the researcher lacks an earlier counter baseline. Authorization and actual operator execution remain unresolved. The report also corrects its own publication time from the earlier **05:10 to 05:17 UTC**; first public disclosure remains the January 1 issue.

Expanded CI evidence separates the observed `dockerhub-publish` jobs from the **requested `api_keys` context, for which no `cont_api` build was found**. Its contents remain unknown; precautionary rotation is not a claim of proven access to every context. Other repositories name three AWS accounts, a Google Cloud project and `helper.mainnet.near.org`, but ownership, approval and successful access are not established. In particular, a proof page's assertion of control is not independent confirmation of a NEAR breach.

Keep the unsuccessful paths separate. The report records **198 refused npm token exchanges**, no release in the named UMA/Across npm scopes after the January 1 19:24 UTC baseline, and refused GitHub pushes through the read-only deploy key. GitHub PRs 5002, 5004 and 5005 closed without merging; these observations do not establish a CircleCI platform breach, an npm package compromise, an Across protocol breach or a change to UMA's on-chain contracts. The same account's other-project probes are leads, not proof that those projects executed the jobs. No CVE or fixed software version is supplied.
