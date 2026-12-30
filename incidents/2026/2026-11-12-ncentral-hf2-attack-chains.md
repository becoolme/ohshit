---
title: Apache Axis attacks reach N-central, Confluence and Citrix Endpoint Management
date: '2026-11-12'
level: 4
tags:
- N-able
- N-central
- RMM
- Windows
summary: Apache Axis exploitation spans N-central and Confluence. Citrix now confirms customer data copied from its CEM cloud service and exploitation of unmitigated XenMobile Server. All CEM cloud customers should rotate configured secrets; self-hosted customers need the specified Hotfix. Earlier N-central and Confluence fixes still apply.
splash: CEM cloud, reachable unmitigated XenMobile, N-central Legacy API, Confluence Remote API, and conditional Windows endpoint paths
wipe: Patch XenMobile with the specified Hotfix; rotate CEM cloud secrets. Use N-central HF5 and Confluence fixes, restrict exposure and investigate.
inTheWild: 'yes'
inTheWildNote: Citrix confirms cloud theft and XenMobile attacks; Windows paths remain unconfirmed.
timeline:
- date: Nov 12, 2026
  title: Researcher posts new server and Windows endpoint chains
  body: The published tests name N-central Appliance 2026.4.1.26 HF2.
- date: Nov 12, 07:48 UTC
  title: Research repository records the server prerequisite
  body: The 4EverAble2Shell test had Legacy API enabled.
- date: Nov 12, 08:24 UTC
  title: Previdian records attempts against its sensors
  body: Its public report counts two attempts from one source IP, with no confirmed successful compromise.
- date: Nov 12, 09:16 UTC
  title: Huntback captures the full chain on decoys
  body: The payload attempts to install XMRig after reaching root.
- date: Nov 12, 12:50 UTC
  title: Huntback links 21 active miners to N-central servers
  body: It cross-checks mining pool labels and recent shares against N-central services at the corresponding addresses. Nineteen report build 2026.4.1.26.
- date: Nov 12, 16:00 UTC
  title: N-able restricts Intune integration and issues deployment-specific guidance
  body: The vendor applies temporary controls to hosted environments and asks on-premises customers to verify that Legacy API is disabled. Earlier Agent and Probe upgrade guidance still applies.
- date: Nov 13, 03:50 UTC
  title: N-able begins checking additional indicators with specific customers
  body: The vendor says it is working with those customers to assess and mitigate risk.
- date: Nov 13, 13:40 UTC
  title: N-able publishes indicators for Legacy API exposure
  body: The vendor provides download and callback paths for customers who have not disabled Legacy API. Assessment and remediation continue.
- date: Nov 13, 2026
  title: N-able outlines Legacy API removal and endpoint hardening for HF3
  body: The vendor plans to remove Legacy API permanently and strengthen authentication and communication for Agents, Probes and appliances.
- date: Nov 13, 2026
  title: Italy’s CSIRT reports active exploitation of the Apache Axis flaw
  body: The alert documents exploitation of CVE-2026-90436 and recommends migrating from unsupported Axis 1.x or applying Apache’s source patch. It does not identify which downstream products were observed under attack.
- date: Nov 16, 2026
  title: N-able releases HF3
  body: Server build 2026.4.1.39 permanently blocks Legacy APIs. Hosted and on-premises customers both need to update their Agents and Probes to 2026.4.1 HF3.
- date: Nov 16, 2026
  title: Rapid7 reports exploitation against Confluence in a customer environment
  body: Rapid7 detected exploitation against Confluence on November 13 and published four associated IP addresses.
- date: Nov 18, 2026
  title: CISA adds Apache Axis to KEV
  body: CVE-2026-90436 is listed as exploited, with forensic triage required and a November 21 remediation deadline for FCEB agencies.
- date: Nov 21, 2026
  title: N-central HF4 restores Intune and remote control
  body: Build 2026.4.1.40 supersedes HF3, retains its fixes and requires Agent and Probe upgrades for both deployment types.
- date: Dec 7, 2026
  title: N-central HF5 supersedes HF4
  body: Server build 2026.4.1.57 is required before future upgrades. Agents and Probes already upgraded to HF4 need no further HF5 upgrade; other endpoints still need updates.
- date: Dec 24, 2026
  title: Citrix CEM cloud customer data copied
  body: Citrix later attributes server access to the known Axis flaw, followed by access to service credentials, customer databases and backups.
