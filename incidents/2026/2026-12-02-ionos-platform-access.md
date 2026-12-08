---
title: IONOS confirms platform credential access and intrusion into some customer systems
level: 4
date: '2026-12-02'
updated: '2026-12-08'
tags:
- IONOS
- cloud
- credential exposure
summary: IONOS confirms platform/customer-system intrusion; data theft is unresolved. Passwords were reset; key renewal/rebuilding continues. Existing Kubernetes management is restored; cluster creation stays disabled. Most VPN Gateways recovered Dec 8. Follow verified instructions, rotate credentials/certificates, validate settings and reconnect manually.
splash: Notified IONOS customers, including Public Cloud and selected Bare-Metal/VPS users; scope and affected-customer count are undisclosed.
wipe: Verify IONOS notices; rotate VPN credentials/certificates, validate settings and reconnect manually as managed service returns.
inTheWild: 'yes'
inTheWildNote: IONOS confirms unauthorized platform-data access and access to some customer systems.
cves: []
fixed: []
timeline:
- date: Nov 29, 2026
  title: Public VPN outage notice begins
  body: The original service report starts at 09:28 UTC; this operational notice is not itself public confirmation of a cyberattack or the intrusion start.
- date: Dec 2, 2026
  title: Company confirmation appears in public reporting
  body: The dated German report relays IONOS’s confirmation to heise. No timezone is given for its article time, so only the date is used.
- date: Dec 3, 2026, 12:23 UTC
  title: Kubernetes API audit logs unavailable during maintenance
  body: The Kubernetes incident report says the team is working to restore logging; it does not give a restoration timestamp.
- date: Dec 3, 2026
  title: Company publishes security notice and detailed FAQ
  body: IONOS confirms platform access/configuration data and some customer-system access, second-half-November detection, password resets/key renewal and component rebuilding. Customer-data reading or extraction remains under investigation; the status advisory is posted at 15:00 UTC.
- date: Dec 4, 2026, 14:45 UTC
  title: VPN infrastructure still under validation
  body: The service-detail page says provisioning maintenance is complete, but managed VPN remains unavailable and has no reliable restoration time. This does not establish completed security remediation.
- date: Dec 5, 2026, 20:25 UTC
  title: Kubernetes recovery begins with US locations
  body: Earlier that day the registry was reactivated. Node-pool management recovery is estimated within four hours, with Europe following the US and new-cluster creation later. IONOS identifies December 3–4 changes to the cluster-admin ServiceAccount as expected recovery work.
- date: Dec 5, 2026, 20:42 UTC
  title: VPN recovery plan requires customer credential rotation and reconnection
  body: IONOS plans gradual VPN restoration and lifting NAT Gateway/Load Balancer restrictions, estimating availability by December 6 at 22:00 UTC. It asks customers to rotate credentials and certificates, validate settings and reconnect tunnels manually; this is not a completed recovery report.
- date: Dec 6, 2026, 10:09 UTC
  title: Existing Kubernetes cluster management reported restored
  body: IONOS says customers should again be able to fully manage existing clusters. New-cluster creation remains disabled; this service update does not establish final security remediation or restored API audit logging.
- date: Dec 6, 2026, 10:25 UTC
  title: VPN recovery and configuration communications remain in preparation
  body: IONOS still expects gradual VPN recovery that day and is preparing customer communications containing current configurations. NAT Gateway and Load Balancer recovery approaches are still being aligned; the next regular update is planned for 17:00 UTC.
- date: Dec 6, 2026, 20:43 UTC
  title: VPN recovery delayed beyond the prior target
  body: IONOS no longer expects the first VPN Gateways to recover on December 6, superseding the earlier 22:00 UTC estimate. It has begun sending customer instructions, usable once provider-side recovery is complete. The next update is due by December 7 at 11:00 UTC; this is an update deadline, not a restoration target.
