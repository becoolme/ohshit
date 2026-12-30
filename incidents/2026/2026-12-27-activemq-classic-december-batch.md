---
title: ActiveMQ Classic fixes 17 flaws; reachable WebSocket connectors allow pre-authentication RCE
level: 3
date: '2026-12-27'
tags:
- ActiveMQ
- WebSocket
- JMS
- LDAP
ecosystems:
- java
summary: Apache fixes 17 ActiveMQ Classic flaws in 5.19.13 and 6.4.1. Enabled, reachable WS/WSS connectors permit pre-authentication RCE; old activemq.xml files can retain exposed listeners. Review wildcard-subscription plugins and transaction limits after upgrading. The active 6.3.x line has no listed fixed patch; exploitation is not confirmed.
splash: Classic brokers with reachable WS/WSS for RCE; other flaws depend on LDAP, TLS, ACLs, durable subscriptions, clients or transactions.
wipe: Upgrade to 5.19.13 or 6.4.1; restrict WS/WSS now. Review retained config, opt-in wildcard controls, transaction limits and affected client libraries.
inTheWild: unknown
inTheWildNote: No confirmed exploitation in the checked vendor/CISA material.
cves:
- id: CVE-2026-149118
  name: Pre-authentication WebSocket remote execution
  description: A reachable enabled WS/WSS connector can load attacker-controlled broker configuration before authentication. The RCE range is 5.14.0–5.19.12 and 6.0.0–6.4.0.
- id: CVE-2026-149112
  name: LDAP login bypass with a missing filter
  description: LDAPLoginModule or EncryptableLDAPLoginModule can accept a username without checking credentials when userSearchMatching is missing or empty; this does not grant LDAP groups or bypass group-based destination ACLs by itself.
- id: CVE-2026-149146
  name: Wildcard durable subscription read bypass
  description: An authenticated subscriber can receive unauthorized topics when a wildcard durable subscription is attached or reactivated. The reactivation case needs the opt-in WildcardAuthorizationPlugin as well as the upgrade.
- id: CVE-2026-153094
  name: Wildcard destination write bypass
  description: An authenticated client with limited write access can publish beyond its allowed scope because an overlapping grant is accepted for a broader wildcard pattern.
- id: CVE-2026-154346
  name: Composite destination write bypass
  description: An authenticated publisher can bypass per-component write checks with SimpleAuthorizationMap backed by a plain DestinationMap. DefaultAuthorizationMap is not affected by this issue.
- id: CVE-2026-155805
  name: Writing after permission revocation
  description: An authenticated custom OpenWire client can continue writing to a previously permitted destination while its connection stays open and it can still write elsewhere. The standard JMS client does not send these messages; read permissions are unaffected.
- id: CVE-2026-148989
  name: TLS client-certificate bypass after handshake failure
  description: Blocking SSL transport can keep processing after an initial handshake fails with a Java Error. Required client certificates may be bypassed, while other broker authentication and authorization controls still apply.
- id: CVE-2026-154292
  name: Blocking transport ignores required client certificates
  description: Blocking TLS transports such as ssl:// and mqtt+ssl:// can accept clients without required certificates; the announcement highlights 5.19.12 and 6.4.0. Its NIO exclusion applies to this issue, not the entire batch.
- id: CVE-2026-154290
  name: TLS context changes after connector administration
  description: In 6.4.0, stopping and restarting a connector through JMX/Jolokia can lose stricter TLS requirements. This is a connector administrative-operation prerequisite, not a universal authentication bypass.
- id: CVE-2026-148953
  name: Client deserialization allowlist bypass
  description: Applications deserializing crafted ObjectMessage or ObjectStreamWireFormat data can accept otherwise disallowed proxy interfaces. Impact depends on the receiving application classpath and initialization code.
- id: CVE-2026-148904
  name: KahaDB durable subscription identity collisions
  description: An authenticated client permitted to create durable subscriptions can delete another subscription even on a topic it cannot access. Receiving another subscription’s pending messages requires read access to that topic, but not authorization for the other client ID.
- id: CVE-2026-142467
  name: KahaDB multibyte identifier denial of service
  description: A client permitted to create durable topic subscriptions can exceed the persistence byte limit with multibyte identifiers; the default I/O error handling can shut down the broker.
