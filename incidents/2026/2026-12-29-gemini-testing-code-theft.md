---
title: Google confirms Gemini model code copied from a breached cloud testing environment
level: 3
date: 2026-12-29
tags: [Google, Gemini, cloud, code theft]
summary: Google says an attacker copied code from Gemini 4 Hydrogen and Carbon versions in a standalone cloud testing environment on December 24–25. Access was blocked. The company reports no signs of model tampering or access to customer, user or training data; operations remain normal and investigation continues.
splash: Google's standalone Gemini testing environment; the disclosed theft concerns code from two already available models.
wipe: Follow Google's original investigation notice and use established service channels; no incident-specific customer patch or reset is announced.
inTheWild: 'yes'
inTheWildNote: Google and Alphabet confirm an intrusion and copying of code from two model versions.
cves: []
fixed: []
timeline:
  - date: Dec 24–25, 2026
    title: Attacker accesses the standalone testing environment
    body: Google later says a vulnerability involving an employee credential enabled copying code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon.
  - date: Dec 29, 2026
    title: Google and Alphabet disclose the theft
    body: Access has been blocked and law enforcement is assisting the investigation. The notice reports normal operations and no signs of customer-data access or model tampering, without dating containment separately.
checklist:
  - title: Use the original notice to assess your exposure
    hint: Independently open Google's security post below. Its findings concern an internal testing environment; it does not announce customer credential theft or an incident-specific client upgrade. Assess any separate evidence involving your own account through your normal support channel.
  - title: Keep production integrations on established channels
    hint: Continue using your approved Google service endpoints and software distribution routes. Treat unsolicited downloads advertised as stolen models or emergency fixes as untrusted; the announcement supplies no customer recovery download.
  - title: Track the investigation before changing the scope
    hint: Follow the Google notice and Alphabet filing for a technical cause, revised data scope or customer instructions. Preserve the distinction between code copying, model modification and customer-data access; broader industry attack campaigns do not identify this attacker.
sources:
  - name: Google original testing-environment security notice
    url: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
    primary: true
    says: December 29 disclosure identifies the two models, December 24–25 intrusion, employee-credential involvement, access block, current exclusions and law-enforcement investigation.
  - name: Alphabet December 29 Form 8-K, Item 1.05
    url: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm
    primary: true
    says: Repeats the company's code-theft and scope account. Same corporate origin as Google's post, not independent corroboration; the report's earliest-event date is not its public-disclosure date.
---

Google and Alphabet disclosed the incident on **December 29**, dating the intrusion to December 24–25. An employee credential was involved, but the precise vulnerability and how the attacker obtained access are undisclosed. Confirmed code theft from a mainstream AI provider supports L3; the disclosed scope remains a standalone test environment.

Google says it blocked access and found no signs of model tampering, insider involvement, unauthorized customer/user/training-data access, or access to other models, including unreleased offerings. These are current company findings, not a completed independent forensic review. The notice describes copies of code from versions of two available models; it does not enumerate the stolen artifacts or their volume.

Products and operations are reported normal. No CVE, customer software-version threshold, customer reset mandate or recovery package is supplied. The investigation with law enforcement continues, and no attacker is identified.
