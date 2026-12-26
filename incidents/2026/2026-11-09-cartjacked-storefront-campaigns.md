---
title: CartJacked researchers verify live checkout skimmers and malware lures
summary: Guardio found live script injection, fake payment forms and ClickFix lures on compromised storefronts. Its October crawl estimate was about 12,200 hijacked shops. In sealed tests, code from 63 October shops captured a test card. The study does not count stolen customer cards.
splash: Compromised e-commerce pages, including checkout pages serving a skimmer and storefronts presenting fake verification prompts.
wipe: Inspect storefront and checkout as a guest, contain suspect scripts and verify the restored payment flow before reopening.
inTheWildNote: Guardio observed live malicious code and reproduced card capture with test data.
level: 4
date: '2026-11-09'
updated: '2026-12-26'
tags:
- e-commerce
- skimming
- ClickFix
inTheWild: 'yes'
timeline:
- date: Nov 9, 2026
  title: Guardio publishes CartJacked measurements
  body: The report separates crawl estimates, live storefront observations and sealed checkout testing.
- date: Nov 12, 2026
  title: Ohey counts 26 sites serving RTCGnaw
  body: The November 12 snapshot counts 26 affected sites observed since September 4 and identifies overlap with two hosts in the CartJacked appendix.
- date: Nov 14, 2026
  title: Ohey records a change in RTCGnaw contract routing
  body: Ohey dates a route from a BNB Smart Chain testnet contract to a Sepolia payload contract to November 14.
- date: Nov 15, 2026
  title: Ohey updates the observed RTCGnaw scope
  body: The cumulative count stays at 26 sites. Ohey matched 17 sites in the past 30 days and reads 16 related contracts daily.
- date: Nov 16, 2026
  title: Ohey updates the RTCGnaw match count
  body: Researchers matched 27 sites in their full dataset and 18 sites in the past 30 days.
- date: Dec 22, 2026
  title: Ohey dates a current Polygon destination change
  body: Its December 26 tracker lists six current RTCGnaw contracts; the Polygon row last changed on December 22. This live inventory differs from the historical 16-contract November snapshot and does not show that earlier destinations are safe.
- date: Dec 24, 2026
  title: RTCGnaw inline loaders found on five Electrolux Australia shops
  body: Ohey reports clarityws.org loaders on five brand stores and four other shops, with WebSocket delivery and HTTP fallback disguised as analytics.
- date: Dec 25, 2026
  title: Electrolux shops clean up while other RTCGnaw loaders remain
  body: Ohey reports maintenance from 06:29 UTC and all five stores back clean by 13:16 UTC. Its expanded snapshot counts 23 sites carrying the family across seven controllers, including tags whose controller is unavailable; that is not 23 verified card-theft sessions.
- date: Dec 26, 2026
  title: Electrolux reports remediation with investigation still open
  body: In statements quoted by ABC and AAP, the company dates the affected five-site window to September 1–December 25 and says checkout/payment services are restored. No evidence of core-system/database compromise is reported; affected customer numbers, actual card theft and notification scope remain unconfirmed.
checklist:
- title: Inspect and contain payment-page modifications
  hint: Compare production themes, plugins, inline scripts and third-party assets to known-good versions. Test payment as a guest in an isolated browser with test data. If you find a skimmer, preserve page, network and deploy evidence, suspend affected checkout and coordinate with your payment processor.
