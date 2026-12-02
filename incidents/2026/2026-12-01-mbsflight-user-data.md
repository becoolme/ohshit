---
title: "MBS confirms intrusion into its video-transfer system; about 1,100 user records may be exposed"
level: 4
date: 2026-12-01
tags: [MBS, MBSFLight, data breach]
summary: "MBS confirms intrusion and database manipulation in MBSFLight, its production video-transfer system. About 1,100 business-user records may have been viewed or obtained; actual leakage remains under investigation. MBS stopped the system and blocked outside access, and says its separate broadcast network is unaffected."
splash: "MBSFLight's registered broadcast-business users; about 1,100 records may be exposed, not a confirmed viewer-data leak"
wipe: "Use independently verified MBS contacts for transfer arrangements and exposure questions; await the investigation and official instructions"
inTheWild: 'yes'
inTheWildNote: "MBS confirms intrusion and database manipulation; actual information leakage is unconfirmed"
cves: []
fixed: []
timeline:
  - date: Nov 29, 2026
    title: "Users report email-notification faults"
    body: "The development and maintenance company investigates. This is a reported symptom date, not a confirmed intrusion start."
  - date: Nov 30, 2026
    title: "Unauthorized access is discovered"
    body: "MBS reports signs of intrusion from overseas and database manipulation. After discovery it stops MBSFLight and blocks outside access; it gives no separate exact containment time."
  - date: Dec 1, 2026
    title: "MBS publishes its initial disclosure"
    body: "About 1,100 registered-user records may have been viewed or obtained. CSIRT and the system developer/maintainer continue investigating leakage and other data, including program materials."
checklist:
  - title: "Confirm transfer arrangements with your existing MBS contact"
    hint: "MBS has stopped MBSFLight and blocked external access. Use an independently verified business contact to confirm how to exchange materials; the notice does not announce a replacement upload site or restoration date. Do not send production files or credentials to a link offered in an unsolicited recovery message."
  - title: "Distinguish a potentially affected user record from confirmed theft"
    hint: "The approximately 1,100 records concern registered broadcast-business users and include names, contact details and account information. Ask MBS through its official announcement/contact route about your involvement. The notice does not establish 1,100 unique victims, exposed passwords, a public viewer database or confirmed exfiltration."
  - title: "Verify suspicious contact and follow later official instructions"
    hint: "If someone cites your business relationship or account details, verify the request through a known contact before sharing files or credentials. Preserve relevant messages without publishing personal data. This is a precaution for potentially exposed contact information; MBS has not confirmed secondary misuse. No mandatory password reset, customer patch or completed notification campaign is announced."
  - title: "Track the investigation rather than treating containment as closure"
    hint: "Check MBS's official releases for revised scope, program-material findings, restoration and account-specific action. MBS says it has not seen further damage expansion and its separately networked broadcast transmission system is unaffected. Those statements do not prove no records were obtained or that every production service has resumed."
sources:
  - name: "MBS December 1 original incident announcement (Japanese PDF)"
    url: https://www.mbs.jp/kouhou/log/9f38f737e042ab50334a23b0ceec6a79df12147d.pdf
    primary: true
    says: "Confirms MBSFLight intrusion/database manipulation, November 29 symptoms and November 30 discovery, shutdown and access blocking, about 1,100 potentially exposed business-user records, continuing investigation and unaffected separate broadcast transmission."
---

MBS disclosed on December 1 that a third party entered **MBSFLight**, the system it uses to receive and exchange production video materials. Following email-notification faults reported from November 29, its development and maintenance company found signs of intrusion from overseas and database manipulation. Discovery was November 30; the announcement gives a clock time without a timezone, so the timeline uses the date only. It does not establish the first attacker-access time, an exploit mechanism, a CVE or attribution to a particular country or actor.

MBS says roughly **1,100 records** in the system's user database may have been viewed or obtained, including names, contact details and account information. The stated scope is registered users involved in MBS broadcast business, rather than a confirmed leak of general viewers' information. Neither actual data leakage nor exposed passwords are confirmed. Other information, including broadcast-program data, remains under investigation; MBS promises an update if people outside the system's users may be involved. The notice reports no observed secondary misuse.

MBS stopped the system and blocked outside access after discovery. Its CSIRT and the developer/maintainer are investigating. The company reports no newly expanding damage and says the television broadcast transmission system runs on a separate network and is unaffected. Containment is not a published final investigation or restoration announcement. No patch threshold, blanket reset or completed individual-notification campaign is supplied. The L4 rating reflects the vendor-confirmed intrusion and database manipulation, not a claim of confirmed mass exfiltration.
