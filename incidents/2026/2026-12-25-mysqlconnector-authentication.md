---
title: MySqlConnector 3.1.0 fixes three server-authentication flaws
level: 3
date: '2026-12-25'
tags: [MySqlConnector, .NET, database, TLS, credentials]
summary: MySqlConnector 3.1.0 fixes deferred TLS validation, invalid certificate acceptance with SslCa, and unsolicited Windows authentication. Exposure depends on connection settings and a malicious or intercepted server. Upgrade and check the changed defaults; enabling deferred validation retains relay risk. Exploitation is not confirmed.
splash: .NET applications using affected MySqlConnector versions and TLS settings; Windows clients with unverified servers face credential exposure.
wipe: Upgrade MySqlConnector to 3.1.0, keep deferred certificate validation disabled and review TLS, SslCa and Windows authentication settings.
inTheWild: unknown
inTheWildNote: The maintainer confirms three flaws; the cited notices do not confirm exploitation.
cves:
- id: CVE-2026-160212
  score: 7.4
  name: Deferred certificate validation permits authentication relay
  description: GHSA-7mx5-fvfm-f6jj affects 2.4.0 through 3.0.0 with VerifyCA or VerifyFull and supported password authentication methods. A network-positioned attacker can obtain a database session; the password itself is not disclosed by this relay.
- id: GHSA-w59r-f6h9-v29h
  score: 7.4
  name: SslCa validation accepts invalid server certificates
  description: Versions 2.3.6 through 3.0.0 can accept forged, expired or otherwise invalid certificates with VerifyCA or VerifyFull and SslCa when that CA is not trusted by the operating system.
- id: GHSA-jx6c-6rxp-3j2m
  score: 5.9
  name: Unverified servers can request Windows authentication
  description: Versions 0.47.0 through 3.0.0 can send the process user's Windows authentication response to an unverified peer, even when the connection specifies a database username and password. Windows with outgoing NTLM allowed and no TLS or Preferred/Required is affected.
fixed:
- product: MySqlConnector NuGet package
  branch: '*'
  version: 3.1.0
  status: Fixes all three advisories; review changed authentication defaults
timeline:
- date: Dec 25, 2026
  title: Maintainer publishes three advisories and MySqlConnector 3.1.0
  body: The release fixes the three authentication issues and changes deferred validation, certificate revocation and GSSAPI defaults. The advisories give different affected-version and configuration ranges.
- date: Dec 26, 2026
  title: CNA publishes CVE-2026-160212 for the deferred-validation issue
  body: VulnCheck maps the CVE to GHSA-7mx5-fvfm-f6jj and records December 25 as the public disclosure date. Its CVSS 4.0 score is 9.1; the maintainer's CVSS 3.1 score is 7.4.
checklist:
- title: Inventory direct and transitive dependencies, then upgrade
  hint: Run dotnet list package --include-transitive in each application and inspect lockfiles, published artifacts and deployed services for MySqlConnector. Update to 3.1.0, rebuild and redeploy every affected application, then test database connections and transaction handling. A package update in one project does not update other deployed copies.
- title: Keep server verification ahead of authentication
  hint: Review connection strings for SslMode, SslCa and DeferCertificateValidation. Use verified server certificates and leave DeferCertificateValidation disabled. The maintainer says setting it true retains relay risk and cannot be combined with SslCa. Preferred and Required do not authenticate the server and are not substitutes for VerifyCA or VerifyFull. Unix socket connections are outside the deferred-validation issue.
- title: Check certificate trust and revocation after upgrading
  hint: Version 3.1.0 validates the server's own certificate against SslCa. With VerifyFull it rejects revoked certificates unless SkipCertificateRevocationCheck is enabled; do not disable that check simply to restore a connection. Installing the CA in the operating-system trust store is the maintainer's workaround for the SslCa issue only; it does not fix the separate deferred-validation flaw.
- title: Review Windows integrated-authentication exposure
  hint: "On Windows, identify connections without TLS or using Preferred/Required and whether outgoing NTLM is permitted. The maintainer recommends 3.1.0 or the policy Network security: Restrict NTLM: Outgoing NTLM traffic to remote servers. Setting ServerSPN alone is not a workaround in vulnerable versions. In 3.1.0 GSSAPI is used only if ServerSPN is set or no password is specified; test intended integrated-authentication deployments."
