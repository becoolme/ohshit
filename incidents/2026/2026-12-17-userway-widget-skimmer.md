---
title: Report URI finds a skimmer campaign delivered through UserWay’s widget
summary: Report URI observed three periods of skimmer activity tied to a tampered UserWay accessibility script on December 17. A later loader listed 16 targets. Researchers verified a clean script, and UserWay reported an outage across all sites. Reflectiz observed a loader reference as late as 16:36 UTC.
splash: Sites that served the modified UserWay widget and shoppers who paid during the observed activity windows.
wipe: Keep the affected widget offline until verified clean. Provide an accessible fallback and investigate past browser activity.
inTheWildNote: Researchers recovered live skimmer code. The number of affected shoppers is unknown.
level: 4
date: '2026-12-17'
updated: '2026-12-20'
tags:
- UserWay
- browser scripts
- payment cards
inTheWild: 'yes'
timeline:
- date: 2026-12-17 03:46 UTC
  title: Researchers observe the changed script
  body: The modified widget is observed at 03:46 UTC. The file metadata indicates an earlier change at about 03:37 UTC.
- date: 2026-12-17 09:28 UTC
  title: The first two investigation windows open
  body: Report URI estimates 09:28–10:33 and 11:15–11:33 UTC from its observations.
- date: 2026-12-17 14:15 UTC
  title: Researchers observe the loader active for a third time
  body: The third activation was after 14:04 UTC. At 14:17:20 UTC the loader listed 14 targets.
- date: 2026-12-17 14:34 UTC
  title: Clean copy returns, with residual caching
  body: A clean file was restored at 14:34:21 UTC.
- date: 2026-12-17 14:43 UTC
  title: A later loader lists 16 targets
  body: Report URI observed the build at 14:43:20 UTC. Some CDN URLs still served stale widget copies at 14:54 UTC.
- date: 2026-12-17 15:32 UTC
  title: Researchers observe the malicious bucket gone and the widget unavailable
  body: At 15:32 UTC, Source Defense found that the loader bucket no longer existed and the main widget returned HTTP 403.
- date: 2026-12-17 17:37 UTC
  title: UserWay reports a widget outage
  body: UserWay says the widget is temporarily offline on all sites and that it is working to restore service.
- date: Dec 20, 2026
  title: Reflectiz revises its observation window
  body: Its December 17 monitoring showed an intermittent payload through about 14:45 UTC and a loader reference on at least one site at 16:36 UTC.
checklist:
- title: Contain the affected widget without losing access
  hint: Identify where checkout pages load UserWay. Disable the affected widget and test accessible alternatives. Use browser monitoring and Content Security Policy as additional controls. Review unexpected WebRTC connections on checkout and payment pages. Source Defense warns that the connect-src directive may miss WebRTC traffic. Verify clean assets and cached responses before restoring the widget.
- title: Preserve browser evidence and check published indicators
  hint: Review browser telemetry for the first two windows and again from after 14:04 UTC. Include cached or retained loader references through at least the separate 16:36 UTC Reflectiz observation. Preserve affected CDN responses and contact your payment acquirer if payment data may have been exposed. Hunt for published malicious network indicators including userway-static[.]s3[.]amazonaws[.]com, bigbullmarketing[.]com, topadi[.]com, libgyjka[.]top, hgnklghtu[.]top, 204.194.50[.]215, 204.194.51[.]216 and 104.234.172[.]128. Compare the UserWay asset to known-good files. Source Defense reports additional campaign indicators including paths /_cf/ice and /_cf/rel and hosts qzmxui[.]com, puhomu[.]com, penns-static.s3.amazonaws[.]com, dovuwu[.]com, jqzwex[.]com, rojuso[.]com, jakeve[.]com, gufitu[.]com, zjxqav[.]com, northbridgeads[.]com, shoeshowmega.bigbullmarketing[.]com, liveghotbfg[.]top, 134.122.208[.]174, 134.122.208[.]181 and 104.234.172[.]198. Its full table also gives URL paths, nine file hashes and script markers. See Report URI’s full table for additional hashes, URLs and script markers. ujs[.]cx and turn.cloudflare[.]com are public services. A match alone does not establish payment-data theft.
- title: Verify unusual charges with the card issuer
  hint: If a merchant notifies you that your checkout may have been exposed, follow its confirmed guidance and review card activity. Contact the issuer using the number on the back of your card for unfamiliar charges.
sources:
- name: Report URI research and restoration update
  says: Documents the modified widget, investigation windows, restoration observations and incident indicators.
  url: https://blog.report-uri.com/magecart-supply-chain-attack-userway-accessibility-widget-compromised/
  primary: true
- name: UserWay service status notice
  says: Confirms the widget outage and reports that restoration is underway.
  url: https://status.userway.org/incident/1158960?mp=true
  primary: true
- name: Source Defense independent campaign investigation
  says: Reports the bucket and widget going offline and distinguishes browser connections from confirmed skimming.
  url: https://sourcedefense.com/resources/sd-research/one-attacker-toolkit-four-third-party-providers-inside-a-webrtc-magecart-campaign/
  primary: true
- name: Reflectiz research and December 20 correction
  url: https://www.reflectiz.com/blog/userway-widget-compromised-webrtc-skimmer/
  primary: true
  says: Extends its observed payload window and documents the later loader reference. Its adoption and monitoring counts do not measure theft.
---

Report URI found that UserWay’s accessibility widget script had been modified on December 17. The researchers recovered skimmers for ten businesses in the initial investigation and used 09:28–10:33 and 11:15–11:33 UTC as conservative windows. They confirmed that four of those businesses’ pages loaded the altered widget and contacted the malicious host. For the other six they recovered skimmers designed for those checkout pages. Their expanded timeline records the loader active again at 14:15 UTC, after 14:04 UTC. A build listed 14 targets at 14:17:20 UTC and another listed 16 at 14:43:20 UTC. The lists describe targeting. The number of merchants whose checkout data was sent and the number of affected customers remain unknown. Sites that loaded the altered widget were potentially exposed outside the initial checkout windows.

The clean script returned at 14:34:21 UTC. The researchers still observed stale copies at some CDN URLs at 14:54 UTC, and estimated that a browser could still be using a cached copy until about 15:55 UTC. Reflectiz’s December 20 correction reports intermittent delivery of its observed payload until about 14:45 UTC and a reference to that payload still present on at least one monitored site at 16:36 UTC. This later observation establishes the reference was present. It does not establish that the payload was still served or that payment data was stolen. Reflectiz reports that 654 sites in its monitoring dataset used UserWay. That count measures widget adoption in the dataset. The original intrusion method and full scope remain unknown.

In a separate analysis, Source Defense reported that by 15:32 UTC the third-party bucket used by the modified widget was gone and the widget itself returned HTTP 403. By 15:34 UTC, its review of public scans counted 59 websites contacting the host associated with the malicious loader. Those contacts do not establish that checkout data left any of those sites, and the count measures a different population from the loader’s target lists.

At 17:37 UTC UserWay and Level Access reported that the widget was temporarily offline across all sites. The notice lists the widget and API services and gives no cause or restoration estimate. While the widget is offline, keep an accessible fallback available. Before resuming use, confirm that the widget is available and verify the script actually served, including cached responses.

Report URI links the campaign to related infrastructure seen in the separate [Lowe’s checkout incident](/incidents/lowes-checkout-skimmer/). This disclosure concerns a distinct compromised widget and additional targeted sites.