- date: Dec 6, 2026, 20:45 UTC
  title: New Kubernetes cluster creation remains unavailable
  body: IONOS is still restoring cluster creation and promises another update by December 7 at 11:00 UTC, sooner for significant developments. This does not reverse the reported restoration of existing-cluster management or confirm audit-log recovery.
- date: Dec 7, 2026, 10:26 UTC
  title: API route offered for a specific blocked-provisioning case
  body: IONOS is still restoring VPN, NAT Gateway and Load Balancer functionality. For VDCs blocked at the DCD level by pending changes to those resources, customers can submit VM, Storage and VM-level network provisioning requests through the API or API-based tools such as IonosCTL. This does not announce restoration of the underlying network services.
- date: Dec 7, 2026, 10:29 UTC
  title: Cluster creation still pending; next update due by 17:00 UTC
  body: IONOS still has new Kubernetes cluster creation under restoration. Both this report and the 10:26 UTC network report now promise an update by 17:00 UTC on December 7, not service restoration by that time.
- date: Dec 7, 2026, 16:28 UTC
  title: Internal VPN Gateways start up ahead of customer recovery
  body: IONOS is bringing up its first internal VPN Gateways in preparation for the recovery rollout. It will announce customer-facing VPN or underlying-network improvements when available; none is confirmed in this update. The next regular network update is December 8 at 11:00 UTC.
- date: Dec 8, 2026, 09:02 UTC
  title: Most VPN Gateways reported recovered
  body: IONOS says most VPN Gateways recovered overnight and downgrades the service incident severity. This is partial service recovery, not confirmation that every gateway, NAT Gateway, Load Balancer or Kubernetes cluster-creation operation is restored. It does not close the security investigation or supersede customer credential/certificate rotation, configuration validation and manual reconnection instructions.
checklist:
- title: Review the account-holder notifications and ask for your scope
  hint: Independently open IONOS’s original newsroom FAQ and status advisory. Check the registered contact address, generic/shared mailboxes and spam folder. IONOS says it directly informed affected account holders and sends specific required actions individually; obtain your own instructions rather than treating the provider’s group-wide customer total as an affected count.
- title: Verify credential recovery and inspect your own systems
  hint: IONOS reports precautionary password resets and ongoing platform credential/key renewal. Follow your verified individual notice through the usual account/support route, and ask which customer-system access was observed and which logs or credentials need review. Platform rebuilding does not prove every customer system is clean; customer-data reading/exfiltration and possible changes remain under investigation. Do not infer confirmed theft of every VPN key or all hosting data.
- title: Prepare the managed VPN reconnection safely
  hint: Open https://status.ionos.cloud/incidents/5wm6hxsyvsmf and your verified IONOS instructions. The December 5 update asks customers to rotate credentials and certificates in use, validate the VPN configuration, then reconnect tunnels themselves. Tunnels will not reconnect automatically. IONOS has begun sending customer instructions; verify your own notice, without assuming every customer has received it. The December 6 20:43 UTC notice says these steps can be carried out once IONOS has recovered the service on its side; do not attempt managed reconnection merely because instructions arrived. VPN Gateway and Load Balancer IP assignments are expected to remain, so verify the actual assignments and configuration before switching routes. Provisioning jobs depending on VPN or underlying network services may still fail during recovery. Keep the interim setup until the managed connection has been validated, then follow the guide’s route/resource cleanup steps. The December 8 09:02 UTC report says most VPN Gateways have recovered; verify your own gateway is ready before carrying out reconnection steps. A service-severity downgrade does not establish full recovery or final security clearance.
- title: Use the vendor’s interim VPN guide only for affected connectivity
  hint: If the managed VPN outage affects you, review https://s3.eu-central-3.ionoscloud.com/vpngwmanual/index.html for site-to-site, VDC-to-VDC or client-to-site setup. It needs an existing VDC, ionosctl/jq, SSH keys and a dedicated non-admin token with required resource permissions. Use fresh tunnel keys, non-overlapping subnets, per-NIC tunnel-port rules and static routes on each participating VM; account for OS forwarding/firewalls, test from a non-gateway VM and plan cleanup after managed service returns. The guide is an interim connectivity procedure, not a security fix or evidence old keys were stolen.
