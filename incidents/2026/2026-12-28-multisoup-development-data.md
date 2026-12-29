---
title: Multisoup server breach exposes customer data, including Obayashi development records
level: 4
date: '2026-12-28'
tags: [Multisoup, Obayashi, data breach, development servers]
summary: Multisoup confirms a December 11 intrusion spread from a public server to some customer production servers and internal development servers, with data leakage. Obayashi confirms names and construction-site addresses in development material supplied around 2013 and 2021 leaked. Scope remains under investigation; Multisoup says iField is outside this incident.
splash: Some Multisoup customers and people in Obayashi development records; Multisoup says the iField environment is outside scope.
wipe: Verify exposure with the supplier, preserve evidence, confirm containment and remediation before reconnecting, and watch for impersonation messages.
inTheWild: 'yes'
inTheWildNote: Multisoup confirms intrusion and leakage; Obayashi confirms personal data leaked.
cves: []
fixed: []
timeline:
- date: Dec 11, 2026
  title: Intrusion through a vulnerable public server spreads to other environments
  body: Multisoup says some customer production servers in the same cloud environment suffered attacks, unauthorized access and data leakage. Remote code execution also reached its internal development environment; an internal server became a foothold for attacks on other development servers on that network, with leakage confirmed on several servers.
- date: Dec 21, 2026
  title: Multisoup privately notifies Obayashi
  body: Obayashi receives the supplier's leakage notice and verifies that personal information in material supplied for system development around 2013 and 2021 leaked. Those years describe the data handover, not the intrusion date.
- date: Dec 28, 2026
  title: Supplier and customer publish notices; investigation continues
  body: Multisoup reports stopping malicious processes, blocking inbound and outbound external connections for its internal development environment, and stopping all servers in the affected cloud environment. Obayashi says it is identifying affected information and people and will contact them individually where possible; neither notice announces completed recovery.
checklist:
- title: Establish whether your data or environment is affected
  hint: Check individual notices and known project contacts with Multisoup. Include old development handovers and former personnel when identifying exposure; Obayashi identifies material supplied around 2013 and 2021. Multisoup's published contact is contact@multisoup.co.jp or 03-3518-9013. Its statement excludes the iField environment from this incident; do not infer that every customer or service was compromised.
- title: Preserve records and request a specific exposure assessment
  hint: Retain supplier notices, project and data-handover records, and available access logs before changing or deleting evidence. Ask which production or development servers and data sets were affected and what period was exposed. No affected-person count, full data inventory or credential compromise is published. If your own assessment identifies exposed credentials, revoke and replace those credentials and review their use; do not assume the notices confirm secret theft.
- title: Verify containment and remediation before reconnecting
  hint: Ask the supplier to confirm the stopped servers in the affected cloud environment and both inbound and outbound external isolation for internal development. Stopping a malicious process does not establish that persistence is removed or that reconnection is safe. Request validated remediation and restoration guidance before restoring affected integrations. No CVE, fixed version, public exploit indicator or completed recovery is supplied; there is no published version threshold to check.
- title: Verify personal-data notifications through known channels
  hint: Obayashi's contact is privacy@ml.obayashi.co.jp. It is identifying affected people and will contact them where possible; people with unknown contact details may receive only the public notice. Independently verify messages purporting to come from Obayashi or its service provider, and avoid unsolicited URLs and attachments. Follow the companies' original notices for scope and recovery updates; Obayashi's announced regulatory procedures include a report to Japan's Personal Information Protection Commission, but the notice does not confirm that filing is complete.
sources:
- name: Multisoup original server intrusion and information leakage notice
  url: https://www.multisoup.co.jp/news/20261228/
  primary: true
  says: December 28 notice confirms December 11 intrusion, leakage across some customer production and internal development servers, containment and continuing investigation. It explicitly excludes the iField environment. The web reader was unavailable; the full public original was read through a normal HTTP fetch.
- name: Obayashi original personal information leakage notice
  url: https://www.obayashi.co.jp/news/detail/news20261228_3.html
  primary: true
  says: December 28 notice confirms personal data leaked from Multisoup's development server, December 21 supplier notification, data supplied around 2013 and 2021, affected data categories, ongoing identification, notification plans and an impersonation warning.
---

Multisoup confirms that an attacker entered a **vulnerable public server on December 11**. The attack reached some customer production servers in the same cloud environment and, through remote code execution, the company's internal development environment. A compromised internal server was used to attack other development servers on the same network. Multisoup confirms data leakage from several servers and information entrusted by some business partners. This is a confirmed intrusion and customer-data breach, supporting L4; the number of servers is not a count of affected customers or people.

Obayashi identifies one concrete downstream exposure. Its system supports checking construction records and responding to disasters. Material it supplied to Multisoup **around 2013 and 2021 for system development** included ordering clients' names and construction-site addresses, plus names of current and former employees, including construction-office heads, system staff and users. Those handover years are not attack dates, and construction-site addresses should not all be described as residential addresses. No number of affected people or records is disclosed.

The supplier says it stopped malicious processes, blocked **both inbound and outbound external connections** for internal development, and stopped all servers in **the affected cloud environment**. This does not mean all Multisoup services worldwide were shut down. Its December 28 notice explicitly states that the **iField environment is outside this incident's scope**; that is the supplier's current scope statement, not an independent audit of every service.

Obayashi received private notification on December 21; both original public notices are dated December 28. Multisoup is individually contacting customers whose impact is known, while Obayashi is still identifying affected information and people. Obayashi plans individual contact where possible and uses its public notice for those it cannot reach. It says it will carry out required procedures including a regulatory report; do not treat that as confirmation of a completed filing.

Neither notice gives a final loss figure, complete exposure inventory, fixed software release, technical vulnerability identifier or restoration date. Preserve evidence and obtain project-specific confirmation rather than treating isolation as completed cleanup. Follow the original notices and independently verify any message asking you to open an attachment or follow a recovery link.
