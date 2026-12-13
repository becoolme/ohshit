---
title: French Treasury confirms Microsoft-application intrusion and takes services offline
level: 4
date: 2026-12-12
tags: [France, Treasury, intrusion, Microsoft]
summary: France’s finance ministry confirms an intrusion into the Treasury directorate through a recent critical Microsoft-application flaw. Some services were taken offline during investigation. The ministry does not identify the application, CVE, affected versions or data-loss scope; restoration remains under way.
splash: The Direction générale du Trésor’s information system; the affected Microsoft application and access prerequisites are undisclosed.
wipe: Use known Treasury channels for service updates; system owners should identify the affected application and verify recovery with incident responders.
inTheWild: yes
inTheWildNote: The ministry confirms a malicious actor exploited a flaw to enter the Treasury system.
timeline:
  - date: Night of Dec 9–10, 2026
    title: Intruder exploits a Microsoft-application flaw
    body: The ministry dates unauthorized entry to this night, without an exact time or timezone.
  - date: Dec 11, 2026
    title: Ministry dates its incident statement
    body: Statement 1323 describes investigation, defensive measures and preventive service shutdowns; it does not separately date those actions.
  - date: Dec 12, 2026
    title: Official press page publishes the statement
    body: The page is dated December 12 although the enclosed statement is dated December 11. Restoration is an objective, not an announced completion.
checklist:
  - title: Identify the actual application before choosing a patch
    hint: Affected system owners should use internal asset records and the incident-response team to establish the Microsoft product, installed build and exposure. Then follow that product’s verified advisory and deployment procedure. The ministry supplies no CVE or version threshold; proximity to IIS or Exchange alerts cannot identify this incident’s flaw.
  - title: Coordinate containment and evidence preservation
    hint: The ministry reports preventive shutdowns. As defensive follow-up, system owners should coordinate isolation and preserve available access, application and administrative logs with their responders before disruptive recovery work. Record timestamps and changes; an outage or a suspicious log entry alone does not establish intrusion scope.
  - title: Verify restoration through an established service contact
    hint: Users of affected Treasury services should independently open their usual official channel or contact their established service owner about availability and approved alternatives. Do not treat an unofficial replacement portal or a caller’s recovery instructions as authorized. The press notice supplies no restoration deadline or public technical recovery procedure.
sources:
  - name: French finance ministry press statement 1323 and official publication page
    url: https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/
    primary: true
    says: Page dated December12, statement dated December11; confirms entry during the night of December9–10 through a recent critical Microsoft-application flaw, preventive shutdowns and ongoing diagnosis/restoration work with government security teams.
  - name: Ministry August 14 notice about the separate DGFiP incident
    url: https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-des-finances-publiques/
    primary: true
    says: Describes June/July credential-impersonation intrusions at the public-finance directorate, publicly reported in August. Used only to distinguish that event from the December Treasury intrusion.
---

The ministry confirms actual intrusion, supporting L4 for active exploitation against a government information system. It names neither the Microsoft application nor the vulnerability. Do not assign a nearby IIS or Exchange CVE to this victim without evidence.

The notice gives no stolen-data finding, affected-person count, financial-loss figure, attacker identity, technical indicators or final forensic conclusion. Preventive shutdowns are containment measures; they do not prove that recovery is complete. The checklist’s log-preservation and verification steps are defensive recommendations, not additional ministry-announced actions.

This December Treasury incident is distinct from the summer 2026 attacks on the separate public-finance directorate, DGFiP. Do not transfer that incident’s tax-data figures to this one.
