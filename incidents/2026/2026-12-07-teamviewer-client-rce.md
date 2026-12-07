---
title: TeamViewer fixes a critical remote code execution chain across its clients
level: 3
date: '2026-12-07'
updated: '2026-12-07'
tags: [TeamViewer, remote access, RCE]
summary: TeamViewer disclosed a CVSS 10.0 client vulnerability chain affecting Remote, Tensor and ONE. Fixes cover desktop, mobile and legacy clients. Server-side restrictions on new connections reduce exposure but do not replace updating. The vendor reports no indication of exploitation and is withholding technical details.
splash: TeamViewer Remote, Tensor and ONE clients; the vendor rates the chain network-accessible without authentication or user interaction.
wipe: Update every client and platform to its listed fixed version; if that cannot be done immediately, stop its applications and services.
inTheWild: 'no'
inTheWildNote: TeamViewer reports no exploitation indication at publication; technical details withheld.
oneLiner: A chain of client vulnerabilities could let an attacker run code on a device over the network; the vendor has not published the technical mechanism.
cves:
- id: CVE-2026-125690
  score: 10.0
  name: Critical client vulnerability chain
  description: TeamViewer rates the chain CVSS 3.1 AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H. It could allow remote code execution; the bulletin withholds technical details and does not publish a complete vulnerable-version range.
fixed:
- product: Full Client, Host and Quick Support — Windows, Linux, macOS
  version: 15.84.7
- product: Portable — Windows
  version: 15.84.7
- product: Windows ARM Client
  version: 15.84.7
- product: Quick Support — Android
  version: 15.84.325
- product: Quick Support — iOS
  version: 15.84.419
- product: Host — Android
  version: 15.84.326
- product: Assist AR (Pilot) — Android
  version: 15.84.322
- product: Assist AR (Pilot) — iOS
  version: 15.84.425
- product: Assist AR Smartglasses — Android
  version: 15.84.317
- product: Android TeamViewerSDK
  version: 15.84.316
- product: Legacy v15.64 Full Client, Host, Quick Support and Portable — Windows 7 and 8
  version: 15.64.12
- product: Legacy v14.7 Full Client, Host and Quick Support — Windows, Linux, macOS
  version: 14.7.48883
- product: Legacy v13.2 Full Client, Host and Quick Support — Windows
  version: 13.2.36233
- product: Legacy v13.2 Full Client, Host and Quick Support — Linux
  version: 13.2.154025
- product: Legacy v13.2 Full Client, Host and Quick Support — macOS
  version: 13.2.154024
timeline:
- date: Dec 7, 2026
  title: Vendor discloses the chain and publishes fixed versions
  body: Bulletin TV-2026-1017 covers Remote, Tensor and ONE clients, with fixes for desktop, mobile, SDK and listed legacy clients. The vendor reports no indication of exploitation and plans to disclose technical details after users have had time to update.
- date: Dec 7, 2026
  title: Server-side protection restricts new partners on affected devices
  body: TeamViewer says affected devices now accept connections only from partners that successfully connected before. New partner connections require updating the device. The restriction is an additional precaution, not a substitute for the client update; no separate activation time is given.
- date: Dec 7, 2026
  title: Vendor adds daily managed-device update-policy guidance
  body: The revised bulletin recommends more frequent daily updates for managed devices and links its policy setup guide. That guide covers Full Client and Host with eligible licenses; this does not change the fixed-version matrix, stop-service fallback or the finding that exploitation has not been indicated.
checklist:
- title: Inventory and update each installed client variant
  hint: Open TV-2026-1017 through TeamViewer's Trust Center and match the client name, operating system and release line to its fixed-version table. Include Host, Quick Support, Portable, ARM, Assist AR and SDK deployments, not just the main desktop app. The vendor recommends the latest available version; verify the installed version on each device after rollout.
- title: Use the appropriate mobile, SDK and legacy update route
  hint: Get Android and iOS mobile updates from the stores specified in the bulletin; Assist AR Smartglasses has a download, and Android TeamViewerSDK updates use the Maven feed. Legacy v14.7 and v13.2 Full Client updates are in-product only. Their Host and Quick Support updates have downloads; the Windows 7/8 v15.64 clients also have downloads. Use the bulletin's links rather than unsolicited update messages.
- title: Stop affected applications and services if updating must wait
  hint: TeamViewer explicitly recommends stopping its applications and services on affected devices until the update is applied. Use your existing endpoint-management tools to confirm they are stopped, then verify the fixed version before re-enabling them. The server-side previously-connected-partner restriction does not replace this action or prove an endpoint safe.