- date: Dec 28, 2026
  title: Citrix publishes XenMobile fixes and confirms exploitation
  body: CTX697472 requires the specified Hotfix for both branches. Its linked cloud incident notice recommends secret rotation and review for every CEM cloud customer, even without direct notification.
checklist:
- title: Install the XenMobile Hotfix and investigate prior exposure
  hint: Follow CTX697472 for 10.15 Rolling Patch 15 Hotfix or later 10.15 releases, or 10.16 Rolling Patch 10 Hotfix or later 10.16 releases. Confirm the Hotfix, not only the base rolling-patch number. Updated NetScaler Web App Firewall signatures can help mitigate; they do not replace patching. Preserve evidence and investigate previously exposed servers under the Axis forensic-triage guidance.
- title: Rotate CEM cloud tokens and certificates now
  hint: Every CEM cloud customer should act, whether notified or not. Replace API keys and access tokens configured in CEM, including Apple VPP and DEP tokens; renew or replace associated certificates such as APNs. For affected customers, Citrix treats every stored credential and key as exposed, including encrypted values.
- title: Reset CEM-linked directory and device-policy passwords
  hint: Reset Active Directory and Microsoft Entra ID credentials provisioned to or through CEM, including the LDAP bind service-account password in CEM LDAP settings. Change passwords in device policies, including Wi-Fi and VPN. Citrix-managed secret rotation does not replace these customer actions.
- title: Review CEM activity and contact-data exposure
  hint: Check enrolled devices and provisioned accounts for unfamiliar activity since December 24, 2026. Warn users about phishing using their name, email or mobile number. Assess personal-data exposure and applicable notification duties. Ask the Citrix account team or open a support case for incident-specific guidance.
- title: Disable Legacy API and restrict exposure now
  hint: Before HF3, open Administration → Mail and Network Settings → Network Security → Legacy APIs and verify that deprecated APIs are disabled. HF3 and later remove that setting and permanently block the APIs. Restrict appliance access from untrusted networks. Preserve required Agent and Probe access through controlled paths and verify managed devices
    still check in.
- title: Hunt on servers and downstream Windows systems
  hint: Preserve proxy, appliance, task and endpoint logs. Hunt 157.20.241[.]16 (TCP 8080 and 19202–19418), 139.99.69[.]109:10128 and 79.76.51[.]56:39100. Correlate /dms/services/ServerUI requests, unexpected processes and Windows Agent or Probe tasks. Huntback lists 12 indicator groups and host artifacts
    at the end of its report, including /tmp/.xvd, /var/tmp/.xvd, xvd.service and the jline.internal.TerminalLineSettings SOAP class. A match alone does not establish compromise.
- title: Track separate fixes for the appliance and Windows chains
  hint: HF3 build 2026.4.1.39 first blocked Legacy API, but HF5 build 2026.4.1.57 supersedes it and is required before later server releases. Follow the documented upgrade path; older versions may need an intermediate supported build. N-able updates hosted servers. Both deployment types need Agent/Probe updates unless already on HF4 (2026.4.1.40). After reconnection, review Inactive Assets for unexpected agents and investigate downstream exposure.
- title: Check temporary protections and Intune status for your deployment
  hint: N-able initially disabled hosted Intune and attempted to deactivate on-premises integrations; HF4 later fixed and re-enabled Intune and remote control. Verify endpoint updates before relying on restored features. Keep Legacy API removed from dependent integrations; use the vendor support team for deployment-specific restoration issues.
- title: Hunt using the vendor’s Legacy API indicators
  hint: 'Review outbound traffic to 157.20.241[.]16 (TCP 8080 and 19202–19418), 139.99.69[.]109:10128 and 79.76.51[.]56:39100. On 157.20.241[.]16:8080, look for /jup.sh, /xvgz, /xmrig.tgz, /ob/cronhit?h=jup_start_<rig>&persist=<method> and /ob/fcheck. Correlate matches with past configuration and host activity. A match alone does not establish compromise.'
