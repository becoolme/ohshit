---
title: PAN-OS SAML validation flaw enters KEV; active authentication profiles expose firewalls and Panorama
level: 4
date: 2026-12-09
tags: [PAN-OS, SAML, GlobalProtect, authentication]
summary: CVE-2026-0342 can cause reboots/maintenance mode or requests to internal services through an active SAML authentication profile. CISA lists exploitation; Palo Alto reports attempts. Install the matching hotfix or replace SAML across every active use. Signature mitigation has a Captive Portal gap; some backports remain scheduled.
splash: PAN-OS firewalls/Panorama and affected Prisma Access versions using active SAML profiles; Cloud NGFW is excluded.
wipe: Install an available matching hotfix or replace all active SAML references; verify signature coverage and preserve suspicious activity.
inTheWild: 'yes'
inTheWildNote: CISA added the flaw on December 10; the vendor reports exploit attempts.
cves:
  - id: CVE-2026-0342
    score: 8.3
    name: SAML signature-validation weakness
    description: Unauthenticated crafted SAML responses can cause denial of service or unauthorized firewall requests to internal services. Vendor CVSS 4.0 is 8.3.
fixed:
  - {product: PAN-OS 12.2, version: 12.2.4-h5, status: Available fixed target; use vendor upgrade path}
  - {product: PAN-OS 12.1, version: 12.1.11-h1, status: Available fixed target; earlier maintenance hotfixes also listed below}
  - {product: PAN-OS 11.2, version: 11.2.16-h4, status: Available fixed target; some earlier backports remain scheduled}
  - {product: PAN-OS 11.1, version: 11.1.16-h8, status: Available fixed target; some earlier backports remain scheduled}
  - {product: PAN-OS 10.2, version: 10.2.18-h16, status: Available fixed target; some earlier backports remain scheduled}
  - {product: Prisma Access 12.1, version: 12.1.10-h7, status: Contact support/account team for an on-demand upgrade if required}
  - {product: Prisma Access 11.2, version: 11.2.7-h26, status: Contact support/account team for an on-demand upgrade if required}
  - {product: Prisma Access 10.2, version: 10.2.10-h46, status: Contact support/account team for an on-demand upgrade if required}
timeline:
  - date: Dec 9, 2026
    title: Vendor publishes SAML vulnerability and service-specific mitigations
    body: The advisory covers PA-Series/VM-Series firewalls, virtual/M-Series Panorama and listed Prisma Access releases; an active SAML authentication profile is required. Cloud NGFW is unaffected.
  - date: Dec 10, 2026
    title: KEV addition and decryption clarification
    body: CISA adds the flaw with a December 24 federal deadline. The vendor clarifies which signature scenarios require SSL decryption and removes the ETA for released 11.1.6-h43.
  - date: Dec 11, 2026
    title: More maintenance hotfixes become available
    body: Advisory history removes ETAs for additional 12.1/11.1 fixes and for 12.1.4/11.2.10. Seven other maintenance hotfixes still show December 16 estimates.
  - date: Dec 16, 2026 (scheduled)
    title: Seven maintenance backports are estimated, not confirmed available
    body: The December 11 table still marks 11.2.4-h26, 11.2.13-h7, 11.1.4-h41, 11.1.7-h15, 10.2.7-h42, 10.2.13-h30 and 10.2.16-h15 with this ETA. Use available alternatives or mitigations meanwhile.
