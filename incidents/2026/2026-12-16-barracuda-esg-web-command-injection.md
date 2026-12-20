---
title: Barracuda patches exploited command injection in Email Security Gateway
summary: Barracuda confirms exploitation of CVE-2026-151754 on a limited number of Email Security Gateway appliances. The web interface must be reachable. CISA added it to KEV and flagged forensic triage. Barracuda published six network indicators.
splash: Barracuda Email Security Gateway appliances with an accessible web interface.
wipe: Verify BNSF-40690. Upgrade firmware 9.1.x or earlier to 9.4.0.033 and apply the patch. Investigate potential compromise.
inTheWildNote: Barracuda observed exploitation on a limited number of appliances. CISA lists the CVE.
level: 4
date: '2026-12-16'
updated: '2026-12-20'
tags:
- Barracuda
- email security
- gateway
inTheWild: 'yes'
cves:
- name: Barracuda patches exploited command injection in Email Security Gateway
  description: Barracuda Email Security Gateway appliances with an accessible web interface.
  id: CVE-2026-151754
  score: 9.2
timeline:
- date: '2026-12-16'
  title: Barracuda releases patch and reports exploitation
  body: BNSF-40690 is available for supported firmware lines listed in the advisory.
- date: '2026-12-17'
  title: CISA adds the vulnerability to KEV
  body: The catalog flags forensic triage and lists a December 20 federal deadline.
- date: Dec 18, 2026, 22:00 UTC
  title: Barracuda publishes six network indicators
  body: The vendor identifies four attacker nodes and two relays, one associated with admin UI access and the other with reconnaissance.
checklist:
- title: Limit access and confirm the patch
  hint: Restrict the appliance web interface to trusted networks. Confirm BNSF-40690 on firmware 9.2.x through 9.4.x. Upgrade older firmware to 9.4.0.033 first and verify the patch. Manually apply the patch if automatic patching did not install it. Multiple firmware steps may be necessary.
- title: Triage suspected appliances
  hint: Follow your incident-response process to isolate suspicious appliances and preserve available logs and records. Check for unexpected files, scheduled tasks and unexplained gaps in logs. Search available appliance access, firewall and proxy logs for 58.241.7[.]174, 123.203.135[.]164, 103.40.172[.]18, 180.158.190[.]248, 45.76.52[.]198 and 149.54.250[.]15. A match alone does not prove compromise. Preserve matching records and correlate them with device activity. Contact Barracuda Support immediately if you find suspicious activity. Covered US federal agencies should also follow the forensic triage requirements linked from the KEV entry. Patching does not remove existing attacker changes.
sources:
- name: Barracuda Trust Center CVE-2026-151754 advisory
  says: Confirms affected firmware, hotfix, exploitation, triage guidance and the six indicators added December 18.
  url: https://trust.barracuda.com/security/cve-2026-151754
  primary: true
- name: CISA Known Exploited Vulnerabilities Catalog
  says: Lists CVE-2026-151754, the federal deadline and forensic triage flag.
  url: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  primary: true
---

Barracuda says an unauthenticated attacker with network access to the appliance web interface can execute commands. The vendor reports exploitation on a limited number of devices, including root access, persistent changes and deletion of log entries. Its public notice gives no count of affected customers. Barracuda identifies Email Security Gateway appliances and reports no other products affected by this issue.

Barracuda released hotfix BNSF-40690 for ESG 9.2.x, 9.3.x and 9.4.x. For 9.1.x and earlier, upgrade to 9.4.0.033 and confirm the hotfix is applied. Check appliance patch status even when auto-patching is configured and restrict the web interface to trusted networks. Follow the vendor’s [support channel](https://www.barracuda.com/support/contact) for suspicious devices and preserve evidence. CISA’s December 20 deadline applies to covered US federal agencies and its entry flags forensic triage.

Barracuda says it is contacting customers whose appliances show signs of compromise. The December 18 indicator update supports checking both exposed devices and surrounding network logs. A successful hotfix does not resolve an earlier compromise.

This issue requires a separate patch from the [November Barracuda appliance advisory](/incidents/barracuda-appliance-admin-chain/).
