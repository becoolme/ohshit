---
title: Shelly Cloud confirms account database backup access and asks users to reset passwords
level: 4
date: '2026-12-18'
tags: [Shelly, IoT, cloud, credentials]
summary: Shelly confirmed unauthorized access to Shelly Cloud account database backups containing email and device IP addresses. The 4.1.15 app update prompts a password change that generates a new API key. Cloud integrations need relinking, and firmware updates were paused as a precaution.
splash: Shelly Cloud and Smart Control app users, devices that receive Cloud firmware updates and connected third-party services.
wipe: Change your password in the official app, replace reused passwords, relink Cloud integrations and review account changes.
inTheWild: 'yes'
inTheWildNote: Shelly confirmed access to copies of its Cloud account database.
timeline:
- date: Dec 17, 2026
  title: Shelly detects unauthorized access
  body: The provider later says it found and stopped unauthorized access to part of its Cloud infrastructure that day.
- date: Dec 17, 2026
  title: Community notice warns of intrusion attempts and possible interruptions
  body: The early notice describes attempted intrusions and possible interruptions to Cloud functions. It says local device control continues to work.
- date: Dec 18, 2026
  title: Shelly confirms account backup access and publishes recovery steps
  body: Its detailed notice identifies email and device IP addresses, describes the password reset and API key change, and says it paused firmware updates while rebuilding the update system.
checklist:
- title: Change your Shelly Cloud password in the official app
  hint: Open the official Shelly Smart Control app and start the password change or request a reset yourself. Use a unique password and change it wherever you reused it. If your requested reset email does not arrive, check spam and contact verified Shelly support. Use only the reset message you requested through the app.
- title: Relink your Cloud integrations
  hint: The password change creates a new API key and disconnects existing Cloud API integrations. Reconnect Amazon Alexa, Google Home, SmartThings and other integrations you use through their official settings. Update any integration that stores the old key and test the devices and automations you rely on.
- title: Review your account and update devices through official channels
  hint: Review devices, scenes, shared users and integrations for changes you did not authorize. Install firmware only through the official Shelly app or the device’s web interface when updates are available. Verify security messages through Shelly support and keep passwords and payment details private.
sources:
- name: Shelly official detailed Cloud security notice
  url: https://community.shelly.cloud/announcement/64-service-notice-security-updates-and-cloud-api-integrations/
  primary: true
  says: Confirms backup access, affected categories, credential changes, the precautionary firmware-update pause and instructions for customers.
- name: Shelly community notice on earlier intrusion attempts
  url: https://community.shelly.cloud/announcement/63-%E2%9A%A0%EF%B8%8F-security-notice-intrusion-attempts-on-our-cloud-infrastructure/
  primary: true
  says: The provider’s earlier notice describes attempts and possible service interruptions, without disclosing confirmed backup access.
---

Shelly confirms access to account database backups and identifies email addresses and device IP addresses. It warns that weak passwords could be recovered from their protected form but does not publish the password storage format, detailed affected fields for each account or an affected-user count. It reports blocking access, revoking exposed credentials and replacing affected security keys. Neither the entry point nor the full scope has been published.

Shelly says it found no malicious firmware in its update system and paused firmware updates as a precaution while rebuilding it. Version 4.1.15 refers to the app update that prompts account password changes. The notice gives no fixed device firmware version or confirmed date for resuming firmware updates.
