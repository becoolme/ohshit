---
title: Ubiquiti Bulletin 075 fixes ten UniFi OS account, session and recovery flaws
level: 3
date: 2026-12-30
tags:
  - UniFi OS
  - Ubiquiti
  - authentication
  - privilege escalation
ecosystems:
  - network
summary: Ten UniFi OS flaws include conditional authentication bypass, low-privilege account/Directory abuse and local persistence across reset. Update listed hardware to 6.1.13, Express 7 to 5.2.18 or UniFi OS Server to 6.0.27; rollout is staged. The sources do not report active exploitation.
splash: "Listed UniFi OS hosts: network access is needed for most flaws; two require local access and existing low/high privileges."
wipe: Install model-specific 6.1.13 / Express 7 5.2.18 / OS Server 6.0.27 or later; restrict management access while awaiting staged rollout.
inTheWild: unknown
inTheWildNote: Ubiquiti’s bulletin and CNA records do not report confirmed exploitation.
cves:
  - id: CVE-2026-162355
    score: 9.6
    name: Path control exposes information usable against external-directory accounts
    description: A low-privilege user with network access can obtain sensitive information through a filename/path-control flaw; it may enable unauthorized external-directory account changes.
  - id: CVE-2026-162356
    score: 9.6
    name: Missing authorization exposes information usable for directory changes
    description: A low-privilege user with network access can obtain sensitive information that may enable unauthorized changes to accounts in an external directory.
  - id: CVE-2026-162357
    score: 9
    name: Conditional session-isolation failure bypasses authentication
    description: A network attacker can bypass authentication and reach the host under unspecified conditions. The vendor assigns high attack complexity, no required privileges and no user interaction; this is not a claim of unconditional remote code execution.
  - id: CVE-2026-162358
    score: 7.8
    name: Local ownership assignment enables privilege escalation
    description: Local access and low privileges are required to exploit incorrect ownership assignment and raise privileges on the host.
  - id: CVE-2026-162359
    score: 7.1
    name: Unauthorized user-account changes
    description: A low-privilege network user can change user accounts without the required authorization.
  - id: CVE-2026-162360
    score: 7.1
    name: Unauthorized Directory configuration changes
    description: A low-privilege network user can change Directory configuration and disrupt its services.
  - id: CVE-2026-162361
    score: 7.1
    name: Unauthorized restore operations disrupt Directory
    description: A low-privilege network user can perform unauthorized restores and disrupt Directory services.
  - id: CVE-2026-162362
    score: 6.7
    name: Privileged access can survive reset or firmware recovery
    description: An attacker already holding local high privileges can retain device access through incomplete cleanup after factory reset or firmware recovery. This hardware-device issue does not list UniFi OS Server.
  - id: CVE-2026-162363
    score: 6.5
    name: Authenticated SQL injection discloses sensitive information
    description: A low-privilege user with network access can use SQL injection to obtain sensitive information.
  - id: CVE-2026-162364
    score: 5.4
    name: Privileges can remain after revocation
    description: A low-privilege network user can retain privileges after access should have been revoked.
fixed:
  - product: "UniFi OS: Cloud Keys, Network Video Recorders, Enterprise Network Video Recorders, Network Attached Storage, Enterprise Network Attached Storage, Dream Machines, Dream Routers, Dream Wall, Cloud Gateways, Enterprise Firewalls"
    version: 6.1.13
    status: These ten hardware families; vendor bulletin lists 6.1.12 and earlier
  - product: UniFi OS Express 7
    version: 5.2.18
    status: Vendor bulletin lists 5.2.17 and earlier
  - product: UniFi OS Server
    version: 6.0.27
    status: Bulletin lists 6.0.24 and earlier; CNA records use before 6.0.27; excludes reset-persistence CVE
timeline:
  - date: Dec 29, 2026
    title: Fixed-version release records are dated December 29
    body: The vendor release records were created on December 29; their current December 30 revisions link Bulletin 075. The release-record date is distinct from the bulletin’s public vulnerability disclosure.
  - date: Dec 30, 2026
    title: Bulletin 075 discloses ten vulnerabilities
    body: Ubiquiti publishes CVE-2026-162355 through CVE-2026-162364, three model-specific fixed-version groups and the staged-rollout caveat. The sources do not report a victim count or active attacks.
