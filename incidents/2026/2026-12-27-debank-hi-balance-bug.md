---
title: DeBank Hi bug involves 1,511 addresses; company reports full refunds
level: 3
date: 2026-12-27
tags: [DeBank, messaging, in-app balances, refunds]
summary: DeBank confirms a Hi messaging bug involving 1,511 addresses and $21,128. It reports full refunds, safe L2 balances and restored withdrawals. Root cause, affected versions and refund mechanics are undisclosed. Check your balance and message history through official channels; this does not establish a Rabby wallet compromise.
splash: Users with DeBank in-app balances or Hi messaging activity; the statement does not establish exposure of external wallet keys.
wipe: Check your DeBank balance, message history, refund and withdrawal status through official channels; report discrepancies and reject recovery phishing.
inTheWild: unknown
inTheWildNote: DeBank confirms affected funds, but does not establish malicious exploitation.
cves: []
fixed: []
timeline:
- date: Dec 27, 2026
  title: DeBank confirms the bug and reports completed refunds
  body: Its official statement identifies 1,511 addresses and $21,128, says every affected user has been fully refunded, calls L2 balances safe and says normal withdrawals are restored. It gives no incident start, restriction duration, root cause or fixed version.
checklist:
- title: Reconcile your own balance and message history
  hint: Independently open your existing DeBank service through a known official route. Compare the displayed balance and Hi message activity with your own records. Preserve unexpected messages, debits, dates and screenshots, and ask official support to reconcile discrepancies; the aggregate address count does not identify your individual exposure.
- title: Verify your refund and service-specific withdrawal status
  hint: Compare any refund with your own disputed debit and retain the support case reference. DeBank says all affected users were refunded and normal withdrawals restored; that company-wide statement is not an independent check of your account. Report a missing refund or continuing restriction through the official support channel. Do not send a payment or sign an unfamiliar request to unlock a refund.
- title: Reject refund and recovery impersonation
  hint: DeBank warns that it will never ask for your seed phrase or private key. Ignore unsolicited recovery links, replies and direct messages offering reimbursement help. Reach support independently through the existing service rather than providing recovery credentials or remote access to someone who contacts you.
- title: Follow the investigation without assuming a wider wallet breach
  hint: Seek an official explanation of the cause, affected feature or versions, debit authorization and refund process. The notice supplies no patch version or complete technical workaround. Do not infer that external wallet keys or Rabby were compromised from a DeBank Hi balance discrepancy, and do not reuse an unrelated wallet incident's migration instructions as this event's confirmed remedy.
sources:
- name: DeBank official statement via its public X embed
  url: https://publish.twitter.com/oembed?url=https%3A%2F%2Fx.com%2FDeBankDeFi%2Fstatus%2F2137255623255621659&omit_script=true
  primary: true
  says: The original company text identifies the Hi bug, 1,511 addresses and $21,128, and claims completed refunds, safe L2 balances and restored normal withdrawals. The embed dates the statement December 27; its final text is truncated after directing users to official channels.
- name: DeBank original statement URL
  url: https://x.com/DeBankDeFi/status/2137255623255621659
  says: Direct X reading was unavailable; the official embed above exposes the original core statement. This is the same evidentiary origin, not an independent report.
- name: Public copy of the DeBank statement
  url: https://www.sotwe.com/DeBankDeFi
  says: The readable copy repeats the same figures and restoration claims and includes the final warning against seed-phrase/private-key requests and phishing links. This is a copy of DeBank's statement, not independent verification of refunds.
---

DeBank acknowledged a defect in its **Hi messaging feature** on December 27, involving **1,511 addresses and $21,128**. This is L3 for an established application's balance-affecting software defect at that scale; the statement does not establish an active attacker or wider compromise. Addresses are not a count of unique people, and the amount involved is not a confirmed permanent loss.

The company says **all affected users have been fully refunded**, all L2 balances remain safe, and normal withdrawals have been restored. These are DeBank's claims. The notice does not supply refund transactions, a per-account reconciliation, the asset used for repayment or an independent verification of completion. Restored withdrawals do not establish the incident's start or the duration of any restriction.

The root cause, exact debit mechanism, affected software versions and technical fix are undisclosed. No CVE, campaign indicators or confirmed private-key exposure are supplied. A Hi balance incident does not by itself establish that external wallet funds or the Rabby wallet product were compromised. Verify your own records through official support and reject requests for secrets or payments presented as refund assistance.
