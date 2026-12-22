---
title: eventos intrusion exposes client integration keys and puts 1.98 million records at risk
level: 4
date: '2026-12-11'
updated: '2026-12-22'
tags: [eventos, bravesoft, SaaS, data breach]
summary: bravesoft confirms an eventos administrator login and misuse of integration keys to retrieve registrations at 74 client organizations. About 1.98 million personal-data records may have leaked. Passwords and card numbers are excluded. KDDI and JAMA now identify affected cohorts. A preventive holiday shutdown is scheduled separately.
splash: Client staff and event registrants stored in eventos; fields and final individual scope vary by client and event.
wipe: Verify your organizer’s notice and integration-key replacement, then check affected registrations through official support.
inTheWild: 'yes'
inTheWildNote: bravesoft confirms an administrator intrusion, data access and integration-key misuse.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026
  title: Administrator login probing recorded
  body: bravesoft suspects probing sought to bypass login-attempt limits. Password guessing began late on December 7, according to its Japan-time chronology.
- date: Dec 8–9, 2026
  title: Administrator account and integration keys abused
  body: One administrator login led to viewing staff details and keys, exporting some client data and retrieving event registrations at 74 organizations. Some data-changing operations were also found.
- date: Dec 10, 2026
  title: Vendor confirms intrusion and takes containment steps
  body: bravesoft deletes unauthorized accounts/settings, restricts administration to internal access, changes the compromised password, replaces per-client integration keys and preserves logs. Oriental Land receives notice that afternoon.
- date: Dec 11, 2026
  title: Public disclosure and downstream service shutdowns
  body: bravesoft reports about 1.98 million potentially leaked records and normal service operation. Tokyo Disney Resort’s three companies stop their eventos-backed services from December 11 onward; this is not a shutdown of all resort services.
- date: Dec 12, 2026
  title: bravesoft requires two-step authentication
  body: Client organizations must enable it for client administration accounts.
- date: Dec 14, 2026
  title: bravesoft files an initial privacy regulator report
  body: The vendor says it sent a preliminary report to Japan's Personal Information Protection Commission.
- date: Dec 18, 2026
  title: KDDI and JAMA publish their affected cohorts
  body: KDDI reports up to 12,887 participant records. JAMA confirms 54,221 email login IDs from its Japan Mobility Show 2025 app.
- date: Dec 21, 2026
  title: bravesoft announces a preventive holiday shutdown
  body: It plans to pause eventos and Exhibitor Booster from December 27, 2026 at 20:00 to January 5, 2027 at 11:00 Japan time, including administration access.
- date: Dec 21, 2026
  title: Tokyo Disney Resort operators identify exposed field categories and open a hotline
  body: The three operators will email affected applicants where possible. All their eventos-backed services remain suspended.
checklist:
- title: Confirm exposure with your event organizer
  hint: Use your established organizer contact or https://eventos.tokyo/inquiry/. For the listed Tokyo Disney Resort offerings, call the dedicated line in Japan at 0120-771-187 from December 21, 2026 through January 22, 2027, 10:00–17:00 Japan time including weekends and holidays. Ask which registration fields and events apply. Reject unexpected email/SMS/call links and requests for personal information, even if they contain real booking details.
- title: Verify the vendor’s key replacement and check records
  hint: Client administrators should confirm their per-client integration key replacement with bravesoft and review registration, application/payment lists and settings for unexplained changes, preserving discrepancies for support. The vendor reports key replacement; it does not publish a universal customer-side rotation command or full final scope. Do not infer all planned hardening is complete.
- title: Check the resort’s specific service list
  hint: Open https://www.tokyodisneyresort.jp/attention/20261212/ for the full list, including selected fan-club events/sales, campaigns, gala, wedding/MiraCosta events, a Resort Line lottery and Halloween changing space. Regular park tickets, Premier Access, shopping, Priority Seating, mobile orders, hotel/vacation-package reservations and entry requests are excluded. Check your specific booking with the organizer rather than assuming a resort-wide breach or closure.
