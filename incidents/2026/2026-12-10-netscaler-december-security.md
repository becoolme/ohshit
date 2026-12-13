---
title: Citrix fixes 14 December NetScaler flaws across appliances, SVM and Console
level: 3
date: '2026-12-10'
tags:
- Citrix
- NetScaler
- VPN
- authentication
summary: Two Citrix bulletins fix 14 NetScaler flaws, six rated critical. SVM login bypass and possible Gateway/AAA, LB/CS or Console code execution have distinct prerequisites; a core packet-processing flaw affects default ADC/Gateway deployments. Apply each product’s fixed build. Exploitation is not established.
splash: Customer-managed NetScaler ADC, Gateway, SVM and Console/Agent; SPA Hybrid NetScaler instances also need appliance updates.
wipe: Patch ADC/Gateway and SVM to the applicable December builds; upgrade Console separately to 14.1-74.36 or later and verify every node.
inTheWild: unknown
inTheWildNote: CERT-EU reported no public exploitation on December 10; no attacks verified here.
cves:
- id: CVE-2026-141110
  score: 9.4
  name: SVM authentication bypass
  description: Unauthenticated access to restricted SVM resources requires SVM management-IP access; the vendor CVSS4 vector specifies adjacent-network access.
- id: CVE-2026-141111
  score: 9.3
  name: Gateway and AAA memory overflows
  description: Potential RCE/DoS requires a Gateway (SSL VPN, ICA Proxy, CVPN or RDP Proxy) or AAA virtual server.
- id: CVE-2026-141112
  score: 9.3
  name: LB/CS and related traffic overflows
  description: Potential RCE/DoS requires LB/CS, authoritative ADNS services, or LSN with SIP/RTSP ALG.
- id: CVE-2026-141113
  score: 9.3
  name: Feature-specific datapath memory safety
  description: Potential RCE, disclosure or DoS with LSN, stateful NAT64, IPIP/GRE/VXLAN/Geneve tunnels, DHCP client (off by default), LLDP, SASP/WLM, HA, or an IPv6-source netprofile in a non-default traffic domain of a cluster.
- id: CVE-2026-141114
  score: 7.7
  name: Dynamic-routing memory safety
  description: 'DoS requires configured dynamic-routing neighbours: OSPFv3, IS-IS with clear-text authentication or RIP with MD5 authentication.'
- id: CVE-2026-141115
  score: 8.7
  name: TLS/DTLS processing overflows
  description: DoS affects configured SSL/DTLS processing; the vendor also lists SSL interception, encryption-key expressions and ICA request policies.
- id: CVE-2026-141116
  score: 8.7
  name: GSLB memory corruption
  description: Requires Global Server Load Balancing with a GSLB site configured.
- id: CVE-2026-141117
  score: 8.7
  name: HTTP traffic memory corruption and smuggling
  description: Request desynchronization and DoS affect relevant HTTP/SSL/TCP/HTTP_QUIC LB, CS or VPN virtual servers; inspect the full vendor service-type list.
- id: CVE-2026-141118
  score: 8.7
  name: Advanced-policy and WASM memory corruption
  description: DoS requires an expression-based advanced policy or WASM module bound globally or to a virtual server carrying traffic.
- id: CVE-2026-141119
  score: 8.3
  name: Application Firewall/API inspection corruption
  description: DoS requires a bound AppFW/API-Security profile with affected XML, multipart, content-type inference, body-signature, sessionless URL closure, gRPC or OpenAPI protections.
- id: CVE-2026-141120
  score: 8.8
  name: Core packet-processing out-of-bounds read
  description: IPv6/ICMP/L3 processing can disclose information or cause DoS in default ADC/Gateway deployments; no extra feature is needed, and both management and data paths are affected.
- id: CVE-2026-141121
  score: 8.7
  name: Appliance management privilege escalation
  description: A low-privileged attacker needs access to an NSIP/CLIP/SNIP management interface.
- id: CVE-2026-141122
  score: 9.4
  name: Console/Agent memory overflows
  description: Potential RCE or DoS requires access to the NetScaler Console IP; the vendor vector requires no privileges and adjacent-network access.
- id: CVE-2026-141123
  score: 9.4
  name: Console/Agent root privilege escalation
  description: A low-privileged user with access to the Console IP can exploit injection flaws to escalate to root.
fixed:
- product: NetScaler ADC / Gateway 14.1
  version: 14.1-73.64
- product: NetScaler ADC / Gateway 13.1
  version: 13.1-64.43
- product: NetScaler ADC 14.1-FIPS
  version: 14.1-73.64 FIPS
- product: NetScaler ADC 13.1-FIPS / 13.1-NDcPP
  version: 13.1-37.296
- product: NetScaler SVM 14.1
  version: 14.1-73.64
- product: NetScaler SVM 13.1
  version: 13.1-64.43
- product: NetScaler Console 14.1
  version: 14.1-74.36
