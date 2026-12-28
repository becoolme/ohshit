---
title: Japan Digital Agency identifies 61,000 potentially exposed personal records in GSS files
level: 4
date: '2026-11-20'
tags:
- GSS
- data breach
- Japan
summary: Japan’s Digital Agency confirms that potentially leaked GSS files contain about 61,000 personal-information records. Field counts overlap and do not establish unique victims or confirmed exfiltration. It plans individual notices with participating agencies; service recovery and the entry mechanism remain unresolved.
splash: GSS-agency staff, public officials working on agency business, and participating businesses or individuals represented in shared files.
wipe: Keep using approved alternatives; identify shared files and coordinate exposure checks with your agency contact.
inTheWild: 'yes'
inTheWildNote: Unauthorized access is confirmed; personal data is present, but leakage remains possible.
timeline:
- date: Jul 30, 2026
  title: Start of the access period identified so far
- date: Nov 12, 2026
  title: Access detected; service stopped and external communication blocked
- date: Nov 20, 2026
  title: Digital Agency publicly discloses possible file leakage
- date: Dec 28, 2026
  title: Agency confirms personal-data contents and preliminary record scope
  body: Potentially leaked files contain about 61,000 personal-information records. Overlapping fields include about 41,000 names, 5,000 emails, 15,000 telephone numbers and 15,000 addresses. The agency plans sequential individual contact after identifying those affected with GSS agencies; no secondary misuse is confirmed.
checklist:
- title: Identify documents shared through the affected service
  hint: Review upload and sharing records with your government agency contact; document sensitivity and recipients. The December 28 notice identifies staff, officials and external businesses/individuals but gives no affected-file list or finalized person-level scope. Approximately 61,000 records is not a unique-person count; the listed field counts overlap.
- title: Use approved alternatives and follow official updates
  hint: The service was stopped November 12. Coordinate sensitive exchanges through your agency’s approved channel; verify unexpected requests independently. This is general precautionary guidance.
- title: Verify individual contact through the dedicated GSS route
  hint: The agency will identify affected people with participating institutions and contact them sequentially; notification is not complete. For questions use 03-6866-0151, during the notice’s weekday opening hours, with December 29–31 also accepting inquiries, or kojin-info-gss@digital.go.jp. The source displays _atmark_ in place of @.
- title: Reject messages requesting secrets or card information
  hint: Do not open links or attachments in unexpected messages or enter passwords, authentication details or card information. Digital Agency and participating GSS agencies say they do not request these by email or phone. Independently verify requests through the known institution or dedicated contact, even when a sender knows accurate personal details.
sources:
- name: Digital Agency November 20 notice
  url: https://www.digital.go.jp/press/a966ee61-478c-4194-8f13-f97599fae986
  primary: true
  says: Confirms unauthorized access, possible leakage, containment and ongoing investigation.
- name: Digital Agency September 11 notice
  url: https://www.digital.go.jp/news/2026-0911-01
  primary: true
  says: Separate earlier GSS disclosure; its VPN explanation and approximately 246,000 records must not be assigned to the November case.
- name: Digital Agency December 28 GSS follow-up
  url: https://www.digital.go.jp/press/2d392f0d-68ee-4c04-af72-9902e8dad315
  primary: true
  says: Confirms personal information in potentially leaked files, about 61,000 records, overlapping field counts, affected cohorts, planned individual contact, no identified secondary misuse and dedicated support. Does not confirm all records were exfiltrated.
updated: '2026-12-28'
---

The December 28 follow-up confirms that the files potentially leaked from GSS file sharing contain **about 61,000 personal-information records**. This warrants L4 for the scale of potential exposure, while unauthorized access is confirmed and external leakage remains possible rather than established for every record.

The affected cohorts are staff of GSS-using institutions, public officials working on their business, and businesses or individuals involved in that work. Listed fields include **about 41,000 names, 5,000 email addresses, 15,000 telephone numbers and 15,000 addresses**, among others. Categories overlap; do not add these into a total or equate records with unique people. The notice does not establish that every listed field was exposed for each person.

The confirmed access period is **July 30–November 12**, not proof of uninterrupted daily access. The service was stopped and external communication blocked on November 12. The agency’s original notice reports cooperation with police and external specialists and a report to Japan’s Personal Information Protection Commission. The follow-up plans sequential contact after identifying affected people with participating agencies and reports no confirmed secondary misuse. Notification, full remediation and restoration are not established as complete.

Continue approved alternative exchanges and verify suspicious requests independently. The December 28 notice adds a dedicated email and weekday support hours, including December 29–31. It does not disclose an entry mechanism or restart date. Keep this case separate from September’s GSS incident: its VPN explanation and approximately 246,000 records do not describe this file-sharing event, and this is not evidence that every GSS system was compromised.
