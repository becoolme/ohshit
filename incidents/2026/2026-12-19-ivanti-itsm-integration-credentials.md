---
title: "Ivanti suspends cloud ITSM after customer integration credentials are misused"
level: 4
date: 2026-12-19
updated: 2026-12-22
tags: [Ivanti, cloud, credentials, Microsoft Entra]
summary: "Ivanti suspended its hosted IT Service Management service during a security investigation. Nomios observed successful sign-ins with credentials associated with Ivanti integrations and suspicious Microsoft Graph activity. Microsoft reports mailbox searches and attempts to maintain access. The full customer impact remains under investigation."
splash: "Ivanti Cloud ITSM customers and systems connected using application secrets, API keys or service-account credentials shared with ITSM."
wipe: "Rotate exposed integration credentials, verify the old credentials fail, and correlate application sign-ins with downstream activity."
inTheWild: 'yes'
inTheWildNote: "Nomios confirmed successful application sign-ins and suspicious Graph activity."
timeline:
  - date: Dec 17, 2026
    title: "Ivanti later dates the first suspicious activity in WAZ"
    body: "Nomios attributes the date to Ivanti. It is the earliest observation reported, while the entry route remains unknown."
  - date: Dec 18, 22:19 UTC
    title: "Ivanti restricts access to WAZ"
    body: "A regional status notice links the precautionary lockout to an ongoing security investigation."
  - date: Dec 19, 03:30 UTC
    title: "Ivanti links the named ITSM disruption to the security investigation"
    body: "Ivanti warns of possible global disruption. A 15:49 UTC update says the suspicious activity then appeared limited to WAZ."
  - date: Dec 20, 01:38 UTC
    title: "Nomios starts observing attempts against connected applications"
    body: "Its December 21 advisory reports successful application authentication and subsequent suspicious Microsoft Graph activity."
  - date: Dec 21, 03:22 UTC
    title: "Ivanti announces cloud ITSM suspension"
    body: "Ivanti consolidates several status threads into the active incident. Closing those earlier threads does not indicate service restoration."
  - date: Dec 21, 22:10 UTC
    title: "Microsoft details abuse of Ivanti-linked Entra integrations"
    body: "Microsoft dates its own detections to December 19. It tracks the activity as Storm-3429 and observed Graph access, mailbox searches and activity to maintain access."
  - date: Dec 22, 10:07 UTC
    title: "The official status still shows service suspended"
    body: "Ivanti repeats the containment notice and directs affected customers to its authenticated advisory."
checklist:
  - title: "Inventory and rotate integration credentials"
    hint: "Find Ivanti-linked Enterprise Applications and App Registrations, then inventory secrets, API keys and service accounts across connected products. Start with identity and email. Use each provider's console to replace the credentials, invalidate the old ones and review each app's granted permissions. Re-enable necessary integrations only after checking the current Ivanti notice."
  - title: "Hunt from December 17 and preserve evidence"
    hint: "Correlate Entra service-principal sign-ins (AADServicePrincipalSignInLogs) with MicrosoftGraphActivityLogs, Entra AuditLogs and Exchange or Purview audit records. Compare against normal sign-ins and investigate unexpected directory and role queries, mailbox access, and new secrets, certificates or grants. Correlate these 23 reported IPs with timestamps, app identities, authentication results and later activity. 43.129.162.44, 43.132.115.221, 43.132.131.52, 43.132.192.10, 43.132.193.105, 43.132.198.185, 43.135.15.21, 43.135.19.148, 43.135.41.35, 43.135.87.132, 43.154.207.124, 43.159.193.195, 43.162.132.81, 43.162.133.89, 43.162.217.241, 101.32.72.225, 101.32.76.2, 101.32.202.214, 101.32.207.229, 119.28.10.96, 124.156.107.54, 129.226.67.248, 150.109.104.46. An IP match alone does not prove compromise."
  - title: "Verify containment and check your tenant's restoration status"
    hint: "Confirm the replaced credentials fail and that suspicious authentication has stopped. Reopen the official status incident and authenticated advisory independently for your environment. Preserve relevant evidence and investigate any sensitive resources reached under the app's existing permissions."
sources:
  - name: "Ivanti WAZ security investigation"
    url: https://status.ivanticloud.com/api/v2/incidents/sm5vbcd26yyx.json
    says: "Dates the precautionary WAZ lockout and records consolidation into the longer-running incident."
    primary: true
  - name: "Ivanti ITSM service-disruption history"
    url: https://status.ivanticloud.com/api/v2/incidents/25bwc1m88sl6.json
    says: "Dates the VPN disruption and subsequent ITSM security updates, including the WAZ scope understood on December 19."
    primary: true
  - name: "Ivanti cloud ITSM incident history"
    url: https://status.ivanticloud.com/api/v2/incidents/7s1snlgcr914.json
    says: "Confirms the suspension and records the latest containment update and official support link."
    primary: true
  - name: "Nomios UK incident response findings"
    url: https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/
    says: "Reports successful application sign-ins and suspicious Graph activity, with investigation and rotation guidance."
    primary: true
  - name: "Microsoft Threat Intelligence campaign disclosure (public copy)"
    url: https://api.fxtwitter.com/MsftSecIntel/status/2135135786915807389
    says: "Reports activity in connected environments and advises checking abnormal service-principal sign-ins, investigating unauthorized credential additions and rotating exposed secrets."
    primary: true
  - name: "The Hacker News reporting from Ivanti's customer advisory"
    url: https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html
    says: "Reports access to an integration credential database and reproduces the expanded 23-IP list from the sign-in-required advisory."
---

Ivanti linked its **Cloud IT Service Management (ITSM)** disruption to an ongoing security investigation on December 19, after a precautionary regional lockout the preceding evening. Ivanti suspended the hosted service on December 21. The December 22 status update still reported the suspension. The dates of those public notices do not establish the initial intrusion date.

Nomios confirmed successful authentication involving Microsoft Entra applications associated with Ivanti ITSM integrations and subsequent suspicious activity through Microsoft Graph. A connection is exposed when its credentials were shared with ITSM and could still authenticate to the connected service. A working application credential can authenticate without an interactive user sign-in. Its existing permissions determine which resources it can reach. [Microsoft independently reports](https://x.com/MsftSecIntel/status/2135135786915807389) that the campaign it tracks as Storm-3429 used the credentials to access Graph, search mailboxes and establish persistent access. Microsoft dates its detection to December 19. These observations do not establish that all connected environments were accessed.

Nomios and The Hacker News report that Ivanti's customer advisory identified access to a database of integration credentials and possible effects in a limited number of customer environments. The number affected, data taken and entry route remain unverified in the public sources reviewed. The [separate December product advisory for CVE-2026-126124](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-181/) does not establish that the flaw caused this incident. This entry covers the hosted service and connected systems, including integrations a customer hosts separately. The separate [Cegedim ticketing intrusion](/incidents/cegedim-ivanti-ticketing/) was disclosed on December 12. The public notices give no confirmed link to the cloud credential incident.

The full rotation list is linked from the [official incident page](https://status.ivanticloud.com/incidents/7s1snlgcr914) and requires sign-in.
