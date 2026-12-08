---
title: Tera Term fixes malicious-server parsing flaws; 4.x will not receive fixes
level: 3
date: '2026-12-07'
tags:
- Tera Term
- TTSSH2
- TTProxy
- terminal
summary: Tera Term 5.7.2 fixes terminal, SSH/SCP, B-Plus and proxy parsing flaws. Connecting to a malicious host or proxy can crash the client or, for some bugs, execute code depending on the environment. Use TTSSH2 3.7.2 and TTProxy 1.0.0.28; no 4.x fix is planned. The sources do not report active exploitation.
splash: Tera Term clients through 5.7.1 connecting to malicious hosts/proxies; some paths require SCP or B-Plus reception or proxy use.
wipe: Upgrade to Tera Term 5.7.2 with TTSSH2 3.7.2 and TTProxy 1.0.0.28; migrate 4.x deployments to the fixed 5.x release.
inTheWild: unknown
inTheWildNote: Developer and JVN publish vulnerabilities and fixes, without reporting active attacks.
cves:
- id: CVE-2026-137692
  name: SCP receive integer underflow
  description: A zero-length server data packet during SCP reception can underflow the copy length and overflow a stack buffer; crashes or code execution depend on the environment.
- id: CVE-2026-137693
  name: Terminal tab-stop out-of-bounds write
  description: Host control sequences setting more than 256 tab stops can write beyond a fixed array; crashes or code execution depend on the environment.
- id: CVE-2026-137694
  name: SOCKS5 proxy off-by-one write
  description: A SOCKS5 CONNECT reply containing a 255-character domain can cause a receive-buffer off-by-one write and abnormal behaviour or a crash.
- id: CVE-2026-137695
  name: SSH2 packet-length integer overflow
  description: Improper validation of packet and padding lengths can corrupt internal information or crash the client when it connects to a malicious server.
- id: CVE-2026-137696
  name: SSH2 packet-length integer underflow
  description: A received-packet data-length calculation can underflow, causing internal-information corruption or a client crash.
- id: CVE-2026-137697
  name: SSH mpint and EC-point out-of-bounds read
  description: Unvalidated lengths in server-supplied mpint or EC-point data can cause out-of-bounds reads; JVN lists information disclosure or a crash.
- id: CVE-2026-137698
  name: B-Plus receive signedness error
  description: An abnormally short B-Plus packet can produce an invalid unsigned length, writing process memory to the received file or crashing the client.
- id: CVE-2026-137699
  name: HTTP proxy unchecked return value
  description: An HTTP proxy response whose first line has no space can pass NULL to atoi() and crash the client.
fixed:
- product: Tera Term 5.x
  branch: '5'
  version: 5.7.2
  status: Fixed release
- product: TTSSH2
  branch: '3'
  version: 3.7.2
  status: Fixed plugin release
- product: TTProxy
  version: 1.0.0.28
  status: Fixed plugin release; vendor uses a four-part version
- product: Tera Term 4.x
  version: none
  status: No fix planned; migrate to fixed Tera Term 5.x
timeline:
- date: Dec 7, 2026
  title: Developer publishes the advisory
  body: The advisory describes seven parser/function groups across Tera Term, TTSSH2 and TTProxy, lists fixed versions and says no 4.x fix is planned.
- date: Dec 7, 2026 · 16:59 UTC
  title: Tera Term 5.7.2 release is published
  body: The official GitHub release supplies updated installer and portable packages, with TTSSH2 3.7.2 and fixes for the advisory’s parsing paths.
- date: Dec 8, 2026
  title: JVN publishes eight CVE identifiers
  body: JVN#95360045 assigns CVE-2026-137692 through CVE-2026-137699, splitting the SSH2 packet-length issue into two CVEs. The developer adds the JVN link; the original disclosure date remains December 7.