- title: Inventory other Axis 1.x deployments and apply product-specific fixes
  hint: For standalone deployments, migrate to a supported SOAP engine or use a build with Apache’s source patch. Upgrade Confluence Data Center 9.2 to 9.2.28 or move to a supported 10.x or later release. If you cannot upgrade yet, test dependent scripts, automations and add-ons in a non-production environment. As an administrator, open General Configuration → Further Configuration (/admin/viewspacesconfig.action), select Edit, clear Remote API (XML-RPC & SOAP), and save. The change takes effect immediately without a restart. Verify that /plugins/servlet/soap-axis1/confluenceservice-v2 returns 403 and investigate previously exposed instances for compromise.
- title: Investigate previously exposed Confluence Data Center instances
  hint: Preserve reverse proxy and Confluence access logs and correlate unexpected SOAP endpoint requests with unusual child processes from the application. Check 192.238.253[.]176, 5.133.47[.]243, 163.182.68[.]109 and 104.13.106[.]166. A match alone does not prove compromise, and no match does not rule it out.
- title: Include forensic triage in the Axis response
  hint: CISA marks CVE-2026-90436 for forensic triage. Preserve and examine evidence from previously exposed deployments alongside product-specific remediation. The November 21 KEV deadline applies to FCEB agencies; other organizations should prioritize the confirmed exploitation.
fixed:
- product: Citrix XenMobile Server 10.15
  version: 10.15 Rolling Patch 15 Hotfix
- product: Citrix XenMobile Server 10.16
  version: 10.16 Rolling Patch 10 Hotfix
sources:
- name: N-able HF3 release notes
  url: https://status.n-able.com/2026/11/16/n-central-2026-4-hf3-release-notes/
  says: Gives the fixed build, endpoint upgrade requirements and known limitations.
  primary: true
- name: Researcher’s 4EverAble2Shell report
  url: https://raw.githubusercontent.com/MSPNightmare/CVEs/ac2c37497f5d19639ec2f9a996a5c186a43dd8d7/0-Days/N-Central%20N-Able/4EverAble2Shell/README.md
  says: Documents the tested server build, SOAP endpoint, root chain and Legacy API prerequisite.
  primary: true
- name: Researcher’s Agent2Shell report
  url: https://raw.githubusercontent.com/MSPNightmare/CVEs/288a6b0a312ff2c8586bcd97911b97245439af2b/0-Days/N-Central%20N-Able/Agent2Shell/README.md
  says: Documents the tested build, device identifiers and distinct Windows Agent and Probe prerequisites.
  primary: true
- name: Researcher’s publication and correction history
  url: https://github.com/MSPNightmare/CVEs/commits/main/
  says: Records the initial repository commits and the Legacy API clarification.
  primary: true
- name: N-able Legacy APIs documentation
  url: https://documentation.n-able.com/N-central/Release_Notes/GA/Content/N-central_2025.4_Release_Notes.htm
  says: Locates the setting that permits re-enabling deprecated APIs.
  primary: true
- name: N-able HF2 release notes
  url: https://status.n-able.com/2026/11/10/n-central-2026-4-hf2-release-notes/
  says: Identifies HF2 as build 2026.4.1.26 and describes Agent and Probe rollout for the previous fixes.
  primary: true
- name: Previdian sensor observations
  url: https://previdian.com/VULN-2026-0009
  says: First-party sensor report records two attempts from one source IP, with no evidence of success.
  primary: true
- name: Huntback exploitation report
  url: https://huntback.io/blog/ncentral-4everable2shell-miners-on-live-servers
  primary: true
  says: Correlates a full chain captured on decoys and mining-pool telemetry with 21 live N-central servers and publishes indicators.
- name: Apache Software Foundation Axis advisory
  url: https://lists.apache.org/thread/8slf0j9gz35z56t0glt5h0ncwlbn4bdz
  primary: true
  says: Documents class instantiation while processing an inbound SOAP fault in Apache Axis 1.x. The Apache notice is also available at mail-archive.com.
- name: Apache Axis mailing-list notice (readable archive)
  url: https://www.mail-archive.com/java-user@axis.apache.org/msg05810.html
  primary: true
  says: Preserves the original Apache advisory and links its patch commit.
- name: N-able public incident record 202613
  url: https://uptime.n-able.com/event/202613/
  primary: true
  says: Provides deployment-specific guidance, Intune restrictions and indicators for customers who have not disabled Legacy API.
- name: N-able November 13 security update
  url: https://www.n-able.com/blog/new-security-update-on-n-central
  primary: true
  says: Publishes Legacy API indicators and the actions for hosted and on-premises deployments.
