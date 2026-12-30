---
title: VMware fixes 13 flaws in ESX, vCenter and desktop virtualization, including three guest escapes
level: 4
date: 2026-12-17
updated: 2026-12-30
tags: [VMware, virtualization, ESX, vCenter]
summary: CISA confirms exploitation of vCenter command injection CVE-2026-149566, which requires administrative privileges and network access. Apply the separate vCenter fixes and investigate prior exposure. The 13-flaw batch also includes three guest escapes with virtual-device prerequisites; their exploitation is not established here.
splash: "vCenter admins with network access; guest admins with 3D, shared-folder or VMXNET3 exposure as specified for each product."
wipe: "Match ESX and vCenter separately to VMSA-2026-0012.1, and patch Workstation, Fusion and Remote Console."
inTheWild: yes
inTheWildNote: CISA confirms CVE-2026-149566 exploitation; no blanket claim for the other 12.
cves:
  - id: CVE-2026-149556
    score: 9.3
    name: "SVGA guest-to-host escape"
    description: "With 3D acceleration enabled, guest administrators can execute host code on ESX, Workstation or Fusion."
  - id: CVE-2026-149557
    score: 9.3
    name: "9PFS shared-folder guest-to-host escape"
    description: "Workstation or Fusion guest administrators can execute code on the host when shared folders are enabled. The feature is off by default."
  - id: CVE-2026-149558
    score: 9.3
    name: "VMXNET3 guest-to-host escape"
    description: "Workstation or Fusion guest administrators can execute code on the host when the VM uses a VMXNET3 virtual adapter."
  - id: CVE-2026-149559
    score: 8.1
    name: "Windows Workstation shared-folder boundary bypass"
    description: "With a writable shared folder, a local guest user can access or modify host files outside it."
  - id: CVE-2026-149560
    score: 7.8
    name: "Windows Workstation local privilege escalation"
    description: "A non-admin Windows host user can gain SYSTEM privileges through VMware Authorization Service."
  - id: CVE-2026-149561
    score: 7.8
    name: "Windows Workstation service privilege escalation"
    description: "A separate VMware Authorization Service flaw can give a non-admin Windows host user SYSTEM privileges."
  - id: CVE-2026-149562
    score: 7.3
    name: "Workstation VM configuration path traversal"
    description: "Opening and starting an untrusted virtual machine can allow writes outside its directory under the host user’s privileges."
  - id: CVE-2026-149563
    score: 6.0
    name: "9PFS denial of service"
    description: "An administrator inside an affected guest can crash the VM process. The advisory description names Workstation, and its response matrix also lists Fusion."
  - id: CVE-2026-149564
    score: 4.4
    name: "Workstation driver denial of service"
    description: "A user with a handle to the hcmon driver can cause denial of service on the host."
  - id: CVE-2026-149565
    score: 8.8
    name: "vCenter backup workflow command injection"
    description: "Write access to vCenter’s file-based backup repository can lead to code execution on vCenter."
  - id: CVE-2026-149566
    score: 7.2
    name: "vCenter authenticated command injection"
    description: "An administrator with network access can execute commands on vCenter."
  - id: CVE-2026-149567
    score: 7.2
    name: "vCenter server-side request forgery"
    description: "Network access to vCenter can expose certain internal services without signing in."
  - id: CVE-2026-149568
    score: 8.8
    name: "VMware desktop and console link handling"
    description: "Opening an untrusted link can allow code execution on the system running Workstation, Fusion or Remote Console."
fixed:
  - product: "ESX 9.1.x in VCF or VVF"
    version: "ESXi-9.1.2.0-25946735"
  - product: "ESX 9.0.x in VCF or VVF"
    version: "ESXi-9.0.2.0200-25953133"
  - product: "ESX 8.0"
    version: "ESXi80U3m-25926933"
  - product: "Workstation 26H1 / 26H1u1"
    version: "26H2"
  - product: "Fusion 26H1 / 26H1u1"
    version: "26H2"
  - product: "Remote Console 13.x"
    version: "13.1.2"
  - product: "ESX in VCF 5.x"
    version: "5.2.5"
  - product: "ESX in Telco Cloud Platform 5.0.x / 5.1.x"
    version: "KB467817"
  - product: "vCenter 9.1.x in VCF or VVF"
    version: "9.1.2.0100"
  - product: "vCenter 9.0.x in VCF or VVF"
    version: "9.0.2.0400"
  - product: "vCenter 8.0"
    version: "8.0 U3n"
  - product: "vCenter in VCF 5.x"
    version: "8.0 U3n via KB344935"
  - product: "vCenter in Telco Cloud Platform 3.0 / 4.x / 5.0.x / 5.1.x / 5.2"
    version: "KB467817"
  - product: "vCenter in Telco Cloud Infrastructure 3.0"
    version: "KB467817"