- title: Configure daily update checks for supported managed clients
  hint: "The bulletin links the official update-policy guide below. For Full Client and Host with Business, Premium, Corporate or Tensor licenses, open Admin settings > Policies. Edit the policy already assigned to your devices, or create a policy and select TeamViewer as the product. Add Check for new version with a daily frequency and Install new versions automatically; the guide recommends All updates (includes new major versions). Optionally enforce the settings to prevent end-user changes, then Save. An edited assigned policy applies to its devices; for a new policy, use the linked assignment guide: in TeamViewer Remote select Company > Policies, select that policy, click Assign, choose the intended individual devices or device groups, and click Assign again. If assigning a group policy, also set each device to inherit the intended group: Devices > All managed devices > select device > Edit > TeamViewer policies > Inherit policy from group > select the group policy > Save. Check Device information > TeamViewer policy, then verify installed versions; group assignment alone is insufficient. This guide does not replace the separate Quick Support, Portable, mobile, SDK or legacy update routes, nor justify leaving an unpatched application running."
- title: Verify rollout and follow the later technical disclosure
  hint: Check the bulletin for revisions and enable automatic client updates as recommended by the vendor. Investigate unexpected sessions through your normal incident process, but do not infer compromise from the advisory alone. No attack indicators, exploit details or complete vulnerable-version ranges are supplied; the absence of reported exploitation is not a guarantee against future attacks.
sources:
- name: TeamViewer bulletin TV-2026-1017
  url: https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/
  primary: true
  says: December 7 original bulletin provides CVE-2026-125690, CVSS 10.0, all fixed client/platform builds, the server-side partner restriction, stop-service fallback, unaffected products and no indication of exploitation. Technical details are withheld. The revised bulletin additionally recommends daily update policies for managed devices.
- name: TeamViewer official update-policy setup guide
  url: https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-remote/update/update-teamviewer-via-policy/
  primary: true
  says: May 29 guide referenced by the revised December 7 advisory. Documents Full Client/Host, eligible licenses, update-check and automatic-install settings, optional enforcement, saving and assignment of new policies. The older guide date is not a new vulnerability disclosure.
- name: TeamViewer official policy-assignment procedure
  url: https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-remote/devices/policies/
  primary: true
  says: Documents policy assignment through Company > Policies > Assign, choosing devices or groups and confirming Assign, plus alternative group-policy assignment and explicit per-device inheritance from the intended group. Group assignment alone is insufficient. Referenced for completing the new-policy rollout.
---

TeamViewer disclosed **CVE-2026-125690** on December 7, 2026. Its bug bounty program identified a vulnerability chain that could enable remote code execution in clients used by **TeamViewer Remote, Tensor and ONE**. The vendor's CVSS 3.1 vector describes a network attack requiring neither privileges nor user interaction. It has not published the mechanism, a complete vulnerable-version range or additional prerequisites, so the bulletin does not establish that every network configuration is equally reachable.

The vendor reports no indication of exploitation and says the chain was not publicly known before its bulletin, to its knowledge. It is withholding technical details until users have had an opportunity to update. The severity and broad remote-access client footprint support a serious patching priority, without evidence here of an active attack or a victim count.

The fixed-version table above preserves the vendor's different platform and legacy builds. The current desktop **15.84.7** fixes cover Full Client, Host and Quick Support on Windows, Linux and macOS, Portable on Windows, and the Windows ARM Client. Mobile clients and the Android SDK require their own listed builds. The legacy v13.2 fixes differ by operating system; do not apply the Windows version number to Linux or macOS. TeamViewer DEX, Frontline and Engage are explicitly unaffected.

TeamViewer also implemented a server-side precaution: an affected device accepts connections only from partners that successfully connected to it before, and new partner connections require the device to be updated. This may explain a newly blocked connection, but it does not fix the underlying client chain or establish that previously connected partners are safe. Update the client; if that must wait, the vendor recommends stopping the affected applications and services until it is patched.

The revised December 7 bulletin adds a recommendation to configure **daily update policies for managed devices**. Its linked guide covers **Full Client and Host** with Business, Premium, Corporate or Tensor licensing, combining update-check frequency with automatic installation. A saved policy is not proof that every endpoint has installed the fixed build; confirm assignment and installed versions, and keep the stop-service fallback until patched. The guide predates this incident and does not extend that policy workflow to every mobile, SDK or legacy variant.
