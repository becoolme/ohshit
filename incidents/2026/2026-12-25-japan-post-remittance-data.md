---
title: Japan Post Bank confirms data leaked from its international remittance website
level: 4
date: 2026-12-25
tags: [Japan Post Bank, banking, data breach]
summary: Japan Post Bank confirms leaked information for 379 remittance senders and 360 recipients after unauthorized access to its web service. About 45,000 registered customers are not the confirmed victim count. The service is suspended; the bank reports no unauthorized remittances or identified impact on other services.
splash: Senders and recipients using Japan Post Bank's web international remittance service; individual field scope is still under investigation.
wipe: Verify the bank's individual notice independently, reject links requesting account details, and use its published support contact.
inTheWild: 'yes'
inTheWildNote: The bank confirms unauthorized access and customer-information leakage.
timeline:
  - date: Dec 20–21, 2026
    title: Unauthorized access occurs
    body: The bank later identifies access to the international remittance website over these two days.
  - date: Dec 24, 2026
    title: Bank discovers access and suspends the service
    body: External communications are blocked while the cause and data scope are investigated.
  - date: Dec 25, 2026
    title: Bank discloses confirmed sender and recipient exposure
    body: Confirmed leakage covers 379 senders and 360 recipients. Individual contact by post or similar means is planned; the bank reports no unauthorized international transfers.
checklist:
  - title: Verify whether your sender or recipient information was involved
    hint: Read the bank's original notice and use its published call centre 0120-108-420 for Japanese support or jp.bank-cs.answer9900.ii@jp-bank.jp for English inquiries. Check opening hours on the bank website. Individual postal contact is planned, not confirmed complete. Ask about your specific fields; do not assume every registered customer is affected.
  - title: Reject requests using your transfer or account details
    hint: Do not follow suspicious email/SMS links, open their attachments or enter account numbers, passwords or other personal details. The bank says it does not ask customers to enter information through email or SMS. Verify a communication through the bank directly, even if it contains a genuine transfer detail.
  - title: Check the official service status before arranging a transfer
    hint: The website is suspended while the bank investigates; verify current service availability through the bank. The service requires the Yucho authentication app or passbook app. No unauthorized international transfer or other-service impact is identified in this notice; this is not a finding that leaked information is harmless or that recovery is complete.
sources:
  - name: Japan Post Bank original December 25 notice
    url: https://www.jp-bank.japanpost.jp/aboutus/press/2026/pdf/pr26122501.pdf
    primary: true
    says: Dates intrusion and discovery, confirms the two leakage counts, lists possible fields and current exclusions, suspension, notification plans, support and anti-phishing guidance.
---

Japan Post Bank confirms that its web-based international remittance service suffered unauthorized access on December 20–21, discovered December 24. It blocked external communications and suspended the service that day. Its December 25 notice confirms leaked information for **379 senders and 360 recipients**. These categories are not established as a deduplicated person total; the site's roughly **45,000 registered customers** are not all confirmed victims. Confirmed banking-customer data leakage supports L4.

Potential fields are senders' alphabetic names, addresses, account numbers and telephone numbers; recipients' alphabetic names, addresses, receiving banks, remittance details and account numbers. The investigation has not finalized which fields were exposed for each person. The bank has not confirmed exposure of balances, PINs or service passwords.

The bank says no unauthorized international remittances occurred and no impact on other services has been identified. Use requires its authentication or passbook app; the notice does not establish that those controls were bypassed. It is reporting to authorities and consulting police, and plans individual contact. The cause, final affected population and restoration time remain under investigation; no compensation outcome is announced.
