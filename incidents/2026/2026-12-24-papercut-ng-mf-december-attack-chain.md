---
title: PaperCut confirms targeted NG/MF attack chains before scheduled security release
level: 4
date: '2026-12-24'
tags:
- PaperCut
- printing
- active exploitation
summary: PaperCut confirms targeted exploitation of internet-reachable NG/MF servers. Block public access and investigate now. Versions 26.0.8 and 25.0.15 are scheduled for December 28 at 23:00 UTC; 26.0.7 and 25.0.14 do not cover the new chain.
splash: PaperCut NG/MF servers reachable from the internet; internal access also carries risk. Unused features do not remove exposure.
wipe: Block internet access now, use VPN for remote access, investigate, and install 26.0.8 or 25.0.15 once released.
inTheWild: 'yes'
inTheWildNote: PaperCut confirms targeted exploitation; the attack details and CVE IDs are pending.
cves: []
fixed:
- product: PaperCut NG/MF 26.x
  version: 26.0.8
  status: Scheduled; not yet available
- product: PaperCut NG/MF 25.x
  version: 25.0.15
  status: Scheduled; not yet available
- product: PaperCut NG/MF 24 and earlier
  version: none
  status: No backport; migrate to 26, then apply the release
timeline:
- date: Dec 24, 2026, 05:00 UTC
  title: PaperCut warns of targeted exploitation
  body: The vendor publishes advance notice at 16:00 AEDT, asks customers to cut public access, and withholds CVE IDs and technical details until release.
- date: Dec 28, 2026, 23:00 UTC (scheduled)
  title: NG/MF 26.0.8 and 25.0.15 security release
  body: Equivalent to December 29 at 10:00 AEDT. Timing may change; verify availability and the bulletin before deploying.
checklist:
- title: Cut every route from the internet
  hint: Ask the network team to check firewall rules, port forwarding, reverse proxies, load balancers and published services. Block all inbound internet access to the server, including proxy paths, until patched. A reverse proxy alone, a hidden address or a different port is insufficient. Use VPN for required remote management; payment-gateway dependencies do not remove the recommendation.
- title: Hunt for every published warning sign
  hint: Preserve evidence and review unknown administrators/users; account creation followed by deletion or unexpected administrator-right changes; unapproved scan actions, Site Servers or configuration changes; unfamiliar plugins in [install dir]/server/lib-ext/; missing, truncated or edited server.log; unexplained service restarts; unfamiliar outbound Application Server connections; and endpoint/WAF/SIEM/IDS/IPS alerts involving that server. Keep monitoring current and actively staffed. A match alone does not prove compromise, and no match does not prove safety.
- title: Prepare the correct upgrade and verify release
  hint: 'Reserve maintenance for December 28 at 23:00 UTC, follow the linked vendor page for timing changes and the in-product check for upgrades. Install 26.0.8 or 25.0.15 once available even if 26.0.7/25.0.14 was just installed. Keep existing security updates current. Version 24 or earlier cannot receive these fixes: plan migration to 26 and then apply the new release. Keep internet access blocked until upgraded.'
- title: Rebuild when compromise is suspected
  hint: Activate incident response and secure current backups and investigation evidence. PaperCut recommends wiping and rebuilding the Application Server and restoring a clean backup from before suspicious activity. Investigate the wider environment and exposed credentials through incident response; installing a future patch will not establish cleanup.
- title: Check internal exposure too
  hint: Verify non-public status with the network team, restrict which internal systems can reach NG/MF, and prioritize networks shared with students, guests or unmanaged devices. Not using a feature is not protection. PaperCut explicitly excludes Hive, Pocket, Mobility Print and Print Deploy from this notice.
sources:
- name: PaperCut original advance notice and FAQ
  url: https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/
  primary: true
  says: Confirms targeted attacks, planned versions/time, exclusions, full warning-sign list, isolation and rebuild guidance; no victim count, CVE IDs or attacker identity yet.
---

PaperCut reports that security intelligence groups and Anthropic briefed it on multi-step attacks being used against NG/MF. The vendor describes AI assistance, but has not identified the attackers or disclosed authentication requirements, CVE IDs, a victim total or full technical impact. Internet reachability is the confirmed exposure condition; internal reachability still merits restrictions. Vendor-confirmed exploitation supports L4.

The December 10 updates are a different release and do not replace the upcoming fixes. The August attacks are background, not evidence that the same actor or victim total applies now. Planned patch availability is not a claim that a safe build is already downloadable.
