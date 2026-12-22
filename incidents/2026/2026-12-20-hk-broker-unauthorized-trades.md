---
title: "Hong Kong SFC reports unauthorized trades at multiple licensed brokerages"
level: 4
date: 2026-12-20
tags: [Hong Kong SFC, brokerage, IIS, unauthorized trading]
summary: "Several licensed firms reported unauthorized trades. Hong Kong’s SFC says some suspected intrusions may involve unpatched Microsoft IIS servers. It told firms to apply the applicable patch by December 24 and report suspected unauthorized trades within 12 hours."
splash: "Hong Kong SFC-licensed firms operating internet trading systems, their providers, and clients whose accounts show suspicious trades."
wipe: "Check IIS patching immediately. Restrict access or isolate if patching must wait. Contain and report suspected trades within 12 hours."
inTheWild: disputed
inTheWildNote: "Several firms reported unauthorized trades. IIS exploitation is a preliminary finding."
timeline:
  - date: Dec 17, 2026
    title: "Hung Sing Securities discloses an intrusion into its trading system"
  - date: Dec 18, 2026
    title: "The Stock Exchange confirms Hung Sing’s voluntary suspension on the exchange"
  - date: Dec 20, 2026
    title: "The broader incident is reported publicly"
    body: "A Hung Sing spokesperson discusses the effects on multiple firms in an interview with Sing Tao."
  - date: Dec 21, 2026
    title: "The SFC publishes patching, monitoring and incident response instructions"
    body: "The regulator gives licensed firms until December 24 to apply the applicable IIS patch and says to report suspected unauthorized trades within 12 hours of identification."
checklist:
  - title: "Inventory and patch trading-system IIS servers"
    hint: "Check all IIS hosts supporting internet trading and get explicit patch confirmation from hosting providers. Match updates to the installed Windows and .NET versions and verify patch installation and required restarts. Apply the applicable patch by December 24. If deployment must wait, restrict access to or isolate affected systems immediately."
  - title: "Detect and contain suspected unauthorized trades"
    hint: "Monitor trading and login alerts outside business hours. Review unusual trades in thinly traded securities, simultaneous sales and rapid withdrawal requests against a client’s history. Preserve authentication and IP logs, orders, payments, account records and communications. Report suspected unauthorized transactions to the SFC within 12 hours of identification. Where appropriate, suspend affected accounts or systems and ask the exchange whether trade cancellation is possible."
  - title: "Review counterparty accounts and verify client activity"
    hint: "Brokerages alerted as counterparties should identify and document the relevant accounts and trades, assess proportionate asset restrictions, and report actions to the SFC. When the circumstances warrant, notify Hong Kong Police and file a suspicious transaction report with the JFIU. Clients should verify orders and withdrawals through their broker’s official channels. Hung Sing lists +852 3589 1668 for phone orders and customer verification while its online platform is suspended."
sources:
  - name: "Hong Kong SFC December 21 internet trading circular"
    url: https://apps.sfc.hk/edistributionWeb/api/circular/openFile?lang=EN&refNo=26EC89
    says: "Describes reports from licensed firms, the preliminary IIS link, patch deadline, evidence preservation and reporting instructions."
    primary: true
  - name: "Hung Sing Securities’ notices and response"
    url: https://www.hungsing.org/sc/comment_details.php?newsId=4253
    says: "Confirms the trading-system intrusion, reversal of affected client trades and temporary customer arrangements."
    primary: true
  - name: "Stock Exchange of Hong Kong suspension circular"
    url: https://www.hkex.com.hk/-/media/HKEX-Market/Services/Circulars-and-Notices/Participant-and-Members-Circulars/SEHK/2026/ce_SEHK_PA_024_2026.pdf
    says: "Confirms the December 18 exchange suspension."
    primary: true
  - name: "December 20 original Sing Tao interview with a Hung Sing spokesperson"
    url: https://www.stheadline.com/zh-hans/realtime-finance/3649891
    says: "Dates public reporting of the multi-broker incident before the SFC circular."
---

Hong Kong’s Securities and Futures Commission said several licensed firms identified unauthorized transactions in client accounts in December. The regulator’s preliminary assessment suggests intruders may have exploited a Microsoft IIS vulnerability on trading infrastructure in some cases. A number of affected firms had yet to install the available patches. The circular did not identify the firms, give the number of accounts or losses, or name the specific CVE.

The SFC’s December 21 circular tells firms to identify and patch the IIS servers that support internet trading by December 24, or immediately restrict access or isolate affected systems if patching must wait. Firms should report suspected unauthorized transactions within 12 hours of identifying them and take immediate steps to prevent further activity. The reports span multiple brokers and involve unauthorized trades in client accounts, which supports L4 even while the access route remains under investigation.

Hung Sing Securities disclosed a trading-system intrusion on December 17 and voluntarily suspended trading on the Stock Exchange of Hong Kong the next day. The broker says affected client trades were removed and its clients suffered no asset loss from the incident. It says it is replacing its online trading system and network connection. Online and mobile operations remain suspended under its notice, and the broker lists a phone-order service. In its December 21 response, Hung Sing said proceeds of suspicious trades had been frozen. The freeze is a containment measure. Hung Sing has not named its access route. Its statement about customer assets applies to its own customers.

Microsoft’s [December 8 IIS and HTTP.sys security updates](/incidents/iis-december-server-flaws/) and [separate December 10 IIS out-of-band fix](/incidents/iis-forms-auth-bypass/) cover different flaws. The SFC circular does not establish which one, if any, enabled the reported intrusions.
