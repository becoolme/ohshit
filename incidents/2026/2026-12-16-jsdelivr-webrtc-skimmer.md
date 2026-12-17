---
title: Reflectiz finds disguised WebRTC payment skimmer loaders on eight websites
summary: Reflectiz confirmed malicious loaders on eight live sites. The scripts imitated popular libraries and were delivered from GitHub repositories via jsDelivr. The researchers did not assess checkout or establish any theft of customers’ payment data.
splash: Sites with the injected references in shared templates or page headers, and visitors to affected payment flows.
wipe: Preserve and remove unauthorized scripts, review shared templates and payment pages, and enforce script authorization.
inTheWildNote: Reflectiz observed malicious loaders on eight live sites. Card theft remains unknown.
level: 4
date: '2026-12-16'
tags:
- skimming
- WebRTC
- e-commerce
inTheWild: 'yes'
timeline:
- date: Nov 30, 2026
  title: Earliest variant noted in the report
  body: Reflectiz dates a fake jQuery variant to this day.
- date: Dec 15, 2026, 16:06 UTC
  title: Reflectiz captures a live placement
  body: Reflectiz captures the fake Vue script on the first website. Its repository’s only commit was at 03:44 UTC that day.
- date: Dec 16, 2026
  title: Report published and accounts removed
  body: Reflectiz notified the affected organizations and both services. GitHub removed the five accounts. Reflectiz found the injected references gone from the public pages it rechecked on all six regional sites.
checklist:
- title: Audit shared templates and payment pages
  hint: Compare retained HTML, headers, footers, script inventories and browser telemetry with trusted copies. Review the repository owner and exact file behind each approved CDN URL.
- title: Hunt the published indicators
  hint: The six-site fake Vue file had SHA-256 c96423e1cf2b1296e27ee61685f16154839366bdbf9b973cb090892b314633d2. Correlate unexpected image event handlers or header libraries, unfamiliar GitHub-backed paths on cdn.jsdelivr[.]net, the ChatSDK global and anomalous WebRTC traffic on UDP 40000. The report counts nine peer addresses without listing their values. Check asset provenance and content as well. A match in isolation does not prove compromise.
- title: Contain and verify
  hint: Preserve affected HTML, scripts and change logs. Remove unauthorized references, investigate who modified the content, and separately validate checkout with test data. Enforce a Content Security Policy that blocks unauthorized inline handlers and string evaluation. Review browser telemetry separately for unexpected WebRTC connections. Coordinate the exposure window and any notifications with your payment processor or acquirer.
- title: Check for payment-card misuse if notified
  hint: If a merchant confirms your checkout was affected, verify the notice independently. Review card statements and discuss unexpected charges or card replacement with the issuer.
sources:
- name: Reflectiz original investigation
  says: Documents the eight live sites, the observed files and public indicators, removal, and what the research could establish about card-data impact.
  url: https://www.reflectiz.com/blog/webrtc-skimmer-github-jsdelivr/
  primary: true
- name: Guardio’s November PaperCut investigation
  says: Documents the earlier newspaper checkout campaign used for the comparison.
  url: https://guard.io/labs/papercut---80-us-newspaper-websites-served-a-credit-card-stealer
  primary: true
---

Reflectiz found the loaders on eight websites. Six regional sites on one platform loaded the same fake Vue file from a modified shared footer. The other two used different placements or variants. The research found 11 variants associated with five GitHub accounts and identified nine distinct peer addresses. The genuine jsDelivr service delivered files uploaded to those repositories. Reflectiz found no evidence that GitHub, jsDelivr or the official library packages were compromised.

The malicious code was present on live pages, including pages reached before checkout. Reflectiz did not test checkout, connect to the remote servers or retrieve the next-stage code. Whether customers’ card details were exposed is unknown. Public CDN statistics counted 240,383 requests across nine files over 30 days and excluded both fake Vue files. Of those requests, 211,516 were for eight variants with no confirmed deployment. Traffic includes repeat and automated requests and cannot determine the affected shopper count. Reflectiz reported that GitHub removed all five accounts and that jsDelivr had yet to remove the files when the research appeared. The cleanup observation covers only the public pages rechecked at the six regional sites.

Reflectiz compared this group with Guardio’s November newspaper skimmer and found similar loaders with entirely different accounts and peer addresses. The common operator remains unverified. The separately documented [November retail WebRTC skimmer](/incidents/retail-webrtc-skimmer/) involved different retailers and delivery paths.
