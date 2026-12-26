---
title: ChatSDK payment skimmers persist after CDN takedowns and move to new servers
summary: Reflectiz found eight sites; Report URI counted 11 loaders, nine accounts and 1,061,562 CDN requests in 30 days. RenCommerce surveys count 220, 285 and 310 sites with differing scopes. ChatSDK re-armed and changed ports; RenCommerce’s script stayed altered December25 while its old server was dark. Stolen-card totals are unknown.
splash: Sites with the injected references in shared templates or page headers, and visitors to affected payment flows.
wipe: Preserve and remove unauthorized scripts, review shared templates and payment pages, and enforce script authorization.
inTheWildNote: Reflectiz observed malicious loaders on eight live sites. Card theft remains unknown.
level: 4
date: '2026-12-16'
updated: '2026-12-26'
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
- date: Dec 18, 2026
  title: Report URI verifies more placements and CDN activity
  body: The report counts 11 loaders, nine accounts and 1,061,562 CDN requests, describes observations on three sites and later reports the listed files stopped serving from the CDN.
- date: Dec 18, 2026
  title: Sansec discloses modified RenCommerce shared script
  body: Sansec finds 79 storefronts still loading the modified file and notifies RenCommerce.
- date: Dec 19, 2026
  title: Report URI confirms a shared server and broadens the survey
  body: Report URI identifies 285 distinct storefronts loading the modified file and links its WebRTC server to one of the jsDelivr loaders.
- date: Dec 20, 2026
  title: Sansec expands its count and confirms continued delivery
  body: Sansec identifies 220 stores loading the file on their own domains and reports the modified file is still available from RenCommerce's CDN.
- date: Dec 23, 2026, 02:59–03:00 UTC
  title: Alabama county files are armed again on a new port
  body: Guardio observes the ChatSDK loader restored across 14 county S3 buckets after a December21 pause, now using 31.222.250[.]138 on UDP 45179. This bypasses a hunt restricted to the older fleet’s certificate or UDP40000.
- date: Dec 24, 2026
  title: Guardio and Ohey publish broader campaign follow-up
  body: Guardio documents over 300 payment pages and 1,698,885 jsDelivr requests over November10–December18. Ohey maps 43 servers including three Wave5 peers and reports its separate December19 RenCommerce sweep counted 310 stores. These scopes overlap earlier reports and are not additive victim totals.
- date: Dec 25, 2026
  title: Repo removal and offline peers do not clear affected pages
  body: Ohey finds RenCommerce’s modified jQuery still served while its hardcoded peer is unreachable; 31 of 40 legacy nodes answer on TCP8443. At 08:19 UTC maxjohnson953 empties three repos. The Guatemala bus site also reads clean in the December25 checks; its exact removal time is not given. PR Ticket and Cheers Travel remain active end-to-end skimmers in Ohey’s checks.
checklist:
- title: Audit shared templates and payment pages
  hint: Compare retained HTML, headers, footers, script inventories and browser telemetry with trusted copies. Review the repository owner and exact file behind each approved CDN URL.
- title: Hunt the published indicators
  hint: The six-site fake Vue file had SHA-256 c96423e1cf2b1296e27ee61685f16154839366bdbf9b973cb090892b314633d2. Correlate unexpected image event handlers or header libraries, unfamiliar GitHub-backed paths on cdn.jsdelivr[.]net, the ChatSDK global and anomalous WebRTC traffic on UDP 40000. The report counts nine peer addresses without listing their values. Check asset provenance and content as well. A match in isolation does not prove compromise.
- title: Contain and verify
  hint: Preserve affected HTML, scripts and change logs. Remove unauthorized references, investigate who modified the content, and separately validate checkout with test data. Enforce a Content Security Policy that blocks unauthorized inline handlers and string evaluation. Review browser telemetry separately for unexpected WebRTC connections. Coordinate the exposure window and any notifications with your payment processor or acquirer.
- title: Check for payment-card misuse if notified
  hint: If a merchant confirms your checkout was affected, verify the notice independently. Review card statements and discuss unexpected charges or card replacement with the issuer.
- title: Check the newer network indicators
  hint: Match possible UDP 40000 connections against the 11 published peers 187[.]52[.]42[.]16, 187[.]52[.]42[.]25, 187[.]52[.]42[.]27, 89[.]116[.]246[.]4, 89[.]116[.]246[.]100, 89[.]116[.]246[.]131, 89[.]116[.]246[.]178, 89[.]117[.]134[.]66, 50[.]115[.]46[.]54, 107[.]149[.]55[.]159, 89[.]116[.]171[.]109. Use the original indicator table for all 11 script origins and the hash. Pin and verify legitimate CDN assets and narrow script permissions. A match alone does not prove theft, and no match does not rule it out.
