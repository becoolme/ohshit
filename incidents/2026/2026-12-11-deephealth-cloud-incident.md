---
title: DeepHealth cloud incident interrupts some imaging workflows; patient-data impact remains under investigation
level: 3
date: 2026-12-11
tags: [RadNet, DeepHealth, cloud, service disruption]
summary: RadNet reports a December DeepHealth cloud security incident. Isolation and service shutdowns interrupted some customer and imaging-center workflows; information impact remains under investigation. Its December 11 filing separately describes October eRAD and November integration-server incidents, with potential patient-data exposure.
splash: A limited set of DeepHealth cloud customers and certain RadNet-owned or managed centers; exact services and counts are undisclosed.
wipe: Confirm your affected environment with established support, coordinate verified restoration and preserve workflow and credential-reset records.
inTheWild: unknown
inTheWildNote: Cloud incident confirmed; exploit details and customer/patient data impact remain unknown.
timeline:
  - date: Dec 11, 2026
    title: RadNet discloses cloud containment and separate earlier incidents
    body: The SEC filing reports December cloud isolation and interrupted clinical/workflow operations, with restoration and information-impact assessment ongoing. October older-eRAD access and November integration-server exposure are described separately; no common attack chain is established.
checklist:
  - title: Identify which environment and incident your notice covers
    hint: Ask your existing DeepHealth/eRAD service owner or contract support contact to identify the affected deployment, services and incident month. Compare that answer with your system inventory. The filing distinguishes a December cloud environment, a November on-premise data-exchange integration server and October older-eRAD software at one customer; do not apply one incident’s exclusions or response to every deployment.
  - title: Coordinate restoration through your clinical IT team
    hint: RadNet says it is working directly with affected customers and centers to restore safely. Obtain service-specific instructions through that established route. As a precaution, use your institution’s established downtime procedures, preserve failed-transfer/job identifiers and timestamps, and reconcile queued work with the responsible team before relying on restored interfaces. A reachable portal alone does not establish that every affected workflow has recovered; the filing supplies no restoration deadline.
  - title: Confirm any credential reset against the specific incident
    hint: For the November integration-server incident, the company lists server isolation, service transfer and suspension of potentially exposed credentials pending reset; it does not separately date or order those actions. If your administrator receives a related notice, confirm which credentials require replacement, perform that reset through the issuing system’s trusted controls and update authorized integrations. The filing does not confirm reset completion or establish that all December cloud credentials were stolen. It gives no affected/fixed software versions for the older-eRAD flaw; ask support for your deployment’s verified remediation rather than guessing a version.
  - title: Verify individual information notices and retain records
    hint: Patients can use contact details from their existing imaging-center appointment documents; customer organizations should use their established service contact. Ask whether a notice applies to your own information and retain correspondence. Treat unexpected requests for passwords, payment or identity documents as unverified until independently confirmed. These are precautionary communication steps; the filing does not identify affected people, fields, a final patient count or a compensation process.
sources:
  - name: RadNet December 11 Form 8-K, Item 8.01
    url: https://www.sec.gov/Archives/edgar/data/790526/000168316826009451/radnet_8k.htm
    primary: true
    says: Distinguishes October older-eRAD access, November integration-server containment and December cloud-service disruption. Earlier cases involve potential patient-data exposure; December information impact remains under investigation. Says overall operations/patient-serving ability were not materially disrupted as of the filing. Full original read through the public web reader after ordinary HTTP 403.
---

RadNet’s December 11 filing describes a **December security incident in DeepHealth’s cloud environment**. Isolating environments and taking some services offline interrupted a limited set of DeepHealth customers and certain clinical and workflow operations at RadNet-owned or managed centers. The company is working directly on restoration and is still assessing possible customer or patient information impact. L3 reflects disruption of a healthcare software platform and clinical workflows, rather than a claim of confirmed mass data theft.

The same filing describes **two separate earlier scopes**. In October, older eRAD software was exploited to access data for one customer; services were restored after remediation, with no other customer environments identified as compromised through those incidents at that point. In November, a third-party integration server used for on-premise eRAD data exchange was isolated, services moved to a separate server and potentially exposed credentials suspended pending reset; customer clinical workflows were not disrupted in that incident. Both earlier investigations identified potential patient-data exposure. These facts do not establish a shared cause or equivalent data exposure in the December cloud event.

RadNet says the incidents had not materially disrupted its overall business or ability to serve patients as of the filing, while also reporting specific workflow interruptions. The broad materiality statement does not mean every customer service was available. Its description of increased AI-driven intrusion attempts is a company characterization, not a published forensic account attributing the December incident to AI. Exact attack dates, affected software versions, technical indicators, patient totals, a completed restoration and final information findings are not supplied.