checklist:
- title: Update every installed and portable client and plugin
  hint: Get Tera Term 5.7.2 from the official TeraTermProject release linked below. Inventory installer, portable and separately copied plugin deployments; confirm Tera Term 5.7.2, TTSSH2 3.7.2 and TTProxy 1.0.0.28 in the deployed files/version information, then restart clients. Updating one executable does not establish that every old portable copy or plugin was replaced.
- title: Move 4.x deployments to the fixed 5.x release
  hint: The developer explicitly plans no Tera Term 4.x fix. Replace that deployment with the fixed 5.x package rather than waiting for a 4.x patch or assuming its age excludes it. The vendor dates terminal/B-Plus paths to Pro 2.3 or earlier, SCP to TTSSH2 2.45, SSH packet/mpint paths to TTSSH2 1.00 alpha1, and proxy paths to at least TTProxy 1.0.0.16; the exact ranges differ by path.
- title: Avoid untrusted endpoints until patched
  hint: Use known hosts and trusted proxy configuration while deploying the update. A malicious connected host can supply terminal control sequences or crafted SSH data; SCP/B-Plus flaws require file reception, and SOCKS5/HTTP issues require those proxy paths. Disabling only a file-transfer mode does not cover terminal-control or SSH packet parsing. The advisory gives no complete configuration-only workaround.
- title: Investigate suspicious sessions without treating crashes as proof
  hint: If a client behaved unexpectedly after an untrusted connection or transfer, preserve the endpoint/server/proxy identity, session time, client/plugin versions and any received-file or crash evidence for your response team. Code execution is environment-dependent and not claimed for every CVE. No campaign IoCs or confirmed victim count are published; a crash or vulnerable version alone does not prove compromise.
sources:
- name: TeraTerm Project original December 7 advisory
  url: https://teratermproject.github.io/SA/SA_2026-12-07_en.html
  primary: true
  says: First-party seven-group descriptions, affected component ranges, three fixed versions and no planned 4.x fix; history dates initial publication December 7 and JVN-link addition December 8.
- name: JVN#95360045 coordinated vulnerability notice
  url: https://jvn.jp/en/jp/JVN95360045/
  primary: true
  says: December 8 notice lists eight CVEs and per-CVE effects. Its bundled TTProxy version text is inconsistent with the developer’s component numbering; use the original advisory’s TTProxy range and fixed version.
- name: Official Tera Term 5.7.2 GitHub release
  url: https://github.com/TeraTermProject/teraterm/releases/tag/v5.7.2
  primary: true
  says: Release notes and assets confirm the fixed bundle and parsing changes; the public GitHub release API dates publication to December 7 at16:59 UTC.
---

TeraTerm Project disclosed a batch of client-side parsing vulnerabilities on **December 7**, fixed in **Tera Term 5.7.2, TTSSH2 3.7.2 and TTProxy 1.0.0.28**. JVN published eight CVE identifiers the next day. This is L3 because a widely used terminal client can process attacker-controlled server data, with environment-dependent code execution in the SCP and tab-stop cases. The sources do not report active exploitation, a public exploit or a victim count.

Exposure requires a connection to a malicious host or proxy; some paths additionally require SCP or B-Plus file reception. These are client-side flaws, not proof that any SSH server is itself vulnerable. Other paths can corrupt internal data, disclose process memory or crash the client. The developer groups the SSH2 packet-length problems together, while JVN lists separate overflow and underflow CVEs; seven advisory groups therefore correspond to eight identifiers, not eight confirmed code-execution bugs.

The developer’s proxy range ends at **TTProxy 1.0.0.27**, fixed in **1.0.0.28**. JVN’s bundled-component text includes an inconsistent TTProxy number; the fixed plugin version here follows the original developer advisory. The developer plans **no 4.x fix** and directs users to the latest 5.x release. The bundle and independently deployed plugins have different version schemes; verify all three deployed component versions.

Update installer and portable copies and verify deployed plugin versions. Avoid untrusted endpoints while doing so; disabling just one transfer path does not address all parsing paths. Preserve suspicious session and crash evidence for investigation, without treating a crash alone as proof of compromise.