- id: CVE-2026-147401
  name: Pre-authentication OpenWire recursion
  description: A peer reaching OpenWire can trigger StackOverflowError before authentication with nested exception causes. The announcement describes closure of the offending connection, not confirmed broker-wide termination.
- id: CVE-2026-151882
  name: Local transaction ownership bypass
  description: An authenticated client that obtains another connection’s ephemeral local transaction identifiers can access that connection’s transactions.
- id: CVE-2026-151800
  name: Prepared XA transaction ownership bypass
  description: An authenticated client that obtains in-flight transaction identifiers can access other users’ prepared XA transactions.
- id: CVE-2026-151796
  name: Unlimited open transactions exhaust memory
  description: An authenticated application can exhaust heap by opening transactions. The update adds configurable broker-wide and per-connection limits; those limits must be configured.
- id: CVE-2026-158212
  name: Connection identifier takeover
  description: A client that knows active connection identifiers can spoof them during connection attempts and close other clients’ connections before authentication completes.
fixed:
- product: ActiveMQ Classic 5.19.x and affected client components
  version: 5.19.13
  status: Available; review retained configuration and opt-in controls
- product: ActiveMQ Classic 6.4.x and affected client components
  version: 6.4.1
  status: Available; review retained configuration and opt-in controls
- product: ActiveMQ Classic 6.3.x
  version: none
  status: Listed active, but no fixed 6.3 patch is established; move to 6.4.1
- product: Inactive older 5.x/6.x release lines
  version: none
  status: Migrate to a fixed release after Java/JMS compatibility checks
timeline:
- date: Dec 25, 2026
  title: Fixed releases become available
  body: Apache’s download page dates 5.19.13 and 6.4.1 to this day; release availability precedes the public CVE batch.
- date: Dec 27, 2026
  title: Apache publishes the 17-CVE batch
  body: Apache CNA records publish the WebSocket RCE, LDAP/TLS/authorization, client and denial-of-service issues. The older CVE-2026-144427 correction is not counted as a new disclosure in this batch.
checklist:
- title: Check the effective configuration and stop unneeded WS/WSS access
  hint: Find the configuration actually loaded by each broker, including conf/activemq.xml, imported files and container-mounted copies. Inspect every ws:// or wss:// transportConnector, bound address, firewall, reverse proxy and load balancer path. Disable unused connectors, restart/apply the supported change and verify the listener is gone with ss -ltnp or lsof -nP -iTCP -sTCP:LISTEN. Port 61614 is an old shipped example, not the only possible port. Broker login and destination ACLs do not stop this pre-authentication path. Restrict necessary connectors to trusted clients while upgrading; this does not mitigate the other sixteen issues.
- title: Upgrade brokers and affected application libraries, checking Java/JMS
  hint: Use Apache’s official downloads and verify ASC signatures or SHA512 checksums. Back up persistent data and configuration using your recovery procedure, and validate the upgrade before production. Target 5.19.13 or 6.4.1 across all broker instances; inspect embedded org.apache.activemq dependencies and upgrade affected client libraries too, especially ObjectMessage/deserialization consumers. Apache lists Java 11/17/21 for 5.19.13 and 17/21/25 for 6.4.1. The 5.19 broker supports Javax JMS 1.1, while its clients have Javax JMS 1.1/Jakarta JMS 2 variants. The 6.4 broker lists Jakarta JMS 2/3.1 (partial), and its clients Jakarta JMS 2/3.1; test the actual client and broker API combination before migrating. Active 6.3.3 remains within the affected 6.x range; no fixed 6.3 patch is listed. Verify the running version, not only the downloaded archive.
- title: Enable the additional wildcard-subscription control
  hint: For CVE-2026-149146, the upgrade checks new-topic attachment but reactivation also needs WildcardAuthorizationPlugin. In the broker plugin configuration, enable wildcardAuthorizationPlugin with its required map, alongside the existing AuthorizationPlugin; it is not installed automatically by upgrading. Deny wildcard subscriptions where unnecessary. Where required, allow only patterns for which the role may read every matching topic, including future topics. Test denied-topic access and durable-subscription reconnects with representative low-privilege test accounts in staging; do not replace destination ACLs with the new plugin.
