---
title: "Chubu Electric Power Grid flags 86,565 records at risk after an Osaki ransomware attack"
level: 4
date: 2026-12-18
tags: [Chubu Electric, ransomware, utility, breach]
summary: >-
  Chubu Electric Power Grid first disclosed that 86,565 customer records may have been exposed through meter-parts supplier Osaki Electric. Osaki confirmed transfer of data to external cloud storage, but it has yet to establish whether the attacker obtained the utility’s customer records.
splash: "Chubu Electric Power Grid records shared with Osaki Electric through meter supplier Chubuseiki."
wipe: "Verify messages through the utility, report suspected fraud and monitor its official notices for changes in scope."
inTheWild: 'yes'
inTheWildNote: "Osaki confirmed ransomware and external transfers. Utility data theft is unconfirmed."
timeline:
  - date: Nov 15, 2026
    title: Osaki dates the initial intrusion
    body: Its later filing attributes entry to a VPN device.
  - date: Nov 17, 2026
    title: Osaki confirms ransomware
    body: Osaki discovers encrypted servers, disconnects from external networks and stops internal systems. It publicly reports the ransomware incident the following day.
  - date: Nov 25, 2026
    title: Osaki reports evidence of outside transfers
    body: The November update confirms data was sent from its systems to an external destination.
  - date: Dec 16, 2026
    title: Osaki informs Chubu Electric Power Grid
    body: Osaki reports that records entrusted to it through Chubuseiki could have been exposed.
  - date: Dec 18, 2026
    title: Utility and meter supplier disclose the customer scope
    body: They identify 86,565 potentially affected records. Chubu Electric Power Grid reports the matter to Japan's Personal Information Protection Commission.
checklist:
  - title: Verify any contact about your meter or account
    hint: Use the contact details in the official Chubu Electric Power Grid notice. Its network call center is 0120-985-232, open weekdays 09:00–17:00 local time except holidays. Avoid links, attachments and requests for information in unexpected messages, even when they refer to a real address or customer number.
  - title: Report suspected misuse and retain evidence
    hint: Preserve suspicious messages and call details. Check unusual account or service changes through a known utility channel and report them to the provider. Organizations that shared data with Osaki should use its official notice to verify any individual notification and establish the scope of the records involved.
sources:
  - name: Chubu Electric Power Grid and Chubuseiki December 18 disclosure
    url: https://powergrid.chuden.co.jp/news/press/1218871_3281.html
    primary: true
  - name: Osaki Electric December 18 investigation update
    url: https://www.osaki.co.jp/ja/ir/news/auto_20261218599553/pdfFile.pdf
    primary: true
  - name: Osaki Electric November 25 update
    url: https://www.osaki.co.jp/ja/notice/20261125.html
    primary: true
---

Chubu Electric Power Grid shared the data with Chubuseiki, its meter supplier, which passed it to parts supplier Osaki Electric. The utility's December 18 disclosure lists 70,259 individual customer records and 16,306 corporate customer records. Fields include names, customer numbers, contract types, contract change histories and meter readings. Some data could identify an address.

Osaki reported the underlying ransomware attack in November. Its December filing confirms leakage of some Osaki-held information. The utility data was among the records sent to an external cloud storage service. Osaki says the misused cloud account was suspended and it has yet to verify attacker acquisition of this specific data or deletion from the external service. The utility records were absent from the material published on the dark web that Osaki identified. The count is the scope of possible exposure. Osaki says production at the affected sites listed in its filing, shipping and new orders have operated normally since December 10. The filing closes its production stoppage updates while the data investigation continues.