- title: Hunt the published network indicators
  hint: Guardio’s Selected indicators appendix lists 90 entries across seven groups. Network indicators include kjhg[.]lol · ath.pleh[.]org · gentle-dew-e922.avsecurity.workers[.]dev (newusdt.png, /download/Pro*.dll) · fastly.jsdelivr[.]net/gh/Katy7684/ · fastly.jsdelivr[.]net/gh/sdedyk172/ · cdn.jsdelivr[.]net/gh/zor-876/futures-import@04e2419/llm · dc84406c-gei55kj16cf-d1fa3d9fc.fablegrid[.]cc/install.ps1 · swingerwives[.]com · escapeai[.]live/loader_v2.sh · t-trustrest[.]com/govnologi/ · cosmical2049[.]com · copiose[.]org · interseq[.]at · latoem[.]biz · ncheck-brows[.]beer · hagosuro[.]lc · gfisoda[.]biz · forecast-chaos[.]com · stand-medal[.]com · notion-brown[.]com · railroad-boot[.]com · great-basic[.]com · highlight-pyramid[.]com · basic-junior[.]com · cold-pyramid[.]com (September) · rehearsal-b[.]com · correspondabb[.]com · chordapple[.]com (October; some already in September) · hostpdf[.]co · zendlock[.]shop · ledon[.]pics · iresume[.]shop · jetmaster[.]wiki · globalstat[.]shop · gload[.]pics · hightraff[.]shop · homed[.]pics (g.php, r.php) · ymsi[.]my · phobosp[.]info · armedsurf[.]wiki · xincha[.]vip · habcd[.]cc · hiends[.]top · bidirect[.]shop · vsign[.]biz · dccome[.]app · resultip[.]cc · geotagcloud[.]shop · ministat[.]shop · hyperstat[.]shop · statmaster[.]shop (/cdn/) · streetmeriks[.]top · worldpixelwide[.]top · searchpixelstuff[.]top · variuspixel[.]top · fabulo[.]xyz (/api/accept-car) · google-api.hhos[.]net · lomivos[.]com · onlinestatus[.]site · gstatls[.]cc · pixelhaimer[.]top · jinoapi[.]com · bugsolve[.]net · speed-rankeer-east[.]com · visscoregate[.]com · securities-cdn[.]com · socket-connect[.]com · medianinfer[.]com · iostatic[.]net · llvechatinc[.]com · api.securesflare[.]com · cloud.protectionflare[.]com · api.cloudservicecon[.]com (TURN on 443). Consult the appendix for hashes, contracts and paths. Match only the listed paths or subdomains on shared services, and corroborate any hit before concluding compromise.
- title: Restore trusted checkout and respond to exposed users
  hint: Rebuild from trusted code, remove injected assets, investigate entry points and unauthorized accounts, rotate relevant admin and deployment credentials, and validate external requests before reopening. Follow your payment processor’s incident guidance. If you entered card details on a confirmed affected checkout, contact your issuer through a trusted channel.
- title: Look for RTCGnaw in checkout traffic
  hint: Use Ohey’s current RTCGnaw page and full dated contract history; the 16-contract figure is the historical November inventory, not a current fixed count. Current contract destinations are listed below. Network indicators include systmshield[.]com · threatblck[.]com · defendsstm[.]com · guardsstm[.]com · contentprotectiongate[.]com · cdn[.]api-middle-connect[.]com/metrics · tawoauth[.]com/chat · scomper[.]store/sslsocket · mouseflow[.]nexus/connection · woocompay[.]com/assets · wpguarding[.]com/system · api[.]cloudservicecon[.]com · cloud[.]protectionflare[.]com · 185[.]141[.]27[.]56:3479 · 103[.]141[.]13[.]26:3479 · app[.]dinkfoundry[.]com · authwic[.]com (historical) · blanautch[.]com (historical). Check deployed JavaScript for 0xe2179b8e, 0xd62aa7b8, __S_INITED and __OWE_EARLY. Check checkout traffic for WebRTC data channels and image requests with p and t. Correlate hits with the published script markers and payment logs. Treat beacon payloads as sensitive and corroborate a hit before concluding compromise. Look for a Blob worker receiving nodes, contractAddress and functionSelector. Check WebSocket requests under /api/bundle/ and beacons to /api/events. Also check ak_bmsc_login, __ow, revslider6620n/rbtools.min.js, /media/cache/2026-10-29/pixel.gif, bdGo, bdGo2 and monthly trn.<generated>.xyz relays; inspect /gtag/js parameters cd, _p and id and GTM custom-HTML tags carrying setup:passive or webrtc-datachannel. See the kit page for ss5(...) wrapping and the full pattern set. Legitimate Akamai cookies and shared RPC services alone are not proof of compromise.