- title: Check RenCommerce’s shared jQuery
  hint: Inspect the response for cdn[.]rencdn[.]com/assets/global/plugins/front/jquery.min.js. The malicious file, loader and skimmer have SHA-256 values e62495e1e7195c1dbcec684d15e62944d4986fb2d1d05e1523c3f723ec7f3038, d75cbe861f66224023c73af9d8173b02f554eee52b7979953869d99aa56c31d0, ead90362e3f9feb4fd6dbc186a2f7a4d79c84b63416b1140fba5a135c429ddd2, respectively. The researchers' clean copy hashes to c5aff4c33cfd63995781d8918e4c77753c1151bc3179efbd19f0ef0946d2a103. Correlate 187[.]52[.]42[.]25 on UDP 40000, DTLS fingerprint 88:29:B6:45:B2:AF:A8:0B:F4:50:8F:DD:0E:9C:34:A7:2D:2C:EA:9A:EA:3A:2D:B9:16:08:2C:C9:41:2D:3E:98, object header x-amz-meta-rtk with value append-20261125, globals ChatSDK and window.__chatFormMessageTemplate, and the ctrl and chat data channels. The CDN is a legitimate host. A match alone does not establish card theft.
- title: Suspend affected card payments and contact your acquirer
  hint: Pause affected payments while the altered file is in use. Ask RenCommerce to confirm replacement and CDN cache clearing, then verify checkout. Contact your payment provider and investigate completed and abandoned checkouts since November 25.
- title: Hunt the full expanded fleet and changing ports
  hint: 'The follow-up has more than ten ChatSDK indicators: Ohey maps 40 legacy peers plus three Wave5 peers. Legacy IPs (historically UDP40000, management TCP8443): 187[.]52.42.25, 187[.]52.42.27, 107[.]149.55.159, 107[.]149.55.134, 89[.]117.172.130, 89[.]116.171.109, 89[.]117.134.66, 89[.]116.44.80, 89[.]116.44.81, 89[.]116.44.82, 89[.]116.171.223, 89[.]116.246.4, 89[.]116.246.100, 89[.]116.246.131, 89[.]116.246.132, 89[.]116.246.144, 89[.]116.246.161, 89[.]116.246.164, 89[.]116.246.176, 89[.]116.246.178, 89[.]117.172.15, 89[.]117.172.119, 187[.]52.42.14, 187[.]52.42.16, 187[.]52.42.17, 187[.]52.42.18, 187[.]52.42.20, 187[.]52.42.24, 187[.]52.42.26, 187[.]52.42.29, 80[.]78.19.173, 107[.]149.55.130, 107[.]149.55.136, 107[.]149.55.138, 107[.]149.55.160, 107[.]149.55.161, 107[.]149.55.162, 107[.]149.55.163, 50[.]115.46.54, 23[.]167.252.79. Wave5: 103.114.160[.]107:47254, 82.29.67[.]68:26001, 31.222.250[.]138:45179; the last is UDP45179 in Guardio’s county build. Do not rely on TCP8443, UDP40000 or CN=WebRTC node management alone. Preserve ChatSDK, a=ice-lite, hello2:, ctrl/chat and a=candidate evidence. A fingerprint-only host is not a confirmed victim deployment; offline peers and no matches do not clear stored injectors. See Guardio and both Ohey tables for all hashes, account/file mappings and dated status. A match alone does not prove card theft.'
- title: Remove injectors as well as blocked delivery references
  hint: 'Search templates, stored contact text, image event handlers, payment bundles and county S3 customforms/jquery-3.6.3.min.js or jquery-3.6.4.min.js. Hunt cdn.jsdelivr[.]net/gh/<account>/ including maxjohnson953/{npm,react-18.3.2,ajax}; transport[.]bonto[.]page, cdnjs[.]bonto[.]page, cc2[.]bonto[.]page and vue[.]bonto[.]page (DNS-only evidence for the last); f5ucdj.pages[.]dev/init-39d2xr.js; dvtuw1sdeyetv.cloudfront[.]net/jquery-3.5.1.min.js; and the RenCommerce path above. Preserve local component_definitions.js and cheerstravel.com.au/js/intltelinput.js. Look for String.fromCodePoint.apply with .reverse() and createElement("script"). These CDNs/storage providers and affected merchant domains are legitimate services: correlate exact altered assets and time windows. Inspect storage permissions and access logs, remove unauthorized writers and rotate exposed administrative credentials. Restore trusted code, purge controlled caches and retest authorized checkout with test data before resuming; a blocked file, licence-only stub, HTTP403/404 or unreachable peer is not sufficient cleanup.'
