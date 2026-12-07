---
title: Collab.Land warns against bot-created webhook links amid drainer reports
level: 3
date: '2026-12-07'
tags:
- Collab.Land
- Discord
- webhooks
- wallet drainer
summary: Collab.Land is investigating reports and warns users not to click links posted through webhooks created by its bot. Quit reports drainer messages and recommends removing the bot as a precaution. The vendor has not confirmed the entry point, scope, losses or completed remediation.
splash: Discord communities using the Collab.Land bot and members encountering links from webhooks it created.
wipe: Do not click the flagged webhook links; admins should review the bot and its webhooks, preserve evidence and follow official updates.
inTheWild: unknown
inTheWildNote: Quit reports drainer messages; the vendor has not confirmed the mechanism or losses.
cves: []
fixed: []
timeline:
- date: Dec 7, 2026
  title: Quit reports suspected bot compromise and drainer messages
  body: The researcher says the bot appears compromised and is posting drainers in servers; recommends not clicking and removing it from servers as a precaution. This is a report, not a confirmed root-cause analysis.
- date: Dec 7, 2026
  title: Collab.Land acknowledges reports and investigates
  body: The project says its team is aware of the reports and actively investigating.
- date: Dec 7, 2026
  title: Vendor warns against bot-created webhook links
  body: Collab.Land advises users not to click any links posted through webhooks created by its bot. It does not announce completed containment, bot-token rotation or a safe restart.
checklist:
- title: Stop following links from the flagged webhooks
  hint: Use Collab.Land’s official @collabland notices below, opened independently. Its December7 warning specifically covers links posted through webhooks created by the bot. Do not use a verification or recovery link from such a message, even if its name/avatar looks familiar.
- title: Review the bot and its webhooks in your server
  hint: 'Quit recommends removing the bot as a precaution. For admins, Discord documents Server Settings > Integrations: inspect the bot/app, its requested permissions and associated webhooks, including who added each webhook, when and which channel it posts to. Preserve message links and screenshots, and remove suspicious webhooks through those controls. Review the webhooks as well as the bot entry; no vendor-confirmed all-clear or restart procedure is published in the cited notices.'
- title: Reject requests to move funds or reveal wallet secrets
  hint: Collab.Land’s normal verification is documented as read-only access to public holdings, not permission to act for your wallet. Its support will not contact you first or request a private key/seed phrase. Stop if a message asks for a transfer, token approval or secret; if you already signed, preserve the transaction/signature details and review them through your wallet provider’s independently opened support rather than signing another message claiming to reverse it.
- title: Preserve and report the actual sender and message
  hint: Use the support-ticket link in Collab.Land’s Report Scams documentation. Include the sender user ID, full bot-profile screenshot, Discord message link (right click/long press > Copy Message Link), server invite URL and suspicious website URL without visiting it. The documentation lists legitimate bot ID 704521096837464076; that is an identity reference, not a malicious indicator or proof a message is safe. A name or ID match alone does not prove compromise or wallet loss.
sources:
- name: Collab.Land original webhook precaution
  url: https://x.com/collabland/status/2129836984676082167
  primary: true
  says: December7 vendor warning not to click links posted through webhooks created by its bot; no root cause, loss count or completed remediation.
- name: Collab.Land original investigation acknowledgement
  url: https://x.com/collabland/status/2129826769624830042
  primary: true
  says: Project says reports are known and actively investigated, without confirming a platform-wide compromise.
- name: Quit original drainer warning
  url: https://x.com/0xQuit/status/2129817054714945965
  primary: true
  says: Researcher reports apparent bot compromise and drainer messages, recommends avoiding links/removing the bot. The attached screenshot could not be read due to public media HTTP403; no screenshot-only indicator is inferred.
- name: Public copy of vendor warning
  url: https://teapawt.org/collabland/status/2129836984676082167
  primary: false
  says: Full readable copy checked against official embed; same evidentiary origin, not independent corroboration.
- name: Collab.Land security and privacy documentation
  url: https://docs.collab.land/help-docs/FAQ/security/
  primary: true
  says: Normal verification is read-only; support does not initiate contact or request wallet secrets. General guidance, not proof the incident is contained.
- name: Discord server integration controls
  url: https://support.discord.com/hc/en-us/articles/360045093012-Server-Integrations-Page
  primary: true
  says: Documents bot/app permissions and associated webhook review, creator/time/channel details and webhook deletion. General defensive controls, not an incident finding.
- name: Collab.Land scam-reporting documentation
  url: https://docs.collab.land/help-docs/FAQ/report-scams/
  primary: true
  says: Lists legitimate bot ID and support-ticket evidence requirements; normal identity references are not attacker indicators.
---

Collab.Land has issued a precautionary warning about links posted through webhooks created by its bot, after security researcher Quit reported drainer messages in Discord servers and an apparent bot compromise. The project acknowledges the reports and is investigating. This is a warning about an active reported distribution route, not a completed technical explanation of how access was obtained.

L3 reflects actionable vendor guidance concerning a widely integrated community-verification service while scope and mechanism remain unresolved. The cited project notices do not confirm that all Collab.Land infrastructure, every installed bot, Discord itself or individual wallets were compromised. They do not establish token theft, an affected-server/user count or a confirmed loss total. The researcher’s suspicion must not be promoted to a vendor-confirmed platform breach.

The affected route in the warning is **messages from webhooks created by the Collab.Land bot**. Discord documents that webhooks can have their own name, avatar and destination channel, and associated webhooks are visible under the bot/app integration. Admins should inspect the actual integration and webhooks, preserve evidence and remove suspicious posting paths; members should avoid the flagged links. Normal read-only verification does not justify signing a token approval or supplying a seed phrase.

The vendor has not announced a vulnerable release, CVE, patch version, completed token rotation, full containment or a safe re-enable procedure in the cited notices. It has not supplied malicious domains or wallet addresses in those statements. The researcher’s attached screenshot was inaccessible through its public media URL; this entry does not claim to have extracted its indicators. No loss is inferred from replies, an unsolicited message or onchain transfers alone. Follow the original project account for the investigation and recovery instructions, and submit evidence through independently opened official support.
