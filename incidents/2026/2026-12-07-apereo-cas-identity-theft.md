---
title: Apereo CAS intrusions expose MFA seeds and signing keys at three organizations
level: 4
date: '2026-12-07'
tags:
- Apereo CAS
- SSO
- credential theft
- SpEL injection
summary: CrowdStrike discloses three October CAS intrusions involving directory credentials, signing keys and about 9,000 MFA seeds at one insurer. It links the likely entry to a September-patched unauthenticated flaw. Upgrade affected CAS 7.3.x to 7.3.8.3 or later and investigate identity-material exposure; patching cannot revoke stolen secrets.
splash: CAS 7.3.x login endpoints reachable by an attacker; no authentication, user interaction, custom theme or optional module is needed.
wipe: Upgrade CAS 7.3.x to 7.3.8.3 or later; investigate hosts and rotate or re-enroll identity material confirmed exposed.
inTheWild: 'yes'
inTheWildNote: CrowdStrike observed three compromises and re-exploitation; initial entry is inferred.
cves: []
fixed:
- product: Apereo CAS 7.3.x
  version: 7.3.8.3
  status: Security fix published September 8, 2026
timeline:
- date: Sep 8, 2026
  title: Apereo discloses unauthenticated theme-header command execution and fix
  body: The project identifies CAS 7.3.x and releases 7.3.8.3. This is the earlier vulnerability disclosure, separate from the newly published intrusion campaign.
- date: Oct 4, 2026
  title: Logistics-company CAS container compromised
  body: CrowdStrike reports LDAP theft, four account-password overwrites and SSO tickets generated for six downstream applications. A Linux container-escape attempt has no evidence of success.
- date: Oct 5, 2026
  title: Two insurer hosts lose authentication material
  body: CrowdStrike reports about 9,000 TOTP seeds from one insurer’s MFA database, Kerberos keytabs and SAML/OAuth/JWT signing material. This is not a count of affected people across all three organizations.
- date: Oct 9, 2026
  title: Three-node insurer cluster compromised in a 74-minute session
  body: The report describes credential decryption, Active Directory access, Kerberoasting, LAPS password theft and a TLS private key taken, without a separate C2 channel or persistence mechanism in this case.
- date: Dec 7, 2026
  title: CrowdStrike publishes the three-intrusion campaign
  body: The initial exploit was not directly observed. A re-exploitation and Java CAS child processes point to the September theme-resolution flaw. LLM assistance and specific model use are assessments; no named actor is attributed.
checklist:
- title: Rebuild every affected CAS overlay with the project’s fix
  hint: Inventory production, test and clustered CAS nodes. In the overlay root’s gradle.properties, set cas.version to 7.3.8.3 or a later appropriate release and follow its README to run ./gradlew clean build (gradlew.bat on Windows), then deploy and verify every node. Review custom Java overlays that may overwrite upstream fixes. The project lists 7.3.x; do not infer unsupported older branches are safe. There is no assigned CVE for the entry flaw in these sources, so verify versions rather than relying only on CVE scans.
- title: Hunt across CAS processes, requests and every cluster node
  hint: Preserve logs and host evidence before cleanup. Inspect login requests carrying a theme header, unexpected Java/Tomcat child shells, BusyBox ssl_client, JShell or Python, SSH-key changes and the complete published indicators listed below. Correlate with account, ticket and directory activity. A match alone does not prove compromise; absence of these indicators does not clear a host because the third case used no C2 or persistence.
- title: Scope and replace identity material that the investigation finds exposed
  hint: Patching closes the known entry but does not invalidate stolen identity secrets. If exposure is confirmed, coordinate affected systems to rotate LDAP/AD and application credentials, Kerberos keytabs, SAML/OAuth/JWT signing keys, LAPS passwords and TLS private keys as applicable; re-enroll exposed TOTP factors and invalidate affected sessions/tokens. Check downstream relying parties and unexpected SSO tickets. These are exposure-based response steps, not a vendor claim that all CAS customers lost those secrets.