- title: Expand archived bucket and account searches
  hint: 'For <county>.s3.amazonaws[.]com/customforms/jquery-3.6.3.min.js and jquery-3.6.4.min.js, Guardio lists all 14 bucket labels: autaugaal, barboural, bullockal, cleburneal, coosaal, elmoreal, henryal, jeffcoal, limestonecoal, maconal, morganal, russellal, shelbycountyalabama, wilcoxal. Its 13 historical GitHub accounts are caq586cxk2, wyuvlpnffm, h6xqyziicy, qvwx, mblzjjmvil, ynup6u7z, kfooorvwsx, falcon8639, ninimar123, fs82g9omml, l2913ppvb1, yjctdg5vy0, quiet-ledger28; include maxjohnson953 from Ohey separately. Commit-email leads: ninimarrioo@proton[.]me, papaabuu@proton[.]me, test99887711@proton[.]me, zcmtb@proton[.]me. Legacy management JARM: 40d40d40d00000000043d43d00043d6aff5ab0f4fc31897186312c9e639319. Use the source tables for complete loader hashes and per-account paths. These labels identify observed resources or attribution leads, not proof every government site, account user or provider was compromised. Correlate content, time and origin; preserve evidence and do not visit live skimmer peers or submit real card data.'
sources:
- name: Reflectiz original investigation
  says: Documents the eight live sites, the observed files and public indicators, removal, and what the research could establish about card-data impact.
  url: https://www.reflectiz.com/blog/webrtc-skimmer-github-jsdelivr/
  primary: true
- name: Guardio’s November PaperCut investigation
  says: Documents the earlier newspaper checkout campaign used for the comparison.
  url: https://guard.io/labs/papercut---80-us-newspaper-websites-served-a-credit-card-stealer
  primary: true
- name: Report URI December 18 investigation and takedown update
  says: Documents the loaders, accounts, request count, confirmed observations on sites and later CDN takedown.
  url: https://blog.report-uri.com/over-a-million-loads-the-payment-card-skimmers-hiding-on-jsdelivr/
  primary: true
- name: Sansec original RenCommerce investigation
  url: https://sansec.io/research/rencommerce-webrtc-skimmer
  primary: true
  says: Documents the modified shared file, the initial count of 79 storefronts, the December 20 revision to 220, continued delivery and cleanup guidance.
- name: Report URI original RenCommerce investigation
  url: https://blog.report-uri.com/one-jquery-file-285-stores-the-rencommerce-card-skimmer/
  primary: true
  says: Documents 285 distinct storefronts loading the modified file and links its peer to a jsDelivr loader.
- name: Guardio December24 PartyLine original follow-up
  url: https://guard.io/labs/partyline---the-card-skimming-crew-behind-papercut-on-300-payment-pages
  primary: true
  says: Original telemetry and archived artifacts document cross-platform loader overlap, 14-county re-arming, 1,698,885 CDN requests, issuer advice and complete indicators; initial write access and stolen-card total remain unknown.
- name: Ohey December19 original three-family research, updated December25
  url: https://ohey.ca/research/three-holiday-checkout-skimmers-december-2026/
  primary: true
  says: Independent 310-store RenCommerce sweep, full 40-node legacy ChatSDK fleet and distinct-family boundaries; December25 update links the newer status report.
- name: Ohey Christmas original research and December25 status update
  url: https://ohey.ca/research/christmas-2026-checkout-skimmers/
  primary: true
  says: Original browser/artifact checks map 43 ChatSDK nodes, Wave5 ports, local/fallback delivery and December25 repository/storefront changes; script presence, peer availability and actual card theft remain distinct.
---

Reflectiz found the loaders on eight websites. Six regional sites on one platform loaded the same fake Vue file from a modified shared footer. The other two used different placements or variants. The research found 11 variants associated with five GitHub accounts and identified nine distinct peer addresses. The genuine jsDelivr service delivered files uploaded to those repositories. Reflectiz found no evidence that GitHub, jsDelivr or the official library packages were compromised.

