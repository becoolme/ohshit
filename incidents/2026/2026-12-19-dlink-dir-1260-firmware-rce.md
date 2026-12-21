---
title: "D-Link DIR-1260 command injection reported in firmware 4.5.0 through 4.5.2"
level: 3
date: 2026-12-19
tags: [D-Link, router, firmware, command injection]
summary: >-
  VulDB reports a command injection flaw in D-Link DIR-1260 firmware 4.5.0, 4.5.1 and 4.5.2. The published assessment requires network access and low privileges. No fixed release is identified for the listed firmware.
splash: "D-Link lists the affected firmware versions on its DIR-1260/R1 regional product page. Check the hardware revision and installed version."
wipe: "Disable internet-facing administration and restrict management to a trusted network. Ask regional support about a fixed release or replacement."
inTheWild: 'unknown'
inTheWildNote: "VulDB reports a public proof of concept. CISA KEV did not list it on December 21."
cves:
  - id: CVE-2026-156215
    name: DIR-1260 command injection
    description: A low-privileged user with network access to the router can execute operating system commands.
    score: 9.4
timeline:
  - date: Dec 19, 2026
    title: Vulnerability disclosed
    body: The assigning authority dates the advisory disclosure to December 19.
  - date: Dec 20, 2026
    title: CVE record published
    body: The record lists three affected firmware versions and a CVSS 4.0 score of 9.4.
checklist:
  - title: Verify the hardware and firmware versions
    hint: Read the hardware revision on the router label and the installed firmware in the management interface. Compare both with the official support page for your region.
  - title: Limit access to router management
    hint: Turn off administration from the internet. Keep management access on a trusted local network and restrict it from guest and untrusted networks.
  - title: Confirm a supported fix or replace the router
    hint: Ask regional D-Link support whether your exact revision has a fix before installing firmware. If there is no supported fix for your device, arrange a replacement. If you find unauthorized administrator accounts or DNS changes, isolate the router and preserve available logs and settings before rebuilding.
sources:
  - name: VulDB CVE-2026-156215 record from the CVE Program
    url: https://cveawg.mitre.org/api/cve/CVE-2026-156215
    primary: true
  - name: D-Link regional DIR-1260/R1 firmware listing
    url: https://dlink.ru/mn/products/1637/2494.html
    primary: true
  - name: CISA Known Exploited Vulnerabilities Catalog
    url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
    primary: true
---

The CVE record lists firmware 4.5.0, 4.5.1 and 4.5.2. D-Link publishes those versions for the regional DIR-1260/R1. The CVE record does not specify the status of other revisions or regional firmware branches. Use the support page for the exact hardware and region when checking for updates.
