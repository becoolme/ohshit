---
title: Collab.Land confirms bot-permission abuse; admins must remove malicious webhooks
level: 4
date: '2026-12-07'
updated: '2026-12-07'
tags:
- Collab.Land
- Discord
- webhooks
- wallet drainer
summary: Collab.Land confirms unauthorized parties abused bot admin permissions on specific servers to create channels and post malicious links. It says identified Discord and Telegram issues are fixed, but admins must delete existing malicious webhooks and messages. Root cause, full scope and losses remain unconfirmed; bot removal is not currently required.
splash: Servers where Collab.Land held admin permissions and members exposed to malicious links; the vendor also reports a Telegram fix.
wipe: Delete existing malicious webhooks and messages; do not follow old links, connect wallets or sign through them. Track the ongoing investigation.
inTheWild: 'yes'
inTheWildNote: Collab.Land confirms unauthorized bot-permission abuse and malicious link posting.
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
- date: Dec 7, 2026
  title: Project reports Discord fix, then Telegram fix
  body: Successive updates say the affected method can no longer create new malicious webhooks or post new links, then report the Telegram issue resolved. Existing malicious Discord webhooks must still be deleted by server admins; earlier links remain unsafe.
- date: Dec 7, 2026
  title: Vendor confirms permission abuse and publishes cleanup FAQ
  body: Collab.Land confirms an incident on specific servers where the bot had administrative permissions, used to create channels and post malicious links. It says identified Discord and Telegram issues are fixed, but root cause and full scope remain under investigation. Deleting messages alone is insufficient; admins must remove existing malicious webhooks. The FAQ says bot removal is not currently required.
checklist:
- title: Stop following links from the flagged webhooks
  hint: Use Collab.Land’s official @collabland notices below, opened independently. Its December7 warning specifically covers links posted through webhooks created by the bot. Do not use a verification or recovery link from such a message, even if its name/avatar looks familiar.
- title: Review the bot and its webhooks in your server
  hint: 'Discord documents Server Settings > Integrations: inspect the bot/app, its administrative permissions and associated webhooks, including creator, creation time and destination channel. Preserve message links/screenshots, then delete malicious webhooks and remove malicious messages. Collab.Land says deleting messages alone is insufficient and existing webhooks survive the fix. Quit initially recommended bot removal as a precaution; the later vendor FAQ says removal is not currently required. Neither retaining nor removing the bot replaces webhook cleanup or establishes that every server is unaffected.'
- title: Reject requests to move funds or reveal wallet secrets
  hint: Collab.Land’s normal verification is read-only access to public holdings, not permission to move funds. Its support will not contact you first or request a private key/seed phrase. Do not connect a wallet, sign transactions or share information through incident links, even after the service fix. The vendor says anyone who connected or signed should review wallet activity with their wallet provider or a trusted security resource. Preserve transaction/signature details and use independently opened support; do not sign another message claiming to reverse a loss.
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
- name: Collab.Land Discord containment update
  url: https://x.com/collabland/status/2129951967971779045
  primary: true
  says: Reports the Discord issue resolved and new posting/webhook creation through the affected method stopped, while existing malicious webhooks require admin deletion and Telegram investigation initially continues.
- name: Collab.Land Telegram containment update
  url: https://x.com/collabland/status/2129953845312971020
  primary: true
  says: Engineering reports Telegram resolved as well; existing Discord webhook cleanup and avoidance of earlier malicious links are still required.
- name: Collab.Land confirmed-incident statement
  url: https://x.com/collabland/status/2129962330729685196
  primary: true
  says: Confirms an incident affecting specific servers and unauthorized channel creation/malicious posting through the bot, while root cause/full scope remain under investigation and normal wallet connections remain read-only.
- name: Collab.Land security incident FAQ
  url: https://x.com/collabland/status/2129970963655839913
  primary: true
  says: Confirms abuse of bot administrative permissions, fixes for identified Discord/Telegram issues, mandatory deletion of existing malicious webhooks as well as messages, connected/signed-wallet review and no current requirement to remove the bot. No full scope, root cause or loss accounting is provided.
- name: Public copy of Collab.Land incident FAQ
  url: https://teapawt.org/collabland/status/2129970963655839913
  primary: false
  says: Full readable copy checked against the original project statement; same evidentiary origin, not independent corroboration.
---

Collab.Land initially warned against links posted through webhooks created by its bot after researcher Quit reported drainer messages and apparent bot compromise. Later on December 7, the vendor **confirmed an incident affecting specific servers where the bot had administrative permissions**. Unauthorized parties used those permissions to create channels and post malicious links. This confirms abuse of the service's bot permissions, while the technical root cause and full scope remain under investigation.

The entry moves from L3 to **L4** because the vendor now confirms malicious use of bot administrative permissions, beyond the earlier reports and precautionary warning. The notices do not establish that all Collab.Land infrastructure, every installed bot, Discord or Telegram itself, or individual wallets were compromised. No affected-server/user count, token theft or confirmed loss total is supplied. Normal read-only wallet verification does not authorize moving funds, but that does not make signatures obtained through malicious links safe.

The project first reported the Discord issue fixed and the affected method unable to create new malicious webhooks or post new links, then said the Telegram issue was also resolved. Its later FAQ says the identified issues on both platforms have been addressed; these are vendor containment claims, not a completed forensic report. **Existing malicious webhooks must still be deleted by server admins. Deleting messages alone is insufficient.** Remove malicious messages too and continue avoiding old links. Discord's integration controls expose webhook names, avatars, creators and destination channels for review; bot removal alone is not the prescribed cleanup.

Quit's early precautionary recommendation was to remove the bot. The later vendor FAQ says removal is **not currently required** as part of remediation, while webhook and message deletion remains necessary. Members who connected a wallet or signed through a malicious link should review their wallet activity and seek guidance through their wallet provider or a trusted security resource. Do not reconnect, sign or disclose secrets through those links.

The vendor has not published a vulnerable release, CVE, patch version, completed token rotation, final root cause or loss accounting. Its statements contain no malicious domains or wallet addresses. The researcher's attached screenshot was inaccessible through its public media URL; no screenshot-only indicators are inferred. No loss is inferred from replies, unsolicited messages or onchain transfers alone. Follow the original project account for verified findings and use independently opened official support to submit evidence.