- title: Track restoration and reject phishing
  hint: Use https://status.ionos.cloud/incidents/3pxl5h24h79m and the linked service-detail reports, not just green component badges. The December 6 20:43 UTC update says IONOS no longer expects even the first VPN Gateways to recover that day; the earlier 22:00 UTC target is superseded. The December 7 10:26 UTC report still has VPN, NAT Gateway and Load Balancer functionality under restoration. The December 7 16:28 UTC network update reports the first internal VPN Gateways starting up for the recovery rollout, without confirming customer-facing improvements. Its next regular update is December 8 at 11:00 UTC, replacing the network report’s December 7 17:00 UTC deadline; this is not a restoration promise. Internal gateway preparation and the API provisioning route below do not mean network-service restrictions have been lifted. IONOS warns all customers about phishing; independently verify reset/support messages. Its notice says customers acting as data controllers assess their own notification duties with available IONOS information; do not assume the provider’s reports discharge your own assessment.
- title: Verify Kubernetes recovery changes and logging availability
  hint: Check https://status.ionos.cloud/incidents/8pzb4n5kmcnl . IONOS says changes to the cluster-admin ServiceAccount on December 3–4 are expected recovery work; verify your change against that notice, without treating every admin change as benign. The December 3 report says API audit logs were unavailable, so confirm current availability with support and retain other available logs. The December 6 10:09 UTC update says existing-cluster management should be restored, while new-cluster creation remains disabled. The December 7 10:29 UTC update still has new-cluster creation under restoration, with the next update due by 17:00 UTC that day rather than the earlier 11:00 UTC deadline. No newer cluster-creation update was present at this check, so the stated update deadline is not evidence of recovery. Validate existing-cluster operations in your environment and wait for an explicit new-cluster recovery notice before relying on that function.
- title: Use the API route only for the documented VDC provisioning blockage
  hint: 'If pending VPN, NAT Gateway or Load Balancer changes block provisioning at the Data Center Designer (DCD) level, IONOS’s December 7 update permits submission of requests for VMs, Storage and VM-level network resources through the API or an API-based tool such as IonosCTL. Follow the linked official CLI documentation at https://docs.ionos.com/cloud/tools-cli and use your normal authorized account workflow. This is limited to the specified requests: it does not restore VPN tunnels, NAT/Load Balancer functionality or Kubernetes cluster creation, or guarantee every dependent job succeeds. Retain the credential/certificate rotation, configuration validation and manual VPN reconnection steps above.'
sources:
- name: IONOS original December 3 statement and complete FAQ
  url: https://www.ionos.de/newsroom/news/angriff-durch-cyberkriminelle-bei-ionos-schutzmassnahmen-fuer-kunden-eingeleitet/
  primary: true
  says: Confirms platform credential/configuration access, some customer-system access, approximate detection, resets/key renewal/rebuild, individual notices, affected service categories and unresolved customer-data scope.
- name: IONOS original security incident detail
  url: https://status.ionos.cloud/incidents/3pxl5h24h79m
  primary: true
  says: 'December 3 at 15:00 UTC: unauthorized public-cloud access, precautionary restrictions, customer notification and ongoing investigation; links the detailed company FAQ.'
- name: IONOS original VPN disruption history
  url: https://status.ionos.cloud/incidents/5wm6hxsyvsmf
  primary: true
  says: November 29 outage, December 4 validation and December 5 at 20:42 UTC recovery plan with estimated December 6 availability, credential/certificate rotation, settings validation and manual tunnel reconnection. The December 6 10:25 UTC update still prepares configuration communications and gradual VPN recovery, with NAT/Load Balancer recovery approaches being aligned. December 6 at 20:43 UTC supersedes that day’s recovery expectation, begins customer instructions and promises an update by December 7 11:00 UTC. December 7 at 10:26 UTC adds an API-based submission path for specific DCD-blocked VDC provisioning while VPN/NAT/Load Balancer recovery continues; the next update deadline becomes 17:00 UTC that day. An outage timestamp is not an intrusion timestamp. December 7 at 16:28 UTC adds internal VPN Gateway startup preparation, no confirmed customer-facing improvement and the next regular network update on December 8 at 11:00 UTC.
