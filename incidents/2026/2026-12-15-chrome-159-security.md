---
title: Chrome 159’s December 15 update fixes 236 security issues
level: 3
date: 2026-12-15
tags: [Chrome, Chromium, browser]
summary: Google announced 236 fixes in the December 15 desktop Stable update, with 22 rated critical. Android received a corresponding update. Windows and macOS Extended Stable received a separate nine-fix release. A newer update followed on December 17.
splash: Chrome desktop and Android users on older Stable releases, plus managed Windows and macOS Extended Stable deployments.
wipe: Update Chrome to the latest build for your channel, restart it and check the running version.
inTheWild: unknown
inTheWildNote: Google’s December 15 release notices did not report active exploitation.
cves:
- id: CVE-2026-153134
  name: Tint use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153207
  name: Tint use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153241
  name: Tint buffer overflow
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153227
  name: Tint expired pointer dereference
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153324
  name: Tint type confusion
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153226
  name: Dawn buffer overflow
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153268
  name: Network use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153270
  name: SVG use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153124
  name: Layout use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153315
  name: Paint use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153260
  name: Core use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153100
  name: BFCache use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153102
  name: Contextual Tasks use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153115
  name: Views use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153117
  name: WebAppInstalls use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153119
  name: Navigation use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153280
  name: BFCache use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153281
  name: Navigation use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153284
  name: SiteIsolation use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153285
  name: Navigation use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153299
  name: Tint use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
- id: CVE-2026-153172
  name: Navigation use after free
  description: Google rates this entry Critical in the December 15 desktop Stable release.
fixed:
- product: Desktop Stable on Windows and macOS
  version: 159.0.8154.107
  status: Google shipped .107 and .108 for this batch
- product: Desktop Stable on Linux
  version: 159.0.8154.107
  status: December 15 release
- product: Android Stable
  version: 159.0.8154.107
  status: Google Play rollout
- product: Desktop Extended Stable on Windows and macOS
  version: 156.0.8078.157
  status: Separate nine-fix release
timeline:
- date: Dec 15, 2026
  title: Google releases the desktop and Android security updates
  body: Desktop Stable lists 236 security fixes. Google also shipped the corresponding Android release and a separate desktop Extended Stable batch.
- date: Dec 17, 2026
  title: Google publishes subsequent security releases
  body: The December 17 Stable and Extended Stable releases each include a critical FileAPI fix.
checklist:
- title: Apply and verify the latest update for your channel
  hint: Open Help, then About Google Chrome. Install the update, restart the browser and check the displayed version. On Linux, update through your package manager where applicable.
- title: Check Android and managed desktop devices separately
  hint: Check Chrome in Google Play on Android, reopen it and verify the build. For managed Windows or macOS devices, verify the administratively selected channel and installed version. Use the December 17 or a later update where available.
sources:
- name: Google December 15 desktop Stable release
  url: https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html
  says: Gives the 236-fix list and names the 22 critical items.
  primary: true
- name: Google December 15 desktop Extended Stable release
  url: https://chromereleases.googleblog.com/2026/12/extended-stable-update-for-desktop_01746129279.html
  says: Gives the nine-fix list and its separate Extended Stable build.
  primary: true
- name: Google December 15 Android Stable release
  url: https://chromereleases.googleblog.com/2026/12/chrome-for-android-update_01932218289.html
  says: Gives the Android build and correspondence with desktop security fixes.
  primary: true
---

Google’s December 15 desktop Stable update for Chrome 159 contains **236 security fixes**, including **22 critical items** across Tint, Dawn, Network, Layout, Navigation and other components. The vulnerability list here highlights the critical items. Google’s Stable announcement contains the complete list. The conditions vary by vulnerability, and the announcement limits access to some individual bug details during rollout.

Windows and macOS received **159.0.8154.107 or .108**, while Linux and Android received **159.0.8154.107**. The separate Extended Stable release for Windows and macOS, **156.0.8078.157**, lists nine fixes, including the previously disclosed critical CVE-2026-121035. The [December 17 release](/incidents/chrome-december-fileapi/) supersedes these build thresholds for users applying current patches.