checklist:
  - title: Map each device family to its UniFi OS fix
    hint: Inventory the running OS version in each console’s device/software details. The ten hardware families listed below need 6.1.13 or later; Express 7 needs 5.2.18; UniFi OS Server needs 6.0.27. Use the corresponding vendor release linked by Bulletin 075, complete the update and verify the running OS afterwards. A bundled UniFi Network application update does not establish that the OS was patched.
  - title: Restrict management access while staged updates are pending
    hint: The bulletin and model releases warn that rollout is staged. If the fixed version is not offered yet, restrict access to device management to trusted administrative networks, reduce unnecessary low-privilege accounts and monitor the official model release. Network restriction is temporary exposure reduction, not a complete workaround for local flaws or proof of safety from an already authorized user.
  - title: Review account, Directory and restore activity
    hint: Preserve available console/admin, authentication and external-directory audit records before changing accounts. Compare current users, roles, Directory configuration and restore activity with approved changes, including external-directory accounts if connected. Investigate mismatches; if misuse is suspected, contain access and rotate affected credentials under the relevant provider’s recovery procedure. The vendor publishes no campaign IoCs or precise log paths; a suspicious event alone is not proof of compromise.
  - title: Verify revocation and do not rely on an old factory reset
    hint: After patching, confirm removed users and revoked privileges can no longer access the managed services. For a hardware device suspected of prior local high-privilege access, do not treat a reset or firmware recovery on a vulnerable version as evidence it is clean. Isolate the device and ask Ubiquiti for trusted recovery guidance; installing a patch alone does not establish that earlier persistent access was removed. The reset-persistence CVE does not list UniFi OS Server.
sources:
  - name: Ubiquiti Security Advisory Bulletin 075
    url: https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6
    says: Original bulletin URL; static page exposes only a shell. Complete ten-summary original read through the normal public GetRelease API used by this page.
  - name: Ubiquiti public community release API
    url: https://community.svc.ui.com
    primary: true
    says: "Public GetRelease query for bulletin id b532d872-07a2-4281-aa7a-c276010e5ee6 and its twelve linked model releases: complete impacts, affected products, fixed versions, release timestamps and staged rollout. Same vendor origin, not independent corroboration."
  - name: Ubiquiti CNA — CVE-2026-162355
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162355.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162356
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162356.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162357
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162357.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162358
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162358.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162359
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162359.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162360
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162360.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162361
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162361.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162362
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162362.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162363
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162363.json
    primary: true
  - name: Ubiquiti CNA — CVE-2026-162364
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/162xxx/CVE-2026-162364.json
    primary: true
---

Ubiquiti’s December 30 Bulletin 075 contains **ten** vulnerabilities, CVE-2026-162355 through CVE-2026-162364. L3 reflects a mainstream management/edge platform with critical authentication and account-control issues; the vendor’s scores do not establish active exploitation. No confirmed victim count, campaign indicators or attack losses are reported.

The three highest-scored issues are different: CVE-2026-162355 and CVE-2026-162356 need network access and low privileges, and can expose information usable for external-directory account changes. CVE-2026-162357 permits authentication bypass under conditions the public notice does not specify; its CVSS 3.1 vector has high complexity, no prior privileges and no user interaction. Do not describe all ten issues as unauthenticated remote code execution.

Most other account, Directory, restore and SQL-injection flaws also require low-privilege network access. CVE-2026-162358 instead requires local low privileges; CVE-2026-162362 requires local high privileges and can preserve access after reset or firmware recovery on the listed hardware. **UniFi OS Server is not listed for that reset-persistence issue**, although it is listed for the other nine. Revocation failure and persistence mean an upgrade is not proof of a completed incident cleanup.

For **6.1.13**, the bulletin lists these ten hardware families: Cloud Keys; Network Video Recorders; Enterprise Network Video Recorders; Network Attached Storage; Enterprise Network Attached Storage; Dream Machines; Dream Routers; Dream Wall; Cloud Gateways; Enterprise Firewalls. **Express 7 uses 5.2.18**; **UniFi OS Server uses 6.0.27**. These are UniFi OS fixes, distinct from bundled application versions. For Server, the bulletin’s affected range ends at 6.0.24, while the CNA records mark versions below 6.0.27 affected. Both recommend 6.0.27; do not infer that intermediate builds are safe from that range difference.

The linked model release records were created December 29; their current December 30 revisions reference this bulletin. The initial release text was not preserved in the sources read here. The bulletin and CNA publication dates are December 30. All model releases warn that updates arrive in stages. There is no universal configuration-only workaround in these sources; limiting management reachability reduces network exposure while waiting but does not cover local or already-authorized misuse. The checklist’s log review, conditional credential rotation and recovery escalation are defensive recommendations derived from the reported impacts, not a vendor claim that all users must reset every credential.
