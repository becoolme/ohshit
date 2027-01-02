---
title: ThingsBoard Cloud US breach steals stored secrets and their encryption keys
level: 4
date: 2027-01-01
tags: [ThingsBoard, IoT, cloud, credentials]
summary: ThingsBoard confirms theft of US Cloud customer secrets and their encryption keys, some device credentials and AI chats/logs. Other database data may have been read. US customers must replace issuer-side secrets, device credentials, account API keys and authentication settings. EU customer data and self-managed installations are excluded.
splash: ThingsBoard Cloud US accounts at thingsboard.cloud, including saved external secrets, devices and accounts without an individual notice.
wipe: Revoke and replace saved secrets at their issuers, replace device/API credentials, change passwords and reset existing 2FA; audit connected services.
inTheWild: yes
inTheWildNote: ThingsBoard confirms unauthorized access and theft of US Cloud customer data.
timeline:
  - date: Dec 31, 2026, about 17:00 UTC
    title: ThingsBoard discovers the intrusion
    body: The company begins containment after detecting the attack; this is the discovery time, not a confirmed start time.
  - date: Dec 31, 2026, 19:18 UTC
    title: Last observed attacker activity
    body: ThingsBoard says access was blocked that evening, but does not equate this last-observed timestamp with completed containment.
  - date: Jan 1, 2027
    title: Vendor publishes scope and customer remediation
    body: The report confirms US data theft, corrects earlier precautionary EU reset instructions and promises another update no later than January 10. Investigation and direct customer notification continue.
checklist:
  - title: Replace external credentials in the systems that issued them
    hint: US-region customers must inventory Secrets Storage, GitHub/other Git access, integrations, rule chains, AI models, email/SMS settings and secrets shared in AI assistant chats. At each issuer, such as GitHub, AWS or the mail provider, create replacements and revoke the old keys, tokens and passwords, then update ThingsBoard. Changing only the ThingsBoard copy or its internal encryption keys does not invalidate stolen credentials. Also replace secrets stored in connected Git repositories. Act even without an individual notice.
  - title: Replace device credentials, starting with critical devices
    hint: Identify devices using the US account and replace access tokens, usernames and passwords through your trusted device/platform management process. Prioritize critical devices and verify authorized connectivity after replacement; do not assume the vendor's internal password reset replaced your device credentials.
  - title: Secure the ThingsBoard account and reset existing 2FA
    hint: Change the account password and any reused copy elsewhere, replace account API keys and enable two-factor authentication. Reconfigure an existing authenticator app and backup codes because the old settings may be exposed. ThingsBoard stores account passwords as bcrypt hashes, not plaintext; the database-access finding does not establish that every hash was copied.
  - title: Audit users, logs and connected services
    hint: Review ThingsBoard users, audit logs and activity in connected services since December 31. Preserve suspicious activity for your security team and ask security@thingsboard.io about organization-specific scope or reporting. The vendor has no indication of customer-data changes but cannot fully exclude them. Do not send passwords, keys or device tokens by email; the vendor says it will never request them there.
  - title: Apply the region-specific guidance and track recovery
    hint: The corrected report says EU-only customers at eu.thingsboard.cloud need no credential/2FA changes for this incident; users with a US account must still remediate it. Reports remain disabled in both regions, while the US AI assistant is available again. Follow the official article for restoration and the next investigation update by January 10; neither is a completed recovery promise. Self-managed installations are unaffected by this Cloud setup, but the vendor separately recommends upgrading to the latest release for other security fixes.
sources:
  - name: ThingsBoard official incident report and remediation instructions
    url: https://thingsboard.io/blog/thingsboard-cloud-security-incident/
    primary: true
    says: January 1 report confirms US secrets/key theft and device/chat exposure, distinguishes other potentially read data, corrects EU instructions, excludes self-managed installations and details issuer/device/account remediation, regional feature status and the January 10 update commitment. Full original read by direct public retrieval; web opening was unavailable.
---

ThingsBoard confirms that an attacker accessed its Cloud service on December 31 and took US-region customer data. **Saved secrets and their protecting encryption keys were both taken**, so customers must treat those secrets as exposed. Some device credentials and AI assistant chats/service logs were also taken. Actual credential/data theft from a mainstream connected-device platform warrants L4; no affected-customer or device total is published.

The attacker could also access the US database, containing names, emails, account password hashes, two-factor settings, API keys and device data. The company has not established everything read. This broader access is distinct from the categories confirmed stolen; it does not prove plaintext account-password theft or identical exposure for every customer.

ThingsBoard says the attacker reached an EU internal monitoring system but not the EU customer database or secrets; no EU customer data was taken. Its earlier email requesting EU credential resets was precautionary and is superseded by this correction. This is not a claim that every EU internal system was untouched. Self-managed ThingsBoard is outside this incident's Cloud-specific setup.

The vendor reports blocking known access, disabling attacker accounts, applying Cloud security fixes in both regions and replacing internal passwords/keys. Those actions do not revoke external or device credentials already copied. The technical entry mechanism is withheld; highly automated activity leads the company to suspect AI use, not independently prove it. No incident-specific CVE, fixed-version threshold, attacker indicators, final scope or compensation is published. Individual notices and investigation continue.
