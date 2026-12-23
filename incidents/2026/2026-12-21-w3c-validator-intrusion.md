---
title: W3C resets account passwords after intrusion through Nu HTML Checker
level: 4
date: '2026-12-21'
tags: [W3C, Nu HTML Checker, RCE, credentials]
summary: W3C confirms an intrusion through its public HTML checker, exposing password hashes and internal records. It reset account passwords and suspended validators. Self-hosted Nu HTML Checker services before 26.12.22 need upgrading and credential review; standalone CLI use has different exposure.
splash: W3C account holders and operators exposing Nu HTML Checker services before 26.12.22 to untrusted requests.
wipe: Reset W3C/reused passwords. Upgrade exposed checker services to 26.12.22, investigate access and rotate readable credentials; isolate the service.
inTheWild: 'yes'
inTheWildNote: W3C confirms attackers used the checker vulnerability to enter its infrastructure.
cves:
- id: GHSA-h42g-x9f9-rgvr
  score: 9.8
  name: Request-supplied schema processing in Nu HTML Checker
  description: Unauthenticated requests to vulnerable checker services can execute commands or read files as the service user. Command execution depends on the Saxon edition; Maven's declared Saxon-HE still permits file reading.
fixed:
- product: Nu HTML Checker service (including nu.validator:validator and vnu-jar)
  version: 26.12.22
  status: Upstream fixed release; patching does not remove an existing intrusion
timeline:
- date: Dec 19, 2026
  title: Attacker enters the validator service
  body: W3C reports subsequent internal movement using server credentials over about 32 hours.
- date: 'Dec 20, 2026, 16:40 UTC'
  title: Last attacker activity observed
  body: W3C detects the intrusion that day and cuts off access. This observation is not a completed investigation.
- date: Dec 21, 2026
  title: W3C publishes its incident account
  body: Password hashes and internal records are exposed; account passwords are reset and validators suspended.
- date: Dec 22, 2026
  title: Upstream publishes the security advisory and fixed version
  body: The advisory identifies 26.12.22 and distinguishes service, Saxon and CLI exposure. W3C's incident status still reports suspended validators.
checklist:
- title: Replace W3C and reused passwords, and verify financial requests
  hint: Independently open https://www.w3.org/account/recover/ and set a unique password. Change it at other services where it was reused. Verify unexpected payment or bank-detail changes through an established voice/contact channel; real conversation details do not authenticate a message. W3C will not ask for a password by email.
- title: Upgrade or restrict vulnerable checker services
  hint: Inventory nu.validator.servlet.Main, vnu.war, Docker and services passing untrusted schema URLs to the CLI or SimpleDocumentValidator. Upgrade to 26.12.22. Until then, remove untrusted access or reject every non-empty schema/preset value not exactly in the presets file, covering query strings and POST bodies, including multipart fields. Ordinary standalone CLI use is not affected by itself. Maven with its declared Saxon-HE avoids the Java-command path but remains exposed to file reading; bundled Saxon 9.1, Saxon-PE and Saxon-EE permit the command-execution path.
- title: Investigate exposed hosts and replace reachable secrets
  hint: Treat previously reachable vulnerable services as possibly compromised. Preserve and inspect logs for schema/preset values outside the presets file; ordinary access logs often omit POST bodies. Rotate every credential the checker user could read and investigate related accounts and systems. A parameter match alone does not prove compromise, and clean URL logs do not clear a host. Restrict the checker from internal services; upgrading alone does not revoke copied credentials.
- title: Track W3C recovery separately from the software fix
  hint: Follow https://status.w3.org/incidents/rldclvrkyfxb and the incident report. Validator suspension includes CSS, internationalization, feed, RDF and link services. Do not assume publication of 26.12.22 means W3C has restored them. Send related concerns to sysreq@w3.org; the fuller investigation remains pending.
sources:
- name: W3C original incident report
  url: https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/
  primary: true
  says: December 21 disclosure of exploitation, copied hashes, internal exposure, containment and user precautions; fuller report pending.
- name: Nu HTML Checker upstream security advisory
  url: https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr
  primary: true
  says: Versions before 26.12.22, fixed release, CVSS 9.8, Saxon/CLI prerequisites, interim filtering and investigation guidance. No CVE assigned in the advisory.
- name: W3C incident status detail
  url: https://status.w3.org/incidents/rldclvrkyfxb
  primary: true
  says: December 22 monitoring update retains the password reset and validator suspension; no recovery declaration.
- name: Nu HTML Checker 26.12.22 official release
  url: https://github.com/validator/validator/releases/tag/26.12.22
  primary: true
  says: Original upstream distribution for the version identified as fixed in the advisory.
---

W3C reports that the attacker copied its account credential directory and reached member/participant databases, some staff and board mailboxes, internal documents/tickets, and source/configuration repositories. It treats readable information as exposed. No victim total is given. W3C found no evidence of financial misuse or email sent through its systems and verified published specifications/documents were unchanged. L4 reflects the confirmed intrusion and data exposure.

W3C revoked abused keys, tokens and sessions, locked taken-over accounts, and began broader credential replacement and system rebuilding. Those actions and the upstream patch do not establish completed recovery. The advisory covers remotely exposed checker services; it does not mean every local HTML check or Maven deployment permits command execution.