- title: Set up client administrator two-step authentication and plan for the outage
  hint: Follow the setup article linked in the vendor's incident updates. Ask your vendor contact to configure IP restrictions or arrange migration from the legacy web service if applicable. The announced preventive pause also affects the administration interface. Plan alternate access for December 27 at 20:00 to January 5 at 11:00 Japan time.
sources:
- name: bravesoft December 11 original incident notice
  url: https://bravesoft.co.jp/news/20261211/
  primary: true
  says: Provides the administrator/key-access chronology, 74-client retrieval, provisional record count, field categories/exclusions, containment, normal vendor operations, customer guidance and planned hardening.
- name: Tokyo Disney Resort original downstream notice
  url: https://www.tokyodisneyresort.jp/attention/20261212/
  primary: true
  says: The three resort companies identify their eventos-backed service scope, shutdown from December 11, exclusions, ongoing investigation and published support route.
- name: OLC group dated December 12 original report
  url: https://www.olc.co.jp/ja/news/news_olc/20261212_1/main/0/link/20261212.pdf
  primary: true
  says: Dated report supports the same downstream scope, December 11 shutdown, exclusions and support instructions. Public PDF fetch timed out; the original was readable through the web reader.
- name: bravesoft current incident updates
  url: https://eventos.tokyo/incident/
  primary: true
  says: Confirms the preliminary regulatory report, required two-step authentication, ongoing customer contact and scheduled preventive pause.
- name: KDDI SUMMIT 2026 affected organizer notice
  url: https://www.kddi.com/important-news/20261217
  primary: true
  says: Identifies KDDI-specific fields, record ceiling and notifications.
- name: Japan Automobile Manufacturers Association affected organizer notice
  url: https://www.japan-mobility-show.com/en/press_release/2026/1218/index.html
  primary: true
  says: Confirms its app's email login ID count and excludes passwords and other contact fields.
- name: Tokyo Disney Resort operators’ December 21 follow-up
  url: https://www.olc.co.jp/ja/news/news_olc/20261221_1/main/0/link/20261221.pdf
  primary: true
  says: Identifies potentially exposed fields, continued suspension, individual notices and a time-limited dedicated hotline.
---

bravesoft confirms password-guessing access to one eventos administrator account, followed by viewing integration keys and using them to obtain registration data at **74 client organizations**. About **1.98 million personal-information records may have leaked**; that is a provisional record count, not a unique-person total. Confirmed unauthorized access and large potential data exposure support L4. No CVE, software patch version or technical IoCs are published.

Staff information includes names, emails and phone numbers. Registrant fields vary: contact/address/birth/gender details, employer/department/title, member/login IDs, ticket purchases and payment histories, survey answers and custom fields. The vendor excludes passwords and credit-card numbers, reports some data-changing operations and has not identified misuse of leaked information so far. Payment history is distinct from card-number exposure.

Containment includes account/settings removal, internal-only administration, password changes, per-client key replacement and log preservation. The original disclosure listed stricter login protections and hiding plaintext integration keys among its planned measures. The December 21 update says the access route has been closed and monitoring strengthened, with additional hardening under way. The December 21 status page says bravesoft filed an initial privacy-regulator report on December 14 and began sending customer-specific counts and fields on December 18. It requires two-step authentication for customer administrator accounts. The provider is still working toward a final report.

Tokyo Disney Resort’s Oriental Land, Milial Resort Hotels and Maihama Resort Line separately report possible exposure and suspension of their eventos-backed offerings. Their December 21 notice identifies names, dates of birth, gender, phone numbers, email addresses and postal addresses as examples of potentially exposed fields, depending on the offering. It excludes card numbers and passwords. The operators will email applicants in stages and use the public notice where individual contact is unavailable. They still report no evidence of unauthorized access to their own systems or harm from misuse of the information.

KDDI reports up to **12,887** affected SUMMIT 2026 participant records, including names, contact and employer details. Survey responses and session viewing histories may also have been exposed. KDDI excludes passwords and says it collected no payment information for this event. JAMA confirms **54,221** email login IDs from the 2025 show app. Its notice excludes names, addresses, phone numbers, cards and passwords. These are organizer-specific figures within the broader incident, with no confirmed unique-person total.
