---
title: Asteria confirms credential and API key exposure in Platio Canvas and Click
level: 4
date: 2026-12-18
tags: [Asteria, Platio Canvas, Click, credential exposure]
summary: Asteria confirmed theft of customer registration and authentication data from Platio Canvas and Click, including password hashes, two-step recovery codes and some integration API keys. The company forced account resets. Two company notices give different Click API key counts.
splash: Platio Canvas and Click users and operators of connected external services whose keys are identified by Asteria.
wipe: Reset affected passwords and two-step verification. Revoke exposed integration keys at their issuing services and replace them.
inTheWild: "yes"
inTheWildNote: Asteria confirmed unauthorized access and data theft in both products.
timeline:
  - date: Dec 17, 2026
    title: Platio Canvas and Click are accessed without authorization
    body: Asteria confirmed that the intrusion exposed customer registration and authentication data.
  - date: Dec 18, 2026
    title: Asteria discloses the breach and account reset measures
    body: The issuer notice lists 231 Platio Canvas and 35,940 Click registration and authentication records. The FAQ and issuer notice give different counts for Click integration keys.
  - date: Dec 29, 2026–Jan 4, 2027 (scheduled)
    title: Asteria plans to pause new registrations
    body: The issuer notice lists a temporary pause in new registrations for both products during maintenance.
checklist:
  - title: Reset affected sign-in credentials
    hint: Open the product or the Asteria security FAQ independently. Follow the vendor’s reset instructions, set a unique password and re-enroll two-step verification with fresh recovery codes. Change reused passwords on other services, including when you no longer use the affected product. If the reset notice is missing, check the registered email address and spam folder, then contact Asteria through its security FAQ.
  - title: Revoke and replace exposed integration keys
    hint: If Asteria notified you about a key, revoke it at the external service that issued it even if you no longer use Platio Canvas or Click. Issue a replacement, update and test the integration, then check the issuing service’s audit logs for unexpected API activity.
  - title: Verify incident communications
    hint: Contact Asteria through the address in its security FAQ to confirm scope or report suspicious API activity. Avoid sign-in links and attachments in unexpected messages.
sources:
  - name: Joint Asteria and Asteria Canvas issuer notice
    url: https://tdnet-pdf.kabutan.jp/20261218/140120261218599625.pdf
    says: Confirms intrusion and lists 231 Platio Canvas records, 35,940 Click records, two Platio Canvas integration keys and 61 Click integration keys.
    primary: true
  - name: Asteria security FAQ updated December 18
    url: https://jp.asteria.com/cs-info-faq202612/
    says: Agrees on both record counts and two Platio Canvas keys, lists 31 Click keys and provides reset and revocation guidance.
    primary: true
---

Asteria and its subsidiary Asteria Canvas disclosed that an intrusion on December 17 exposed registration and authentication data for **231 Platio Canvas records** and **35,940 Click records**. These are record counts. The listed data includes email addresses, usernames, company names, hashed passwords and two-step verification recovery codes. The issuer notice excludes credit card data and says investigators have not confirmed exposure of business data stored in apps that customers built.

The companies confirmed exposure of external-service API keys. Both sources list **two Platio Canvas keys**. The joint notice lists **61 Click keys**, while Asteria’s FAQ lists **31**. Asteria has not reconciled the public figures. Customers should follow their individual key notifications.

Asteria blocked the unauthorized access, fixed a program flaw, increased monitoring and forced password and two-step verification resets. The issuer notice says the old passwords and recovery codes were invalidated. The FAQ says affected customers were contacted and asks them to invalidate exposed integration keys. Asteria reported the incident to Japan’s Personal Information Protection Commission. The notices give no CVE, patch version or entry prerequisites. The same FAQ also covers earlier incidents in Asteria’s contract systems and Handbook. The joint notice identifies a separate December 17 intrusion into Platio Canvas and Click and gives no verified technical connection to those earlier events.
