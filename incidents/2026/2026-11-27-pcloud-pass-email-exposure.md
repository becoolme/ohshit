---
title: pCloud Pass notice copy adds encrypted-vault exposure and recovery guidance
date: 2026-11-27
updated: 2026-12-13
level: 4
tags: [pCloud, Password manager, Data breach]
summary: pCloud says it contained Pass access within hours on Nov27, fixed the flaw, signed out sessions and emailed all Pass users after investigation; Drive/Encryption were unaffected. A customer-published notice adds encrypted-copy access, password precautions and 2FA re-enrollment. Plaintext theft and copy counts remain unconfirmed.
splash: pCloud Pass users; a published notice copy describes email and encrypted-vault exposure. Counts and entry prerequisites remain unknown.
wipe: Check devices, verify Pass notices via official support, reject phishing, replace reused Master Passwords/critical passwords and set up/reset Pass 2FA.
inTheWild: yes
inTheWildNote: pCloud’s own statement confirms an attack, email exposure and login attempts.
timeline:
  - date: Nov 27, 2026
    title: pCloud confirms the Pass incident
    body: The pCloud Team says the attack was contained, some Pass email addresses were exposed and login attempts generated automatic notifications. It says vault contents and Cloud Storage were not compromised; no affected count or technical entry point is supplied.
  - date: By Dec 2, 2026
    title: Public follow-up notice copy adds encrypted-data scope and recovery steps
    body: BleepingComputer reports the customer-published copy by this date; the email send date is not established. It describes encrypted-copy access, not confirmed plaintext theft, and adds password precautions and fresh Pass 2FA enrollment.
  - date: After Nov 27, 2026 (exact dates not stated)
    title: Vendor confirms session sign-outs and customer notification
    body: pCloudApp says the vulnerability was fixed, all sessions were signed out and all Pass users were emailed after internal investigation. The replies do not date each response action.
checklist:
  - title: Check unfamiliar-device alerts through the service directly
    hint: Open the pCloud site yourself. In Settings > Security > Logged devices, remove sessions you do not recognize. Preserve the alert, device name, IP and time, then contact support@pcloud.com about unexplained access; do not send master passwords or recovery words. A notification alone does not establish vault access.
  - title: Secure unexpected account access
    hint: pCloud’s general login guidance recommends changing the pCloud account password after an unfamiliar login. Open my.pcloud.com > account avatar > Settings > Security, re-enter the current password and follow the prompts to choose a strong, unique password. This general account step is separate from the later Pass notice copy; it recommends replacing a reused Pass Master Password and, as a precaution, important stored-account passwords such as email and banking. Use a trusted device and update legitimate consumers; this is not a claim every stored credential was stolen.
  - title: Enable two-factor authentication and retain recovery access
    hint: For general pCloud-account setup, in my.pcloud.com > Settings > Security turn on Two-factor authentication, confirm your account password, then enter a phone number for SMS or scan the authenticator QR code. Enter the resulting security code and save recovery codes securely. If you only use a social login and have no account password, first set one through the official login form’s Forgot password process. The later notice copy separately recommends resetting existing Pass 2FA; verify the instruction with known official support, preserve recovery access, then turn Pass 2FA off and on with a fresh authenticator setup and save new backup codes. Test the new setup before removing your remaining recovery access. These steps do not establish a 2FA bypass.
  - title: Reject follow-up phishing
    hint: pCloud says it will never request your Master Password or recovery words by email, phone or chat. Do not supply them in response to an alert or an unsolicited support message; open the official service independently to investigate.
