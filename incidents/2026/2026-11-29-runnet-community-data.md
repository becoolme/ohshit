---
title: "RUNNET confirms community-data leak affecting up to 14,097 people and partly restores services"
level: 4
date: 2026-11-29
tags: [RUNNET, data breach, Japan]
summary: "R-bies confirms unauthorized access to RUNNET community data, with up to 14,097 people potentially affected. It invalidated passwords for accounts with confirmed unauthorized logins. Services partly resumed November 30; social login and several other functions remain unavailable in its December 1 notice."
splash: "Mainly RUNNET community users, people mentioned in their exchanges and accounts with unauthorized logins; exact scope under investigation."
wipe: "Verify suspicious contact independently; use official recovery and event-specific entry guidance, and check affected account instructions."
inTheWild: 'yes'
inTheWildNote: "R-bies confirms unauthorized access and traces of personal information being obtained."
cves: []
fixed: []
timeline:
  - date: Nov 26, 2026
    title: "Community intrusion begins in the disclosed access window"
    body: "The first notice describes unauthorized access spanning November 26–27 to diary/friend functionality and traces of personal information obtained from community-related databases. Its displayed times have no explicit timezone and are not converted here."
  - date: Nov 27, 2026
    title: "Operator suspends services as a precaution"
    body: "RUNNET entry and member login become unavailable, with some related-service functions also suspended. The first report does not date each individual containment action to this shutdown."
  - date: Nov 29, 2026
    title: "First disclosure gives a provisional upper bound and field list"
    body: "Up to 14,097 people may be affected; exact scope remains under investigation. By this report, the operator says it blocked the source, closed the problematic page and logged out accounts with confirmed unauthorized logins, invalidating their passwords. The operator confirms a leak, reports no observed intrusion into the core membership database managing passwords, excludes credit-card leakage and says no entry, order or RUNPO misuse is confirmed as of that notice's noon assessment."
  - date: Nov 30, 2026
    title: "Selected services including event entry resume"
    body: "The operator reports selected RUNNET functions restored, e-moshicom, TATTA, Sports Town WALKER and Ouen Navi resumed, and MyRunnet still limited. Several RUNNET functions including AmazonPay remain suspended in that day's detailed list. The next recovery update is planned for December 2; it is not a restoration deadline."
  - date: Dec 1, 2026
    title: "Current service notice reports containment steps and remaining restrictions"
    body: "R-bies says it identified and blocked the access path, separated the problematic system and strengthened detection and blocking. Its current list still restricts several functions; MyRUNNET is marked resumed except certificate viewing. Partial restoration does not close the data-scope investigation."
checklist:
  - title: "Treat the affected scope and contact risks accurately"
    hint: "The first notice primarily covers diary/friend users, people mentioned in their exchanges and accounts with unauthorized logins. Potential fields are email, name, phone, birth date, gender, prefecture and community content such as diaries, messages and event records; combinations differ by person. The 14,097 figure is an upper bound, not a confirmed exact victim total or all RUNNET members. Be wary of impersonation email or SMS: do not open unsolicited URLs or attachments or supply passwords or verification codes. Use https://chat-support.one.runnet.jp/ independently for member enquiries."
  - title: "Follow account-specific recovery instructions"
    hint: "R-bies says it logged out accounts with confirmed unauthorized logins and invalidated their passwords. Use the established official site/support for the appropriate recovery process rather than an unsolicited reset link. The absence of observed intrusion into the password-managing membership database is not a guarantee that no account was accessed. The first notice excludes credit-card leakage and reports no confirmed entry/order/RUNPO misuse at its November 29 assessment; do not extrapolate that dated statement into a final all-clear."
  - title: "Check the current function list before relying on partial restoration"
    hint: "The December 1 notice lists social login, event clips, certificate uploads, premium Runners Online articles, event results/personal-best display, MCC certificates, Castle Marathon content and old diary downloads as unavailable. MyRUNNET is marked resumed except certificate viewing. The November 30 PDF additionally listed AmazonPay, two logged-in homepage displays and MyRunnet login linkage/entry as suspended; the later notice does not explicitly reconcile every earlier item, so verify the specific function through official support rather than infer restoration from omission. Do not bypass disabled features."
  - title: "Verify entry and payment deadlines with the event organiser"
    hint: "Entries completed before shutdown remain valid under the first notice. R-bies is coordinating events whose entry/payment deadlines fell during, or are expected around, the interruption; changes will be published on individual RUNNET event pages. Check the event-specific notice and retain entry/payment confirmations. No blanket extension, automatic refund or universal replacement payment route is announced."
  - title: "Follow later scope and notification updates"
    hint: "The first notice plans individual contact after investigation; it does not establish notification is complete. The November 30 PDF plans another recovery-status update on December 2, without an explicit timezone for its clock and without promising full restoration. Follow the operator's original notices for revised affected scope, restored functions and case-specific remedies. No entry-point vulnerability, CVE, customer software patch or attack-indicator set is disclosed; resumed service does not prove data recovery or completed forensics."
sources:
  - name: "R-bies first RUNNET incident notice"
    url: https://static.runnet.jp/info/1129_21_rev1.pdf
    primary: true
    says: "November 29 three-page original confirms leak and access window, gives upper bound and field list, password-database evidence limitation and card exclusion, account containment, valid prior entries, phishing precautions and notification plan."
  - name: "R-bies November 30 partial-restoration notice"
    url: https://runnet.jp/project/notice/pdf/1130_17_rev2.pdf
    primary: true
    says: "Three-page original linked from the operator's news release lists resumed and still-suspended functions, event-specific deadline handling and a planned December 2 recovery-status update."
  - name: "RUNNET December 1 current service notice"
    url: https://runnet.jp/form12/pub/runnet/info261201
    primary: true
    says: "Describes access-path blocking, separation and stronger detection; partial restart from November 30, remaining restrictions and MyRUNNET resumption except certificate viewing. Refers affected entry/payment cases to further guidance."
---

R-bies' November 29 first report confirms unauthorized access to RUNNET's community functionality and traces that personal information was obtained. The disclosed access period spans November 26–27; this is not the disclosure date. It principally concerns diary/friend users, people mentioned in their communications and accounts with unauthorized logins. The maximum 14,097 affected people and exact scope remain under investigation, with different exposed field combinations for different people. The operator-confirmed leak supports L4; it is not a claim that every RUNNET member was affected.

Potentially exposed information includes email, name, phone number, birth date, gender, prefecture and community content, including diaries, messages and event records. The first report says it has not observed intrusion into the core membership database managing passwords and that credit-card information did not leak. It nevertheless confirms unauthorized account logins and says those accounts were logged out and their passwords invalidated. No confirmed misuse of entries, orders or RUNPO at the November 29 assessment does not establish no later misuse or no data theft.

The operator initially stopped services on November 27. Its November 30 original lists selected services, including event entry, as resumed while other functions remain suspended. The December 1 notice says it identified and blocked the access route, isolated the problematic system and strengthened detection and blocking; it marks MyRUNNET resumed except certificate viewing and gives a revised restriction list. It does not explicitly reconcile every November 30 restriction, including AmazonPay, so absence from a later list is not treated as proof of recovery. The next announced recovery update is December 2, not a promised full restoration date.

Completed pre-shutdown entries remain valid. Event organisers are coordinating entry and payment deadlines individually, with changes announced per event. The sources provide no blanket refund or extension, final affected-person count, completed individual notification, root-cause vulnerability or patch. Initial disclosure confirms a leak, while the later service message uses possible-exposure wording; neither establishes every listed field was taken for every person. Source clocks lack explicit timezones, so only dates are used here.
