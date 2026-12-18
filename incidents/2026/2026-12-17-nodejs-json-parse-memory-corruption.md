---
title: Node.js 26.15.1 fixes critical memory corruption in JSON.parse
level: 3
date: '2026-12-17'
tags: [Node.js, V8, JSON]
ecosystems: [node]
summary: Node.js 26.15.1 fixes CVE-2026-143945, a critical bug in V8’s JSON parser. Applications that parse untrusted JSON can crash, and the project reproduced code execution in testing. Upgrade Node.js 26 and redeploy or restart every affected process.
splash: Node.js 26 before 26.15.1 and Node.js 27 alpha through 27.0.0-alpha.0.3.0. Prioritize services that parse untrusted JSON.
wipe: Upgrade to Node.js 26.15.1 or a later patched release. For Node.js 27 alpha use 27.0.0-alpha.0.4.0 or later. Rebuild images and restart affected services.
inTheWild: unknown
inTheWildNote: Node.js reproduced code execution in testing. No attacks confirmed by the sources checked.
cves:
  - id: CVE-2026-143945
    score: 9.8
    name: V8 JSON parser use-after-free
    description: Parsing malformed JSON can corrupt process memory, leading to a crash or, under some conditions, code execution.
fixed:
  - product: Node.js 26
    branch: '26'
    version: 26.15.1
    status: Patched LTS release
  - product: Node.js 27 alpha
    version: 27.0.0-alpha.0.4.0
    status: Patched prerelease
timeline:
  - date: Dec 17, 2026
    title: Node.js ships 26.15.1 with the V8 fix
    body: The regular release includes a backport from V8.
  - date: Dec 17, 2026, 18:44 UTC
    title: OpenJS publishes CVE-2026-143945
    body: The Node.js project issued a separate security notice following the release. The CVE record rates the issue 9.8.
checklist:
  - title: Inventory the runtime in production and build images
    hint: Run node --version inside each deployed service and container. Check workers and image bases as well as your shell. Prioritize workloads that accept untrusted JSON through application code or a framework parser.
  - title: Upgrade, rebuild and restart affected processes
    hint: Use 26.15.1 or a later patched release for Node.js 26. If you use Node.js 27 alpha, use 27.0.0-alpha.0.4.0 or later. Refresh base images and version pins, rebuild images, roll out replacements, and verify node --version after every process has restarted.
  - title: Check availability and review abnormal crashes
    hint: Check service health after rollout. Review application, proxy and process-supervisor logs for unexpected exits associated with JSON-handling endpoints during the exposure period. A crash alone does not establish code execution or compromise. Treat suspicious findings through your incident response process.
sources:
  - name: Node.js project security notice
    url: https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability
    says: Confirms affected branches, both fixed versions, reproduced code execution, deployment caveats and upgrade guidance.
    primary: true
  - name: Node.js 26.15.1 release notes
    url: https://nodejs.org/en/blog/release/v26.15.1
    says: Records the December 17 LTS release that includes the V8 backport.
    primary: true
  - name: OpenJS CVE record
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/143xxx/CVE-2026-143945.json
    says: Publishes the CVE, the Node.js 26 affected range and its CVSS 3.0 score of 9.8.
    primary: true
  - name: Red Hat product security assessment
    url: https://access.redhat.com/security/cve/cve-2026-143945
    says: Scores the flaw 8.1 using CVSS 3.1 and recommends restricting access to trusted clients while applying the fix.
    primary: true
---

The Node.js project confirmed a use-after-free in the version of V8’s JSON parser bundled with Node.js 26. A service is remotely exposed when an attacker can submit JSON that the affected process parses. This includes services that use their framework’s JSON body parser. Catching a syntax error does not prevent memory corruption. The project reproduced remote code execution in a test application. The result depended on the build and deployment, while the crash risk extends beyond the setup tested. The vendor calls upgrading the only fix. Do not rely on exception handling or the presence of a reverse proxy. If you cannot upgrade immediately, Red Hat recommends limiting access to affected services to trusted clients.

Node.js 26.15.1 includes the fix from V8. The Node.js notice also lists `27.0.0-alpha.0.4.0` as the fixed Node.js 27 prerelease, in addition to the 26.x range in the CVE record. Node.js 24 and 22 are unaffected by this issue.

OpenJS scores the flaw 9.8 (CVSS 3.0). Red Hat rates it Important and scores it 8.1 (CVSS 3.1), citing the higher complexity of achieving code execution. Both assessments support prioritizing exposed applications.
