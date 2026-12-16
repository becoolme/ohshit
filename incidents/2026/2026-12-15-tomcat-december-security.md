---
title: Apache Tomcat discloses 17 December vulnerabilities across its three supported branches
level: 3
date: '2026-12-15'
tags: [Apache Tomcat, Java, security update]
ecosystems: [java]
summary: Apache disclosed 17 Tomcat flaws on December 15, including cluster-message authentication, request isolation and resource exhaustion issues. Tomcat 9.0.125, 10.1.63 and 11.0.30 fix the batch and the critical TLS-PSK peer-validation flaw disclosed in November.
splash: Tomcat 9.0, 10.1 and 11.0. Exposure varies by version and use of clustering, AJP, HTTP/2, WebDAV or other affected features.
wipe: Upgrade to 9.0.125, 10.1.63 or 11.0.30 or later on your supported branch, restart all instances and verify the running builds.
inTheWild: unknown
inTheWildNote: The Apache notices and current CISA KEV do not establish active exploitation.
cves:
  - id: CVE-2026-140028
    name: Cluster message authentication
    description: Clusters configured for TLS and multicast membership could process unauthenticated channel messages.
  - id: CVE-2026-138046
    name: WebDAV authorization constraints
    description: Certain WebDAV write methods could bypass exact-path and file-extension access rules.
  - id: CVE-2026-137918
    name: HTTP/2 stream retention
    description: Tomcat could retain memory after an HTTP/2 stream was reset while waiting to be processed.
  - id: CVE-2026-137599
    name: Asynchronous dispatch CPU exhaustion
    description: Path normalization during asynchronous dispatch could consume excessive CPU and deny service.
  - id: CVE-2026-137115
    name: Asynchronous dispatch connection leak
    description: Incorrect request URL handling during asynchronous dispatch could leave resources allocated.
  - id: CVE-2026-136989
    name: HTTP/2 request and response mix-up
    description: Closing a stream during asynchronous processing could cause request or response data to be associated with the wrong stream.
  - id: CVE-2026-136824
    name: WebSocket compression state
    description: Compression state could lose synchronization when an application had no handler for a received compressed message.
  - id: CVE-2026-136767
    name: HTTP request parsing inconsistency
    description: Different interpretations of request boundaries could allow request smuggling.
  - id: CVE-2026-136450
    name: WebDAV protected resource handling
    description: Incomplete WebDAV checks could expose files or directories through copy or move operations.
  - id: CVE-2026-135902
    name: Request filter valve authentication
    description: Authentication could be bypassed on a request filter valve configured with invalidAuthenticationWhenDeny.
  - id: CVE-2026-135329
    name: AJP request parsing inconsistency
    description: Different interpretations of request boundaries in the AJP connector could allow request smuggling.
  - id: CVE-2026-135281
    name: AJP response isolation
    description: Some nonblocking writes could leak response data into a later request on the same connection.
  - id: CVE-2026-135103
    name: Cleartext HTTP/2 resource exhaustion
    description: Missing connection timeouts in h2c processing could deny service.
  - id: CVE-2026-133868
    name: HTTP/2 processor leak
    description: An HTTP/2 stream error during asynchronous processing could retain processors and deny service.
  - id: CVE-2026-132614
    name: HTTP/2 sendfile connection exhaustion
    description: An HTTP/2 sendfile write timeout could leave a connection open and exhaust connection capacity.
  - id: CVE-2026-118580
    name: LockOutRealm authentication throttling
    description: Inconsistent handling of account identifiers could bypass the realm's lockout protection.
  - id: CVE-2026-94232
    name: Strict SNI validation
    description: The incomplete fix for CVE-2026-65637 could allow name validation to be bypassed when strict SNI is configured.
  - id: CVE-2026-133325
    name: TLS 1.3 PSK cluster peer validation
    description: Disclosed in November, this flaw could allow an unauthenticated peer to join a cluster using TLS 1.3 with pre-shared keys.
fixed:
  - { product: Apache Tomcat 9.0, branch: "9.0", version: 9.0.125 }
  - { product: Apache Tomcat 10.1, branch: "10.1", version: 10.1.63 }
  - { product: Apache Tomcat 11.0, branch: "11.0", version: 11.0.30 }
checker:
  runtime: Apache Tomcat
  command: "$CATALINA_HOME/bin/version.sh"
  examples: ["9.0.124", "9.0.125", "10.1.62", "10.1.63", "11.0.29", "11.0.30"]
timeline:
  - date: Nov 19, 2026
    title: Apache discloses the TLS 1.3 PSK peer-validation flaw
    body: Apache recommends using TLS 1.2 for affected clusters until the corrected release is available.
  - date: Dec 8, 2026
    title: Tomcat 9.0.125 and 11.0.30 become available
  - date: Dec 9, 2026
    title: Tomcat 10.1.63 becomes available
  - date: Dec 15, 2026
    title: Apache discloses the 17 remaining vulnerabilities in the release batch
  - date: Dec 16, 2026
    title: JPCERT/CC and IPA publish the coordinated advisory index
    body: JVNVU#92029921 links the 17 notices and their fixed releases.
