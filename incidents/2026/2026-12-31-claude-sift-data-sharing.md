---
title: Claude sent private titles and some mobile location data to Sift
level: 3
date: 2026-12-31
tags: [Claude, Anthropic, Sift, privacy]
summary: Anthropic confirms erroneous sharing with its fraud vendor, including titles that may contain prompt text. Refresh web tabs, restart Desktop and update mobile apps to 1.260709 or later; vendor-side deletion and investigation remain ongoing.
splash: Claude web/Desktop users across all plans; some Code/Duet surfaces, Console URLs and permission-enabled mobile location data.
wipe: Refresh web tabs, restart Claude Desktop, update iOS/Android to 1.260709+ and review sensitive titles or prompt-bearing URLs.
inTheWild: n/a
inTheWildNote: Confirmed erroneous vendor sharing; no malicious exploitation established.
timeline:
  - date: Dec 31, 2026, 02:12 UTC
    title: Researcher publicly reports plaintext titles in cached requests
    body: David Bellamy describes account IDs, hardware details, chat URLs and sensitive conversation titles in requests from one Mac. This does not establish a population total.
  - date: Jan 1, 2027, 02:24 UTC
    title: Anthropic acknowledges privacy failures and delayed communication
    body: Engineering lead Rahul Patil promises vendor and data-collection audits, published operating principles and additional investment. These are commitments, not completed remediation.
checklist:
  - title: Apply the Sift-specific client refresh instructions
    hint: Refresh every open Claude or Claude Duet web tab and restart Claude Desktop. On iOS and Android, check the installed app version and update through the official store to 1.260709 or later. Ask users of unmanaged devices to do the same. These steps apply the vendor's fixes; they do not prove historical data has been deleted.
  - title: Assess what sensitive information could be in titles and URLs
    hint: Review relevant chat, project and artifact names and any links with pre-filled prompts. Console URLs may contain search text, usage filters or the beginning of shared Playground prompts. Record possible sensitive exposure for your privacy/security team; reset a secret through its issuing service if your assessment finds it was exposed. No blanket credential-compromise finding is published.
  - title: Keep the separate device-test remediation distinct
    hint: The other fraud-prevention test ran December 15–27 on fewer than 10% of personal-plan Desktop accounts, excluding Team/Enterprise. Its inactive code is removed in stable 20.3155.2, latest 20.9373.0+ or staggered 19.39161.8+; use the official update channel. Linux apt installs require sudo apt update && sudo apt upgrade; managed installs require IT to deploy the update. Those are device-test versions, not a Sift-specific Desktop fix version. An Umber Finch file alone does not prove the test ran.
  - title: Follow deletion and scope updates through official support
    hint: Contact Claude support or your Anthropic account team about affected surfaces and any sensitive records. Track the Sift help-center article for corrections and deletion progress; avoid treating a refreshed client, a promise to audit or a vendor assurance about model training as a final incident closure.
sources:
  - name: Anthropic original Sift data-sharing notice
    url: https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider
    primary: true
    says: Defines affected products and periods, exclusions, mobile prerequisites, refresh/version instructions and ongoing investigation/deletion. Readable through web retrieval; direct HTTP returned 403.
  - name: David Bellamy original research post, December 31
    url: https://x.com/DavidRBellamy/status/2138458339247833340
    primary: true
    says: First-hand observations from one Mac, not a mass victim count. Public post copy read through api.fxtwitter.com with December31 02:12:53 UTC metadata.
  - name: Anthropic engineering lead's original January 1 statement
    url: https://x.com/AnthropicAI/status/2138823724597948788
    primary: true
    says: Acknowledges two privacy incidents, communication failures and planned audits/investment; public copy read through api.fxtwitter.com with January1 02:24:48 UTC metadata.
  - name: Anthropic separate fraud-prevention test removal notice
    url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
    primary: true
    says: Device-test scope and release-channel cleanup versions must not be confused with Sift sharing, which also affected Team and Enterprise.
---

Anthropic says **titles** reached Sift, its fraud-detection supplier. They can reproduce prompts, despite usually being short summaries. Full conversations and API requests/responses were not shared. Page addresses could also expose prompt text. Mobile location collection required prior location permission and apps released **September 2025–July 2026**.

The title-sharing windows are **June 2024–December 2026** for Claude web/Desktop on all plans, **January–May 2026** for Code web, **January–December 2026** for Code Desktop, and **September–December 2026** for Duet web/Desktop. Exclusions cover the API, Bedrock, Vertex AI, Foundry, terminal Code, third-party-mode Desktop and Claude for Government.

This is rated L3 because a mainstream service exposed potentially sensitive metadata; no affected-user total establishes a mass leak. Bellamy's **December 31** public observation supplies the disclosure date. Anthropic's **January 1** acknowledgement is later, not the start of collection. No CVE, attacker, confirmed account takeover or financial-loss total is established.

Sift's assurance that title data is not used for model training does not undo disclosure. Deletion and the investigation remain underway. The separate, discontinued device-fingerprinting test did not read chats/documents and excluded Team/Enterprise; those exclusions do **not** apply to Sift title sharing.

The public copies actually read are the [researcher's post](https://api.fxtwitter.com/DavidRBellamy/status/2138458339247833340) and [Anthropic's statement](https://api.fxtwitter.com/AnthropicAI/status/2138823724597948788); original post URLs are listed above.
