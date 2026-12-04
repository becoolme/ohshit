---
title: University of Tokyo confirms JHPCN research-data theft and possible initial-password exposure
level: 4
date: '2026-12-04'
tags:
- University of Tokyo
- JHPCN
- data breach
- credentials
summary: The University of Tokyo confirms theft of 65 research applications covering 470 people. Other JHPCN records may also be exposed; 2,001 people are in the combined, deduplicated scope, including 327 with potentially exposed initial passwords. Investigation and notifications continue.
splash: Applicants, reviewers and symposium registrants in historical JHPCN records; 327 may have initial passwords exposed.
wipe: Verify your university notice, review any still-used initial or reused passwords, and beware of research-themed impersonation.
inTheWildNote: The university confirms unauthorized access and theft of 2020 applications.
timeline:
- date: Nov 12, 2026
  title: University confirms leakage and possible additional exposure
  body: A JHPCN project-management web server has configuration defects and external unauthorized access. The initial intrusion date is not disclosed.
- date: Nov 20, 2026
  title: Privacy authority notified
  body: The university reports to the Personal Information Protection Commission; it also removes the affected files from the server to prevent further leakage, without dating that removal.
- date: Dec 4, 2026
  title: Public notice distinguishes confirmed and possible exposure
  body: The university lists 470 people in confirmed stolen applications, 1,531 additional people in potentially exposed records, and an overlapping subset of 327 initial-password records. Individual contact and scope/cause investigation continue.
checklist:
- title: Establish which category applies to your notification
  hint: Independently open the university’s December 4 notice and use your known Information Technology Center/JHPCN contact. Confirm whether your data is in the 470 confirmed group, one of the additional possible groups or the 327 initial-password subset; these figures must not be added as separate unique populations.
- title: Review any initial password still used or reused elsewhere
  hint: The notice identifies office-assigned initial passwords for 327 users as potentially exposed, without saying how they were stored or whether they remain valid. As precautionary guidance, ask official support whether your initial password is involved and revoke/change it if still usable, plus any reused credentials through the legitimate service. This does not establish compromise of HPC login credentials or all university accounts.
- title: Verify messages referring to real research details
  hint: The university warns about messages impersonating itself, its Information Technology Center or JHPCN. Application/review information may make a message convincing. Use an existing contact route rather than a new link asking for login details or files.
- title: Track the investigation beyond file removal
  hint: The university says affected files were removed and no sensitive-information leakage was confirmed. That does not retract the confirmed application-data theft or prove all remediation complete. Watch its official notice for final scope, cause and credential guidance; no CVE, public IoCs or completed compensation is announced.
sources:
- name: University of Tokyo December 4 JHPCN original disclosure
  url: https://www.u-tokyo.ac.jp/focus/ja/articles/z0310_00075.html
  primary: true
  says: Distinguishes 65 stolen 2020 applications/470 people from additional possible groups of 1,212, 12 and 307; combined 2,001 people, overlapping 327 initial passwords, November 12 confirmation/20 report, file removal and continuing investigation.
inTheWild: 'yes'
cves: []
fixed: []
---

The University of Tokyo disclosed on December 4 that configuration defects and external unauthorized access affected the JHPCN project-management web server operated by its Information Technology Center. It confirmed the issue November 12 and reported to the privacy authority November 20. L4 reflects confirmed research-application data theft plus potential credential exposure; no compromise of a supercomputer, HPC login service or unrelated university system is established.

Confirmed stolen material comprises 65 applications for fiscal year 2020 involving 470 people (names, affiliations, contacts and research plans). Additional possible exposure concerns 1,212 applicants from fiscal years 2011–2019, 12 reviewers from 2012–2020, and 307 symposium registrants from 2013–2019. These additional populations do not overlap the other listed groups: together the scope is 2,001 people, not 2,001 confirmed theft victims. Review records may include evaluations; symposium records include names and email addresses.

An overlapping subset of 327 users may have office-assigned initial passwords exposed. The notice gives no password storage format, validity status or evidence of password use by attackers. The university says no sensitive-information leakage has been confirmed, while explicitly confirming application-data theft; retain both statements without interpreting that phrase as no personal data being lost.

Affected files have been removed from the server. Scope and cause investigation and individual contact continue, with recurrence-prevention work planned. Credential review in the checklist is conditional defensive guidance, not a university-wide mandatory reset announced by the notice.
