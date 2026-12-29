---
title: Ansible Galaxy confirms security incident; researchers trace registry credential theft
level: 4
date: '2026-12-28'
updated: '2026-12-29'
tags:
- Ansible Galaxy
- supply chain
- credentials
ecosystems: []
summary: Ansible Galaxy is offline after a confirmed security incident. Researchers trace attacker uploads to December 7 and advise artifact checks, GitHub OAuth revocation and publishing-token rotation. StepSecurity found no malicious user-installable changes in 1,026 recovered versions; gaps prevent an all-clear.
splash: Galaxy users, publishers and December 7–26 downloaders, including mirrors/caches; upload-enabled private registries need review.
wipe: Preserve cached artifacts, verify against trusted external copies, revoke Galaxy GitHub OAuth access and rotate publishing tokens.
inTheWild: 'yes'
inTheWildNote: Community confirms the incident; researchers report exploitation of Galaxy infrastructure.
cves: []
fixed: []
timeline:
- date: Dec 7, 2026
  title: Researcher-traced uploads target Galaxy infrastructure
  body: StepSecurity later recovers 14 attacker uploads targeting the import worker and credentials. Lava also dates the attack to December 7; Red Hat has not published its own root cause or start date.
- date: Dec 26, 2026
  title: Lava reports compromise; Galaxy goes offline
  body: Lava says it discovers and reports the compromise to Red Hat that day. The community initially describes the outage as maintenance.
- date: Dec 27, 2026
  title: Importer configuration change appears during the outage
  body: StepSecurity identifies a public galaxy_ng configuration change disabling ansible-doc during import; this is not proof that every deployment is remediated or Automation Hub was attacked.
- date: Dec 28, 2026, 14:20 UTC
  title: Community confirms security incident and containment
  body: The updated official post reports credential rotation and invalidation of all Galaxy sessions, with the service remaining offline for investigation, remediation and validation.
- date: Dec 28, 2026
  title: Researchers publish scope checks and remaining gaps
  body: Lava warns about download integrity. StepSecurity reviews 1,026 recovered versions across 318 collections and finds no malicious user-installable change, while retaining missing-replacement, role-metadata, late-window and client-specific gaps.
- date: Dec 29, 2026
  title: Lava publishes credential exposure and precise upload times
  body: Lava places six collections and 14 versions at December 7, 09:02–09:18 UTC; StepSecurity’s mirror reconstruction instead gives 09:11–09:22 UTC. Logs exposed 31 Galaxy API tokens, including tokens for 12 administrators, and 62 GitHub user tokens; database population counts are not confirmed victims.
checklist:
- title: Preserve what your jobs actually downloaded
  hint: Inventory collections and roles downloaded since December 7, including re-downloads of pinned old versions, ephemeral CI jobs, mirrors/proxies, private Automation Hub and Artifactory/Nexus caches. Preserve job logs, original archives and installed files; do not purge or re-sync caches. StepSecurity recommends keeping existing copies and avoiding fresh Galaxy downloads until Red Hat identifies affected versions, if any. An existing copy still needs verification; it is not automatically trusted.
- title: Verify archives, dependencies and role origins outside Galaxy
  hint: 'List installed collections with ansible-galaxy collection list --format json and inspect their .info/GALAXY.yml source/version metadata. Compare original archives with previously approved SHA-256 values or compare files with trusted maintainer release tags/assets or an approved build. Review MANIFEST.json dependencies and requirements.txt changes too. Check each role’s expected GitHub repository: its Galaxy pointer could differ even when repository content is unchanged. A fresh download or matching version label is insufficient. StepSecurity says community artifacts it inspected were unsigned, and collection verify --offline only checks against the archive’s own manifest. An unexplained mismatch warrants investigation; repackaging can also change an archive checksum.'
