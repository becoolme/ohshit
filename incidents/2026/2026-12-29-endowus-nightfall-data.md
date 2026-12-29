---
title: Endowus confirms client files downloaded through Nightfall vendor access
level: 4
date: '2026-12-29'
tags: [Endowus, Nightfall, data breach, third-party access]
summary: Endowus says an unauthorized party used Nightfall's access to download internal files containing some clients' personal information on December 24. It reports no sign of unauthorized app, website or client-account access and no passwords or OTPs in the files. The affected population and individual data fields remain unspecified.
splash: Endowus clients whose personal information appeared in the downloaded internal documents; individual scope requires direct confirmation.
wipe: Verify your notice with Endowus, monitor account activity and reject unsolicited requests for passwords, OTPs or transfers.
inTheWild: 'yes'
inTheWildNote: Endowus confirms unauthorized downloading of internal files containing client information.
cves: []
fixed: []
timeline:
- date: Dec 24, 2026
  title: Unauthorized party downloads Endowus files through Nightfall access
  body: Endowus's later notice says Nightfall disabled the access key used that day. The notice does not establish when the intrusion began.
- date: Dec 29, 2026
  title: Endowus discloses the incident and client notification
  body: The firm says it has since revoked all other Nightfall access, notified MAS and PDPC, and is conducting a full review with Nightfall. Its website banner says clients have been notified directly; the notice describes contact as ongoing without quantifying completion.
checklist:
- title: Verify your notice and individual exposure directly
  hint: Independently call +65 3138 9167 or email support@endowus.com. Ask whether your information was in the downloaded files and which fields were involved. The public notice gives neither a client count nor a complete field list; do not infer either from another client's message.
- title: Reject unsolicited account-security instructions
  hint: Open the official Endowus app or type https://endowus.com yourself. Endowus says it never requests passwords or OTPs, transfers to another account, a different website, or account opening or investment transactions outside its platform. Knowing your name or email does not authenticate a caller or message.
- title: Report unusual activity through the established channel
  hint: Review your Endowus account and contact +65 3138 9167 or support@endowus.com about unexpected activity or messages. The firm reports no sign of unauthorized access to accounts, investments or cash and no passwords or OTPs in the files; these findings do not rule out subsequent impersonation attempts.
sources:
- name: Endowus December 29 original Nightfall incident notice
  url: https://endowus.com/important-notices/cybersecurity-incident-at-nightfall-a-third-party-vendor
  primary: true
  says: Confirms the December 24 downloads, key disabling, subsequent access revocation, regulatory notification, current account-access findings and direct client-contact guidance.
- name: Endowus December 4 original UOBKH incident clarification
  url: https://endowus.com/important-notices/cybersecurity-incident-at-uob-kay-hian-stay-alert-to-scams
  primary: true
  says: Excludes Endowus accounts, assets and technology systems from that separate broker incident; distinguishes direct UTRADE accounts.
---

Endowus says an unauthorized party used the access of **Nightfall**, its security vendor for detecting and protecting sensitive internal information, to download documents from Endowus's internal storage. Some files contained client personal information. This confirmed unauthorized data access supports L4 for active compromise; the notice does not establish a mass victim count or financial loss.

The internal document store is separate from the app and website clients use to manage investments. Endowus reports no sign that the incident enabled unauthorized access to those services, including client accounts, investments or cash. Its investigation found no client passwords or OTPs in the files, and the firm says the information alone is insufficient to access, transact or withdraw from accounts. These are Endowus's current findings while its review continues.

Nightfall disabled the used access key on December 24. Endowus subsequently revoked its remaining access, notified MAS and PDPC, and says it is reviewing vendor access, strengthening document-storage controls and continuing to enhance monitoring. The notice supplies no intrusion method, CVE, patch release, complete data-field inventory, affected-client count or compensation arrangement.

This is separate from the earlier [UOB Kay Hian breach](/incidents/uob-kay-hian-client-data/), whose Endowus exclusion concerned that broker's incident. It does not exclude this later download through Nightfall. Verify the specific notice and account involved instead of carrying that earlier assurance across incidents.
