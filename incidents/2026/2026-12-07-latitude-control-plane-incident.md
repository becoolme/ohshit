---
title: Latitude.sh confirms five compromised servers as API and portal access partly return
level: 4
date: '2026-12-07'
updated: '2026-12-09'
tags: [Latitude.sh, Megaport, cloud, credentials]
summary: Megaport confirms five compromised physical servers among 20 accessed, after reviewing logs for about 13,000 of more than 16,000 customer servers. A limited customer-information database appears accessed. APIs and the portal are back with limitations; VM recovery is not confirmed. Customers must still change root passwords, review SSH keys and rotate secrets.
splash: Latitude.sh customers, including operators keeping application credentials or signing keys on hosted servers.
wipe: Change root passwords, inspect SSH keys, rotate server secrets and monitor accounts; ask Latitude.sh to confirm your server’s exposure.
inTheWild: 'yes'
inTheWildNote: Megaport confirms five physical servers compromised; remaining-server analysis continues.
cves: []
fixed: []
timeline:
- date: Dec 7, 15:16 UTC
  title: Latitude.sh takes its API offline
  body: Dashboard, CLI and Terraform access also become unavailable, blocking deployments, reinstalls and power actions. The notice says running servers remain online.
- date: Dec 7, 20:50 UTC
  title: Virtual machines to be temporarily turned off
  body: Latitude.sh later confirms VM access is suspended; running bare-metal servers remain online.
- date: Dec 8, 01:16 UTC
  title: Provider publishes urgent security precautions for all customers
  body: Change root passwords, check SSH keys for unexpected entries, rotate secrets on servers and monitor account/server activity. The security precautions follow the December 7 public platform-incident notice.
- date: Dec 8, 10:17 UTC
  title: External cybersecurity firm joins forensic investigation
  body: VM, API and control-plane restoration continues. Megaport’s separate core network remains operational.
- date: Dec 9, 00:35 UTC
  title: Preliminary analysis confirms customer-server compromises
  body: The status update reports about 13,000 of more than 16,000 active customer servers reviewed, 20 physical servers accessed and five compromised. A back-office database with limited customer information appears accessed; known impacted customers have been notified. Megaport’s December 9 ASX filing says remaining-server analysis continues, credentials were reset as a precaution, monitoring was enhanced and ACSC was notified.
- date: Dec 9, 05:47 UTC
  title: APIs and portal return with functionality limitations
  body: Latitude.sh reports systematic restoration and says APIs and its portal are back online with some functionality limitations while investigations continue. This is not confirmation of full control-plane or VM recovery, completed forensics or revoked customer secrets.
checklist:
- title: Change root passwords and inspect authorized SSH access
  hint: Follow Latitude.sh’s advice for all customers. Use your established server access path to change the root password and inspect root and other privileged users’ authorized_keys files for unexpected entries. Preserve suspicious entries and authentication logs for investigation before removing unauthorized access; request help through Latitude.sh’s known support channel if management access is unavailable.
- title: Rotate secrets held on hosted servers
  hint: Inventory API tokens, database passwords, service credentials and signing keys stored or usable on the hosts. Revoke or replace exposed credentials through their issuing systems from a trusted environment, then update dependants and verify old credentials no longer work. For validator or wallet keys, follow the relevant network’s authority/key replacement procedure; this notice does not establish wallet theft or a loss total.
- title: Monitor accounts and preserve evidence
  hint: Check server authentication logs and account activity for unexpected logins, new SSH keys and credential use. Retain timestamps and affected server identifiers and ask Latitude.sh whether your servers were among those accessed or compromised. The provider has not published technical IoCs or an entry mechanism; an anomaly alone does not prove compromise, and a still-running server does not establish integrity. As defensive follow-up for a confirmed compromised host, preserve evidence, coordinate isolation and recovery with the provider, and rebuild from a trusted image before reintroducing replacement secrets; a password change alone does not remove an implant.
- title: Verify recovery and your individual notification
  hint: Independently open https://status.latitude.sh/ and use the provider’s established support channel for urgent access needs. API, dashboard, deploy automation, IPMI, remote access, VM and private-network components are listed in the incident. The December 9 05:47 UTC update restores APIs and the portal with limitations, without confirming VM recovery or listing the available functions. Verify the specific operation you need; do not assume a generic regional operational badge means full recovery, or that notification of currently known impacted customers completes the investigation.
sources:
- name: Latitude.sh complete incident history and customer precautions
  url: https://status.latitude.sh/
  primary: true
  says: December 7 disruption, December 8 urgent credential/SSH guidance and external forensics, and December 9 preliminary server/database findings. Active bare metal remains operational; December 9 05:47 UTC restores APIs/portal with limitations, without confirming VM restoration.
- name: Megaport December 9 ASX security-incident announcement
  url: https://announcements.asx.com.au/asxpdf/20261209/pdf/077n3ls9tdxg8n.pdf
  primary: true
  says: Confirms five compromised servers among 20 accessed, review of about 13,000 of more than 16,000 servers with remaining analysis ongoing, possible limited customer-database access, notification, credential resets, monitoring and ACSC report. Same corporate evidentiary origin as the status page.
---

Latitude.sh’s parent Megaport confirms that hosted infrastructure was compromised. Its preliminary review found **20 physical servers accessed, including five compromised**, after examining logs for approximately 13,000 of more than 16,000 active customer servers. Those are server counts, not affected-customer totals. Remaining-server analysis and forensics continue. Confirmed customer-server compromise warrants L4; no exploited vulnerability or fixed software version has been identified.

A back-office database containing limited customer information **appears to have been accessed**. The provider does not specify the fields, record count or confirmed exfiltration. Customers currently known to be impacted have been notified, which does not establish that every potentially affected customer has been identified.

The public incident notice began December 7, the disclosure date used here; the provider added explicit security precautions on December 8 and compromise findings on December 9. Early status notices said running bare-metal services were unaffected; the later investigation confirms some physical servers were compromised. Continued operation is distinct from confidentiality or integrity. All active bare metal remains operational. At **05:47 UTC on December 9**, Latitude.sh reports APIs and its portal back online with some functionality limitations while investigations continue. The update does not identify restored functions or confirm VM recovery; the earlier restrictions remain part of the history, not a claim that the API is still entirely offline. The separately operated Megaport Network is reported unimpacted.

The company isolated platform components, reset authentication keys and credentials as a precaution, enhanced monitoring, engaged external specialists and notified the Australian Cyber Security Centre. Customers still need to follow the separate root-password, SSH-key and server-secret advice. Root cause, entry conditions, individual exposure, final recovery time and any financial losses remain undisclosed. Reports of crypto-wallet losses are not treated here as a verified loss total or proof of a platform-wide wallet compromise.
