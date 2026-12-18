---
title: Citizen Lab documents targeted zero-click attacks against WeChat for Android
level: 4
date: '2026-12-17'
tags: [WeChat, Android, spyware, Candiru]
summary: Citizen Lab found evidence of a spyware operation linked to Candiru targeting WeChat for Android. Tencent deployed server-side fixes in October. WeChat 8.0.80 was the first regular Android release with the client fixes. Install the latest official update.
splash: Older WeChat for Android installs. Researchers reproduced the attack on the original 8.0.79 website build and Google Play 8.0.77.
wipe: Update WeChat for Android through your official store or Tencent to 8.0.80 or later, then verify the installed version.
inTheWild: 'yes'
inTheWildNote: Citizen Lab found launch logs. Confirmed infections and victim counts remain unknown.
cves:
  - id: CVE-2026-51936
    name: SQLCipher component vulnerability
    description: This bundled dependency flaw was one part of the reported chain. Its CVE does not identify every WeChat flaw involved.
fixed:
  - product: WeChat for Android, regular release
    version: 8.0.80
    status: First regular release with client fixes
  - product: WeChat for Android, special re-release
    version: 8.0.79 (build 8301)
    status: Specific patched build, not all 8.0.79 builds
timeline:
  - date: Oct 1, 2026
    title: Citizen Lab reports the findings to Tencent
    body: The researchers privately disclose the Android attack and their evidence.
  - date: Oct 8, 2026
    title: Tencent releases fixes
    body: Tencent reports server-side fixes and client updates. Citizen Lab dates the special patched 8.0.79 build 8301 to this day.
  - date: Oct 10, 2026
    title: Citizen Lab verifies server-side mitigation
    body: Researchers verify that the disclosed chain is mitigated on the server side.
  - date: Oct 28, 2026
    title: WeChat ships the fixes in its regular Android release
    body: Citizen Lab identifies 8.0.80 as the first regular release with the client fixes.
  - date: Dec 17, 2026
    title: Citizen Lab publishes the findings
    body: The researchers describe attack-launch records, a lab reproduction and the limits of what they could verify.
checklist:
  - title: Update and verify the Android app
    hint: Open your official app store or Tencent’s download site, install the latest available update and confirm the installed version in Android App info or WeChat’s About screen. Use 8.0.80 or later to avoid confusing the special 8.0.79 re-release with the original affected build.
  - title: Escalate suspected past targeting from a trusted device
    hint: If your organization receives a credible warning of spyware targeting, record when it arrived and the handset model, Android version and WeChat version. Contact your security team or a trusted digital security responder from a separate device. Preserve the handset for triage before resetting it. Updating closes the disclosed route and cannot verify whether the device was previously compromised.
sources:
  - name: Citizen Lab research findings
    url: https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/#key-findings
    says: Describes the targeting evidence, attribution assessment, tested Android app builds and verified mitigation.
    primary: true
  - name: Citizen Lab disclosure timeline and Tencent correspondence
    url: https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/#appendix-a
    says: Dates the private report, Tencent’s fixes, the special 8.0.79 build and the regular 8.0.80 release.
    primary: true
  - name: Official CVE record for CVE-2026-51936
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/51xxx/CVE-2026-51936.json
    says: Identifies the separate SQLCipher component flaw and its fixed library version.
    primary: true
  - name: WeChat official downloads
    url: https://www.wechat.com/
    says: Provides official Android download options.
    primary: true
---

Citizen Lab found logs on a server it linked to spyware vendor Candiru showing launches of the BADFRIEND attack against phone numbers in Israel, Finland, China and Yemen. The researchers assess that the particular server may have been used for development, testing or demonstrations. The logs do not establish who controlled the numbers or whether those devices were successfully infected. The report provides no total victim count.

Users did not need to accept a friend request or tap a link. Opening or bringing WeChat to the foreground was sufficient user activity for the attack the researchers reproduced, subject to app and account state. Their reproduction reached execution with the Android app’s privileges. They did not recover the later stages or establish broader device privileges. The report does not establish an iOS impact.

The researchers found multiple server-side and Android client flaws. One involved SQLCipher, for which CVE-2026-51936 was fixed upstream in 4.15.0. WeChat users need the patched Android app. Tencent’s server fixes and the regular 8.0.80 release address the known route. Use the [official download page](https://www.wechat.com/) or an official app store to update. The download page does not establish which version is installed on your device.
