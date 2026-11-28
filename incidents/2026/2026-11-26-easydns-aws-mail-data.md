---
title: easyDNS AWS intrusion exposes customer AWS keys and unsalted easyMail password hashes
date: 2026-11-26
level: 4
tags: [easyDNS, AWS, Credential exposure, Data breach]
summary: easyDNS reports an AWS-account intrusion and misuse of some customer AWS keys stored for easyRoute53. A broader disclosure includes contact details, partial recurring-billing data and unsalted SHA-256 easyMail password hashes. Rotate stored AWS keys and change easyMail passwords; a control-panel reset is also required at next login.
splash: Customers storing AWS keys for easyRoute53, easyMail users, and customers whose contact or partial billing records were exposed
wipe: Deactivate and replace exposed AWS keys, investigate their use, change easyMail passwords and complete the next-login control-panel reset.
inTheWild: yes
inTheWildNote: easyDNS confirms AWS intrusion and reports misuse of some stored customer AWS keys.
timeline:
  - date: Nov 26, 2026
    title: easyDNS publicly warns customers to rotate stored AWS keys
    body: The vendor reports AWS-key compromises, emails users storing their own keys for Route53 integration and disables the integration. Its later disclosure says it detected unauthorized login to its AWS account that morning and contained the attack that day; the technical entry point is not made public.
  - date: Nov 27, 2026
    title: Broader customer-data exposure and password actions disclosed
    body: easyDNS identifies contact, limited recurring-billing and easyMail hash exposure. It requires control-panel resets at next login despite reporting those passwords unexposed, tells easyMail users to change mailbox passwords and promises a fuller postmortem. The integration remains offline in this notice; weekend restoration is an estimate.
checklist:
  - title: Disable and replace customer AWS keys stored with easyDNS
    hint: easyDNS’s November 26 alert applies to your own AWS keys saved for easyRoute53, not its REST API keys. For an IAM user, use AWS IAM > Users > the relevant user > Security credentials > Access keys, and deactivate the exposed key using Actions > Deactivate. Create a replacement, securely update legitimate clients and verify them before deleting the old key. Misuse is reported, so do not leave the exposed key active for a routine rotation grace period. For a root-user key, involve AWS Support and follow the root-credential actions in the AWS response guide instead. Do not resubmit a replacement to the disabled integration before easyDNS confirms it can be used safely.
  - title: Investigate use of the exposed key and remove unauthorized access
    hint: Preserve AWS CloudTrail events and review Event history for the affected access-key ID, unexpected IAM users, keys, roles, policies, temporary credentials and resource or DNS changes. Check all Regions, resource usage and billing. Follow the AWS account-compromise guide to remove unauthorized access/resources after preserving needed evidence, recover affected resources and verify account contacts and MFA. Contact AWS Support about abuse; an unusual event alone is not proof of compromise.
  - title: Contain temporary sessions as well as long-term keys
    hint: If the exposed key was used to obtain STS credentials, key rotation alone is insufficient. Apply explicit deny controls using AWS’s credential-type-specific guide, including resource-policy grants; merely removing an allow policy may leave access. For a normal IAM role, use IAM > Roles > role name > Revoke sessions > Revoke active sessions, acknowledge the warning and confirm. This denies older sessions and disrupts legitimate users too; block unauthorized new assumptions. IAM Identity Center permission-set sessions must instead be revoked in Identity Center; service-linked role sessions cannot use this IAM revocation procedure. IAM policy changes do not revoke root-derived temporary credentials; involve AWS Support for that case.
  - title: Change the easyMail mailbox password
    hint: easyMail users can open their normal webmail directly and choose SETTINGS > PASSWORD, enter the password information and SAVE. An administrator can instead use the domain’s EMAIL > EASYMAIL > USERS > mailbox > CHANGE ACCOUNT PASSWORD, enter and confirm the replacement, then SAVE PASSWORD. Update mail clients that use the old password, and replace that password wherever else you reused it. The vendor warns that unsalted SHA-256 hashes make weaker passwords crackable; this mailbox action is separate from the control-panel reset.
  - title: Complete the control-panel reset through the real login page
    hint: Open cp.easydns.com yourself and follow the required password reset at next login. easyDNS says control-panel passwords/hashes were not exposed but is forcing this precautionary reset anyway. It separately says REST API keys/Argon2id hashes, dynamic-DNS tokens/salted hashes, security questions and recovery codes were not exposed; do not confuse these with the customer AWS keys or easyMail mailbox hashes.
  - title: Verify messages and track the incident-specific update
    hint: Contact data and partial recurring-billing details can support convincing phishing. Verify suspicious messages through support@easydns.com or the official site, without sending secrets. The November 27 notice says core DNS, domains, mail, certificates, forwarding and web hosting remain operational, while easyRoute53 is offline. Check later incident updates for actual restoration and the promised postmortem; a generic operational-status badge is not evidence of completed forensics or integration recovery.