- title: Investigate suspicious connections without assuming a password leak
  hint: Preserve application connection errors, database audit records and relevant Windows authentication logs. Review unexpected sessions or account activity with your response team. The deferred-validation relay can leave an attacker session open even when the client reports an SSL authentication error; that case does not itself disclose the password. The SslCa issue can expose or modify traffic. The notices publish no incident-specific indicators or confirmed victim count.
sources:
- name: Maintainer deferred-validation advisory
  url: https://github.com/mysql-net/MySqlConnector/security/advisories/GHSA-7mx5-fvfm-f6jj
  primary: true
  says: Published December 25; affected 2.4.0–3.0.0, fixed 3.1.0, authentication-method prerequisites, Unix-socket exclusion and residual risk with explicit deferred validation. The page still says no known CVE.
- name: Maintainer SslCa certificate-validation advisory
  url: https://github.com/mysql-net/MySqlConnector/security/advisories/GHSA-w59r-f6h9-v29h
  primary: true
  says: Published December 25; affected 2.3.6–3.0.0 with specified TLS/CA settings, fixed 3.1.0, OS-trust workaround and changed revocation behavior.
- name: Maintainer Windows authentication advisory
  url: https://github.com/mysql-net/MySqlConnector/security/advisories/GHSA-jx6c-6rxp-3j2m
  primary: true
  says: Published December 25; affected 0.47.0–3.0.0 under Windows/NTLM/unverified-peer conditions, fixed 3.1.0, outgoing-NTLM policy and warning that ServerSPN alone is not a workaround.
- name: MySqlConnector 3.1.0 original release API
  url: https://api.github.com/repos/mysql-net/MySqlConnector/releases/tags/3.1.0
  primary: true
  says: Release published December 25 at 21:35:53 UTC; lists all three security fixes and potentially breaking deferred-validation, revocation, GSSAPI and transaction changes.
- name: VulnCheck original CVE record
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/160xxx/CVE-2026-160212.json
  primary: true
  says: Published December 26; links the deferred-validation GHSA and release, sets public disclosure to December 25 and records CVSS 4.0 9.1 and CVSS 3.1 7.4. This is an alias for one of the three issues, not a fourth flaw.
---

MySqlConnector's maintainer disclosed three server-authentication issues on December 25 and fixed them in **3.1.0**. This is the .NET NuGet database client, not a MySQL server update. The affected settings and version ranges differ, so one connection configuration cannot establish exposure to all three. The mainstream client and verified authentication failures warrant L3; the cited sources do not establish active exploitation, victims or losses.

**Deferred validation**, also assigned **CVE-2026-160212**, affects 2.4.0 through 3.0.0 with `SslMode=VerifyCA` or `VerifyFull`. An attacker able to intercept the connection can obtain a database session under the application's account while the client later reports an authentication error. The maintainer lists `mysql_native_password`, cached `caching_sha2_password`, `client_ed25519` and `parsec` as affected authentication methods. This relay does not disclose the password itself. Unix sockets and versions before 2.4.0 are excluded from this issue. In 3.1.0, untrusted certificates fail before authentication by default; explicitly enabling `DeferCertificateValidation` retains relay risk.

**The SslCa issue** affects 2.3.6 through 3.0.0 with `VerifyCA` or `VerifyFull`, when the configured CA is not also trusted by the operating system. Invalid server certificates can be accepted, allowing a network-positioned attacker to impersonate the database server and read or alter traffic. The fix validates the server's own certificate; `VerifyFull` also changes revoked-certificate handling. Moving the CA into the OS trust store is a workaround for this issue, not for the independent deferred-validation issue.

**The Windows issue** affects 0.47.0 through 3.0.0 when outgoing NTLM is allowed and the peer is unverified: no TLS, or `Preferred`/`Required`. A malicious server or network interceptor can cause authentication as the process's Windows user despite a configured database username/password. The fixed release makes GSSAPI conditional on `ServerSPN` or an absent password. Restricting outgoing NTLM is the published workaround; setting `ServerSPN` alone in an affected release is insufficient.

The release's changed defaults can break previously accepted connections and affect transaction handling. Validate deployments after upgrading instead of weakening certificate checks to make old behavior return. The CNA assigned the first issue a CVE on December 26; the maintainer's GHSA still says no known CVE. Its 7.4 score uses CVSS 3.1, while the CNA's 9.1 uses CVSS 4.0; these are different scoring versions for the same issue.
