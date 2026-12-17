---
title: NXTech confirms unauthorized downloads from GitHub development repositories
summary: NXTech detected unauthorized use of a developer’s GitHub credentials and confirmed repository downloads. Code and personal information for several client companies may have been exposed. The provider removed an account and contained suspicious repository activity.
splash: Clients whose software or data was held in NXTech’s GitHub development repositories.
wipe: Confirm the affected repositories with NXTech, rotate exposed credentials, and verify any builds made during the exposure window.
inTheWildNote: NXTech confirmed unauthorized use of a developer account and repository downloads.
level: 4
date: '2026-12-16'
tags:
- GitHub
- supply chain
- data-leak
inTheWild: 'yes'
timeline:
- date: Nov 12, 2026
  title: Unauthorized account use detected
  body: NXTech detected third-party use of a developer’s credentials and confirmed external downloads through that account.
- date: Dec 16, 2026
  title: NXTech discloses incident and actions
  body: The provider disclosed possible exposure at several client companies and described its GitHub account, token, workflow and branch response.
checklist:
- title: Confirm your project scope
  hint: Use press@nxtech.co.jp or your established provider contact to request affected repositories and the known activity window. Inventory client code, personal information and credentials present in repository history.
- title: Audit GitHub and connected release systems
  hint: Review account and organization audit events, accesses, tokens, branch changes, pull requests and Actions runs. Preserve relevant logs. Revoke and replace exposed secrets and tokens at their issuers, and review their use in connected systems.
- title: Verify artifacts and notifications
  hint: If affected workflows had release access, compare commits and artifacts against trusted copies before resuming releases. If personal data is involved, coordinate scoping and notifications with NXTech.
sources:
- name: NXTech first public disclosure
  says: Confirms account access, external repository downloads, potential scope and actions taken in GitHub.
  url: https://nxtech.co.jp/news/20261216/
  primary: true
---

NXTech detected unauthorized use of a developer’s GitHub credentials on November 12. It confirmed external downloads through that account and said source code, system information and personal information held in repositories for several clients may have been exposed. The company did not name the clients or quantify the repositories or people affected. The published scope concerns NXTech’s development environment.

NXTech removed the suspected account from its GitHub organization, reissued access tokens for all members, removed unneeded members, stopped suspicious Actions and removed suspicious pull requests, extra branches and workflow files. It also coordinated emergency responses with affected clients. Cases involving possible personal-data exposure were reported to Japan’s Personal Information Protection Commission. NXTech reported no known misuse of the exposed information or secondary harm as of disclosure. It did not confirm any altered releases or publish indicators of compromise.
