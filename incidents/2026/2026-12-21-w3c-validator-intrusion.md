---
title: W3C reports a secondary intrusion; Nu HTML Checker flaw gets CVE and KEV listings
level: 4
date: '2026-12-21'
updated: '2026-12-30'
tags: [W3C, Nu HTML Checker, RCE, credentials]
summary: An intrusion exposed W3C password hashes and internal records; W3C later reported a smaller secondary intrusion discovered December 26 and further service suspensions. The initial Nu HTML Checker flaw is now CVE-2026-161211 and in CISA KEV. Upgrade exposed services to 26.12.22, review credentials and reset W3C/reused passwords.
splash: W3C account holders and operators exposing Nu HTML Checker services before 26.12.22 to untrusted requests.
wipe: Reset W3C/reused passwords. Upgrade exposed checker services to 26.12.22, investigate access and rotate readable credentials; isolate the service.
inTheWild: 'yes'
inTheWildNote: W3C confirms attackers used the checker vulnerability to enter its infrastructure.
cves:
- id: CVE-2026-161211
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
  title: Initial intrusion’s last observed activity
  body: W3C initially reports this as the last observed activity after cutting off access. A later update reports a secondary intrusion discovered December 26; this timestamp does not clear subsequent exposure.
- date: Dec 21, 2026
  title: W3C publishes its incident account
  body: Password hashes and internal records are exposed; account passwords are reset and validators suspended.
- date: Dec 22, 2026
  title: Upstream publishes the security advisory and fixed version
  body: The advisory identifies 26.12.22 and distinguishes service, Saxon and CLI exposure. W3C's incident status still reports suspended validators.
- date: Dec 26, 2026
  title: W3C discovers a smaller secondary intrusion
  body: W3C reports smaller scope and impact, disables additional publication tools, labs.w3.org community tools and htmldiff, and expects access to reopen in early January. This is a target, not completed recovery; no entry vector for the secondary intrusion is established.
- date: Dec 28, 2026
  title: CVE-2026-161211 is published for the initial checker flaw
  body: The CNA maps this ID to GHSA-h42g-x9f9-rgvr and the existing 26.12.22 fix. It is an identifier update, not a new independent flaw or proof of the second intrusion’s cause.
- date: Dec 29, 2026
  title: CISA adds the checker vulnerability to KEV
  body: CISA lists exploitation, forensic triage and a January 1, 2027 catalog due date. Covered agencies must determine the applicable deadline per asset under BOD 26-04, including exposure. The KEV date does not change W3C’s original disclosure date.
checklist:
- title: Replace W3C and reused passwords, and verify financial requests
  hint: Independently open https://www.w3.org/account/recover/ and set a unique password. Change it at other services where it was reused. Verify unexpected payment or bank-detail changes through an established voice/contact channel; real conversation details do not authenticate a message. W3C will not ask for a password by email.
- title: Upgrade or restrict vulnerable checker services
  hint: Inventory nu.validator.servlet.Main, vnu.war, Docker and services passing untrusted schema URLs to the CLI or SimpleDocumentValidator. Upgrade to 26.12.22. Until then, remove untrusted access or reject every non-empty schema/preset value not exactly in the presets file, covering query strings and POST bodies, including multipart fields. Ordinary standalone CLI use is not affected by itself. Maven with its declared Saxon-HE avoids the Java-command path but remains exposed to file reading; bundled Saxon 9.1, Saxon-PE and Saxon-EE permit the command-execution path.
- title: Investigate exposed hosts and replace reachable secrets
  hint: Treat previously reachable vulnerable services as possibly compromised. Preserve and inspect logs for schema/preset values outside the presets file; ordinary access logs often omit POST bodies. Rotate every credential the checker user could read and investigate related accounts and systems. A parameter match alone does not prove compromise, and clean URL logs do not clear a host. Restrict the checker from internal services; upgrading alone does not revoke copied credentials.
