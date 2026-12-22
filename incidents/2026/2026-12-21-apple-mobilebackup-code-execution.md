---
title: "Apple patches MobileBackup flaw after targeted attack report, and CISA confirms exploitation"
level: 4
date: 2026-12-21
updated: '2026-12-22'
tags: [Apple, iOS, iPadOS, MobileBackup]
summary: "Apple fixed MobileBackup code execution in iOS and iPadOS 27.3.1. Its attack report concerns targeted people on iOS versions before 27.3. CISA confirms exploitation and sets a December 25 federal deadline. Install 27.3.1 or later on supported devices."
splash: "Supported iPhones and iPads before 27.3.1 when MobileBackup processes a crafted SQLite database during backup."
wipe: "Install iOS or iPadOS 27.3.1 or later. If a device is suspected compromised, coordinate evidence preservation and response."
inTheWild: 'yes'
inTheWildNote: "CISA lists CVE-2026-145459 in KEV. Apple's report concerns pre-27.3 iOS."
cves:
  - id: CVE-2026-145459
    score: 7.0
    name: MobileBackup SQL injection and code execution
    description: Processing a crafted SQLite database during backup can lead to arbitrary code execution. CISA rates it 7.0 in CVSS 3.1.
  - id: CVE-2026-114015
    name: BoringSSL certificate validation
    description: An attacker in a privileged network position may be able to intercept traffic.
  - id: CVE-2026-145443
    name: WebKit Private Relay IP disclosure
    description: A website may learn the visitor's IP address even when Private Relay is enabled.
fixed:
  - { product: iOS, version: 27.3.1 }
  - { product: iPadOS, version: 27.3.1 }
timeline:
  - date: Dec 21, 2026
    title: Apple publishes the iOS and iPadOS fixes and acknowledges the targeted attack report
    body: Apple's CNA record and security advisory identify MobileBackup as the vulnerable component. The update includes two other security fixes.
  - date: Dec 22, 2026
    title: CISA adds the MobileBackup flaw to KEV
    body: CISA gives covered U.S. federal civilian agencies until December 25 to act, flags forensic triage and lists ransomware use as unknown.
checklist:
  - title: Install and verify the update on supported devices
    hint: On a device that is not under investigation, follow Apple's update guide. Open Settings → General → Software Update, install 27.3.1 or later, and verify the version after restart. For managed fleets, confirm deployment by device model and installed OS in your management inventory.
  - title: Verify older devices by exact model before marking them remediated
    hint: Apple's same-day iPadOS 26.7.5, iOS and iPadOS 18.7.13, and iPadOS 17.7.12 bulletins list BoringSSL, without listing MobileBackup. Ask Apple or your device support team whether your specific model and update line has a MobileBackup fix.
  - title: Escalate suspected compromise before erasing or restoring
    hint: If you received an apparent Apple threat notification, open account.apple.com directly from a trusted device and verify the alert after signing in. Retain the notification, the last known OS version and event times. Coordinate collection and containment with the response team, using a separate trusted device to contact them. Covered federal agencies should follow CISA's December 25 deadline and forensic-triage instructions.
sources:
  - name: Apple iOS and iPadOS 27.3.1 security bulletin
    url: https://support.apple.com/en-us/150281
    primary: true
    says: Names all three vulnerabilities, the targeted attack report, the compatible device models and the patch.
  - name: Apple CNA record and CISA assessment for MobileBackup
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/145xxx/CVE-2026-145459.json
    primary: true
    says: Records the fixed version, CVSS 3.1 score, local attack vector, required interaction and active exploitation assessment.
  - name: CISA Known Exploited Vulnerabilities public feed
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: Lists CVE-2026-145459, the December 25 federal deadline, required forensic triage guidance and unknown ransomware use.
  - name: Apple iPadOS 26.7.5 security bulletin
    url: https://support.apple.com/en-us/150282
    primary: true
  - name: Apple iOS and iPadOS 18.7.13 security bulletin
    url: https://support.apple.com/en-us/150283
    primary: true
  - name: Apple iPadOS 17.7.12 security bulletin
    url: https://support.apple.com/en-us/150284
    primary: true
  - name: Apple iPhone and iPad software update instructions
    url: https://support.apple.com/en-us/118575
    primary: true
  - name: Apple threat notification verification and response instructions
    url: https://support.apple.com/en-us/102174
    primary: true
    says: Describes how to verify a threat notification directly and when to seek expert help.
---

Apple limited which folders MobileBackup processes SQLite databases from in **iOS and iPadOS 27.3.1**. The vulnerability, **CVE-2026-145459**, can allow code execution when a crafted database is processed during backup. CISA rates it as a local issue requiring user interaction. Apple has not said what interaction occurred in the reported attacks, who was targeted or how many people were affected.

Apple describes a report of possible exploitation against specific individuals running **iOS versions before 27.3**. That is the scope of the report. The company documents the fix in **27.3.1**. CISA separately added the vulnerability to KEV on December 22, confirming in-the-wild exploitation. CISA flags forensic triage for covered U.S. federal civilian agencies and lists ransomware use as unknown.

The update is available for **iPhone 11 or later**, **12.9-inch iPad Pro (4th generation or later)**, **11-inch iPad Pro (2nd generation or later)**, **iPad Air (4th generation or later)**, **iPad (9th generation or later)** and **iPad mini (6th generation or later)**. Apple's same-day older-device bulletins list the certificate validation fix and do not document a MobileBackup backport. Check the [Apple security releases index](https://support.apple.com/en-us/100100) for the bulletin that applies to your device.

The same iOS and iPadOS release also fixes the BoringSSL and WebKit issues above. The MobileBackup exploitation finding applies only to CVE-2026-145459.
