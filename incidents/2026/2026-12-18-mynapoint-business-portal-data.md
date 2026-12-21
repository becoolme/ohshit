---
title: "Payments Japan confirms 65,139 exposed records from MynaPoint program portal"
level: 4
date: 2026-12-18
tags: [Payments Japan, MynaPoint, Japan, data breach]
summary: >-
  Payments Japan confirmed that a breach of its MynaPoint administration portal exposed 65,139 records across five categories. Another 163,808 files may contain personal data and were potentially exposed. The association says the program did not collect My Number IDs or My Number card PINs.
splash: "Call center contacts, some re-applicants, payment provider and municipal staff, and program office workers."
wipe: "Verify any notice through Payments Japan. Payment provider and municipal staff should change reused portal passwords on other services."
inTheWild: 'yes'
inTheWildNote: "Payments Japan confirmed unauthorized access and information disclosure."
timeline:
  - date: Dec 8, 2026, 03:45–06:00 UTC
    title: Payments Japan detects and isolates the portal intrusion
    body: The association places initial access at about 03:45 UTC, detection at 05:00 UTC and isolation at about 06:00 UTC.
  - date: Dec 9, 2026
    title: Payments Japan contacts Japanese authorities
    body: It contacts the Ministry of Internal Affairs and Communications and gives the Personal Information Protection Commission an initial report.
  - date: Dec 16, 2026
    title: Direct notices and incident support begin
    body: Payments Japan starts notifying confirmed affected people with known contact details and opens an inquiry channel.
  - date: Dec 18, 2026, 07:50 UTC
    title: The association publishes its first public notice
    body: The disclosure gives confirmed and potential exposure figures based on the investigation through December 17.
checklist:
  - title: Verify your notice through the association
    hint: Open the incident notice from paymentsjapan.or.jp and use its inquiry form or listed phone number. Verify unexpected emails, texts or calls independently. Leave suspicious links and attachments unopened and never send funds or disclose passwords, PINs or account details to an unsolicited contact.
  - title: Change reused portal passwords
    hint: If you worked for a payment provider or municipality and reused your portal password, change it on each other service through the genuine sign-in page. Coordinate with your organization's IT team if those credentials were shared.
  - title: Move program administration to verified channels
    hint: The association has isolated the portal and says it will no longer use it for program procedures. Ask your established contact at Payments Japan how to submit any pending material and follow later notices.
sources:
  - name: Payments Japan first incident notice
    url: https://paymentsjapan.or.jp/important-notice/20261218/
    primary: true
---

Payments Japan attributed the intrusion to a flaw in the portal's permission settings that allowed an unauthorized party to gain administrator privileges. The exposed records include 57,795 inquiries and 5,929 re-applications, plus 450 payment-provider contacts, 494 municipal contacts and 471 program workers. The count sums records across categories. Inquiry records could include names, phone numbers, email addresses and the content of the inquiry. Some portal staff and business contacts had password hashes exposed. The payment-provider category also includes corporate bank details for subsidy payments.

The association separately lists 163,808 potentially exposed files that may contain personal data, including up to 74,472 payment-service identifiers, and 67,159 other files that may have been exposed. The association says the identifiers do not contain credit card numbers and that this breach cannot move or reduce points or payment-service balances. As of December 17 it had identified no related misuse. Investigation and notification were continuing.