- title: Hunt the seven hybrid-loader controllers and fallback paths
  hint: 'Ohey’s December 25 table has seven controller hosts and more than ten indicators. Correlate these exact hosts/paths with deployed scripts and checkout traffic: clarityws[.]org (/meta?source=<path>, /meta/c<8>, /meta/tag/5a7313cdbf); rum-metrics[.]com (/shared, /shared/c<8>, /shared/cvzibwpa5); tawoauth[.]com (/chat/c<8>, /chat/tag/c6aa1d46fe, /chat/gtag/js); pogchatauth[.]com (/join, /join/tr); ssl.guardhub[.]info (/storage/c...); imgindexer[.]com; wiciauth[.]com (/i18n/pixel/events.js?sdkid=). Inspect window.__hybridWs and _clar_ng, _gtag_ng, _fbq_ng, _ttq_ng; GA4 /gtag/js?id=, Meta /tr?id= and Clarity /tag/ requests to non-vendor hosts, bracket-property access, reversed character-code arrays and cached Beaver Builder 795570-layout.js. The Electrolux HTML and decoded loader SHA-256 values are 9c759ec23c44c05346f86870a1827ea86400fc76b3b1cd3870d8bbcf15da4555; 528cc98b21eaa91485f361ff7156891bfd6c02fe07ed001771f502989af88a16. See the full RTCGnaw table and hash section in the Christmas report; do not treat unrelated families’ indicators or legitimate Google/Meta/Microsoft/TikTok hosts as malicious. A match alone does not prove compromise. Unreachable controllers or an empty homepage response do not clear an installed loader; inspect checkout as a logged-out guest with synthetic data in an isolated test environment.'
- title: Include current contract destinations in historical hunting
  hint: 'The December 26 RTCGnaw tracker lists six contracts: BNB Smart Chain testnet: 0x34e71278b8d0a778e392544a5314de6fd276d772, 0x6ea51cb4db1a0271fcb6781658d7b8c6972a938c, 0x72507cd2ec62f89d97cbf639e807a63783e5eed6, 0x86b1ee2bc1af4e454c3e4541a85341e10741906d; Ethereum Sepolia: 0xE3451168d30c7e7353178E1dAD1C95Ba66533E3D; Polygon: 0x83f3cb2f941773e97069cb0bbaa9028a843f5be1. Current network destinations include relay[.]backupper[.]pro, backupper[.]pro, 103[.]141[.]13[.]26:3479, 31[.]77[.]57[.]57:3479, wploggers[.]help, wpsimples[.]sbs, wpusers[.]tech and wpvideos[.]online. Retain the older indicators above; consult the original tracker for the complete dated routes. A contract pointing elsewhere today does not establish that a host was clean earlier, and a contract/domain match alone does not prove compromise. Investigate deployed inline scripts, plugins, GTM changes, administrator/deployment access and the entry point before trusting a rebuilt checkout.'
- title: Review Electrolux purchases and preserve payment evidence
  hint: For card entry on shop.electrolux.com.au, shop.westinghouse.com.au, shop.aegaustralia.com.au, shop.beefeaterbbq.com.au or shop.uniluxaccessories.com.au during the company-reported September 1–December 25 window, review statements and contact the issuer using a trusted channel about suspicious transactions. Merchants should compare false declines and retry orders with processor records, retain sensitive request logs with restricted access, and coordinate notification and recovery with the processor. The December 26 restoration claim is not a final investigation report or proof that no cards were taken.
sources:
- name: Guardio Labs CartJacked report
  says: Provides crawl estimates, live checks, controlled test-card capture and indicators.
  url: https://site.guard.io/labs/cartjacked---one-in-195-online-shops-we-scanned-was-hijacked
  primary: true
- says: Documents observed sites, fake checkout behavior, overlapping infrastructure and indicators.
  name: Ohey RTCGnaw research
  url: https://ohey.ca/threats/web-skimmers/rtcgnaw/
  primary: true
- name: Ohey EtherHiding contract tracker
  url: https://ohey.ca/threats/etherhiding/contracts/
  says: Lists RTCGnaw routes by chain and records destination history.
  primary: true
- name: Ohey Christmas skimmer investigation, updated December 25
  url: https://ohey.ca/research/christmas-2026-checkout-skimmers/
  primary: true
  says: 'Original live/archived observations: five Electrolux Australia sites, dated cleanup, seven hybrid controllers and 23 loader-bearing sites, with two RTCGnaw SHA-256 hashes. Controller hold/errors are distinct from active exfiltration; five-family totals are not assigned to RTCGnaw.'
- name: ABC December 26 report quoting Electrolux’s update
  url: https://www.abc.net.au/news/2026-12-26/card-skimming-code-affected-electrolux-sites-since-september/107537944
  says: Secondary account of the company’s September 1–December 25 exposure window, restored checkout/payments, ongoing investigation and no evidence of core/database compromise. Does not establish a stolen-card or affected-customer total.
- name: AAP December 26 report quoting Electrolux
  url: https://aapnews.aap.com.au/news/no-evidence-homeware-brand-compromised-in-card-skim
  says: Reports the same company statement and continuing inquiry; not an independent technical investigation or proof that browser-entered card data was safe.
