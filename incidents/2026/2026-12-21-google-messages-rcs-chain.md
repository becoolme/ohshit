---
title: "Researcher demonstrates zero-click code execution inside Google Messages"
level: 3
date: 2026-12-21
tags: [Google Messages, Android, RCS]
ecosystems: [android]
summary: "Gabriele Digregorio demonstrated RCS-based code execution inside Google Messages without a recipient tap. He says Google closed the entry point and changed component loading. Update the app through Google Play. Published build thresholds are the researcher's reconstruction."
splash: "Android devices receiving RCS in vulnerable Google Messages builds. The full demonstration used a Pixel 9 Pro XL."
wipe: "Update Google Messages in Google Play. If compromise is suspected, preserve evidence and seek response help before clearing app data."
inTheWild: unknown
inTheWildNote: "Research demonstrated. The original report gives no evidence of real attacks."
timeline:
  - date: Sep 2, 2026
    title: Researcher reports the chain to Google
  - date: Sep 23, 2026
    title: Google accepts the report
  - date: Dec 21, 2026
    title: Research and observed patch changes are published
    body: The author keeps the proof-of-concept code private and labels the build history a best-effort reconstruction.
checklist:
  - title: Install the latest Google Messages app update
    hint: Open Google Play → profile → Manage apps & device → Updates available → See details. Update Google Messages and enable its automatic updates. Review update failures or account sign-in errors on managed devices.
  - title: Verify the app release separately from the Android patch date
    hint: Inventory Google Messages on affected devices. The researcher tested version code 322065063 and inferred entry-point protection in 328483063 and further component restrictions in 329290063. Google has not confirmed these thresholds to the author. Obtain the latest app offered for the device through Google Play.
  - title: Preserve evidence before resetting a suspected device
    hint: Retain the app version, suspicious messages and event times, and contact the response team. The author says planted app state survives a crash and clearing Messages data removes it. Coordinate collection first, since clearing app data also removes local state.
sources:
  - name: Gabriele Digregorio's original Google Messages research
    url: https://towerofhanoi.it/writeups/google-messages-rcs-rce/
    primary: true
    says: Documents the test environment, disclosure history and remaining uncertainty about patch builds.
  - name: Google Play app update instructions
    url: https://support.google.com/googleplay/answer/113412?hl=en
    primary: true
    says: Explains manual and automatic updates and account issues that can prevent automatic updates.
---

Digregorio's December 21 research demonstrated native code execution inside Google Messages on a Pixel 9 Pro XL running Android 17. Receiving RCS attachments prepared the chain without a tap. The demonstration also depended on a valid RCS sender identity, app restart and message classification, with build-specific memory conditions affecting reliability. The result was within the app's permissions. The author reports no real attacks and has kept the proof-of-concept code private. The mainstream messaging app and demonstrated impact support L3.

According to the researcher, Google fixed the attachment entry point and removed TinyScheme after the report. The build thresholds above come from his AI-assisted comparison of public builds, with no Google confirmation of their introduction dates. He says two later vulnerabilities remain, while the entry-point fix breaks the demonstrated route. No CVE identifiers are supplied. His Wear OS finding covers the attachment bug only.
