---
title: ZeroTier Central breach prompts hosted-network migration and MFA reset; controller-key access unconfirmed
level: 4
date: 2026-12-25
tags:
  - ZeroTier
  - Central
  - network security
  - data breach
  - MFA
summary: ZeroTier confirms unauthorized access to internal systems, databases and limited billing data. Hosted controller keys might have been reachable, but access is unconfirmed. Recreate hosted networks, migrate devices and reset MFA. The latest FAQ excludes self-hosted controllers, roots and ZeroTier One distributions.
splash: ZeroTier Central accounts and networks using ZeroTier-hosted controllers; self-hosted controller networks are excluded by the vendor.
wipe: Recreate hosted networks, move every device off the old network and reset ZeroTier MFA; audit devices, administrators and settings.
inTheWild: yes
inTheWildNote: ZeroTier confirms system intrusion; hosted controller-key access is unconfirmed.
fixed: []
timeline:
  - date: Dec 18–22, 2026
    title: Preliminary unauthorized-access window
    body: ZeroTier later identifies access to internal networks, databases and limited billing data, with code-repository access possible. This is not a confirmed controller-key theft window.
  - date: Dec 21, 2026
    title: ZeroTier detects unauthorized access
    body: The company says it immediately investigated and began securing its environment. Its reported access window extends into December 22; discovery did not mean access had already ended.
  - date: Dec 25, 2026, 01:00 UTC
    title: Public notice recommends network recreation and MFA reset
    body: The status entry is December 24 at 20:00 EST, which is December 25 UTC. ZeroTier reports credential/key rotation, patches, new servers and monitoring; hosted controller-key access is possible but unconfirmed.
  - date: Dec 27, 2026, 03:00 UTC
    title: FAQ clarifies exclusions and preliminary cause
    body: The December 26 22:00 EST update says self-hosted controllers, roots, ZeroTier One code/binaries/protocol and Quantum are unaffected. Initial analysis points to a patched Legacy Central zero-day. Investigation continues, without evidence that hosted controller keys were accessed.
checklist:
  - title: Inventory affected hosted networks and preserve the current configuration
    hint: Open https://status.zerotier.com/posts/details/PEAUZTB and https://docs.zerotier.com/recreate-network/. Record known device IDs, names/IPs, private/public access, managed routes, DNS, IPv4/IPv6 settings, bridging, SSO, flow rules/tags/capabilities and network-only administrators/service accounts. Review unexpected devices or changes before copying them. The FAQ excludes independently hosted controllers; do not apply hosted-key remediation indiscriminately to those networks.
  - title: Create a private replacement and plan address changes
    hint: Use the official recreation guide in New Central or Legacy Central; confirm plan capacity and features before moving. Network IDs change, node IDs stay the same, and reinstalling the client is unnecessary. MAC and RFC4193/6PLANE IPv6 addresses change; update scripts, routes, flow/firewall rules and DHCP references. Pre-add and authorize known devices to preserve IPv4 addresses if using the same range. With a different range, update dependent IP configurations. New Central Personal plans allow two networks, but Central plans/features are separate.
  - title: Move every endpoint and explicitly leave the old network
    hint: Follow https://docs.zerotier.com/recreate-network/#move. Join the new network, authorize each device, verify zerotier-cli listnetworks shows OK and the intended IP, restore required Allow DNS/Default/Global settings, then run zerotier-cli leave with the old network ID on that device. Deleting the old network in Central does not remove its local membership, addresses or routes. Compare device lists and handle offline devices before deleting the old network; deletion cannot be undone.
  - title: Avoid locking yourself out of remotely managed devices
    hint: Arrange another access route when possible. For the same IP range, join every device including your workstation first, verify OK, then leave the old network on the remote device before leaving it on your workstation and reconnecting; a device remaining on the old range cannot reach one that has left. For a different range, join/authorize the remote endpoint and verify access through its new IP before leaving the old network. Do not delete a network while offline devices still depend on it.
  - title: Reset MFA through the official account settings
    hint: "Follow https://docs.zerotier.com/mfa/#reset: remove old recovery codes first, then the authenticator method, delete the ZeroTier entry in the authenticator app, enroll again and save new recovery codes securely. New Central uses Account > Authentication > Manage ZeroTier Account; Legacy uses Account > Authentication > Manage Account, then Account security > Signing in. One account covers both. If your organization uses SSO and the Authentication card is absent, the identity provider controls MFA; coordinate with its administrator."
  - title: Audit account activity and track confirmed investigation results
    hint: Inspect known devices, administrators and network settings in Central; preserve unexpected IDs, changes, timestamps and support notices before remediation. Ask official support about your data exposure. No affected-user total, detailed billing fields, public CVE, client fixed version or attack IoCs are given in the checked notice. A suspicious configuration alone does not prove controller-key theft. Forensic engagement and authority reporting were planned, not confirmed completed. Do not infer decrypted traffic or compromised client binaries from the hosted-system breach.
sources:
  - name: ZeroTier original incident notice and subsequent FAQ
    url: https://status.zerotier.com/posts/details/PEAUZTB
    primary: true
    says: "Full JavaScript-rendered original read: initial December 25 01:00 UTC notice and December 27 03:00 UTC FAQ, converted from explicit EST timestamps. Confirms system intrusion, potential but unconfirmed hosted-key access, actions, exclusions and preliminary patched Legacy Central cause."
  - name: ZeroTier official complete network recreation guide
    url: https://docs.zerotier.com/recreate-network/
    primary: true
    says: "December 26 updated documentation: inventory, private replacement, address changes, per-device join/authorization/leave, remote-access ordering, offline-device and irreversible-deletion caveats."
  - name: ZeroTier official MFA setup and reset guide
    url: https://docs.zerotier.com/mfa/
    primary: true
    says: "December 25 updated documentation: both Central account paths, shared MFA, remove recovery codes before authenticator, re-enrollment and SSO exception."
---

ZeroTier’s status notice confirms a breach of its hosted systems, with preliminary unauthorized access from December 18–22 and detection on December 21. The first status entry is **December 25 at 01:00 UTC**, despite its December 24 evening EST display and the incident’s December 21 name. Confirmed intrusion into a widely used network-management service and the vendor-recommended precautionary migration support L4. No customer or stolen-record total is published.

Internal networks, databases and limited billing data were accessed; code repositories were initially listed as potentially affected. The later FAQ says **ZeroTier One source code, binaries and protocol are unaffected**, so this is not a confirmed client supply-chain compromise. It also excludes the separately operated root servers, self-hosted controller networks and ZeroTier Quantum. These are vendor findings during an ongoing investigation, not an independent final audit.

Hosted controller keys could have been reachable. ZeroTier says it **cannot confirm access and has no evidence it occurred**; the ability to add unauthorized devices is a conditional risk, not a reported mass takeover. The vendor says existing network traffic remains end-to-end encrypted. Its initial cause assessment points to a previously unknown Legacy Central flaw that is now patched; no public CVE or client-version threshold is given.

The response includes company credential/key rotation and new servers, but users still have a separate migration and MFA-reset task. Create a replacement hosted network and **move every device, explicitly leaving the old network locally**. An operational status badge or deleting the old network in Central is not completion of that device work. The official guide covers remote-access ordering, changed network/MAC/IPv6 identifiers, preserved IPv4 options and offline devices. Preserve access while moving; do not delete the old network before dependent endpoints have migrated. Investigation, individual outreach and planned external forensics/authority reporting do not establish completed notification, compensation or a final scope.
