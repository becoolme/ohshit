---
title: DeepHealth cloud incident interrupts some imaging workflows; patient-data impact remains under investigation
level: 3
date: 2026-12-11
tags:
  - RadNet
  - DeepHealth
  - cloud
  - service disruption
summary: DeepHealth dates cloud detection to December 4 and containment shutdowns to December 5. Its December 16 evening update lists DeepHealth-hosted eRAD PACS and 18 other product entries interrupted. Sites need direct workflow clearance. Cloud information impact remains under investigation; earlier eRAD/integration incidents had potential patient-data exposure.
splash: Some DeepHealth cloud customers and RadNet centers; the December 16 product table spans several incident scopes.
wipe: Confirm your affected environment with established support, coordinate verified restoration and preserve workflow and credential-reset records.
inTheWild: unknown
inTheWildNote: Cloud incident confirmed; exploit details and customer/patient data impact remain unknown.
timeline:
  - date: Dec 4, 2026
    title: Vendor later dates discovery of the cloud incident
    body: The service update says DeepHealth identified a cybersecurity incident in its cloud environment that day. This is a discovery date, not an established initial intrusion time.
  - date: Dec 5, 2026
    title: Selected cloud services taken offline for containment
    body: DeepHealth later dates the shutdowns to this day. Its service update says the cloud incident has been contained, without separately dating completed containment.
  - date: Dec 11, 2026
    title: RadNet discloses cloud containment and separate earlier incidents
    body: The SEC filing reports December cloud isolation and interrupted clinical/workflow operations, with restoration and information-impact assessment ongoing. October older-eRAD access and November integration-server exposure are described separately; no common attack chain is established.
  - date: Dec 13, 2026
    title: CIMAR gateways reported patched and online
    body: The unified service page reports all DeepHealth-managed CIMAR gateways online, but requires direct site confirmation before sending studies and receiving results. This does not establish every product or clinical workflow is restored.
  - date: Dec 15, 2026
    title: Product status shows partial recovery and remaining interruptions
    body: Hosted eRAD PACS is listed running; nine named services remain interrupted. The page distinguishes incident scopes, management responsibilities and separate Microsoft patch notices. No final cloud data-impact finding or universal restoration deadline is supplied.
  - date: Dec 16, 2026
    title: AI Doc Processing appears among interrupted services
    body: An earlier December 16 snapshot listed ten interrupted entries, with hosted eRAD PACS still running. It gave no start time or individual cause for the AI Doc Processing status.
  - date: Dec 16, 2026, 17:55 UTC
    title: DeepHealth-hosted eRAD PACS listed as interrupted
    body: The 18:55 CET update lists 19 interrupted product entries. Customer-managed and South Africa eRAD PACS are listed running. DeepHealth describes phased restoration with additional security controls and functional testing.
checklist:
  - title: Identify which environment and incident your notice covers
    hint: Ask your existing DeepHealth/eRAD service owner or contract support contact to identify the affected deployment, services and incident month. Compare that answer with your system inventory. The filing distinguishes a December cloud environment, a November on-premise data-exchange integration server and October older-eRAD software at one customer; do not apply one incident’s exclusions or response to every deployment.
  - title: Coordinate restoration through your clinical IT team
    hint: "RadNet says it is working directly with affected customers and centers to restore safely. Obtain service-specific instructions through that established route. As a precaution, use your institution’s established downtime procedures, preserve failed-transfer/job identifiers and timestamps, and reconcile queued work with the responsible team before relying on restored interfaces. A reachable portal alone does not establish that every affected workflow has recovered; the filing supplies no restoration deadline. The December 16 18:55 CET table lists 19 interrupted product entries, including DeepHealth-hosted eRAD PACS. Customer-managed and South Africa eRAD PACS are listed running. Match the exact product and hosting arrangement in the live table. The entries cover several incident scopes and give no site-specific clearance. Even an online CIMAR gateway needs direct confirmation that study delivery and results work at your site. Use the regional/product support table at https://deephealth.com/service-update/ or your contracted escalation route. Send organization, site, product and callback details, not patient data, images, passwords or sensitive technical records; ask for a secure sharing channel."
  - title: Confirm any credential reset against the specific incident
    hint: For the November integration-server incident, the company lists server isolation, service transfer and suspension of potentially exposed credentials pending reset; it does not separately date or order those actions. If your administrator receives a related notice, confirm which credentials require replacement, perform that reset through the issuing system’s trusted controls and update authorized integrations. The service page also directs customers using the Mirth API to follow the VPN instructions provided to their IT teams for the November integration-server scope; obtain those site-specific instructions through established support rather than changing connections from the public page alone. The filing does not confirm reset completion or establish that all December cloud credentials were stolen. For all customers, the vendor also recommends unique passwords, an approved password manager and MFA wherever available; review access permissions and unexpected activity, follow your incident-response plan and keep downtime contacts/procedures current. It gives no affected/fixed software versions for the older-eRAD flaw; ask support for your deployment’s verified remediation rather than guessing a version.
  - title: Verify individual information notices and retain records
    hint: Patients can use contact details from their existing imaging-center appointment documents; customer organizations should use their established service contact. Ask whether a notice applies to your own information and retain correspondence. Treat unexpected requests for passwords, payment or identity documents as unverified until independently confirmed. These are precautionary communication steps; the filing does not identify affected people, fields, a final patient count or a compensation process.
  - title: Check separately managed Windows components and both patch notices
    hint: "DeepHealth manages the infrastructure it operates; have your IT team or distributor check customer-managed servers, gateways, routers, virtual machines and hosts. A Linux gateway can have a Windows host, and a cloud service can use a local Windows router. Follow the vendor page’s December 8 .NET Framework and December 10 IIS Microsoft guidance separately: the latter update does not include the former fix. Apply applicable updates, complete required restarts, verify installation and investigate signs of earlier compromise with your provider. The iCAD Cloud router reminder does not apply to standalone iCAD. Do not change connections based solely on the public page. If asked to distribute a notice, partners should promptly deliver it to the relevant sites, route interruption notices to operational teams and patch reminders to IT, confirm delivery and flag unreachable sites. Where DeepHealth already contacted customers directly, use the reference copy to answer questions and report gaps. These are vendor precautions, not an attribution of the December cloud incident to either vulnerability."
