---
title: "JR East confirms theft of JRE MALL customer and order information and 423 JRE IDs"
level: 4
date: 2026-12-21
tags: [JR East, JRE MALL, e-commerce, data breach]
summary: "JR East confirms theft of JRE MALL member and order data and 423 JRE IDs. Its preliminary scope is at most 150,268 members and 234,035 orders. It has yet to verify the final count and has paused some related services."
splash: "JRE MALL members and delivery recipients whose information was in affected orders, and customers whose JRE ID was obtained."
wipe: "Verify orders and individual notices through official JR East channels and ignore suspicious messages about shipping, tickets or account changes."
inTheWild: 'yes'
inTheWildNote: "JR East confirms unauthorized access and acquisition of customer data."
timeline:
  - date: Dec 18, 2026
    title: "JR East identifies unauthorized access to JRE MALL Shopping"
    body: "JR East also detected unauthorized access from the JRE MALL server to the JRE ID server."
  - date: Dec 21, 2026
    title: "JR East discloses the preliminary scope and containment"
    body: "It reports confirmed data theft, blocks related access, pauses some services and prepares individual notifications."
checklist:
  - title: "Verify orders and related service status directly"
    hint: "Open JRE MALL or your existing JR East account through a known entry point. Check recent orders and service notices and verify any shipping or ticket message independently."
  - title: "Use the published support channel"
    hint: "Open the JR East contact form at event.jreast.co.jp/contact or call 03-3514-8020, 10:00–18:00 Japan local hours including weekends and holidays. Wait for individual notices and ignore unexpected links, attachments and requests for account information."
sources:
  - name: "JR East December 21 incident disclosure"
    url: https://www.jreast.co.jp/press/2026/20261221_ho02.pdf
    says: "Confirms both affected systems, released scope figures, data fields, temporary suspensions and official customer support."
    primary: true
  - name: "JR East separate December 18 Multi-Ecube update"
    url: https://www.jreast.co.jp/press/2026/20261218_ho02.pdf
    says: "Describes an earlier Multi-Ecube JRE ID disclosure separately from the JRE MALL investigation."
    primary: true
---

JR East says unauthorized access to **JRE MALL Shopping** exposed member and order information, including login IDs, customer contact details, recipient names and addresses, purchased items and purchase times. Its current scope is **up to 150,268 members and 234,035 orders**, while the operator verifies how many were actually exposed. JR East had not confirmed credit-card or login password exposure.

JR East also confirms that **423 JRE IDs**, which are email addresses or user-selected strings, were obtained after access from the JRE MALL server to the shared JRE ID server. It had not confirmed exposure of other identity-server fields such as names, payment cards or passwords. These figures describe separate datasets and cannot be added to estimate unique victims. JR East's Multi-Ecube notice describes a separately reported event. The public record gives no confirmed link between its figures and the JRE MALL figures.

Confirmed theft at this scale warrants L4. JR East blocked related access, suspended some services and plans to notify confirmed affected customers when ready. The initial entry method and the timing of full restoration remain undisclosed.