timeline:
  - date: Dec 17, 2026
    title: Broadcom publishes VMSA-2026-0012
    body: The advisory lists fixes for ESX, vCenter and desktop products. The vCenter 9.0.x fix is initially pending.
  - date: Dec 18, 2026
    title: Revision 0012.1 adds the vCenter 9.0.x fix
    body: Broadcom lists vCenter 9.0.2.0400 for the 9.0.x line.
  - date: Dec 30, 2026
    title: CISA confirms exploitation of the vCenter admin command-injection flaw
    body: CVE-2026-149566 enters KEV with a January 2 FCEB deadline and forensic-triage requirement; the entry does not confirm exploitation of every CVE in this batch.
checklist:
  - title: Prioritize affected vCenter and investigate before declaring it clean
    hint: Confirm administrative access and management-network exposure for CVE-2026-149566. Apply vCenter 9.1.2.0100, 9.0.2.0400 or 8.0 U3n as applicable, using the existing VCF/Telco paths below. Preserve management/authentication evidence and investigate unexpected administrative activity; patching alone does not establish cleanup. CISA requires forensic triage and gives FCEB agencies January 2, 2027; other organizations should prioritize the confirmed exploitation.
  - title: Inventory builds and virtual devices
    hint: Record ESX and vCenter builds separately. Check which VMs use 3D acceleration, shared folders or VMXNET3 and which operators or tenants have guest administrator access.
  - title: Apply the current vendor response matrix
    hint: Compare exact builds with the December advisory and check interoperability before maintenance. Use KB344935 for VCF 5.x asynchronous updates and KB467817 for the listed Telco products. Update the vSAN Witness Appliance alongside cluster hosts as Broadcom advises. Check build numbers and service health after patching.
  - title: Prioritize guest isolation and protect management access
    hint: If a patch must wait, review the vendor FAQ and disable unused virtual features where workloads allow. Limit vCenter access to management networks and restrict write access to file-based backups. Broadcom lists no official workaround for this batch.
  - title: Replace unsupported deployments
    hint: Move vSphere 7.0 to a supported line or contact Broadcom if you have an extended-support contract. Do not assume a fix for ESX covers vCenter on the same platform.
sources:
  - name: Broadcom advisory VMSA-2026-0012.1
    url: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937
    primary: true
    says: Lists all 13 CVEs, prerequisites, build matrix and the December 18 vCenter correction.
  - name: VMware December advisory FAQ
    url: https://github.com/vmware/vcf-security-and-compliance-guidelines/blob/main/security-advisories/vmsa-2026-0012/README.md
    primary: true
    says: Explains patch sequencing, cumulative updates, unsupported releases and exposure-reduction options. It describes the initial revision, so use the current advisory for vCenter 9.0.x.
  - name: CISA Known Exploited Vulnerabilities catalog
    url: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
    primary: true
    says: December 30 addition confirms vCenter CVE-2026-149566 exploitation, admin/network prerequisites, January 2 FCEB deadline and forensic triage.
---

The three 9.3 guest escapes have different prerequisites. CVE-2026-149556 is the ESX, Workstation and Fusion SVGA issue and requires a guest administrator and enabled 3D graphics. CVE-2026-149557 requires enabled 9PFS shared folders on Workstation or Fusion. CVE-2026-149558 requires a VMXNET3 virtual adapter on Workstation or Fusion. Both desktop-only issues also require administration rights inside the guest.

The vCenter issues involve backup write access, authenticated command execution or network access to the API Gateway, depending on the CVE. Remote Console requires a separate update for CVE-2026-149568. Broadcom says the Workstation and Fusion 26H1u1 release addressed that link-handling issue alone. The current matrix lists 26H2 for the complete desktop batch.

The ESX builds are the same as in the earlier [November advisory](/incidents/vmware-november-platform-batch/). Check the build if you already applied it. The December vCenter fixes are separate, including 9.0.2.0400 in revision 0012.1. The December advisory gives no public vSphere 7.0 patch. Broadcom advises treating unsupported builds as potentially affected and directs eligible users to extended support. A previously provided extended-support ESX patch also addresses CVE-2026-149556, according to the FAQ.

**Exploitation update.** Broadcom’s December advisory says the flaws were privately reported. CISA’s December 30 KEV entry now confirms exploitation of **CVE-2026-149566**, the sendmail workflow issue requiring network access and administrative privileges. This supports raising the incident to L4. It does not turn the guest escapes into confirmed exploited issues, remove their device/guest-admin prerequisites, or establish victim numbers or an attack campaign. All existing branch-specific fixes remain applicable.
