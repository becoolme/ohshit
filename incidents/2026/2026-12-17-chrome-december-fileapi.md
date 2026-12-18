---
title: Chrome 159 security update fixes a critical FileAPI flaw
level: 3
date: 2026-12-17
tags: [Chrome, Chromium, browser]
summary: Google released 16 fixes for Chrome desktop Stable, including the critical FileAPI flaw CVE-2026-155242. Android Stable has a corresponding update. Desktop Extended Stable lists 17 fixes in a partially overlapping set. Google did not report active exploitation.
splash: Users on older Google Chrome builds. A crafted webpage can trigger the critical FileAPI flaw on a vulnerable browser.
wipe: Update and restart Chrome. Stable starts at 159.0.8154.112. Windows and macOS Extended Stable starts at 156.0.8078.159.
inTheWild: unknown
inTheWildNote: Google’s December 17 release notices did not report active exploitation.
cves:
- id: CVE-2026-155242
  name: FileAPI use-after-free
  description: Google severity is Critical. Listed for desktop Stable and Extended Stable. A malicious page can result in code execution beyond the sandbox on an affected browser.
- id: CVE-2026-155243
  name: XML memory lifetime error
  description: Google severity is High. Listed for desktop Stable.
- id: CVE-2026-155244
  name: Downloads authorization error
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155245
  name: Paint memory lifetime error
  description: Google severity is High. Listed for desktop Stable.
- id: CVE-2026-155246
  name: WebUI missing access check
  description: Google severity is High. Listed for desktop Stable.
- id: CVE-2026-155247
  name: Prerender memory lifetime error
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155248
  name: FileSystem memory lifetime error
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155249
  name: Media buffer overflow
  description: Google severity is High. Listed for desktop Stable.
- id: CVE-2026-155250
  name: Storage state validation error
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155251
  name: Interstitials synchronization error
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155252
  name: Scroll integer overflow
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155253
  name: Browser memory lifetime error
  description: Google severity is High. Listed for desktop Stable.
- id: CVE-2026-155254
  name: Layout memory lifetime error
  description: Google severity is High. Listed for desktop Stable.
- id: CVE-2026-155255
  name: TrustedWebActivities data transformation error
  description: Google severity is High. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155256
  name: Animation UI misrepresentation
  description: Google severity is Medium. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-155257
  name: Scroll authorization error
  description: Google severity is Low. Listed for desktop Stable and Extended Stable.
- id: CVE-2026-121185
  name: Picture-in-Picture use-after-free
  description: Google severity is High. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
- id: CVE-2026-130982
  name: Address bar authorization error
  description: Google severity is High. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
- id: CVE-2026-153128
  name: SidePanel use-after-free
  description: Google severity is High. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
- id: CVE-2026-153232
  name: Tint buffer overflow
  description: Google severity is High. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
- id: CVE-2026-153233
  name: Canvas use-after-free
  description: Google severity is High. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
- id: CVE-2026-153311
  name: Paint cross-origin information leak
  description: Google severity is High. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
- id: CVE-2026-121189
  name: Browser use-after-free
  description: Google severity is Low. Previously disclosed for desktop Stable and listed in the December 17 Extended Stable release.
fixed:
- product: Chrome desktop Stable on Windows and macOS
  version: 159.0.8154.112
  status: Google ships .112 and .113
- product: Chrome desktop Stable on Linux
  version: 159.0.8154.112
  status: Stable rollout
- product: Chrome Stable on Android
  version: 159.0.8154.112
  status: Google Play rollout
- product: Chrome desktop Extended Stable on Windows and macOS
  version: 156.0.8078.159
  status: Extended Stable rollout with a separate 17-fix list
timeline:
- date: Dec 17, 2026
  title: Google releases desktop Stable and Extended Stable security updates
  body: Both channels list the critical FileAPI CVE. Desktop Stable lists 16 fixes, and Extended Stable lists 17.
- date: Dec 17, 2026
  title: Google announces corresponding Android release
  body: Chrome for Android 159.0.8154.112 rolls out through Google Play. Google says Android updates normally contain corresponding desktop security fixes.
checklist:
- title: Update and restart desktop Chrome
  hint: Open Chrome’s Help menu and choose About Google Chrome. Apply the update, relaunch and verify the displayed build. Linux users can also update Chrome through their package manager.
- title: Verify your managed release channel
  hint: Check the actual channel and installed build across managed endpoints. Windows and macOS Extended Stable use 156.0.8078.159 or later. Verify other Chromium browsers or platforms against their own vendor advisories.
- title: Update Android through Google Play
  hint: Open Chrome in Google Play, apply the update and reopen the browser. Verify 159.0.8154.112 or later, and check again if the phased rollout has not reached the device.
sources:
- name: Google desktop Stable release
  url: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html
  says: Lists 16 fixes and the fixed Windows, macOS and Linux versions.
  primary: true
- name: Google desktop Extended Stable release
  url: https://chromereleases.googleblog.com/2026/12/extended-stable-update-for-desktop_01884818848.html
  says: Lists 17 fixes for the 156 branch on Windows and macOS.
  primary: true
- name: Google Chrome for Android release
  url: https://chromereleases.googleblog.com/2026/12/chrome-for-android-update_01616861603.html
  says: Announces the corresponding Android release and Google Play rollout.
  primary: true
- name: Google CNA record for CVE-2026-155242
  url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/155xxx/CVE-2026-155242.json
  says: Identifies the critical FileAPI flaw and the crafted page precondition.
  primary: true
- name: Google desktop Chrome update instructions
  url: https://support.google.com/chrome/answer/95414
  says: Describes how to check a version, update and relaunch Chrome.
  primary: true
- name: Google December 15 desktop Stable release
  url: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html
  says: Previously disclosed four of the fixes listed in Extended Stable on December 17.
  primary: true
- name: Google November 3 desktop Stable release
  url: https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop.html
  says: Previously disclosed the Picture-in-Picture and Browser fixes.
  primary: true
- name: Google November 17 desktop Stable release
  url: https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_01699533288.html
  says: Previously disclosed the address bar authorization fix.
  primary: true
---

Google’s December 17 desktop Stable release contains **16 fixes**. It rates CVE-2026-155242 critical. Google’s CVE record says a crafted webpage can cause code execution outside the browser sandbox in an affected release. The runtime’s currently running build is the relevant protection boundary, so check the version after restarting.

Windows and macOS Stable receive **159.0.8154.112 or .113**. Linux Stable and Android receive **159.0.8154.112**. Google lists **17 fixes** in the separate Windows and macOS Extended Stable release **156.0.8078.159**. Ten CVEs are listed in both desktop notices, including the critical FileAPI issue. The seven other Extended Stable entries were published in prior desktop Stable releases. Four are from the [December 15 release](/incidents/chrome-159-security/). Check each channel’s own release notes and installed version. Google’s release notices do not report active exploitation.