sources:
  - name: pCloud Team original incident statement
    url: https://www.reddit.com/r/pcloud/comments/1y6fu1g/comment/19t9lvjcu2sap/
    primary: true
    says: The pCloudApp account confirms the contained Pass attack, email exposure and login attempts; claims vault contents and Cloud Storage were unaffected; warns against phishing. It does not say whether encrypted vault copies were taken.
  - name: pCloud login and account access guidance
    url: https://help.pcloud.com/article/login-account-access-issues
    primary: true
    says: General guidance supplies account password-change steps, a response to unfamiliar login alerts and support escalation. These are not incident-specific mass-reset instructions.
  - name: pCloud two-factor authentication guidance
    url: https://help.pcloud.com/article/two-factor-authentication
    primary: true
    says: Explains 2FA setup, recovery codes and removal of suspicious logged devices; it does not establish how this attack worked.
  - name: pCloudApp direct response on containment and notification
    url: https://www.reddit.com/r/pcloud/comments/1yc91u1/comment/19tlqebr4puv4/
    primary: true
    says: Confirms server-level Pass access, November 27 containment, subsequent email to all Pass users and exclusions for Drive and Encryption; exact response-action dates are not stated.
  - name: pCloudApp direct response on fix and session sign-out
    url: https://www.reddit.com/r/pcloud/comments/1yc91u1/comment/19tlqil677iiq/
    primary: true
    says: Says the incident was stopped within hours November 27, the vulnerability was fixed and all sessions were signed out as a precaution.
  - name: Customer-published copy of the pCloud Pass follow-up email
    url: https://www.reddit.com/r/pcloud/comments/1y9f2ov/hackers_could_see_your_entire_pcloud_pass_data/
    primary: false
    says: Full publicly reproduced notice, read directly; attributes encrypted-copy access and additional password/2FA precautions to pCloud. Email headers and original sending time are not independently authenticated here; not evidence of decrypted theft or a copy count.
  - name: BleepingComputer December 2 report linking the notice copy
    url: https://www.bleepingcomputer.com/news/security/pcloud-confirms-hackers-accessed-encrypted-password-vaults/
    primary: false
    says: Establishes that this notice copy was public by December2; quotes the same document, not independent forensic confirmation or a separate evidentiary origin.
  - name: Help Net Security December 3 report linking the same notice
    url: https://www.helpnetsecurity.com/2026/12/03/pcloud-pass-breach-encrypted-vault-data/
    primary: false
    says: Links the full customer-published notice and describes critical-account password precautions and authenticator re-enrollment; same underlying document, not independent corroboration.
---

On November 27, the pCloud Team confirmed that a cyberattack against pCloud Pass exposed an unspecified, reportedly small number of users’ email addresses and was accompanied by login attempts. It says the attack was contained. This is a confirmed attack on a password-manager service, supporting L4; there is no published victim total or confirmed financial-loss figure.

pCloud says stored passwords, notes and other Pass information remain protected by client-side encryption and the Master Password, and that its Cloud Storage service was unaffected. These are vendor statements, not an independent forensic clearance. The early directly posted statements did not settle encrypted-file access or copying; the later notice copy below describes encrypted-data access. Neither establishes plaintext theft or how many files were retained.

Users in the original discussion dispute the login-attempt explanation and report unfamiliar-device notifications despite having 2FA. Those reports do not establish a 2FA bypass, decrypted vault access or a compromise of Cloud Storage. The entry point, attack prerequisites and any affected software version remain undisclosed. pCloud’s discussion of faster AI-assisted vulnerability discovery does not identify AI as the cause of this incident.

The initial statement supplies no incident-specific patched version or blanket reset of every stored credential; the later notice copy adds narrower password and 2FA precautions. Review unfamiliar activity using the general account guidance above and seek clarification from pCloud; keep the account password distinct from the Pass Master Password when following those instructions.

The pCloudApp account subsequently confirmed unauthorized server-level access to Pass, detection and containment within hours on November 27, a vulnerability fix and precautionary sign-out of all sessions. It says all Pass users were subsequently emailed after internal investigation and reiterates that pCloud Drive and pCloud Encryption were unaffected. The replies do not date each fix, sign-out or notification action. These vendor replies are not a completed forensic report and do not quantify encrypted copies.

**Follow-up notice copy, public by December2:** The linked customer post reproduces an email attributed to pCloud saying attackers could access an encrypted Pass copy. Its plaintext-safety assurance is the sender’s claim, not independent decryption analysis. We have not authenticated email headers or the sending date; the linked news reports quote this same document. Access does not establish confirmed download volume, decrypted passwords, a 2FA bypass or financial loss. Follow the notice-specific precautions above after verification through official support.