- name: IONOS original self-managed interim VPN guide
  url: https://s3.eu-central-3.ionoscloud.com/vpngwmanual/index.html
  primary: true
  says: Setup prerequisites, scoped token, fresh keys, per-NIC firewall, per-VM static routes, non-overlapping subnets, testing and cleanup. No vendor scripts were executed.
- name: December 2 German reporting of the company confirmation
  url: https://www.teltarif.de/ionos-cyberangriff-cloud-vps-stoerung/news/108205.html
  says: Establishes public reporting by December 2, relaying IONOS’s statement to heise. Used for disclosure chronology, not as independent technical corroboration or proof of anonymous key-theft claims.
- name: IONOS complete original Managed Kubernetes incident history
  url: https://status.ionos.cloud/incidents/8pzb4n5kmcnl
  primary: true
  says: Reports maintenance-related API audit-log unavailability, registry reactivation, staged control-plane recovery estimates and expected December 3–4 cluster-admin ServiceAccount changes. December 6 10:09 UTC reports existing-cluster management restored, with new-cluster creation still disabled. December 6 at 20:45 UTC still has cluster creation pending and promises an update by December 7 11:00 UTC. December 7 at 10:29 UTC still has cluster creation pending and sets the next update deadline to 17:00 UTC. No final security clearance or audit-log restoration confirmation.
- name: IONOS official CLI introduction
  url: https://docs.ionos.com/cloud/tools-cli
  primary: true
  says: Introduces IonosCTL as an API-authenticated resource-management tool. Linked from the December 7 incident update for the specific provisioning workaround; CLI documentation is not proof of service restoration. No CLI or vendor script was executed.
- name: IONOS VPN Gateway December 8 recovery update
  url: https://status.ionos.cloud/incidents/5wm6hxsyvsmf
  primary: true
  says: At 09:02 UTC, reports that most VPN Gateways recovered overnight and lowers the operational incident severity. Does not confirm every gateway or other service recovered, withdraw customer rotation/reconnection steps or close security remediation. Same original incident history.
---

IONOS’s intrusion was publicly reported by December 2; its detailed December 3 statement confirms unauthorized access to **credential and configuration data in parts of its platform**, plus access to some customers’ systems. This confirmed cloud-platform and customer-system intrusion supports L4, without implying that every hosted customer was affected or that a mass data theft is established.

Detection was in the second half of November, while the initial intrusion time remains under investigation. VPN disruptions began November 29; an operational outage does not date the attack or prove each concurrent incident has the same cause. IONOS describes restrictions affecting Public Cloud and selected Bare-Metal/VPS products, direct customer notices, password resets, ongoing key/credential renewal and rebuilding central components from a checked system state.

Whether customer data was read or extracted remains unresolved. IONOS reports no current indication of encryption, deletion or sabotage, but continues checking for changes to data or components. Its disclosures do not substantiate anonymous claims that every VPN key was stolen or all identity management was taken over, nor provide a customer total, CVE, final forensic report or compensation scheme. It is working with BSI, police and privacy authorities.

The December 4 VPN report says provisioning maintenance is complete but gateway infrastructure still needs validation; managed VPN remains unavailable with no reliable restoration time. The provider’s self-managed VPN guide is an interim option with fresh keys, scoped credentials, route/firewall prerequisites, testing and eventual cleanup. It is not a declaration that security remediation or customer recovery is complete.

