---
title: Mint fixes six TLS-validation and HTTP client denial-of-service flaws
level: 3
date: '2026-12-12'
tags:
- Mint
- Elixir
- TLS
- HTTP/2
ecosystems:
- elixir
summary: 'Mint 1.12.0 fixes six flaws: a hostname-check bypass with a custom leaf-certificate trust store, plus HTTP/1 and HTTP/2 CPU, memory and blocking attacks by malicious servers. Default OS trust is unaffected by the TLS flaw. Public demonstrations are available; actual exploitation is not established.'
splash: Mint clients and wrappers such as Finch, Req or Tesla; TLS impersonation needs a custom leaf trust store, while DoS depends on protocol.
wipe: Upgrade Mint to 1.12.0 in every deployed dependency graph, rebuild and restart clients; audit custom TLS trust and HTTP pool options.
inTheWild: unknown
inTheWildNote: Maintainer advisories include demonstrations, but do not report real-world exploitation.
cves:
- id: CVE-2026-144982
  score: 9.1
  name: TLS hostname validation bypass
  description: A custom trust store containing a leaf certificate without its issuer can accept that certificate for other hostnames; the default OS trust store is unaffected.
- id: CVE-2026-143856
  score: 6.3
  name: HTTP/2 PING acknowledgement hang
  description: A malicious server that stops reading can block PING acknowledgements beyond receive timeouts unless send_timeout is configured.
- id: CVE-2026-142018
  score: 6.3
  name: HTTP/2 content-length CPU exhaustion
  description: Mint >=1.11.0 and <1.12.0 can spend quadratic CPU formatting a mismatched, oversized content-length; server push can repeat it.
- id: CVE-2026-144881
  score: 6.3
  name: HTTP/1 repeated-header CPU exhaustion
  description: Repeated connection or transfer-encoding lines cause quadratic work, repeated through informational responses.
- id: CVE-2026-140329
  score: 8.2
  name: HTTP/2 CONTINUATION memory exhaustion
  description: Stored fragments retain whole socket reads, so the header-list limit does not bound retained memory; HTTP/2 pools are exposed.
- id: CVE-2026-134902
  score: 6.3
  name: HTTP/1 response-line CPU exhaustion
  description: Slowly fragmented status, header, trailer or chunk-extension lines repeatedly reparse buffered data and exhaust CPU.
fixed:
- product: Mint
  version: 1.12.0
timeline:
- date: Dec 12, 2026
  title: Mint 1.12.0 and six security advisories are published
  body: The release fixes all six issues and changes TLS trust-anchor handling and default TCP/TLS send timeouts. The maintainer publishes six detailed advisories with demonstrations on the same UTC day.
checklist:
- title: Upgrade the resolved Mint dependency and redeploy clients
  hint: Inspect mix.lock and mix deps.tree for direct or transitive Mint, including Finch, Req and Tesla users. Resolve Mint 1.12.0 or later within compatible constraints, rebuild and restart every deployed worker/pool, and verify the deployed lockfile. All six advisories name 1.12.0; the content-length flaw starts at 1.11.0 and the other five list 0.1.0 through versions below 1.12.0.
- title: Inspect custom TLS trust and keep hostname verification enabled
  hint: 'Check :cacertfile, :cacerts and any custom :partial_chain handler. The published TLS case needs an end-entity certificate without its issuer in the trust store and the default Mint handler; default OS trust is outside that flaw. Review leaf-pinning configurations and upgrade rather than disabling certificate or hostname checks. Investigate requests redirected to unexpected servers and credentials sent there; the advisory does not justify a blanket credential reset. Test legitimate pinned-certificate connections after upgrading: a store containing only a non-self-signed leaf now fails with unknown_ca. Follow the application’s intended CA/self-signed trust design instead of disabling verification.'
- title: Bound malicious-server exposure while completing the upgrade
  hint: A finite send_timeout in :transport_opts addresses the PING acknowledgement hang; a receive timeout alone does not. If operationally possible, restrict untrusted destinations and redirects and temporarily use HTTP/1-only pools to avoid HTTP/2-specific paths. HTTP/1 remains exposed to its two CPU flaws, so protocol changes and header limits do not replace upgrading. Confirm wrapper/pool option propagation rather than assuming Mint defaults apply.
