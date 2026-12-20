---
title: SBI Neo Banking System breach exposes Japanese banking app customers’ data
level: 4
date: 2026-12-17
updated: 2026-12-20
tags: [SBI Neo Banking System, banking, data breach]
summary: SBI Neo Banking System confirmed that an intruder obtained server logs containing banking app customer data and misused stolen tokens. Miyazaki Bank confirmed exposure and invalidated tokens. SBI linked the intrusion to Volt MX and suspended all 13 client banks’ apps after finding signs of unauthorized access across multiple server environments.
splash: Some SBI banking app customers’ data was exposed. SBI paused apps for all 13 client financial institutions.
wipe: Follow your bank’s official incident notice, review transactions through a trusted channel and report activity you do not recognize.
inTheWild: yes
inTheWildNote: SBI confirmed unauthorized access, log theft and misuse of stolen tokens.
timeline:
  - date: Oct 2026
    title: SBI identifies vulnerabilities during a review
    body: Eight of the 13 financial institutions using SBI’s banking apps had applied its fixes by the December disclosure.
  - date: Dec 16, 2026
    title: SBI detects unauthorized access
    body: SBI detected access to its development management system and halted systems for some institutions that day.
  - date: Dec 17, 2026
    title: SBI and affected banks issue notices
    body: Miyazaki Bank confirmed exposure and invalidated access tokens. Yamaguchi Financial Group suspended its three banks’ smartphone portal apps.
  - date: Dec 18, 2026
    title: SBI identifies the platform flaw and expands the suspension
    body: SBI attributes the development-system intrusion to Volt MX. It finds signs of unauthorized access in multiple server environments and pauses apps at all 13 client banks. SoftBank announces emergency work on some customer environments.
checklist:
  - title: Check your own bank’s notice
    hint: Open the bank’s website independently for current app availability and information about affected customers. Check the bank’s own notice before reinstalling or resuming the app. Miyazaki Bank directs customers to branches, its ATMs or its separate internet banking service during the suspension.
  - title: Review transactions and report anything unfamiliar
    hint: Check recent balances, transfers and recipients using a known bank channel. Contact the bank promptly about transactions or account activity you do not recognize.
  - title: Verify unexpected requests through a known bank channel
    hint: Ignore unsolicited links and requests for PINs, passwords or one-time codes. Call a number already on your statement or on the bank’s official site if you receive a suspicious message.
  - title: Verify containment before restoring a client app
    hint: Bank and platform operators should use the current SBI and SoftBank notices, preserve access logs, confirm patch status with their supplier and invalidate affected tokens. Confirm the specific environment is cleared before resuming service.
sources:
  - name: SBI Neo Banking System incident disclosure
    url: https://www.sbineobanking.co.jp/news/20261217
    says: Confirms server log theft, customer data exposure and token misuse at institutions where fixes had yet to be applied.
    primary: true
  - name: Miyazaki Bank customer notice
    url: https://www.miyagin.co.jp/cms-hjeg2ccyg8jy/wp-content/uploads/2026/12/20261217.pdf
    says: Confirms exposure for its customers and invalidation of access tokens, and lists alternative banking channels.
    primary: true
  - name: Yamaguchi Financial Group and its three banks
    url: https://www.kitakyushubank.co.jp/portal/news/assets_news/news_20261217.pdf
    says: Confirms the app suspensions and describes the data potentially exposed.
    primary: true
  - name: SBI Neo Banking System December 18 investigation update
    url: https://www.sbineobanking.co.jp/news/20261218
    says: Attributes the intrusion to Volt MX, describes additional server signs, and confirms the 13-bank app suspension.
    primary: true
  - name: SoftBank Volt MX emergency maintenance notice
    url: https://www.softbank.jp/business/news/2026/1218-01
    says: Confirms HCL America reported a platform vulnerability and SoftBank paused service for some customer environments.
    primary: true
---

SBI Neo Banking System confirmed that a third party accessed its development management system and took server logs containing personal information. SBI had found vulnerabilities in October. By disclosure, eight of the 13 financial institutions that used its banking apps had deployed the fixes. SBI says the attackers exploited a vulnerability at institutions where fixes were still outstanding. It also confirmed attempts to access systems with stolen tokens and instances of unauthorized access using those tokens. SBI had found no unauthorized external transfer of funds attributable to the incident at disclosure.

SBI confirmed exposure of names, sex, dates of birth, email addresses, account numbers, some transfer recipient information and notes about transaction counterparties. Miyazaki Bank separately listed its own customers’ exposed names, dates of birth, phone numbers, email addresses, customer and account numbers, and access tokens. Miyazaki invalidated the tokens and suspended its app. Yamaguchi, Momiji and Kitakyushu banks suspended their smartphone portal apps while investigating possible customer data exposure. Their group reported no confirmed unauthorized access to its own systems. The notices did not provide a total number of affected customers.

On December 18, SBI attributed the initial compromise to a vulnerability in Volt MX Development Platform, a service supplied by SoftBank and HCL. SBI found signs of unauthorized access in multiple server environments and suspended its apps at all 13 client banks. SBI is still investigating the impact of the additional access. The 13-bank count measures the app suspension. SBI has not established that all 13 banks had customer data exposed. SoftBank says platform developer HCL America reported the vulnerability and that some customer environments were suspended for emergency maintenance. Neither notice specifies a CVE or a restart date.