The malicious code was present on live pages, including pages reached before checkout. Reflectiz did not test checkout, connect to the remote servers or retrieve the next-stage code. Whether customers’ card details were exposed is unknown. Public CDN statistics counted 240,383 requests across nine files over 30 days and excluded both fake Vue files. Of those requests, 211,516 were for eight variants with no confirmed deployment. Traffic includes repeat and automated requests and cannot determine the affected shopper count. Reflectiz reported that GitHub removed all five accounts and that jsDelivr had yet to remove the files when the research appeared. The cleanup observation covers only the public pages rechecked at the six regional sites.

Reflectiz compared this group with Guardio’s November newspaper skimmer and found similar loaders with entirely different accounts and peer addresses. The common operator remains unverified. The separately documented [November retail WebRTC skimmer](/incidents/retail-webrtc-skimmer/) involved different retailers and delivery paths.

On December 18, Report URI reported a separate sample of 11 loaders across nine GitHub accounts with **1,061,562 CDN requests in 30 days**. That total can include repeat and automated requests. Its sample can overlap Reflectiz’s, so the counts cannot be added or used to estimate visitors, transactions or stolen cards. The researchers verified a loader on FedPhoneLine’s homepage and documented earlier observations on Aviatur on December 7 and the Australian Chamber Orchestra on December 8. The researchers did not observe those two placements again on recheck. They did not verify deployment on three other organizations associated only by file names or script targets. No theft of card data was established.

Report URI initially found eight files still served on December 18. Its later update said the listed malicious accounts were suspended and their files were no longer served by the CDN. Check cached copies, site references and earlier exposure separately. The investigators found infrastructure overlapping with PaperCut and similarities in later-stage code across incidents. Those observations do not identify a single operator or show that the CDN itself was compromised.

Sansec's December 18 disclosure found a modified shared jQuery file on RenCommerce's own CDN and 79 storefronts still loading it. On December 19, Report URI identified 285 distinct storefronts in its broader survey and verified that the file shared a WebRTC server with one jsDelivr loader. On December 20, Sansec revised its own count from 79 to 220 stores loading the file on their own domains and said RenCommerce's CDN still served it. Report URI's 285 includes about 273 shops on their own domains and other shops on RenCommerce subdomains. The investigators did not establish the overlap, so the counts cannot be added. Sansec says sites using RenCommerce's newer storefront do not load this file. The initial file modification route and the number of affected shoppers or cards stolen remain unknown. Exposure can include shoppers who entered card details and abandoned checkout. The jsDelivr takedown did not remove the separately hosted file.

Guardio’s **December24 PartyLine report** links the fake-library and RenCommerce deployments through shared loader artifacts and infrastructure, while leaving operator identity and initial write access unknown. It documents **over 300 payment pages** and **1,698,885 jsDelivr requests during November10–December18**. Those are pages and requests, not unique shoppers or stolen cards, and overlap the earlier Reflectiz/Report URI surveys. Ohey independently counted **310 RenCommerce storefronts on December19**; Sansec’s **220** and Report URI’s **285** retain their own scopes and dates. Do not sum them or apply Ohey’s wider five-family totals to ChatSDK. The separate QuickFetch/KghRtc family is not merged merely because it also uses WebRTC.

The takedowns interrupted delivery without removing every stored injector. Guardio found county files reduced to licence comments on December21, then re-armed in **14 Alabama county S3 buckets at 02:59–03:00 UTC on December23**, using **31.222.250[.]138:45179**. Ohey later found the 28 script URLs returning HTTP403 and four checked county portals clean on December24; that limited observation supersedes Guardio’s December23 live snapshot for those checked resources, not every merchant. Local script copies and new hosting paths also bypassed blocked GitHub-backed URLs. Guardio’s fingerprint survey did not tie every matching server to a known loader; inferred infrastructure is not a confirmed victim count or human attribution.

Ohey’s **December25** checks distinguish an altered file from a working data channel: RenCommerce still served the modified jQuery, but its hardcoded peer **187.52.42[.]25** was unreachable. **31 of 40** legacy nodes answered on TCP8443; three Wave5 peers bring Ohey’s mapped fleet to **43** and use changing ports without the old management fingerprint. At **08:19 UTC**, `maxjohnson953` emptied three repositories. The Guatemala bus site also read clean in the December25 checks, without a sourced exact removal time. Ohey still observed end-to-end skimmers at PR Ticket on **103.114.160[.]107:47254** and Cheers Travel on **187.52.42[.]18:40000**. These are dated research observations, not a guarantee of present availability, a universal all-clear or a quantified theft total. Preserve exposure evidence, remove injection paths and review payment impact with the acquirer even when a peer is offline.
