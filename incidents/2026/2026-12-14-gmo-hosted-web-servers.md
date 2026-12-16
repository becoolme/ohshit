---
title: GMO shuts down Onamae.com and ConoHa WING web servers after confirming an intrusion
level: 4
date: '2026-12-14'
updated: '2026-12-16'
tags: [GMO Internet, web hosting, unauthorized access]
summary: GMO Internet confirmed unauthorized access and shut down all web servers for Onamae.com Rental Server and ConoHa WING. Some customers’ hosted data may have been viewed. Email delivery has resumed, and rebuilding web hosting from pre-incident backups is taking longer than planned.
splash: Onamae.com Rental Server Basic, RS and AI Website Pack, and ConoHa WING. GMO has not disclosed the entry route.
wipe: Confirm your individual restart notice, check your restored site and database, and reconcile changes made after the backup.
inTheWild: 'yes'
inTheWildNote: GMO confirmed unauthorized access to some customer servers.
timeline:
- date: Dec 12, 2026
  title: GMO detects possible unauthorized access
  body: GMO starts investigating activity on some Onamae.com Rental Server web servers.
- date: Dec 13, 2026
  title: GMO confirms the intrusion and takes both web hosting services offline
  body: GMO stops the web servers to limit the impact, posts emergency maintenance notices and subsequently restores most mail sending and receiving.
- date: Dec 14, 2026
  title: Service notices disclose unauthorized access
  body: The service sites publish incident notices, followed by a company statement. GMO later confirms full mail sending and receiving resumed that day. Onamae.com says webmail remained under maintenance.
- date: Dec 15, 2026
  title: GMO outlines a phased restore from backups
  body: Web hosting will be restored onto newly built servers from the latest available backup taken before the December 12 detection. Customers should check for changes that need to be reapplied.
- date: Dec 16, 2026
  title: Web recovery slips and GMO reports possible viewing of hosted data
  body: Building and verifying replacement environments is taking longer than planned. GMO confirms access to some customer servers and says hosted data may have been viewed. GMO plans to notify individual customers as their environments return.
checklist:
- title: Confirm your own service status and follow individual instructions
  hint: Read the GMO incident update and your hosting provider’s service page. GMO will email your registered address when your environment is ready and contact affected customers with individual instructions. Open support separately and watch for suspicious emails, texts and calls. GMO says it does not ask for passwords by email or phone.
- title: Check your site against known-good copies after restart
  hint: Verify pages, site configuration, databases and recent transactions against your own trusted records. Identify updates after the December 12 backup cutoff and restore them selectively from known-good copies. Check outstanding submissions and messages, as mail sent during the disruption may have bounced or arrived late.
- title: Review credentials and data on affected hosting
  hint: If GMO identifies your environment as affected, inventory the secrets and personal data stored there, review available access logs and rotate exposed credentials from a trusted system. To confirm scope or report unexpected changes, use the official support form listed in GMO’s notice. Onamae.com lists 03-5456-2560 and ConoHa lists 03-6702-0428 on weekdays from 10:00 to 18:00 local time.
sources:
- name: GMO Internet December 14 incident disclosure
  url: https://internet.gmo/info/news/3
  primary: true
  says: Confirms detection, unauthorized access, containment shutdown, service scope and initial exclusions.
- name: GMO Internet December 15 restoration plan
  url: https://internet.gmo/info/news/4/
  primary: true
  says: Describes replacement hosting, the backup cutoff, intended service restoration and per-customer notices.
- name: GMO Internet December 16 status report
  url: https://internet.gmo/info/news/5/
  primary: true
  says: Reports a delay, confirmed access to some customer servers, possible viewing of hosted data and full mail sending and receiving restoration.
- name: Onamae.com emergency maintenance and status log
  url: https://www.onamae.com/news/article/11705
  primary: true
  says: The December 13 maintenance notice describes the service outage. Later entries distinguish resumed mail delivery from restricted webmail and link to the December 14 security notice.
---

GMO Internet detected possible unauthorized access on some Onamae.com Rental Server web servers on December 12. After confirming the intrusion the next day, it stopped the web servers for Onamae.com Rental Server (Basic, RS and AI Website Pack) and ConoHa WING. The service sites first described possible unauthorized access publicly on December 14 in Japan. Their December 13 maintenance notices announced the outage. The shutdown affected site display, web-server tools such as SSH and FTP, webmail, phpMyAdmin and control-panel operations. GMO says full mail sending and receiving resumed on December 14.

On December 15, GMO announced a plan for phased restoration on newly built hosts after security checks. It plans to use the latest backups taken before detection at around 19:50 on December 12, as stated in its local notice. Changes made after a customer’s restore point may have to be reapplied. The December 16 notice says the build and configuration checks delayed recovery. It establishes neither full web restoration nor a deadline and directs customers to their own restart emails and the status notice.

GMO confirms unauthorized access to some customers’ servers and says stored data may have been viewed. It has yet to establish the cause, access route, full scope or exfiltration. It reports no sign of mail server intrusion. Its December 14 and 15 notices reported no confirmed leak of customer personal information held by GMO itself and said GMO does not hold customers’ credit card information. Customer-hosted data is a separate investigation. The L4 rating reflects confirmed intrusion into customer hosting and the shutdown across both services. The October [Onamae.com Desktop Cloud incident](/incidents/onamae-desktop-cloud/) affected a different service.