- name: N-able Vulnerability Remediation Update
  url: https://www.n-able.com/blog/n-able-vulnerability-remediation-update
  primary: true
  says: Outlines planned Legacy API removal and stronger authentication and communication for Agents, Probes and appliances in HF3.
- name: CSIRT Italia alert (public republication by CSIRT Toscana)
  url: https://csirt.regione.toscana.it/apache-axis-rilevato-sfruttamento-in-rete-della-cve-2026-90436-al02-261113-csirt-ita/
  primary: true
  says: Reports in-the-wild exploitation of the Axis flaw and gives migration or manual patch guidance for standalone deployments.
- name: Atlassian Confluence Data Center advisory
  url: https://confluence.atlassian.com/security/cve-2026-90436-remote-code-execution-in-confluence-data-center-and-server-1874560038.html
  primary: true
  says: Documents the Remote API prerequisite, fixed release and steps to verify the temporary mitigation.
- name: Rapid7 report on Confluence exploitation
  url: https://www.rapid7.com/blog/post/etr-rapid7-detected-exploitation-of-cve-2026-90436-against-atlassian-confluence-data-center-n-able-n-central-also-exploited
  primary: true
  says: Documents exploitation in a customer environment and four associated IP addresses.
- name: CISA Known Exploited Vulnerabilities catalog
  url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
  primary: true
  says: November 18 Axis addition requires forensic triage and sets a November 21 FCEB remediation deadline.
- name: Citrix XenMobile security bulletin CTX697472
  url: https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html
  primary: true
  says: Published December 28; confirms exploitation, specifies two Hotfix branches and distinguishes vendor-managed cloud patching from on-premises updates.
- name: Citrix CEM cloud incident notice
  url: https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/
  primary: true
  says: Confirms December 24 customer-data copying, scope and vendor containment; recommends seven response steps for all CEM cloud customers.
- name: N-able HF4 release notes
  url: https://status.n-able.com/2026/11/21/n-central-2026-4-hf4-release-notes/
  primary: true
  says: Supersedes HF3, restores Intune and remote control and requires Agent/Probe 2026.4.1.40 updates.
- name: N-able HF5 release notes
  url: https://status.n-able.com/2026/12/07/n-central-2026-4-hf5-release-notes/
  primary: true
  says: December 7 release, revised December 9; requires server 2026.4.1.57 before future releases and exempts endpoints already upgraded to HF4 from another HF5 update.
updated: 2026-12-30
cves:
- id: CVE-2026-90436
  name: Apache Axis SOAP class instantiation
  description: A reachable Axis 1.x SOAP path can instantiate classes for an unauthenticated caller. In N-central the reported server chain needs Legacy API and a separate weakness to reach root.
---

The researcher behind [the earlier Able2Shell disclosure](/incidents/ncentral-able2shell/) published additional chains tested on N-central Appliance 2026.4.1.26 HF2. In the server test, the attacker could reach a SOAP endpoint while Legacy API was enabled. The chain ran commands as the appliance service account and then used privileged helpers to reach root.

The separate Agent2Shell report documents Windows paths. The Reactive path needs the appliance ID and an online Agent with Reactive enabled. The researcher demonstrated command execution as SYSTEM. The Probe path also uses device and task data, an online Probe and an existing task controlled as an output carrier. Disabling Legacy API addresses the stated prerequisite for the server chain. Confirm separate guidance for the Windows paths before treating managed endpoints as protected.

Previdian recorded two attempts against sensors. Huntback later captured the full chain against its decoys, ending in an attempt to install XMRig. It matched the IP addresses encoded in the names of 21 recently active miners to live N-central production servers. Nineteen reported build 2026.4.1.26. This is Huntback’s assessment from mining-pool telemetry and server responses. It supports L4 for in-the-wild exploitation of the server chain. The observations establish neither a count of affected organizations or downstream devices nor exploitation of the Windows chain.

The server chain uses Apache Axis CVE-2026-90436 to execute commands as the N-central service account, then abuses a privileged helper to reach root. Apache says Axis 1.x has reached end of life. The full affected-version range for N-central remains unverified. HF3 blocks the Legacy API path; the Windows paths require separate Agent and Probe updates. HF3 removed this path; now use the superseding HF5 server update and endpoint guidance below, while keeping network and configuration controls in place. Evidence of root access warrants treating the appliance as fully compromised, investigating managed endpoints for unauthorized activity and restoring from trusted systems.