At 20:42 UTC on December 5, IONOS announced a gradual VPN recovery plan as key Kubernetes control-plane functions were about to return, alongside intended removal of NAT Gateway and Load Balancer restrictions. It estimated availability by 22:00 UTC on December 6. Customers must rotate credentials and certificates in use, validate settings and reconnect VPN tunnels manually; IP assignments are expected to remain for VPN Gateways and Load Balancers. Configuration sharing is planned, and dependent provisioning jobs may still encounter problems. This plan supersedes the earlier absence of an estimate, without establishing completed recovery or proving that every old credential was stolen.

The linked Kubernetes history adds operator guidance: API audit logs were reported unavailable during maintenance on December 3. On December 5 the registry was reactivated, then control-plane recovery began with US locations, with Europe to follow. Node-pool management had a four-hour estimate; new-cluster creation would follow later. These are staged recovery reports, not confirmation every operation is restored. IONOS also identifies December 3–4 changes to the `cluster-admin` ServiceAccount as expected recovery work. Verify the specific change against its notice; this does not clear unrelated administrative activity or establish that audit logging has returned.

At 10:09 UTC on December 6, IONOS reported that customers should again be able to fully manage **existing Kubernetes clusters**, while **new-cluster creation remains disabled**. This updates the earlier control-plane recovery estimate; it does not confirm that API audit logging has returned or that the intrusion investigation is complete. At 10:25 UTC, the VPN report still expected gradual recovery that day and said customer communications with current configurations were being prepared. NAT Gateway and Load Balancer recovery approaches were still being aligned. Neither configuration delivery nor full network-service restoration was confirmed; the next regular update was planned for 17:00 UTC.

**Later December 6 update:** At **20:43 UTC**, IONOS said identified blockers had delayed VPN Gateway recovery and the first gateways were **no longer expected to return that day**. This supersedes the earlier December 6 22:00 UTC estimate. Instructions have started going to VPN Gateway customers, but the provider says to carry out those steps once its own service recovery is complete; receiving a notice is not proof the gateway is ready. At **20:45 UTC**, the Kubernetes report still had new-cluster creation pending. Both reports promise the next update by **December 7 at 11:00 UTC**, not restoration by that time. Existing-cluster management remains reported restored, while audit-log availability, full network-service recovery and final security remediation remain unconfirmed.

**December 7 update:** At **10:26 UTC**, IONOS offered a limited provisioning route: customers whose VDC provisioning is blocked in DCD because of pending VPN, NAT Gateway or Load Balancer changes can submit VM, Storage and VM-level network requests through the API or API-based tools such as IonosCTL. The provider is still restoring those network services. At **10:29 UTC**, Kubernetes cluster creation also remained under restoration. Both reports now promise an update by **17:00 UTC on December 7**, superseding the previous update deadline without supplying a restoration target. This does not change the VPN credential/certificate rotation, settings validation and manual reconnection requirements, or establish audit-log recovery or final remediation.

**December 7, 16:28 UTC:** IONOS is bringing up the first **internal** VPN Gateways to prepare the recovery rollout. It promises a separate update when customer-facing VPN or underlying-network improvements are available; this is not such a restoration announcement. The next regular **network** update is **December 8 at 11:00 UTC**. The Kubernetes history still has no newer cluster-creation notice beyond 10:29 UTC; its earlier update deadline does not establish recovery. All customer credential, configuration and reconnection steps remain necessary.

**December 8, 09:02 UTC:** IONOS reports that **most VPN Gateways recovered overnight** and lowers the service incident severity. This is a customer-facing recovery update beyond the December 7 internal-gateway preparation. Verify your own gateway before rotating credentials/certificates, validating settings and manually reconnecting under the existing instructions. The report does not establish that every gateway, NAT Gateway or Load Balancer is restored; the Kubernetes history still has no newer cluster-creation confirmation. No audit-log restoration, completed data-theft assessment or final security remediation is announced. The service-severity change does not change this incident’s security assessment.