- title: Configure open-transaction limits rather than leaving them disabled
  hint: The fixed BrokerService exposes maxOpenTransactions and maxOpenLocalTransactionsPerConnection; both default to -1, which disables the check. Set workload-appropriate positive values in the effective broker configuration and verify they take effect. The first is broker-wide and counts local/XA transactions; the second limits local transactions per connection, not XA branches. Test normal workloads and transaction recovery before rollout. Merely installing the new binary does not configure these resource limits.
- title: Retest LDAP, TLS and authorization after the upgrade
  hint: Review LDAPLoginModule/EncryptableLDAPLoginModule and require a valid nonempty userSearchMatching. Verify failed logins are rejected and group-based destination ACLs remain enforced. Test that connectors requiring client certificates reject clients without them, including after JMX/Jolokia connector stop/start. The blocking-transport NIO exclusion is issue-specific. Review SimpleAuthorizationMap versus DefaultAuthorizationMap, composite/wildcard grants and write-permission revocation; retest representative publish/subscribe and XA/local transaction ownership cases in staging.
- title: Investigate prior exposure without assuming a patch removes an intruder
  hint: Preserve the broker’s configured logs, service journal, effective configuration and proxy/TLS records. Review unexpected children or outbound connections of the broker Java process and unauthorized configuration/message-access changes. Escalate credible compromise through incident response, restore trusted systems and rotate credentials exposed to that process through their issuing services. These are defensive checks, not observed attack indicators. The vendor sources give no attack IP/domain/hash set or victim total; a suspicious event alone is not proof, and no alert does not clear earlier exposure.
sources:
- name: Apache WebSocket RCE announcement
  url: https://activemq.apache.org/security-advisories.data/CVE-2026-149118-announcement.txt
  says: Affected ranges, WS/WSS reachability and pre-authentication requirements; upgrade 5.19.13/6.4.1.
  primary: true
- name: Apache Classic security index
  url: https://activemq.apache.org/components/classic/security
  says: Links the full seventeen-advisory batch. Individual prerequisites and affected components differ; the older 144427 correction is separate.
  primary: true
- name: Apache CNA record for CVE-2026-149118
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/149xxx/CVE-2026-149118.json
  says: Published December 27; Apache calls it critical without a numeric CNA score. CISA ADP records exploitation none on December 29; that is not proof no attack exists.
  primary: true
- name: Apache LDAP announcement
  url: https://activemq.apache.org/security-advisories.data/CVE-2026-149112-announcement.txt
  says: Missing/empty LDAP filter prerequisite; no automatic group grant or group-ACL bypass.
  primary: true
- name: Apache wildcard durable subscription announcement
  url: https://activemq.apache.org/security-advisories.data/CVE-2026-149146-announcement.txt
  says: Upgrade plus opt-in WildcardAuthorizationPlugin for reactivation; role must read all matching current/future topics.
  primary: true
- name: Apache open-transaction announcement
  url: https://activemq.apache.org/security-advisories.data/CVE-2026-151796-announcement.txt
  says: Authenticated heap exhaustion and configurable broker/connection limits.
  primary: true
- name: Apache official download and support matrix
  url: https://activemq.apache.org/components/classic/download/
  says: December 25 releases; Java/JMS compatibility; 6.3.x remains active at 6.3.3 but is not a fixed target.
  primary: true
- name: Apache 5.19.6 shipped connector configuration
  url: https://raw.githubusercontent.com/apache/activemq/activemq-5.19.6/assembly/src/release/conf/activemq.xml
  says: Old 5.19.6/6.2.5 examples enable WS on 0.0.0.0:61614; 5.19.7/6.2.6 comment it out. Retained deployment configuration still needs checking.
  primary: true
- name: Apache 5.19.7 shipped connector configuration
  url: https://raw.githubusercontent.com/apache/activemq/activemq-5.19.7/assembly/src/release/conf/activemq.xml
  says: Old 5.19.6/6.2.5 examples enable WS on 0.0.0.0:61614; 5.19.7/6.2.6 comment it out. Retained deployment configuration still needs checking.
  primary: true
- name: Apache 6.2.5 shipped connector configuration
  url: https://raw.githubusercontent.com/apache/activemq/activemq-6.2.5/assembly/src/release/conf/activemq.xml
  says: Old 5.19.6/6.2.5 examples enable WS on 0.0.0.0:61614; 5.19.7/6.2.6 comment it out. Retained deployment configuration still needs checking.
  primary: true
