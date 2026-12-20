---
title: GMO shuts down Onamae.com and ConoHa WING web servers after confirming an intrusion
level: 4
date: '2026-12-14'
updated: '2026-12-20'
tags: [GMO Internet, web hosting, unauthorized access]
summary: GMO Internet confirmed unauthorized access and shut down all web servers for Onamae.com Rental Server and ConoHa WING. Some customers’ hosted data may have been viewed. Email delivery resumed, and GMO reports all web servers back online on December 20. Some restored sites still have display or functionality issues.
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
- date: Dec 17, 2026
  title: GMO starts restoring website display server by server
  body: GMO says the phased restart began at 08:00 JST (23:00 UTC on December 16) and it will email customers as each server returns. It has not given a completion estimate.
- date: Dec 17, 2026, 05:00 UTC
  title: GMO reports 10% restart progress and display problems at some restored sites
  body: At 14:00 JST the company reported 10% progress. It was addressing display problems affecting some sites after restart. The completion estimate was still unavailable.
- date: Dec 17, 2026, 09:00 UTC
  title: GMO reports 20% progress in the phased website restart
  body: At 18:00 JST GMO raised its progress figure to 20%. It was still resolving display issues after some restarts and had no estimate for completion.
- date: Dec 18, 2026, 01:00 UTC
  title: GMO reports 30% restart progress
  body: GMO reported 30% at 10:00 JST. It was still addressing display issues at some restored sites and had not estimated when all servers would be back.
- date: Dec 18, 2026
  title: GMO reports 40% restart progress
  body: GMO and Onamae.com reported 40% in their evening update, up from 30%. They were still addressing website display issues and gave no completion estimate.
- date: Dec 18, 2026
  title: GMO reports 50% restart progress
  body: A later update raised the reported progress to 50%. Display issues were still being resolved, and the provider gave no completion estimate.
- date: Dec 19, 2026
  title: GMO reports 55% restart progress
  body: GMO and Onamae.com reported 55% in the bulletin dated December 19. Some restored sites still had display problems, and GMO gave no estimate for all servers.
- date: Dec 19, 2026
  title: GMO reports 70% restart progress
  body: GMO and Onamae.com raised the reported progress from 55% to 70%. Display problems persisted at some restored sites and there was no estimate for full recovery.
- date: Dec 19, 2026
  title: GMO reports 85%, 90% and then 95% restart progress
  body: The 10:00 JST bulletin initially displayed 80% and now records 85%. Progress reached 90% at 14:00 JST and 95% at 22:00 JST.
- date: Dec 20, 2026
  title: GMO reports restart progress remains at 95%
  body: At 06:00 JST (December 19, 21:00 UTC), GMO and Onamae.com still reported 95%. Some restored sites still had display problems, and there was no estimate for full recovery.
- date: Dec 20, 2026
  title: GMO reports the web server restart is complete
  body: GMO says it rebuilt the server environments and restored the latest unaffected backups from before 06:00 Japan time on December 12. Some restored sites still have issues. This was the final periodic bulletin.
checklist:
- title: Confirm your own service status and follow individual instructions
  hint: Read the GMO incident update and your hosting provider’s service page. GMO will email your registered address when each server is ready, so customers with multiple servers may receive several notices. It will contact affected customers with individual instructions. Open support separately and watch for suspicious emails, texts and calls. GMO says it does not ask for passwords by email or phone.
- title: Check your site against known-good copies after restart
  hint: Verify pages, site configuration, databases and recent transactions against your own trusted records. Check the restored copy for missing edits and transactions, especially changes at or after 06:00 Japan time on December 12. Reapply missing changes selectively from known-good copies. If a site displays incorrectly or you cannot use webmail or the control panel, check your host’s status and report the issue through official support. Check outstanding submissions and messages, as mail sent during the disruption may have bounced or arrived late.