timeline:
- date: Dec 10, 2026
  title: Citrix publishes two December NetScaler bulletins
  body: CTX697390 covers 12 ADC/Gateway/SVM CVEs; CTX697402 adds two Console/Agent CVEs. Both change logs give this initial-publication date.
- date: Dec 10, 2026
  title: CERT-EU recommends urgent appliance upgrades
  body: Its advisory covers CTX697390’s 12 flaws, including four critical ones, and reports no public exploitation or attempts at that time. It recommends prioritizing internet-facing appliances and keeping management interfaces off the internet.
checklist:
- title: Inventory every appliance, SVM and Console component
  hint: Record model, running build, release train, FIPS/NDcPP status, all HA/cluster members, SVM management and Console/Agent deployments. Use the seven product-specific rows in the fixed-build table. An ADC/Gateway upgrade does not demonstrate that SVM or Console was patched. CTX697402 discusses Agents but supplies only the Console fixed build; obtain applicable Agent update instructions through Citrix support rather than inventing a separate version.
- title: Apply the correct fixed build and verify the running installation
  hint: 'Use the official product upgrade procedure and your maintenance/rollback plan. ADC/Gateway: 14.1-73.64 or 13.1-64.43; ADC 14.1-FIPS: 14.1-73.64 FIPS; ADC 13.1-FIPS/NDcPP: 13.1-37.296. SVM: 14.1-73.64 or 13.1-64.43. Console: 14.1-74.36. Later builds on the corresponding listed trains are acceptable. Verify each affected node/component after restart and test Gateway/AAA access, load-balanced traffic and Console management. Do not install an ordinary image on a FIPS/NDcPP deployment.'
- title: Check feature prerequisites without excluding default deployments
  hint: Inspect ns.conf for add vpn vserver, add authentication vserver, LB/CS, ADNS, LSN/SIP/RTSP ALG, tunnels/NAT64, DHCP/LLDP, SASP/WLM, HA, cluster IPv6 netprofiles, SSL/DTLS, GSLB, advanced expressions/WASM and AppFW/API profiles. Use the per-CVE configuration examples in CTX697390; dynamic-routing checks also use /nsconfig/ZebOS.conf. CVE-2026-141120 needs no extra configuration, so missing optional features does not clear an appliance.
- title: Restrict management access and retain evidence of anomalies
  hint: Limit SVM management IP, NSIP/CLIP/SNIP management access and Console IP reachability to trusted administration networks; CERT-EU says not to expose management interfaces on the internet. This limits some paths but does not fix traffic-plane flaws. Keep crash, reboot and access records and escalate unexplained activity through Citrix support. The cited bulletins publish no campaign IoCs or confirmed victims; an anomalous crash alone is not proof of exploitation.
sources:
- name: Citrix December appliance/SVM bulletin CTX697390
  url: https://support.citrix.com/external/article/CTX697390/
  primary: true
  says: Full 12-CVE vendor matrix, CVSS4 scores, feature checks, six affected/fixed product lines including distinct FIPS and SVM builds, customer-managed and SPA Hybrid scope. Initial publication December10.
- name: Citrix December Console bulletin CTX697402
  url: https://support.citrix.com/external/article/CTX697402/
  primary: true
  says: Two Console/Agent CVEs, adjacent-network/privilege requirements and Console14.1-74.36 fix. No separate Agent numeric version supplied. Initial publication December10.
- name: CERT-EU December NetScaler advisory 2026-027
  url: https://cert.europa.eu/publications/security-advisories/2026-027/
  says: Covers only the12-CVE appliance/SVM bulletin; four critical there, no public attacks reported on December10, urgent updates and management-interface isolation. Vendor originals determine the per-CVE prerequisites.
---

Citrix’s December 10 release spans **14 CVEs in two bulletins**: 12 in ADC/Gateway/SVM and two in Console/Agent. Six have critical CVSS4 scores. This is a new release batch, separate from the [November NetScaler fixes](/incidents/netscaler-november-security/), and is rated L3 for mainstream internet-facing infrastructure and management-plane exposure. The sources do not establish active exploitation or a victim count.

Most flaws depend on configured features or management reachability, as listed per CVE. Gateway/AAA and LB/CS memory flaws may permit remote code execution; Console’s two issues distinguish unauthenticated memory corruption from low-privileged root escalation. **CVE-2026-141120 affects default ADC/Gateway packet-processing paths without an optional feature**, but the vendor describes information disclosure and denial of service, not code execution for that CVE. Do not transfer another row’s prerequisites or consequences to it.

The bulletins cover customer-managed deployments, including NetScaler instances in Secure Private Access Hybrid. Citrix says it upgrades the cloud services and Adaptive Authentication it manages; that does not patch customer appliances. SVM and Console need their own applicable builds. Console Agent is named in the vulnerability descriptions, but the notice does not supply an independent Agent version threshold. Confirm that part of the rollout with support. The vendor bulletins prescribe upgrades, rather than a complete workaround.