- title: Revoke the Galaxy OAuth grant and replace publishing tokens
  hint: If you ever signed into Galaxy through GitHub, open GitHub Settings > Applications > Authorized OAuth Apps and revoke Ansible Galaxy. Rotate Galaxy API tokens used by publishers, including CI publishing actions, through the official service once available; do not assume global session invalidation revoked external GitHub grants or every copied token. Lava’s December 29 report identifies configured permissions to read email addresses and organization membership; actual token permissions and subsequent use still require investigation. Preserve GitHub/CI access evidence and investigate unauthorized activity through your normal response process.
- title: Hunt for the published attacker-upload indicators
  hint: 'StepSecurity lists 14 archive hashes: exfilpoc 1.0.1 and 1.0.3–1.0.9; exfilprobe 1.0.1; exfilprobe2 1.0.1–1.0.2; and exfilprobe3, exfilprobe4 and exfilprobe5 1.0.1. SHA-256 pairs: exfilpoc 1.0.1 1b8b86bf4e53c3b1d1a9b904c3d6b6ef7b318d618984a47a420a26e735ff21bc; exfilpoc 1.0.3 4be42d355faf44b0677a53a38423d7e5be706bd168a3b937232b31b4268ad089; exfilpoc 1.0.4 60073b37caba938f446c86360e5508f7468398d176161d13bf9d0724b5b947d9; exfilpoc 1.0.5 b9494b3aa1db0febfb7497cac9b8510b0e7a37ac38097f005844dfb22040b2d9; exfilpoc 1.0.6 b26a9a52c397b8ab27f008b3cf392d5bf3515b91a09a3f30b4ce5dd18108bb08; exfilpoc 1.0.7 a8ca8eaab567d385d2be33e32cf7c550746c781ab5418d3593f14db3722ebdec; exfilpoc 1.0.8 db10ff9bd1461c69add7b1bfa7f16630b36dd91b7b79ce61d946cb009582fdd7; exfilpoc 1.0.9 3dab1e1c08024a634568f49cccaa8d5ab9926fea65ea8d4f71b48ffd1bb18913; exfilprobe 1.0.1 823640903810e9759a8ed13321673dc1e79e696b5727c46396d7576ecc1775a4; exfilprobe2 1.0.1 968d4a2a8fe1d97d58830554d55df6025d4900302d4aa528ecfad0cddaa69882; exfilprobe2 1.0.2 3c746a9c64448658e0f733227eb5bce78c9df12fc5a042e8f30292898fccaf1b; exfilprobe3 1.0.1 ea22f0d1d6ab804d7403dee715ad5ae9c268e52d08de3c3b8b1a802e6e5cd564; exfilprobe4 1.0.1 83c0cbe0f563cebd90466b0c6c27baf1787453ff616a1ceb335cb6de0fa6035b; exfilprobe5 1.0.1 b26894bb9d67baee7a13b95b5f5b93085a7032fa8e0be57b4a37458556db2a41. Search for pwnfrag.py, module pwn and pwnfrag-db9-done in import logs. It publishes no C2 IP/domain; the reported output path was Galaxy’s own import-error interface. For exposure inventory, galaxy.ansible.com and ansible-galaxy-ng.s3.dualstack.us-east-1.amazonaws.com are legitimate download hosts, not malicious infrastructure. A name/hash/log match alone does not establish the full scope, and no match does not clear an environment.'
- title: Respond to suspect execution and review private import workers
  hint: If differences cannot be explained, treat systems where the automation ran as potentially compromised, preserve evidence and rotate the cloud, SSH, vault, network-device and CI credentials it could access. For upload-enabled self-hosted galaxy_ng or Private Automation Hub, StepSecurity recommends temporarily setting run_ansible_doc = False in /etc/galaxy-importer/galaxy-importer.cfg, reviewing imports since December 7 and rotating import-worker credentials while awaiting a vendor fix. This researcher precaution is not confirmation that every private instance or Red Hat’s hosted Automation Hub was exploited.
