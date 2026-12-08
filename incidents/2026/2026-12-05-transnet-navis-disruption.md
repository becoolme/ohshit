---
title: Transnet isolates NAVIS after malware detection, disrupting five container terminals
level: 4
date: '2026-12-05'
updated: '2026-12-08'
tags: [Transnet, ports, malware, service disruption]
ecosystems: []
summary: Transnet reports vessel loading and offloading resumed at all container terminals, with operations at about 70% capacity after NAVIS isolation. Customer links and integrations are still being restored; force majeure remains. Durban Gateway Terminal was unaffected. The company says no data compromise has been detected.
splash: Customers using Transnet's five affected container terminals; Durban Gateway Terminal uses separate systems and is unaffected.
wipe: Confirm terminal-specific arrangements directly, prioritise refrigerated cargo and wait for official customer-link restoration notices.
inTheWild: 'yes'
inTheWildNote: Transnet confirms malware detection, server isolation and operational disruption.
oneLiner: Containing malicious software in a shared terminal operating system interrupts cargo operations while services are restored in stages.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Malware detected; affected servers quarantined
  body: Transnet's December 5 statements date detection to Friday afternoon. Its initial assessment finds no data compromise; external response specialists assist.
- date: Dec 5, 2026
  title: Transnet publishes initial incident and containment statements
  body: The company confirms malicious activity, continuity measures and ongoing analysis of scope and corrective actions. Separately operated Durban Gateway Terminal is unaffected.
- date: Dec 6, 2026
  title: Force majeure declared after extended NAVIS downtime
  body: The company confirms operational impact at five container terminals and prioritises refrigerated containers with terminal-specific customer arrangements. Its latest assessment still reports no company-data compromise.
- date: Dec 7, 2026
  title: NAVIS recovery work completed; staged service restoration begins
  body: Transnet says technical recovery efforts are complete, with internal functionality being restored first, starting at Durban Container Terminal Pier 1 and activating two terminals at a time. Pier 1 was handed over to operations early that morning; each stage requires checks. Customer-facing links will be re-enabled only after all terminals are restored and stability confirmed, with direct customer notification. The notice's planned Pier 1 operating time has no timezone and does not confirm completion.
- date: Dec 8, 2026
  title: All container terminals resume vessel handling at partial capacity
  body: Transnet reports vessel loading and offloading at all container terminals and approximately 70% container-operation capacity. Named operational facilities include Durban Pier 1, Cape Town, Ngqura and Port Elizabeth container terminals, plus Durban and Cape Town multipurpose terminals. Customer links and third-party integrations remain under restoration; force majeure and continuity measures remain in place. Cybersecurity teams report no detected data compromise.
checklist:
- title: Confirm your terminal and refrigerated-cargo arrangements
  hint: Use your established terminal or shipping contact to obtain the terminal-specific continuity arrangements described in Transnet's December 6 statement. Refrigerated containers are prioritised. Confirm collection, delivery and handling instructions before dispatch; do not assume Durban Gateway Terminal's separate unaffected system means other Durban facilities are working normally.
- title: Wait for direct confirmation of customer-link restoration
  hint: The December 7 statement restores internal NAVIS functions before customer-facing links. The December 8 statement reports vessel handling resumed at all container terminals at about 70% overall capacity, while customer links and third-party integrations are still being restored; force majeure and continuity measures remain in place. Check Transnet's Media Centre and your known terminal contact for direct availability notices. Technical recovery or a planned operating time does not establish that all five terminals or external portals are fully operational. Continue agreed continuity procedures until your own service is confirmed.
- title: Keep security and operational clearance together
  hint: Operators should follow their authorised incident-response process, preserve relevant system and access records, and coordinate with Transnet's response teams before reconnecting isolated dependencies. Transnet requires system recovery, stability and data-integrity checks before bringing further terminals online. Do not bypass isolation simply to restore a customer connection; no public customer-side patch or universal reconnect command is supplied.
- title: Track the investigation through official statements
  hint: Follow the Transnet Media Centre for recovery and scope changes. The company currently reports no company-data compromise, but its investigation remains ongoing. It has not published a malware family, entry flaw, CVE, public attack indicators, ransom demand or quantified cargo/revenue loss. Verify unusual incident-related instructions through an existing contact and retain disruption records for your own continuity review.
sources:
- name: Transnet initial malware-detection statement
  url: https://www.transnet.net/getFile.ashx?id=36152
  primary: true
  says: December 5 statement dates malware detection to Friday afternoon, confirms quarantine, interim no-data-compromise assessment, external responders and separate unaffected Durban Gateway Terminal.
- name: Transnet containment and investigation update
  url: https://www.transnet.net/getFile.ashx?id=36189
  primary: true
  says: December 5 confirms containment, ongoing scope and corrective-action analysis and business continuity during safe restoration.
- name: Transnet force-majeure statement
  url: https://www.transnet.net/getFile.ashx?id=36220
  primary: true
  says: December 6 identifies NAVIS isolation, five affected container terminals, extended downtime, refrigerated-container priority and terminal-specific arrangements; no company-data compromise in its latest assessment.
- name: Transnet phased NAVIS restoration statement
  url: https://www.transnet.net/getFile.ashx?id=36243
  primary: true
  says: December 7 reports completed technical recovery efforts, staged internal restoration starting with Pier 1, two terminals at a time, stability/data-integrity checks and later customer-link restoration with direct notification. No timezone accompanies its planned operating time.
- name: Transnet December 8 container-operations recovery statement
  url: https://www.transnet.net/getFile.ashx?id=36258
  primary: true
  says: Reports vessel loading/offloading resumed at all container terminals and approximately 70% capacity, lists operating container/multipurpose terminals, and retains force majeure while customer links/integrations and final stability checks remain pending. Teams report no detected data compromise.
---

Transnet Port Terminals first publicly confirmed the incident on December 5, after detecting malware the previous afternoon. Precautionary isolation of its NAVIS terminal operating system caused extended disruption at **five container terminals**, prompting force majeure on December 6. The company confirms malware and disruption to port infrastructure. This does not establish a vulnerability in all NAVIS deployments or an attack on the software supplier.

The independently operated **Durban Gateway Terminal remains unaffected** because it uses separate systems. Transnet prioritises refrigerated containers and makes arrangements with customers at each terminal. Its December 7 statement distinguishes completed technical recovery work from **phased restoration of operational functionality**, beginning with internal services at Durban Container Terminal Pier 1, which it says was handed over to operations early that morning. Its unzoned planned operating time is not evidence that this or every terminal has resumed full operations. Customer-facing links remain contingent on restoration of all terminals and confirmed stability.

Transnet says its assessments indicate that early containment prevented company-data compromise; this is the company's interim finding, not completed independent forensics. It has not disclosed the intrusion method, malware family, extortion demand, public indicators or a loss total. Customers should obtain terminal-specific instructions through established contacts and await direct confirmation before relying on restored external services.

**December 8 operational update:** Transnet says all container terminals have resumed vessel loading and offloading, with container operations at **approximately 70% capacity**. It identifies Durban Container Terminal Pier 1, Cape Town, Ngqura and Port Elizabeth container terminals, and the Durban and Cape Town multipurpose terminals as processing cargo. Verification of performance, stability and data integrity preceded operational handover. Teams are still restoring **third-party integrations and customer-facing links**; force majeure and business-continuity measures remain in effect pending final restoration and operational stability. Its cybersecurity teams report that no data compromise has been detected. These are company-reported recovery and investigation findings, not evidence of full capacity, completed external-service recovery or final independent forensic closure.