checklist:
  - title: Inventory active SAML assignments, not only GlobalProtect
    hint: Inspect Device > Authentication Profile for Type SAML and trace every active reference in GlobalProtect portals (including Clientless VPN), gateways, firewall management authentication, Captive Portal, Policies > Authentication and Panorama management. A configured but unused profile is not the stated exposure condition. Restrict management/Captive Portal access to trusted internal IPs as an additional reduction, not a fix for every exposed service.
  - title: Select an available fixed target for your exact maintenance line
    hint: Use the vendor Product Status and Solution tables and supported upgrade path. The fixed targets above are available options, not a universal numeric threshold. The body lists every maintenance hotfix and marks pending backports. Older unsupported releases should move to a supported fixed release. For Prisma Access, default vulnerability profiles provide mitigation; customers still requiring an upgrade should schedule it with support/account teams rather than assume the hosted version is already changed.
  - title: If patching is delayed, replace SAML on every active service
    hint: Create/test a non-SAML alternative under Device > Authentication Profile. Replace SAML in Network > GlobalProtect > Portals/Gateways > Authentication > Client Authentication, Device > Setup > Management > Authentication Settings, Panorama > Setup > Management, Device > User Identification > Captive Portal Settings and all Policies > Authentication rules. Preserve a working administrative access route and commit/verify the intended configuration; changing one profile reference does not remove the others.
  - title: Apply the current signatures to traffic destined for the affected service
    hint: With Threat Prevention, enable IDs 510056, 510059 and 510060 from Applications and Threats 9183-10399 or later. Set the relevant signature action to block (the configuration guide recommends reset-server). Attach the vulnerability protection profile to the security rule covering the actual GlobalProtect portal/gateway interface zone, commit and verify threat logs; an internal VPN-traffic rule alone is insufficient. Use these current IDs, not the old CVE-2024-3400 example IDs in the linked configuration guide. SSL decryption is required for inspecting SAML to management interfaces, including dataplane management profiles, but not GlobalProtect portal/gateway/Clientless VPN. These signatures do not protect Captive Portal; upgrade or replace its SAML configuration.
  - title: Verify optional Shield coverage and investigate suspicious activity
    hint: The advisory recommends PAN-OS Shield on 12.2.4+; follow its enablement guide, including commit and required reboot, and verify GlobalProtect control traffic is actually covered. Shield is disabled by default and does not protect traffic merely because the switch is enabled without GlobalProtect traffic. ATP Plus Frontier Virtual Patching customers received advance coverage December 5 and should install ATP signatures when available. Preserve relevant authentication, threat and reboot/maintenance records for vendor support; signature matches or their absence alone cannot establish or rule out compromise. The advisory publishes no definitive victim total or technical IoC set.
sources:
  - name: Palo Alto Networks original CVE-2026-0342 advisory
    url: https://security.paloaltonetworks.com/CVE-2026-0342
    primary: true
    says: Published December 9, updated December 11; scope, active-SAML prerequisites, attempt reports, full hotfix/ETA matrix, signature IDs and decryption/Captive Portal exceptions. No remote-code-execution or victim-total claim.
  - name: CISA KEV catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: Adds CVE-2026-0342 on December 10 with December 24 federal remediation deadline; ransomware use unknown. KEV evidence supports exploitation status without proving every attempt succeeded.
  - name: Vendor authentication-profile configuration guide
    url: https://docs.paloaltonetworks.com/ngfw/administration/authentication/configure-an-authentication-profile-and-sequence
    primary: true
    says: Describes authentication profiles and alternative authentication services; supporting configuration guidance, not a separate vulnerability report.
  - name: Vendor GlobalProtect vulnerability-protection configuration guide
    url: https://live.paloaltonetworks.com/t5/globalprotect-articles/applying-vulnerability-protection-to-globalprotect-interfaces/ta-p/340184
    primary: true
    says: Explains interface-zone selection, content update, profile attachment and commit. Its old CVE-2024-3400 example is not this incident's signature or product-scope evidence.
  - name: Vendor PAN-OS Shield guide
    url: https://docs.paloaltonetworks.com/ngfw/administration/security-settings/panos-shield
    primary: true
    says: General feature requirements, default-disabled state, GlobalProtect control-traffic scope and commit/reboot requirement; the incident advisory supplies the specific 12.2.4+ recommendation.
---

**CVE-2026-0342 affects active SAML authentication**, including GlobalProtect, management, Captive Portal and authentication-policy uses. Crafted responses can interrupt service, including repeated reboots into maintenance mode, or cause requests to internal services. CISA added it to KEV on December 10; the vendor reports exploit attempts against unpatched, unmitigated devices. L4 reflects that exploitation evidence, without asserting code execution, data theft or a victim count.

Use the vendor's exact maintenance-line mapping. Available hotfixes and pending estimates differ:

| PAN-OS train | Fixed maintenance hotfixes; * still estimated for December 16 |
| --- | --- |
| 12.2 | 12.2.4-h5 |
| 12.1 | 12.1.4-h16, 12.1.7-h16, 12.1.10-h7, 12.1.11-h1 |
| 11.2 | 11.2.4-h26*, 11.2.7-h26, 11.2.10-h20, 11.2.13-h7*, 11.2.16-h4 |
| 11.1 | 11.1.4-h41*, 11.1.6-h43, 11.1.7-h15*, 11.1.10-h39, 11.1.13-h19, 11.1.16-h8 |
| 10.2 | 10.2.7-h42*, 10.2.10-h46, 10.2.13-h30*, 10.2.16-h15*, 10.2.18-h16 |

**Cloud NGFW is unaffected.** Prisma Access has its own version and default-profile mitigation guidance. Management-only restrictions do not protect other active SAML services. Apply mitigations to traffic destined for the service, verify the relevant rule/profile and treat pending backports as unavailable until released.