- title: Track W3C recovery separately from the software fix
  hint: Follow https://status.w3.org/incidents/rldclvrkyfxb and the incident report. Validator suspension includes CSS, internationalization, feed, RDF and link services. The secondary-intrusion update additionally disables automated publication, the spec generator, pubrules checker, community tools on labs.w3.org and htmldiff. The early-January reopening expectation concerns those additional tools, not a confirmed validator recovery date. Check each tool’s status before relying on it. Do not equate the 26.12.22 fix with W3C restoration. Send concerns to sysreq@w3.org; the fuller investigation remains pending.
- title: Follow the KEV requirements where applicable
  hint: "CISA lists January 1, 2027 and requires forensic triage for CVE-2026-161211; covered federal civilian agencies must determine actual timelines per asset under BOD 26-04, including exposure. Follow the linked six-stage guidance: scope systems and establish trusted out-of-band communications; preserve volatile/nonvolatile evidence and its collection log before changes where feasible; patch and stabilize; coordinate containment/isolation with evidence collection; analyze access, lateral movement, persistence and exfiltration; document findings and decide escalation. Suspected or confirmed compromise needs IR escalation/coordination; no evidence still requires monitoring and remediation. The guidance’s target stage timings are recommendations, not separate mandates. Other operators should patch and investigate promptly; the federal deadline is not universal law."
sources:
- name: W3C original incident report
  url: https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/
  primary: true
  says: December 21 disclosure of exploitation, copied hashes, internal exposure, containment and user precautions; fuller report pending.
- name: Nu HTML Checker upstream security advisory
  url: https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr
  primary: true
  says: Versions before 26.12.22, fixed release, CVSS 9.8, Saxon/CLI prerequisites, interim filtering and investigation guidance. Now maps to CVE-2026-161211.
- name: W3C incident status detail
  url: https://status.w3.org/incidents/rldclvrkyfxb
  primary: true
  says: Current monitoring detail retains password reset and validator suspensions and adds the secondary intrusion and further tool shutdowns; no recovery declaration.
- name: Nu HTML Checker 26.12.22 official release
  url: https://github.com/validator/validator/releases/tag/26.12.22
  primary: true
  says: Original upstream distribution for the version identified as fixed in the advisory.
- name: CVE-2026-161211 CNA record
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/161xxx/CVE-2026-161211.json
  primary: true
  says: Published December 28; maps the existing GHSA to a CVE, retaining 26.12.22 and service/Saxon/CLI prerequisites.
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: December 29 addition for CVE-2026-161211; forensic triage and January 1 catalog due date; applicable federal-asset deadlines follow BOD 26-04.
- name: W3C incident-update API
  url: https://status.w3.org/api/v2/incidents/rldclvrkyfxb.json
  primary: true
  says: Monitoring detail updated December 28 describes the December 26 secondary intrusion and expanded service suspension.
- name: CISA BOD 26-04
  url: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk
  primary: true
  says: Federal civilian executive branch applicability and risk/exposure-based remediation timelines.
- name: CISA BOD 26-04 implementation and forensic-triage guidance
  url: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk
  primary: true
  says: Six triage stages; target stage timings are recommended. The agency determines actual exposure and timelines asset by asset rather than applying the catalog date blindly.
---

W3C reports that the attacker copied its account credential directory and reached member/participant databases, some staff and board mailboxes, internal documents/tickets, and source/configuration repositories. It treats readable information as exposed. No victim total is given. In its initial report, W3C found no evidence of financial misuse or email sent through its systems and verified published specifications/documents were unchanged. L4 reflects the confirmed intrusion and data exposure.

W3C revoked abused keys, tokens and sessions, locked taken-over accounts, and began broader credential replacement and system rebuilding. Those actions and the upstream patch do not establish completed recovery. The advisory covers remotely exposed checker services; it does not mean every local HTML check or Maven deployment permits command execution.

A later vendor update reports a second intrusion discovered on December 26, with smaller scope and impact, and broader tool suspensions. The original December 20 last-activity statement concerns the initial intrusion; it cannot establish that subsequent exposure ended. W3C has not established the second intrusion’s entry vector or whether it represents the same access path, so do not infer from it alone that the 26.12.22 software fix failed. No new victim total or completed recovery is established.