- name: Apache 6.2.6 shipped connector configuration
  url: https://raw.githubusercontent.com/apache/activemq/activemq-6.2.6/assembly/src/release/conf/activemq.xml
  says: Old 5.19.6/6.2.5 examples enable WS on 0.0.0.0:61614; 5.19.7/6.2.6 comment it out. Retained deployment configuration still needs checking.
  primary: true
- name: Apache 5.19.13 BrokerService limit definitions
  url: https://raw.githubusercontent.com/apache/activemq/activemq-5.19.13/activemq-broker/src/main/java/org/apache/activemq/broker/BrokerService.java
  says: Exact open-transaction property names, default -1 disabling, broker-wide and local-per-connection semantics.
  primary: true
- name: Apache 6.4.1 BrokerService limit definitions
  url: https://raw.githubusercontent.com/apache/activemq/activemq-6.4.1/activemq-broker/src/main/java/org/apache/activemq/broker/BrokerService.java
  says: Exact open-transaction property names, default -1 disabling, broker-wide and local-per-connection semantics.
  primary: true
- name: Apache fixed-release wildcard plugin definition
  url: https://raw.githubusercontent.com/apache/activemq/activemq-6.4.1/activemq-broker/src/main/java/org/apache/activemq/security/WildcardAuthorizationPlugin.java
  says: Plugin XBean name, required map and additive use beside AuthorizationPlugin; 5.19.13 implementation independently checked.
  primary: true
---

Apache publicly disclosed **17 ActiveMQ Classic CVEs on December 27**, after releasing **5.19.13 and 6.4.1 on December 25**. The most urgent is the vendor-rated critical WebSocket issue: a reachable, enabled **WS or WSS connector** can process attacker-selected transport configuration before broker login or destination authorization. Its affected range is **5.14.0 through 5.19.12 and 6.0.0 through 6.4.0**. This entry covers the batch together; it does not assert that all seventeen issues permit unauthenticated code execution or affect every broker.

Apache describes WebSocket as disabled in its standard configuration. That is insufficient to clear an existing installation: the official **5.19.6 and 6.2.5** example files enable WS on **0.0.0.0:61614**, while the **5.19.7 and 6.2.6** examples comment it out. A deployment retaining its old activemq.xml can retain the listener. Inspect the effective configuration and actual network paths, including WSS, proxies and custom ports. Restricting WebSocket does not address the batch’s separate LDAP, TLS, message authorization, transaction or client-deserialization issues.

The other flaws have distinct prerequisites, listed above. They include LDAP modules with a missing search filter, blocking TLS transports or connector administration, authenticated publishers/subscribers with particular ACLs, durable subscriptions, transaction identifiers and applications that deserialize messages. The OpenWire recursion announcement describes closing the offending connection; it should not be inflated into proven broker-wide termination. Client deserialization impact depends on the receiving application’s classpath. The earlier **CVE-2026-144427** corrects an older TLS denial-of-service range and is not counted among these seventeen new disclosures.

**Upgrading alone does not complete every configuration step.** For wildcard durable-subscription reactivation, enable and configure the additive **WildcardAuthorizationPlugin** and keep normal destination ACLs. For open-transaction exhaustion, configure **maxOpenTransactions** and **maxOpenLocalTransactionsPerConnection**: both default to **-1, disabled**, in the checked fixed releases. Choose limits that fit real workloads and test transaction recovery. Confirm required client certificates, failed LDAP logins, revocation and subscription authorization after upgrading.

Apache still labels **6.3.x active**, but lists 6.3.3 as its latest release, within the affected 6.x range. No fixed 6.3 patch is established in the checked material: use the recommended 6.4.1 target rather than equating support status with remediation. Older inactive lines need migration. Check the published Java compatibility and Javax/Jakarta JMS differences, and update affected embedded client libraries as well as the broker.

This is L3 for a mainstream broker with a vendor-confirmed, exposure-dependent pre-authentication execution flaw. The checked vendor/CISA material does **not confirm exploitation or a victim count**. CISA ADP’s December 29 “none” assessment is time-bounded and is not a guarantee that no attacks occurred. No attack infrastructure or malware indicator set is supplied; configuration examples are not attack indicators.