sources:
  - name: RadNet December 11 Form 8-K, Item 8.01
    url: https://www.sec.gov/Archives/edgar/data/790526/000168316826009451/radnet_8k.htm
    primary: true
    says: Distinguishes October older-eRAD access, November integration-server containment and December cloud-service disruption. Earlier cases involve potential patient-data exposure; December information impact remains under investigation. Says overall operations/patient-serving ability were not materially disrupted as of the filing. Full original read through the public web reader after ordinary HTTP 403.
  - name: DeepHealth official service status, security guidance and incident history
    url: https://deephealth.com/service-update/
    primary: true
    says: "Updated December 16: DeepHealth-hosted eRAD PACS listed as interrupted; cloud discovery December 4/shutdowns December 5, containment claim, December 13 CIMAR gateway recovery, product/hosting-specific status and direct site validation. Separate Microsoft patch notices and Windows-component responsibilities; the no-indication statement concerns those vulnerabilities, not a final all-incident data clearance."
updated: 2026-12-16
---

RadNet’s December 11 filing describes a **December security incident in DeepHealth’s cloud environment**. Isolating environments and taking some services offline interrupted a limited set of DeepHealth customers and certain clinical and workflow operations at RadNet-owned or managed centers. The company is working directly on restoration and is still assessing possible customer or patient information impact. L3 reflects disruption of a healthcare software platform and clinical workflows, rather than a claim of confirmed mass data theft.

The same filing describes **two separate earlier scopes**. In October, older eRAD software was exploited to access data for one customer; services were restored after remediation, with no other customer environments identified as compromised through those incidents at that point. In November, a third-party integration server used for on-premise eRAD data exchange was isolated, services moved to a separate server and potentially exposed credentials suspended pending reset; customer clinical workflows were not disrupted in that incident. Both earlier investigations identified potential patient-data exposure. These facts do not establish a shared cause or equivalent data exposure in the December cloud event.

RadNet says the incidents had not materially disrupted its overall business or ability to serve patients as of the filing, while also reporting specific workflow interruptions. The broad materiality statement does not mean every customer service was available. Its description of increased AI-driven intrusion attempts is a company characterization, not a published forensic account attributing the December incident to AI. The December 11 filing did not supply exact dates, software versions, technical indicators, patient totals, completed restoration or final information findings; the later vendor update below adds discovery and shutdown dates without establishing the initial intrusion time.

**December 15 vendor update:** DeepHealth now dates cloud discovery to **December 4** and selected service shutdowns to **December 5**, and says that incident has been contained. This supplies dates missing from the earlier filing; it does not provide a final cloud information-impact finding. The same service page covers October eRAD, November integration-server, December cloud and later Microsoft-patching interruptions separately. Its statement that it has no indication the Microsoft vulnerabilities compromised customer or patient information must not be generalized to the earlier possible exposures or all December cloud data.

The page reports **all DeepHealth-managed CIMAR gateways patched and online on December 13**. Its December 15 product snapshot lists hosted eRAD PACS running while nine services remained interrupted. An earlier December 16 snapshot added **AI Doc Processing** without dating or attributing that interruption. The 18:55 CET update lists **19 interrupted product entries**, including **DeepHealth-hosted eRAD PACS**. It still lists customer-managed and South Africa eRAD PACS as running. DeepHealth reports phased restoration with added safeguards, tighter access controls and functional validation. A running product or gateway is not site-level clearance: DeepHealth may still need security assessment, independent testing, performance and connectivity checks before directly confirming that a site can resume the affected workflows. Follow clinical downtime procedures until that confirmation; no universal restoration date, affected-patient total or compensation outcome is established.
