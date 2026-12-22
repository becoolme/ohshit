---
title: Compromised Stamped.io review widget redirects Shopify shoppers to fake stores
level: 4
date: '2026-12-21'
tags: [Stamped.io, Shopify, supply chain, browser]
summary: Reflectiz found modified JavaScript on Stamped.io’s CDN and observed redirects to fake storefronts on 28 targeted Shopify stores. The cloned stores could accept payments. The full merchant scope and customer losses are unknown.
splash: Shopify storefronts loading the altered Stamped.io script, especially shoppers on targeted stores using a phone.
wipe: Suspend the affected script, check storefronts and logs for unauthorized redirects, and verify a clean copy before restoring it.
inTheWild: 'yes'
inTheWildNote: Reflectiz traced live storefront redirects to the modified Stamped.io script.
timeline:
- date: 'Dec 18, 2026, 03:47–06:35 UTC'
  title: Last clean copy and first altered copy observed
  body: Reflectiz records a clean widget at 03:47 and a modified copy with one target store at 06:35.
- date: 'Dec 21, 2026, 01:56 UTC'
  title: Target list grows to 43 custom domains
  body: Reflectiz records a new widget version and observes redirects on 10 stores at that point.
- date: 'Dec 21, 2026, 09:21–09:27 UTC'
  title: Redirects observed on 28 stores
  body: The new observations cover about 10–15% of eligible mobile visits on the affected routes.
- date: 'Dec 21, 2026'
  title: Reflectiz discloses the incident and notifies Stamped.io
  body: The researcher still found the altered file live at its 09:45 UTC reporting cutoff.
checklist:
- title: Stop loading the affected script from the published storefront
  hint: In Shopify admin, open Online Store → Themes → Edit code and search the active theme’s theme.liquid for widget.min.js. Save a copy of the theme and disable the affected script reference and its initializer. Check other injection points, including app-managed scripts and legacy Shopify ScriptTags. Confirm in the browser network log that the live storefront no longer loads the script. Removing a review block alone leaves the separate script reference in place.
- title: Preserve evidence and check for unauthorized requests
  hint: >-
    Preserve theme history, request timestamps and URLs, available network logs, browser telemetry, Content Security Policy (CSP) reports and customer reports. Search for
    cdn1.stamped.io/files/widget.min.js and cdn.stamped.io/files/widget.min.js and compare archived copies to
    SHA-256 a64f53e949a129332f12a51a4eb8c99dd0c52c4d5fb1fc20bfaeb8f62f297914. Hunt for
    klaviyocdn[.]com, cdnajax[.]com, trackstampedhub[.]com, mystampedtracking[.]com, gostampedtrack[.]com,
    orderstampedtracking[.]com, livestampedtrack[.]com, smartstampedtracking[.]com, stampedtracking[.]io
    and alemdonormal[.]com/c.png. Reflectiz’s full indicator list includes 10 file hashes.
    A network match alone does not establish compromise or a customer loss.
- title: Verify recovery and handle suspected payments
  hint: Keep the script disabled until Stamped.io confirms a clean release. Purge caches you control and verify the asset separately with a fresh browser profile and a controlled phone session. A single visit without a redirect cannot confirm recovery. The altered response advertised a seven-day cache lifetime. If you paid after an unexpected redirect, save the receipt and URL, contact your card issuer or payment provider promptly, and reach the merchant through its known official address.
sources:
- name: Reflectiz original December 21 investigation
  url: https://www.reflectiz.com/blog/stamped-io-widget-compromised-shopify-shoppers-redirected/
  primary: true
  says: Documents the altered CDN file, target and redirect counts, fake storefronts, cache lifetime, alternate script delivery observation and indicators.
- name: Stamped Help Center Shopify installation instructions
  url: https://stampedsupport.stamped.io/hc/en-us/articles/8866686727579-Shopify-Installing-the-app-main-widget-and-script
  primary: true
  says: Identifies the CDN script in theme.liquid and explains its separate role from review widget placement on Shopify 2.0 and Vintage themes.
---

Reflectiz collected the same altered widget from two Stamped.io CDN hostnames. Its December 21 sample contained 42 Shopify store identifiers and 43 custom domains. Researchers observed redirects on 28 stores and another 14 stores loading the altered file outside the target list. These are observations of storefronts, and the number of people affected is unknown. Reflectiz also cites a report of the same redirect code delivered through a Shopify ScriptTag on at least one store.

The observed redirects took a share of phone visitors to storefront clones that could accept payment. Reflectiz found that the script reported the page URL, referring page and browser and screen details for redirected visits. Reflectiz did not find code harvesting card or form data on the original merchant pages. The observations establish tampering of the shared script and do not establish access to individual merchant servers or to Shopify’s platform. Reflectiz notified Stamped.io. A vendor incident statement, verified clean release and count of fraudulent payments had yet to be located at the time of this entry.
