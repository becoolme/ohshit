---
title: Replicas goes offline after GitHub credential theft and reports of customer repository changes
level: 4
date: 2027-01-02
tags: [Replicas, GitHub Actions, GitHub App, credentials]
ecosystems: [cloud, github]
summary: Replicas confirms an attacker used a team member's GitHub credentials to expose internal secrets through Actions. It also reports customer repository changes through its GitHub App. All users should rotate accessible credentials; workspaces are stopped and App installations suspended, with customer scope unresolved.
splash: All Replicas users with stored or accessible credentials, including plugin API keys; connected repositories need review.
wipe: Revoke and replace accessible credentials at their providers, audit repository changes and Actions, and keep replacements outside Replicas.
inTheWild: yes
inTheWildNote: Replicas confirms internal access; reported customer repository abuse is under investigation.
timeline:
  - date: Jan 2, 02:36 UTC
    title: Reported customer repository changes begin
    body: Replicas later says it received reports of changes through its GitHub App beginning around this time, designed to collect Actions-accessible secrets. The exact copied repositories, files and credentials remain undetermined.
  - date: Jan 2, 03:38 UTC
    title: First public incident notice
    body: Replicas warns that it is investigating a security breach and customers may be affected. This is the initial update's published_at timestamp, not a confirmed intrusion-start time.
  - date: Jan 2, 03:42 UTC
    title: Platform taken offline
    body: A subsequent update says Replicas has been taken offline for investigation. The incident lists Cloud Agents, Automations and API as affected components.
  - date: Jan 2, 07:47 UTC
    title: Credential rotation and repository-review guidance published
    body: Replicas confirms internal GitHub access and secrets exposure, reports customer repository changes and investigation of workspace access, and tells all users to rotate accessible credentials. It says workspaces are stopped, GitHub App installations suspended and organization-specific CSV inventories sent to admins; it remains offline despite the monitoring label.
checklist:
  - title: Revoke and replace every credential Replicas could access
    hint: Inventory credentials stored in or accessible through Replicas, including API keys entered directly into plugins. Revoke and issue replacements at each provider, update legitimate consumers outside Replicas and review provider logs for unusual activity. Include every secret accessible to suspicious workflows. Keep replacement values outside Replicas until the vendor explicitly confirms it is safe to reconnect; App suspension alone does not revoke copied credentials.
  - title: Review repository changes and GitHub Actions since January 1
    hint: Inspect connected repositories' commits, workflow changes and Actions runs, especially those associated with replicas-connector[bot]. Cancel suspicious runs and preserve relevant commit SHAs, run IDs and timestamps for investigation. The bot identity is a review lead, not proof that every matching run is malicious. Independently assess unexpected code or workflow changes before using affected revisions for builds or deployment; do not assume an offline agent reverses repository changes.
  - title: Obtain the organization-specific inventory
    hint: Check the separate CSV Replicas says it emailed organization admins, listing the repositories, environment variables, files and integrations it could identify. Admins missing the list should contact founders@replicas.dev through their established support route. Use it to guide review alongside your own inventory; neither receiving a list nor absence from it establishes the final copied-data scope.
  - title: Keep reconnection gated on an applicable safety notice
    hint: Replicas says all running workspaces have been stopped and GitHub App installations suspended. Its incident is marked monitoring but still describes a full outage and instructs users to keep new credentials outside the platform. Follow the incident detail and direct customer notices for access findings, safe reconnection and the promised timeline/root-cause report. No restart deadline is supplied.
sources:
  - name: Replicas incident detail and embedded publication timestamps
    url: https://status.replicas.dev/incidents/2egknkg9
    primary: true
    says: Confirms internal GitHub credential misuse and Actions secrets exposure; reports customer App changes from around 02:36 UTC, unresolved workspace/data scope, all-user rotation, review since January 1, bot identity, admin CSVs, stopped workspaces and suspended App installations. Embedded UTC publication fields date notices to January 2 at 03:38, 03:42 and 07:47, while rendered clocks use UTC-05:00.
---

Replicas, a cloud coding-agent service, says an attacker used a team member's GitHub credentials to access internal repositories and expose secrets through GitHub Actions. It has also received reports of customer repository changes through the **Replicas GitHub App** intended to collect secrets available to Actions. Customer workspace access is under investigation; the vendor has not determined exactly which repositories, files or credentials may have been copied. L4 reflects confirmed platform intrusion and internal secrets exposure, together with reported downstream repository abuse; it is not a finding that every customer was compromised or that GitHub itself was breached.

The vendor directs **all Replicas users** to revoke and replace stored or accessible credentials, including keys entered into plugins. Its review window is **January 1 onward**, broader than the reported January 2 **02:36 UTC** start of repository changes. Check each provider's logs and every secret a suspicious workflow could access. Repository review, issuer-side credential revocation and safe reconnection are separate tasks; stopping workspaces does not undo prior copies or commits.

The incident page renders some clocks on January 1 in **UTC−05:00**. Its embedded `published_at` fields explicitly place the first public warning at **January 2, 03:38:45 UTC**, the offline notice at **03:42:05 UTC** and the detailed response at **07:47:02 UTC**. These are publication times, not proof of when every intrusion or containment action occurred. The monitoring label does not mean recovery: the current notice still says Replicas is offline, with Cloud Agents, Automations and API affected.

No affected-customer count, final copied-data list, public CVE or fixed software version is given. Organization CSVs describe what the team could identify, not a complete exfiltration verdict. The promised timeline and root-cause analysis are still pending, and the notice supplies no recovery deadline or compensation outcome. Use the original incident and direct organization guidance for later findings.