checklist:
  - title: Update every Tomcat instance and verify the live version
    hint: Inventory standalone servers, containers and applications that bundle Tomcat. Upgrade to at least 9.0.125, 10.1.63 or 11.0.30 on the appropriate line. For embedded servers inspect the runtime dependency or image, then rebuild and redeploy it. Restart all affected instances and verify the running version on each node. Migrate unsupported branches to a supported release.
  - title: Limit access to cluster and AJP interfaces
    hint: Review cluster membership and replication settings and the AJP connector in server.xml. Use firewall or network policy to restrict those interfaces to their intended peers. Before upgrading a cluster affected by CVE-2026-133325, Apache recommends switching its TLS-PSK connections to TLS 1.2. Install the updates for the other issues in this batch.
  - title: Review enabled protocols and check for impact
    hint: Compare the running version with the per-CVE ranges in the Apache advisory for its branch. Review enabled HTTP/2, WebDAV, WebSocket and AJP functionality. Check proxy and Tomcat logs and metrics for unusual authentication or WebDAV activity, response mismatches, elevated memory or CPU, and connection-pool exhaustion. Correlate those signals before attributing them to a specific vulnerability.
sources:
  - name: Apache Tomcat 9 security notices
    url: https://tomcat.apache.org/security-9.html
    primary: true
    says: Lists CVEs, affected ranges and the 9.0.125 fixes.
  - name: Apache Tomcat 10 security notices
    url: https://tomcat.apache.org/security-10.html
    primary: true
    says: Lists CVEs, affected ranges and the 10.1.63 fixes.
  - name: Apache Tomcat 11 security notices
    url: https://tomcat.apache.org/security-11.html
    primary: true
    says: Lists CVEs, affected ranges and the 11.0.30 fixes.
  - name: Apache release catalog
    url: https://release-catalog.apache.org/tomcat/index.html
    primary: true
    says: Records release dates separately from vulnerability disclosure dates.
  - name: JPCERT/CC and IPA advisory index JVNVU#92029921
    url: https://jvn.jp/vu/JVNVU92029921/
    primary: true
    says: Links the 17 December 15 notices and all three vendor security pages.
  - name: Apache currently supported Tomcat versions
    url: https://tomcat.apache.org/whichversion.html
    primary: true
    says: Confirms the supported branch list and the current stable version for each.
  - name: CISA Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: The December 15 snapshot had no entry for the CVEs in this batch.
---

Apache’s December 15 disclosures span Tomcat’s cluster communications, connectors, authentication controls and resource handling. The same three releases also fix CVE-2026-133325, which Apache first disclosed on November 19. The 17 December disclosures and that earlier critical vulnerability bring the total to 18 fixes across this batch.

Both cluster findings depend on the deployment. CVE-2026-140028 concerns TLS encryption together with multicast membership. CVE-2026-133325 concerns TLS 1.3 with pre-shared keys and a reachable cluster interface. For both flaws Apache lists versions 9.0.124, 10.1.62, and 11.0.28 through 11.0.29. Several other findings apply to broader ranges. WebDAV findings matter where the servlet is in use, AJP findings require an enabled connector, and HTTP/2 findings depend on the affected protocol or feature being enabled. Use the branch security pages for each CVE's exact range.

### Affected versions by advisory

The ranges below are inclusive and use Apache’s milestone notation.

| CVE | Tomcat 9.0 | Tomcat 10.1 | Tomcat 11.0 |
| --- | --- | --- | --- |
| CVE-2026-140028 | `9.0.124` | `10.1.62` | `11.0.28–11.0.29` |
| CVE-2026-138046 | `9.0.97–9.0.124` | `10.1.32–10.1.62` | `11.0.1–11.0.29` |
| CVE-2026-137918 | `9.0.0.M14–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-137599 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-137115 | `9.0.0.M22–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-136989 | `9.0.92–9.0.124` | `10.1.27–10.1.62` | `11.0.0-M23–11.0.29` |
| CVE-2026-136824 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-136767 | `9.0.89–9.0.124` | `10.1.24–10.1.62` | `11.0.0-M20–11.0.29` |
| CVE-2026-136450 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-135902 | `9.0.0.M1–9.0.124` | `10.1.0-M5–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-135329 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-135281 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-135103 | `9.0.20–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-133868 | `9.0.95–9.0.124` | `10.1.30–10.1.62` | `11.0.0-M26–11.0.29` |
| CVE-2026-133325 | `9.0.124` | `10.1.62` | `11.0.28–11.0.29` |
| CVE-2026-132614 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-118580 | `9.0.0.M1–9.0.124` | `10.1.0-M1–10.1.62` | `11.0.0-M1–11.0.29` |
| CVE-2026-94232 | `9.0.121–9.0.124` | `10.1.58–10.1.62` | `11.0.25–11.0.29` |

The 9.0 and 11.0 patches shipped December 8 and the 10.1 patch December 9. Apache published the 17 new advisories on December 15. The L3 rating reflects a mainstream server and the range of affected features. Apache's published material and the December 15 KEV snapshot do not establish exploitation in the wild.