---

This is a set of observed campaigns. The figure of roughly 12,200 comes from an adjusted estimate across about 2.38 million stores in October Common Crawl data. The 63 figure comes from sealed tests on code from October shops and measures capture of test data. It does not measure customer losses. Guardio documented fake fields replacing legitimate payment frames, collection via external hosts or browser storage, and fake verification prompts that copy commands. Some kits suppressed the fake form for logged-in administrators. Test as a guest to cover that case.

Ohey’s November 12 snapshot counted 26 sites serving RTCGnaw since September 4, including 16 in the previous 30 days. This is a separate set of observations from Guardio’s crawl and controlled tests. Two hosts appear in both reports. The observed scripts used payloads loaded from blockchain contracts and targeted WooCommerce and Magento stores. Ohey recorded fake forms styled as Stripe and Poynt on separate stores. The skimmer can collect card and billing data, display a fake decline and then stay quiet for 15 minutes. The customer may complete the genuine checkout on retry. During triage, compare reported declines with the processor’s transaction records and look for WebRTC data channels or, in some variants, image beacons with p and t parameters.

**November 15 update.** Ohey’s rolling count rose from 16 to 17 sites, with 26 sites observed in total. These are sites where researchers matched script code. The count gives no measure of stolen cards or confirmed losses. The researchers also observed a two-stage loader on a PrestaShop store. It used a Blob worker to read a BNB Smart Chain testnet contract, then loaded the next stage from Sepolia. Ohey dates the routing record to November 14. BNB Smart Chain testnet contract `0x3596a5d8fdd13763482de91a4ca74b7dbcbd98f9` points to Sepolia contract `0xf7baf5d244086fb305588f1de192e3ae7203e70c`, which lists app[.]dinkfoundry[.]com as its destination.

Ohey’s November 16 count includes 27 matched sites, 18 of them matched in the past 30 days. In that November snapshot, Ohey read 16 related contracts daily. These observations cannot establish how many payment records were captured or how much money was lost.

**December 24–26 RTCGnaw follow-up.** Ohey found an inline hybrid WebSocket/HTTP loader on shop.electrolux.com.au, shop.westinghouse.com.au, shop.aegaustralia.com.au, shop.beefeaterbbq.com.au and shop.uniluxaccessories.com.au, as well as battlefoam.com, directpetsuppliesperth.com.au, westkiss.com and thelane.com. This family also has contract-backed builds; the inline variant does not require a blockchain request. It can fall back after a three-second WebSocket timeout to HTTP delivery and execute the response inside the page. A blocked WebSocket alone therefore does not establish prevention. Analytics-shaped paths and an apparently legitimate checkout URL do not establish that card inputs belong to the real processor.

Ohey dates maintenance on the five Electrolux stores to **December 25 06:29 UTC**, with all five back clean by **13:16 UTC**. Its expanded December 25 snapshot counts **23 sites with RTCGnaw loaders across seven controller hosts**, not 23 proven end-to-end thefts or a worldwide total. imgindexer[.]com was on registrar hold and wiciauth[.]com returned HTTP 521 while pages still carried their tags. The 18 archived ssl.guardhub[.]info sites and the nine-store earlier snapshot must not be added to the 23; neither should the 27 matched sites in the November 16 snapshot or other skimmer-family totals. The additional eight ssl.guardhub sites are not individually named in the table.

**Company update, reported December 26:** ABC and AAP quote Electrolux’s initial finding that the five shops were affected from **September 1 to December 25**, and its statement that checkout and payments are operating normally after remediation. The reported absence of evidence that core systems or databases were compromised does not rule out theft from browser-entered card fields. The company did not confirm an affected-customer count, actual stolen-card total or notification scope in those accounts; investigation continues. No standalone company notice was located in the public scoped search, so these company claims remain attributed to the outlets that quote them. Ohey’s older archive sightings are observation boundaries, not a contradiction of the company’s broader window. Initial access and complete recovery remain unresolved.

The current tracker highlights six RTCGnaw contracts and a December 22 Polygon destination change. This is a different inventory snapshot from November’s 16; keep the earlier indicators and consult dated destination history rather than assuming old infrastructure is benign. The historical Guardio crawl estimate, sealed test-card capture and RTCGnaw site matches remain separate datasets. This update retains L4 for observed active skimming and makes no new confirmed financial-loss claim.