- title: Review stalled clients and resource exhaustion
  hint: Correlate upstream destinations, CPU/memory spikes, BEAM process stalls and abnormal HTTP responses with request logs. Preserve evidence and restore affected workers after patching. The advisories publish no campaign-specific domains, IPs or hashes; example hostnames are test fixtures. Resource spikes alone do not prove exploitation, and public demonstrations are not confirmed victim incidents.
sources:
- name: Mint GHSA-7hwx-r6jm-pwgw
  url: https://github.com/elixir-mint/mint/security/advisories/GHSA-7hwx-r6jm-pwgw
  primary: true
  says: TLS hostname validation bypass; >= 0.1.0, < 1.12.0; patched in 1.12.0. Maintainer-authored advisory with a demonstration.
- name: Mint GHSA-vw3q-mhhx-gfrp
  url: https://github.com/elixir-mint/mint/security/advisories/GHSA-vw3q-mhhx-gfrp
  primary: true
  says: HTTP/2 PING acknowledgement hang; >= 0.1.0, < 1.12.0; patched in 1.12.0. Maintainer-authored advisory with a demonstration.
- name: Mint GHSA-c7px-qp85-wqm6
  url: https://github.com/elixir-mint/mint/security/advisories/GHSA-c7px-qp85-wqm6
  primary: true
  says: HTTP/2 content-length CPU exhaustion; >= 1.11.0, < 1.12.0; patched in 1.12.0. Maintainer-authored advisory with a demonstration.
- name: Mint GHSA-qvvf-x7rf-h74h
  url: https://github.com/elixir-mint/mint/security/advisories/GHSA-qvvf-x7rf-h74h
  primary: true
  says: HTTP/1 repeated-header CPU exhaustion; >= 0.1.0, < 1.12.0; patched in 1.12.0. Maintainer-authored advisory with a demonstration.
- name: Mint GHSA-3c5g-5rm7-34j5
  url: https://github.com/elixir-mint/mint/security/advisories/GHSA-3c5g-5rm7-34j5
  primary: true
  says: HTTP/2 CONTINUATION memory exhaustion; >= 0.1.0, < 1.12.0; patched in 1.12.0. Maintainer-authored advisory with a demonstration.
- name: Mint GHSA-jcq9-7987-wwqq
  url: https://github.com/elixir-mint/mint/security/advisories/GHSA-jcq9-7987-wwqq
  primary: true
  says: HTTP/1 response-line CPU exhaustion; >= 0.1.0, < 1.12.0; patched in 1.12.0. Maintainer-authored advisory with a demonstration.
- name: Mint 1.12.0 original release notes
  url: https://github.com/elixir-mint/mint/releases/tag/v1.12.0
  primary: true
  says: Published December12 17:53:57UTC; fixes all six CVEs, sets 30-second TCP/TLS send timeouts with send_timeout_close, and changes trust-anchor handling. Leaf-only non-self-signed trust now fails with unknown_ca.
---

Mint disclosed six vulnerabilities together on December 12. Five advisories cover versions from 0.1.0 up to, but not including, 1.12.0; CVE-2026-142018 starts at 1.11.0. Each identifies **1.12.0** as patched. This is L3 because the client library and its wrappers face documented, reproducible attacks; the advisories do not establish real-world victims or active exploitation.

The TLS issue is conditional: the default partial-chain handler can trust a leaf certificate as an anchor and skip the intended hostname check when a custom trust store includes that leaf without its issuer. An attacker must control the relevant certificate key and the server reached by the connection, or redirect the connection there. A default OS trust store is unaffected by this TLS flaw; this exclusion does not remove the separate HTTP denial-of-service risks.

A malicious HTTP/2 peer can retain excessive memory through CONTINUATION fragments, burn CPU formatting an oversized mismatched content-length, or stall the calling process by sending PINGs while refusing to read acknowledgements. HTTP/1 peers can trigger repeated-header or fragmented-line quadratic CPU costs. HTTP/2 exposure reaches Finch/Req pools when that protocol is enabled; user-supplied URLs, redirects and webhooks can bring clients into contact with hostile servers. Header-size and receive-timeout settings alone do not cover all five paths. Upgrade the library rather than treating a workaround for one path as a complete fix.

The release also changes connection behavior: TCP/TLS sends default to a 30-second timeout with connection closure on send timeout, and a custom store containing only a non-self-signed leaf no longer authenticates that server. Test valid trust configurations and timeout handling during deployment; do not disable verification to suppress `unknown_ca`.
