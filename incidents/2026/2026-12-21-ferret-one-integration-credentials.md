---
title: "Stolen ferret One integration credentials used to access connected customer services"
level: 4
date: 2026-12-21
tags: [ferret One, Basic, Salesforce, SaaS, credential theft]
summary: "Basic found that integration credentials for 106 ferret One customer sites were obtained. Some customers’ connected services were accessed. Basic confirmed that personal information was read from its own Salesforce environment."
splash: "ferret One customers who registered credentials for external services, and people whose data was held in Basic’s Salesforce environment."
wipe: "Revoke affected credentials at the connected service, audit access there, and follow Basic’s guidance before reconnecting Salesforce."
inTheWild: 'yes'
inTheWildNote: "Basic confirmed credential theft and unauthorized access to connected services."
timeline:
  - date: Nov 27–Dec 17, 2026
    title: "An intruder obtains credentials stored for external service integrations"
  - date: Dec 17, 2026
    title: "An intruder accesses some customer services and Salesforce suspends the integration app"
  - date: Dec 18, 2026
    title: "Basic blocks the access route and deploys a fix"
  - date: Dec 21, 2026
    title: "Basic discloses the incident and notifies Japan’s privacy regulator"
    body: "Basic reports that credentials for 106 customer sites were obtained and says the count may change."
checklist:
  - title: "Revoke affected credentials at the connected service"
    hint: "Identify credentials registered for ferret One and check Basic’s direct notice. Revoke or rotate affected secrets or grants at the service that issued them. Keep the Salesforce integration disconnected until official restoration and reauthorization instructions are available."
  - title: "Check activity in the connected environments"
    hint: "Preserve authorization and access logs. Review activity from November 27 onward, especially December 17, for unexpected sign-ins, data reads and changes. The period of access to Basic’s Salesforce environment remains under investigation."
  - title: "Verify personal-data notices"
    hint: "Verify notices with the dedicated contact basic_20261218@basicinc.jp, listed on the official incident page. Leave unexpected links and attachments unopened and verify requests for personal information independently."
sources:
  - name: "Basic’s first notice on the ferret One integration credential theft"
    url: https://ferret-one.com/notice/20261221
    says: "Confirms the credential theft, connected-service access, Salesforce data reads, preliminary site count and response."
    primary: true
---

Basic says an intruder exploited a flaw in ferret One and obtained credentials registered for connections to external services between November 27 and December 17. Basic did not describe the flaw in its notice. The preliminary scope is **106 customer sites whose integration credentials were obtained**. Basic confirmed access to some customers’ connected services on December 17 and is working with service providers to establish the scope. The site count does not measure how many external environments the intruder accessed.

Basic also used ferret One itself. The intruder used its stored integration credentials to access Basic’s Salesforce environment and read emails, activity and inquiry histories, leads and other information that included personal data about customers, prospects and employees. Basic had not found data changes or deletions and was still investigating the access period and number of people affected. The company had not confirmed disclosure of customer lead data held in ferret One itself.

Salesforce suspended Basic’s integration app on December 17 as a precaution. Basic says it blocked the abused route and deployed a fix on December 18. It is contacting affected customers about invalidating credentials at connected services and plans to notify people whose information was read from its Salesforce environment. The Salesforce integration was unavailable at disclosure. Basic also published a [separate report on an October incident](https://ferret-one.com/notice/20261104) involving ferret One accounts and stored data.