- title: Apply your hosting service’s post-restart credential changes
  hint: Onamae.com Rental Server and ConoHa WING customers should change the FTP password, recreate SSH accounts, change the database user password and change the WordPress admin password, as applicable. After changing the database password, update the site configuration (wp-config.php for WordPress) and check that the site connects. Enable two-step verification for the control panel.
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
- name: GMO Internet phased restart and progress updates
  url: https://internet.gmo/info/news/6
  primary: true
  says: Reports the start of phased restoration at 08:00 JST, 10% progress at 14:00 JST and 20% at 18:00 JST on December 17 and 30% at 10:00 JST and later 40% and 50% on December 18, plus 55%, 70%, 85%, 90% and 95% in the December 19 bulletins. GMO reports all servers restarted on December 20, gives the backup cutoff and describes residual site issues.
- name: Onamae.com Rental Server restart and security instructions
  url: https://www.onamae.com/news/article/11718
  primary: true
  says: Lists the backup cutoff, functions returning in phases and post-restart credential changes.
- name: ConoHa WING December 17 restart and security instructions
  url: https://www.conoha.jp/wing/news/?ap=2015055114&btn_id=top--notice_wing-news
  primary: true
  says: Confirms phased recovery and gives ConoHa-specific instructions for replacing credentials and checking restored websites.
---

GMO Internet detected possible unauthorized access on some Onamae.com Rental Server web servers on December 12. After confirming the intrusion the next day, it stopped the web servers for Onamae.com Rental Server (Basic, RS and AI Website Pack) and ConoHa WING. The service sites first described possible unauthorized access publicly on December 14 in Japan. Their December 13 maintenance notices announced the outage. The shutdown affected site display, web-server tools such as SSH and FTP, webmail, phpMyAdmin and control-panel operations. GMO says full mail sending and receiving resumed on December 14.

On December 15, GMO announced a plan for phased restoration on newly built hosts after security checks. The December 15 plan described using backups taken before detection at about 19:50 Japan time on December 12. The final bulletin says GMO used unaffected backups taken before 06:00 Japan time that day. Changes made after a customer’s restore point may have to be reapplied. The December 16 notice says the build and configuration checks delayed recovery. At 08:00 Japan time on December 17, GMO began restoring website display in stages. At 14:00 JST (05:00 UTC), GMO reported 10% restart progress. At 18:00 JST (09:00 UTC), GMO reported 20% and said it was still resolving website display problems affecting some customers after restart. At 10:00 JST (01:00 UTC) on December 18, GMO reported 30% progress and said it was still addressing the display issues. In their December 18 evening update, GMO and Onamae.com reported 40% and said the remaining website display issues were being addressed. A later December 18 bulletin from both providers reported 50%. Their December 19 bulletins reported 55% and then 70%. The December 19, 10:00 JST bulletin initially displayed 80% and now records 85%. GMO and Onamae.com reported 90% at 14:00 JST and 95% at 22:00 JST. At 06:00 JST on December 20 (21:00 UTC on December 19), progress remained at 95%, with display problems still affecting some restored sites. GMO did not specify the denominator for these percentages. GMO said it would email customers separately as each server returned. Its December 20 final periodic notice reported that all server restarts were complete at about 15:30 Japan time. GMO reinstalled server operating systems, rebuilt the environments with current software, restored the latest unaffected backups from before 06:00 Japan time on December 12 and strengthened monitoring. Some restored sites still have display or functionality issues, depending on configuration or customization. GMO is handling these through the services’ support desks. It directs customers to their service’s own status page for restoration details. Both Onamae.com and ConoHa WING list website display, SSH and FTP, webmail, phpMyAdmin and control-panel operations among the functions returning. Both providers’ restart notices ask customers to update the credentials for the features they use after their server resumes.

GMO confirms unauthorized access to some customers’ servers and says stored data may have been viewed. It has yet to establish the cause, access route, full scope or exfiltration. It reports no sign of mail server intrusion. Its December 14 and 15 notices reported no confirmed leak of customer personal information held by GMO itself and said GMO does not hold customers’ credit card information. Customer-hosted data is a separate investigation. The L4 rating reflects confirmed intrusion into customer hosting and the shutdown across both services. The October [Onamae.com Desktop Cloud incident](/incidents/onamae-desktop-cloud/) affected a different service.
