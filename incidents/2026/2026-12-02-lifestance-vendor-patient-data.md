---
title: LifeStance confirms patient-contact data access through an external vendor
level: 4
date: '2026-12-02'
updated: '2026-12-04'
tags:
- LifeStance
- data breach
- third party
- patient data
summary: LifeStance confirms unauthorized access at an external patient engagement vendor and believes patient names, phone numbers, emails and other data still being assessed were involved. It reports no compromise of its systems or indication of EHR-system access. Some patients received actor messages linking to alleged leaked data.
splash: LifeStance patients whose information was stored by the affected external patient engagement vendor; exact scope remains under review.
wipe: Do not open alleged data-download links; verify messages through known LifeStance channels and follow the official patient notice.
inTheWild: 'yes'
inTheWildNote: LifeStance confirms unauthorized vendor-data access and direct actor messages to patients.
cves: []
fixed: []
timeline:
- date: Dec 2, 2026
  title: LifeStance publicly confirms a third-party breach
  body: A company spokesperson confirms the incident to TechCrunch. The exact access and discovery dates are not disclosed in the current company notice.
- date: Dec 4, 2026, 02:24 UTC
  title: Updated company notice describes patient engagement vendor scope
  body: The notice is stamped December 3 at 9:24 p.m. EST. It describes unauthorized access at an external vendor, patient contact fields and ongoing scope assessment, reports no compromise of LifeStance systems, and warns about messages from the unauthorized actor. Operations and patient services continue.
checklist:
- title: Avoid links claiming to provide your leaked data
  hint: Open https://lifestance.com/patient-update/ independently. LifeStance reports actor messages offering access to or downloads of impacted data and warns that following them can expose you to malware or other electronic threats. Do not click, download, or forward alleged patient data; a convincing message is not authenticated by knowing your name.
- title: Verify requests through your existing care-team contact
  hint: Use a previously known LifeStance office contact or your existing patient portal, reached independently. The company says it will not request sensitive information or login credentials through unsolicited calls, texts or emails. Its notice says patient services continue; do not follow a message demanding credentials to keep access to care.
- title: Report suspicious contact and investigate any interaction
  hint: Retain the message and sender details for your known LifeStance contact or security team without downloading the alleged data. If you entered credentials on a linked page, change those credentials from a clean device and review the account; if a file ran, have the affected device assessed. These are conditional response steps, not evidence that every recipient or link is infected.
- title: Track the completed scope rather than assume exclusions are final
  hint: Follow the dated company notice for further fields, individual impact and safeguards. It currently lists names, phone numbers and email addresses plus limited elements still being assessed, and has no indication of SSNs, insurance policy numbers, financial information or the EHR system being involved. Ask through known channels about your own exposure; absence of EHR-system access is not proof that all sensitive patient context was unaffected.
sources:
- name: LifeStance original vendor-incident notice and full FAQ
  url: https://lifestance.com/patient-update/
  primary: true
  says: 'Current notice, December 3 at 9:24 p.m. EST: vendor access, patient contact fields and ongoing scope assessment; company-system findings, EHR exclusions, actor messages, continuing patient services and response guidance.'
- name: TechCrunch December 2 company confirmation
  url: https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/
  says: Contemporaneous December 2 reporting records company confirmation; used to establish the public disclosure date.
---

LifeStance confirms that an external vendor suffered unauthorized access to LifeStance data on the vendor's systems. The company publicly confirmed the breach on December 2. Its current notice, updated December 3 at 9:24 p.m. EST (December 4 at 02:24 UTC), describes the affected supplier as an external patient engagement vendor. It does not name that vendor, the entry vulnerability, the access period or the affected population.

The company believes the affected information includes patient names, phone numbers, email addresses and other limited elements still being assessed. It reports that some patients have received messages directly from the unauthorized actor offering links to alleged leaked data. Confirmed access and ongoing direct targeting support L4 without relying on an unverified victim total or assigning an attacker identity.

LifeStance says its internal review confirmed no unauthorized access to, or data extraction from, its own systems. The vendor has no access to LifeStance's electronic health record system. So far the company has no indication that Social Security numbers, insurance policy numbers, financial information or that EHR system were involved. These are current company findings while the investigation continues. The EHR system's exclusion should not be interpreted as confirmation that every potentially sensitive detail in vendor-held data was unaffected.

LifeStance activated incident-response procedures and engaged third-party cybersecurity experts. Its investigation and assessment of additional data fields and safeguards remain underway. The notice says business operations and the ability to serve patients are unaffected. It does not announce a final forensic report, completed individual remediation, compensation, a CVE or a customer-installable fix.

Patients should use known contact routes and independently open the official notice. Do not retrieve purported leak files to check your exposure, and do not supply login details to an unsolicited caller or message. The company will provide further updates on its patient-notice page.
