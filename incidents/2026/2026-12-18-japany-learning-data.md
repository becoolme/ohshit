---
title: Japany server intrusion puts up to 30,085 registered users in scope
level: 3
date: 2026-12-18
tags: [Japany, education, data breach]
summary: Meiko Network Japan confirmed unauthorized access to a Japany web server. Up to 30,085 registered users may be affected, including people with inactive accounts. The investigation had found no evidence of data transmission outside the service at disclosure.
splash: Japany learners and administrators, including former users whose inactive accounts fall within the investigation.
wipe: Follow Japany’s service notices. Change any reused password on other services now, and reset your Japany password through the official service when available.
inTheWild: "yes"
inTheWildNote: Meiko confirmed a Japany web server intrusion. Database access is unconfirmed.
timeline:
  - date: Dec 11, 2026
    title: Meiko isolates the affected web server
    body: Maintenance staff found a suspicious file. The operator shut down and isolated the server and changed its database connection password. Meiko later dated the intrusion to about December 9–10.
  - date: Dec 16, 2026
    title: Investigators identify possible database access
    body: The operator could not rule out exposure of personal data in the database.
  - date: Dec 18, 2026
    title: Parent company discloses the intrusion
    body: Meiko set the upper bound at 30,085 registered users and reported ongoing containment and rebuild work.
checklist:
  - title: Protect any account that shares your Japany password
    hint: Change reused passwords directly on those services and enable MFA where supported. When Japany resumes, open it through your employer’s or training provider’s known portal and change the Japany password to a unique one.
  - title: Verify notices and check your organization’s exposure
    hint: Use the security contact in the issuer disclosure or your training administrator. Treat unexpected messages about your course or employer as suspicious and avoid password reset links in unsolicited mail.
sources:
  - name: Meiko Network Japan issuer disclosure
    url: https://www.meikonet.co.jp/ja/ir/ir-news/auto_20261218599331/pdfFile.pdf
    says: Confirms the web server intrusion, identifies the maximum potentially affected population and lists containment measures.
    primary: true
---

Meiko Network Japan confirmed that a third party accessed a web server for **Japany**, a Japanese-language learning service operated by subsidiary Meiko Career Partners. Meiko suspects exploitation of a software vulnerability and did not disclose the affected component, prerequisites, a CVE or fix version.

The investigation could not rule out unauthorized access to the database or disclosure of information for up to **30,085 registered users**, including inactive accounts. Potentially exposed fields include name, email address, learning plans, progress and history, company or group affiliation, learner or administrator role, login ID and password hash. Meiko said it had found no evidence of transmission to an external destination at disclosure. The 30,085 figure is the upper bound under investigation.

The operator isolated the web server and changed its database connection password. Meiko said it was building a replacement environment, applying fixes, invalidating and reissuing relevant credentials and increasing monitoring. It filed a preliminary report with Japan’s Personal Information Protection Commission and said services would return in stages after safety checks.