sources:
- name: Ansible Community official incident notice
  url: https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041
  primary: true
  says: Post originally described December26 maintenance; December28 14:20UTC update confirms security incident, offline service, credential rotation, all Galaxy sessions invalidated and continuing investigation. It does not confirm root cause or collection tampering.
- name: Lava original coordinated disclosure
  url: https://lava.security/blog/ansible-galaxy-compromise
  primary: true
  says: December28 research disclosure dates discovery/report to December26 and attack to December7; warns about collection integrity and privileged automation, gives evidence-preservation and conditional credential-rotation guidance. Originally withheld technical details; the December 29 follow-up is listed separately.
- name: StepSecurity original reconstruction and artifact review
  url: https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure
  primary: true
  says: Reconstructs 14 worker-targeting uploads, OAuth/registry-credential targeting and importer mitigation; reviews 1,026 versions/318 collections without finding malicious user-installable changes. Documents incomplete coverage, all hashes/search terms, OAuth/publishing-token actions and self-hosted precautions.
- name: Lava full technical follow-up, December 29
  url: https://lava.security/blog/ansible-galaxy-zero-day-breach
  primary: true
  says: Reports server-side documentation-fragment execution, exposed production secrets and administrator tokens, exact upload times, database population counts and precautionary OAuth/token/import-worker actions. Does not establish downstream poisoning or later token use.
---

The Ansible Community’s **December 28, 14:20 UTC** notice confirms a security incident affecting the public Galaxy registry. It says the site is offline, credentials have been rotated and all Galaxy sessions invalidated while investigation, remediation and validation continue. The forum post originated as a December 26 maintenance notice; its creation timestamp is not the date of the later security confirmation.

Lava reports finding the compromise and privately reporting it to Red Hat on December 26, with attack activity beginning December 7. StepSecurity independently reconstructs **14 uploads** targeting Galaxy’s import worker, including its infrastructure credentials and users’ GitHub OAuth tokens. Its root-cause account concerns server-side documentation import, not code automatically executing on consumers merely because they downloaded a collection. These are researcher findings; the community notice has not established the precise weakness, total stolen-token population or subsequent use. Confirmed compromise of widely used automation-registry infrastructure supports L4, without claiming confirmed downstream package poisoning.

Lava’s **December 29** technical report places the uploads at **December 7, 09:02–09:18 UTC**, using import records. StepSecurity’s mirror reconstruction instead gives **09:11–09:22 UTC**; the clock discrepancy remains unresolved. StepSecurity inferred probably public-profile-only GitHub access from public code, while Lava reports configuration requesting email and organization-membership reads. Neither establishes every token’s effective permissions or subsequent use. Lava’s import-log evidence exposed **31 Galaxy API tokens**, including tokens for **12 administrators**, and **62 GitHub user tokens**. It also reports a production database password, AWS key pair, OAuth application client secret, Django secret, Redis password and four administrator password hashes. Database totals of **38,215 user accounts, 6,686 API tokens and 20,432 linked GitHub accounts** describe stored populations, not proof that every record was stolen. Administrator publishing rights create a registry-wide risk; they do not prove malicious collection replacement or subsequent token use.

StepSecurity recovered **1,026 versions across 318 collections** published December 7–26. Of these, 374 were compared with maintainer tags and 652 with prior versions and reviewed changes; it reports no malicious user-installable change. Its separate 150-popular-collection mirror comparison found 487 byte-identical versions. These are review populations, not infected packages, organizations or victim counts. The study cannot clear nine unrecovered replacement archives, historical role pointers, downloads after its mirror’s December 26 12:49 UTC cutoff, or client-specific content. Red Hat’s hosted Automation Hub impact and later credential use remain unconfirmed.

Keep the original archives and caches that builds actually used. Pinning a version or fetching it again cannot prove those bytes were safe. Use independent approved content and inspect dependency changes; revoke Galaxy’s GitHub OAuth grant and rotate publishing tokens as the researchers recommend. No CVE or released fixed version is established in these notices. Registry containment does not establish completed forensic cleanup, restored service or safe contents for every historical download.