**Vendor response update.** N-able applied temporary protections to hosted environments and asks on-premises customers to verify that Legacy API is disabled. The November 13 download and callback indicators apply to customers who have not disabled Legacy API. Review historical exposure as well. That November 13 update was still assessing and remediating the incident without naming a fixed build; subsequent HF3, HF4 and HF5 guidance is recorded below.

On November 13, N-able outlined plans for HF3. The vendor intends to remove Legacy API permanently and harden authentication and communication for Agents, Probes and appliances to reduce the risk of agent impersonation. N-able says the agent impersonation it describes requires an existing foothold on an endpoint. The November 16 release notes give the build and its scope.

**Other Axis deployments.** On November 13, Italy’s CSIRT reported active exploitation of CVE-2026-90436 and gave no downstream product names for its observations. Apache lists Axis 1.x through 1.4 as affected. The engine parses the SOAP fault before service-level authentication handlers run. Remote code execution requires a suitable class on the classpath. For standalone Axis 1.x, migrate to a supported SOAP engine or build with the source patch. N-central customers should follow the vendor’s guidance above. [Apache patch](https://github.com/apache/axis-axis1-java/commit/41f3b4e8d04e310ca81f86b92630ab2c11d608bd)

Atlassian lists Confluence Data Center versions 1.x through 9.x as affected before the fix when Remote API (XML-RPC & SOAP) is enabled. The Remote API setting has been off by default on new installations since 3.0. Confluence 9.2.28 fixes the issue. Confluence 10.0 removed the feature, and Atlassian Cloud is unaffected. Rapid7 reported on November 16 that it detected exploitation against Confluence Data Center in a customer environment on November 13. Its report does not establish a broader victim count or impact.

The November 16 HF3 release permanently disables the legacy APIs and lists 17 fixes, CVE-2026-129271 through CVE-2026-129287. Those HF3 release notes listed remote control other than Take Control as disabled; HF4 later restored it. Older endpoints remain susceptible to impersonation: apply the current HF4/HF5 endpoint guidance below even after upgrading the server.

**Citrix cloud and XenMobile update.** Citrix says an attacker exploited the known Axis 1.4 flaw on December 24, took over a CEM cloud server and copied customer data after reaching service credentials, databases and backups. Some cloud customers are affected; no customer count or attribution is given. Depending on the customer, the data includes user names, email/mobile contact details, device information and location history, directory/gateway configuration, and configured credentials, tokens, certificates and keys. Citrix treats affected customers’ stored credentials and keys as exposed even when encrypted. It reports no evidence of access to other Citrix or Cloud Software Group services.

Citrix says containment includes access removal, blocking attacker network addresses, preserving isolated servers for forensics, rebuilding onto new servers for every cloud customer, replacing Citrix-managed credentials/keys/certificates and hardening the entry route. No public attack addresses are supplied in these notices. Vendor containment does not complete the customer actions above: the seven cloud recommendations apply to **every CEM cloud customer**, regardless of direct notification. The bulletin’s statement that cloud customers need no action to patch this vulnerability is not an instruction to skip secret rotation or incident response.

Self-hosted XenMobile was outside this particular cloud data theft, but **CTX697472 separately confirms exploitation of unmitigated XenMobile instances**. Its affected-version list says before 10.15 Rolling Patch 15 or 10.16 Rolling Patch 10; its action section explicitly specifies the respective **Hotfix** releases. Verify the Hotfix rather than assuming a base rolling patch is sufficient. The notice does not establish a XenMobile victim count or a universal no-risk conclusion for on-premises deployments. Existing N-central and Confluence prerequisites and remediation above remain product-specific.

**Later N-central remediation.** HF3’s Legacy API removal remains the historical containment step. HF4 (2026.4.1.40, November 21) superseded it and restored Intune and remote control; HF5 (2026.4.1.57, December 7, notes revised December 9) includes those fixes and is a required server upgrade before future releases. The earlier statements about disabled features and an unnamed forthcoming fix describe the November response, not current guidance. HF5 says endpoints already upgraded to HF4 do not need another Agent/Probe upgrade; all others must update. Use the vendor’s supported server upgrade path rather than assuming every legacy version can jump directly to HF5.