- title: Constrain CAS egress and unnecessary execution tools
  hint: 'CrowdStrike recommends outbound allowlists, monitoring anomalous Java CAS child processes, minimal containers and restricting JShell/Python where not required. Test legitimate authentication/integration dependencies before enforcing controls. Egress limits are defense in depth: the project says the entry flaw needs no outbound connection, and the third intrusion did not use a separate C2 channel.'
sources:
- name: CrowdStrike original three-intrusion investigation, December 7
  url: https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/
  primary: true
  says: Observed October 4–9 compromises, stolen identity material, likely entry and explicit failed/uncertain steps; assesses human-guided LLM assistance, publishes indicators and recommends patching, egress limits and process monitoring.
- name: Apereo original September 8 CAS vulnerability disclosure
  url: https://apereo.github.io/2026/09/08/vuln/
  primary: true
  says: CAS 7.3.x affected; crafted theme header at public login permits unauthenticated command execution with CAS-service privileges. No custom theme/module, user interaction or egress required. Fix is 7.3.8.3; overlay build instructions and custom-Java caveat.
---

CrowdStrike’s **December 7** report makes public a campaign against three organizations’ Apereo CAS single sign-on deployments on **October 4, 5 and 9**. It describes a logistics company and two insurers, without naming them. Observed compromise and authentication-material theft warrant L4. The approximately **9,000 TOTP seeds** belong to one insurer’s MFA database; this is neither a campaign-wide victim total nor a claim that every CAS installation was breached.

The likely entry is the theme-resolution flaw Apereo disclosed on **September 8**, affecting **CAS 7.3.x** and fixed in **7.3.8.3**. A crafted `theme` header reaching the public login endpoint can trigger Spring expression evaluation and commands with CAS-service privileges. Authentication, user interaction, a custom theme, optional modules, writable files and outbound access are not prerequisites. CrowdStrike did not directly observe initial entry; it observed CAS-process child commands and one re-exploitation consistent with this flaw. The report’s separate Linux privilege-escalation attempt has no evidence of success and is not the CAS entry vulnerability.

The stolen material differed by victim: LDAP records and credentials, MFA seeds, Kerberos keytabs, SAML and OAuth/JWT signing material, a LAPS password and a wildcard TLS private key appear across the cases. The last intrusion used only existing tools and left no separate C2 or persistence mechanism. CrowdStrike assesses LLM assistance and human intervention; its moderate-confidence assessment of a custom or fine-tuned model does not establish a specific model or autonomous attack. No named actor or completed ransomware attack is confirmed.

### Published hunting indicators and artifacts

- C2: `84.75.40[.]95`; the report describes TLS shell ports **8443/8444**, probes to **22/443**, and a reverse-SSH attempt over **443** with local reverse-port variable **2223**. The proxy connection likely failed; success of the Python TLS-proxy connection is unclear.
- Recovered exploit-binary SHA-256: `a69d65015a03d12c92875baf311ff000f7937089aeda55165d17fc1208dacc6b`.
- Paths/artifacts: `/tmp/poc`, `/tmp/poc.log`, `/tmp/.x2`, `/root/.ssh/authorized_keys`, `/home/tomcat/.ssh/authorized_keys`, `/home/tomcat/.ssh/tun` and `/home/tomcat/.ssh`; key comment `root@blackfyre`, output marker `KEYON_` and command token `KANAL-TEST-blackfyre`.
- Published SSH public-key material: `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAEY+WUPsMyS9EJR46mPQiHcnUf6fTZZvS0TBtH/UCAs` (comment redacted in source) and `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJ4S761MS692NFtPpDpzTws6XRwwLNg9wBPpxDPhCXRr root@blackfyre`.

Correlate these with behavior and identity logs; an isolated match does not prove compromise. Keep the source’s full case analysis available when hunting. Upgrading alone does not revoke stolen seeds, keys, credentials or tickets; response scope must include the services that trust the affected CAS deployment.