sources:
  - name: easyDNS November 26 urgent AWS-key alert
    url: https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/
    primary: true
    says: First public warning about customers’ stored AWS keys, immediate rotation instructions, direct notification and disabled Route53 integration.
  - name: easyDNS November 27 data-breach disclosure
    url: https://easydns.com/blog/2026/11/27/easydns-data-breach/
    primary: true
    says: Reports AWS intrusion, wider data categories, unsalted easyMail SHA-256 hashes, password actions, excluded credentials, continuing investigation and separate core-service/integration status.
  - name: easyDNS mailbox-password instructions
    url: https://kb.easydns.com/knowledge/how-to-change-your-easymail-password/
    primary: true
    says: Gives separate self-service webmail and administrator steps for changing an easyMail password.
  - name: AWS IAM access-key update instructions
    url: https://docs.aws.amazon.com/IAM/latest/UserGuide/id-credentials-access-keys-update.html
    primary: true
    says: Documents key creation, client migration, deactivation, verification and deletion. Its routine overlap procedure is not a reason to keep a compromised key active.
  - name: AWS official account-compromise response guide
    url: https://repost.aws/knowledge-center/potential-account-compromise/1000
    primary: true
    says: Covers credential audit, CloudTrail, unauthorized IAM/resource cleanup, evidence preservation, recovery, account details and MFA; this is general response guidance, not attribution of this incident to AWS.
  - name: AWS IAM role-session revocation
    url: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html
    primary: true
    says: Gives the role-session revocation workflow, its impact on all affected role users and the need to prevent unauthorized new sessions.
  - name: AWS temporary-credential permission controls
    url: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html
    primary: true
    says: Explains permissions-based containment of temporary credentials, resource-policy grants and the root-user limitation.
---

The first public warning was easyDNS’s **November 26 AWS-key alert**, not the broader November 27 breach announcement. easyDNS says it detected unauthorized login to its own AWS account and received reports that some customers’ AWS keys stored for easyRoute53 were being used without authorization. It alerted those integration users and disabled the integration. L4 reflects the confirmed intrusion and reported downstream credential misuse; no affected-customer or financial-loss total is supplied.

The November 27 disclosure expands the potential data scope, varying by customer: names, email addresses, stored addresses, telephone and fax numbers. Customers with Stripe recurring billing may also have card last-four digits, expiry month/year, postal code, and billing name, address or telephone exposed. easyDNS says it never stored full card numbers and none were obtained; this does not mean every billing field was unaffected.

For easyMail, exposed data includes email addresses and mailbox-password hashes. The hashes were **SHA-256 without salts**, rather than plaintext, and the vendor warns that weaker passwords can be cracked. It tells easyMail users to change their mailbox passwords. This is distinct from the precautionary control-panel reset: easyDNS says control-panel passwords and hashes, REST API keys and their Argon2id hashes, dynamic-DNS tokens and their salted SHA-256 hashes, security-question answers and recovery codes were not exposed.

The vendor reports containment but continues investigating and promises a fuller postmortem. It has not publicly described the technical entry point or a patched version, and explicitly says this incident is unrelated to the recent PHP2Shell vulnerabilities. Its operational assurances about core services do not establish which actions were taken with customer AWS credentials. The AWS investigation and session-containment steps above are general official response guidance; AWS itself is not identified as the breached vendor. No mailbox-content theft, domain hijack or completed easyRoute53 restoration is established by the notices.
