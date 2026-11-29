---
title: DWP cyberattack takes benefit services offline and interrupts council connections
level: 3
date: 2026-11-27
tags: [DWP, cyber incident, public services]
summary: DWP confirms a cyberattack after taking benefit services offline. Its November 29 update says regular payments continue normally and there is currently no evidence of customer data loss. Urgent cases can use benefit helplines; Highland Council suspended several DWP connections.
splash: Users of affected DWP online services and council processes that depend on DWP information
wipe: Use official telephone or in-person channels; continue council applications and check for processing delays.
inTheWild: unknown
inTheWildNote: DWP confirms an attack; successful vulnerability exploitation is not established.
cves: []
fixed: []
timeline:
  - date: Nov 26, 2026
    title: DWP detects suspicious activity and isolates services
    body: The Department for Communities' later statement says DWP took some services offline as a precaution while investigating. This is a detection date, not an established intrusion start time.
  - date: Nov 27, 2026
    title: Government bodies publish service-impact and alternative-contact guidance
    body: Northern Ireland's Department for Communities reports online benefit and child maintenance services unavailable, with no delays expected to regular payments at this stage. Highland Council says several DWP connections are suspended and DWP-dependent processing may take longer; its services remain operational.
  - date: Nov 28, 2026
    title: DWP expands its statement on attempted unauthorized access
    body: The official page history records an update about investigating an attempt to gain unauthorized access to DWP systems. This does not establish that customer information was accessed or removed.
  - date: Nov 29, 2026
    title: DWP confirms attack and publishes expanded support guidance
    body: DWP says regular payments continue normally and there is currently no evidence of customer data loss; access or removal of information remains under investigation. The Information Commissioner was notified on Friday as a precaution. Extra telephone staff are planned for Monday, November 30.
checklist:
  - title: Use the alternative channel for your jurisdiction
    hint: Northern Ireland residents can use Department for Communities telephone services or Jobs and Benefits Offices for advice. Its official notice lists Universal Credit on 0800 012 1331 and the local Jobs and Benefits office on 0800 001 5782, with separate numbers for other benefits. These are Northern Ireland contacts; residents elsewhere should use their established official service channels.
  - title: Continue council applications and enquiries
    hint: Highland Council tells residents to submit applications, claims and enquiries in the normal way. Some processes requiring DWP information may take longer. Keep submission confirmations and contact the Council through its existing channels about urgent cases; do not assume the Council itself has been compromised.
  - title: Check payments separately from website availability
    hint: DWP's November 29 update says regular payments continue normally and it has no indication that regular-payment delays are linked to the attack. Call the usual benefit line during normal opening hours only for urgent issues, such as a missing payment, hardship or support that cannot wait; otherwise wait for online services to return. Urgent changes of circumstances or self-employed earnings can be reported through the appropriate line; working-age customers can also seek Jobcentre support if needed. DWP says it will contact a small number who missed an earnings-reporting deadline to maintain payments. Extra telephone staffing is planned for Monday, November 30; this is not confirmation it has started.
  - title: Check claim and appointment protections
    hint: DWP says customers unable to attend appointments or update their circumstances because of this attack will not be sanctioned; sanctions processed before the attack still apply. New claims that cannot currently be made online can be backdated where appropriate once services return, while urgent cases can receive telephone support. Do not promise automatic backdating or that every pre-existing sanction is cancelled.
  - title: Follow verified recovery instructions
    hint: DWP warns that scammers may exploit the incident and says it never requests personal or financial information by text message or email. Verify unexpected contact independently through established official channels. Preserve relevant errors and correspondence and recheck the official update for recovery or revised scope. No software patch, CVE, attack indicators, blanket password-reset instruction or final restoration deadline is published in the notices read; the absence of current data-loss evidence is not a completed investigation.
sources:
  - name: DWP official incident and support update
    url: https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services
    primary: true
    says: First published November 27 and updated November 29. Confirms a deliberate attack, normal regular payments, no current evidence of customer data loss, continuing investigation, precautionary Friday regulator notification, urgent support channels, conditional claim backdating, sanction protections and Monday telephone staffing plans.
  - name: Department for Communities service-impact statement
    url: https://www.communities-ni.gov.uk/news/dfc-statement-dwp-online-services
    primary: true
    says: November 27 notice describes November 26 detection, precautionary suspension of services including Tell Us Once, Universal Credit and the Pension Credit Calculator, Northern Ireland alternative contacts, and the provisional expectation that regular payments will continue normally.
  - name: Highland Council service and connection notice
    url: https://www.highland.gov.uk/news/article/17579/highland-council-monitoring-temporary-disruption-to-dwp-online-services
    primary: true
    says: November 27 notice confirms several DWP connections were suspended following government guidance; Council services continue, DWP-dependent processing may take longer, and there is currently no evidence Council systems are affected.
---

DWP detected suspicious activity on November 26 and took some online services offline as a precaution. Northern Ireland's Department for Communities published its account on November 27, naming Tell Us Once, Universal Credit and the Pension Credit Calculator among the suspended services. Its online benefit and child maintenance services rely on affected DWP systems. Telephone advice and in-person Jobs and Benefits Office services remain available.

Highland Council separately confirms it suspended access to several DWP systems following Scottish Government and DWP guidance. It says its own services continue and residents should submit applications, claims and enquiries normally, although work requiring DWP information may take longer. The Council reports no current evidence that its own systems are affected; the connection suspension does not establish a compromise of the Council.

This is rated L3 because a significant public-service dependency is disrupted, with operational guidance for users and connected councils. The official notices establish the attack and response, but do not identify a vulnerability, entry point, attack prerequisites, attacker, confirmed data theft or victim count. November 26 is detection; November 27 is the public disclosure date used here. A precautionary shutdown does not by itself prove successful exploitation or exfiltration. The November 27 Northern Ireland payment expectation was provisional; DWP's November 29 update states regular payments continue normally and says it has no indication linking regular-payment delays to the attack. This does not rule out individual payment or earnings-reporting issues.

DWP's November 29 update confirms the event was deliberate and says there is currently no evidence of customer data loss, while access or removal of information remains under investigation. It notified the Information Commissioner on Friday as a precaution because some unavailable systems hold personal data; notification itself does not prove a leak. The update gives conditional claim backdating, protection against sanctions caused by this disruption, urgent support channels and a plan for extra telephone staff on Monday, November 30. These protections do not cancel sanctions already processed before the attack. No final restoration time or completed investigation is announced.
