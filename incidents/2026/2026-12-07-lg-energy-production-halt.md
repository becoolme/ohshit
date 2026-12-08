---
title: LG Energy Solution resumes 13 of 15 plants after cyberattack-related global shutdown
level: 4
date: '2026-12-07'
updated: '2026-12-08'
tags: [LG Energy Solution, manufacturing, cyberattack, service disruption]
summary: LG Energy Solution halted global production after a Dec 6 cyberattack. SBS and Yonhap now report the company says 13 of 15 plants resumed after checks by Dec 7, 23:00 UTC; two remain pending. Full restoration, the attack mechanism, data impact and final financial effect remain unresolved.
splash: LG Energy Solution staff, production operations and supply-chain partners affected by the global production interruption.
wipe: Verify site-specific restart instructions through established company channels; retain safeguards and confirm dependencies before resuming work.
inTheWild: 'yes'
inTheWildNote: LG Energy Solution confirms an external cyberattack and production halt in its filing.
cves: []
fixed: []
timeline:
- date: Dec 6, 2026
  title: Company detects an external cyberattack and stops networks and production
  body: The later filing dates the attack detection to early December 6 and says the precautionary network shutdown halted production across domestic and overseas facilities. It does not give a precise time or identify the exploited system.
- date: Dec 7, 2026
  title: Original filing confirms global scope and security-check-based restart plan
  body: LG Energy Solution reports that response solutions have been applied across systems and plans sequential restarts by entity after security and facility safety checks. At filing time it gives no restart date and is still assessing the effect on financial performance.
- date: Dec 7, 2026
  title: Later reporting describes partial production resumption
  body: Aju Press attributes a 10-of-15-facilities restart update to the company. That exact count is unverified here because a directly published company recovery statement or independently readable corroboration was not obtained. The report says remaining facilities await safety inspections; it does not establish full recovery or final remediation. Its bare clock times are not converted to UTC.
- date: Dec 7, 2026, 23:00 UTC
  title: Two independent reports corroborate the company's 13-of-15 restart update
  body: SBS and Yonhap report that 13 plants had resumed after system checks by December 8 at 08:00 KST. The remaining plants are in Indonesia and China; SBS identifies HLI Green Power in Karawang and Nanjing No. 2. This is attributed operational recovery, not a completed forensic investigation or confirmation that every plant is ready.
checklist:
- title: Verify the status of your own facility and dependencies
  hint: Use your established LG Energy Solution operations or supplier contact and the original DART filing below. Ask which facility, production system and dependent workflow is cleared for use, and whether your delivery or service schedule changed. The filing covers global production, while later reporting describes partial restarts; neither establishes your own site's readiness. Do not infer a technical breach of every factory controller from a precautionary network shutdown.
- title: Keep isolation and restart controls until the responsible team clears them
  hint: The company says restart follows system security verification and facility safety checks. Follow the authorized site response and change-management process, confirm required network/application dependencies, and validate operation before resuming dependent jobs. Do not reconnect isolated systems or disable safeguards just because another facility is reported online. The filing's statement that response solutions were applied does not establish completed forensics or a generally available software fix.
- title: Preserve relevant evidence and verify any credential instructions
  hint: As a general response precaution for affected teams, retain available incident notices, relevant access/network logs and changes through your established response process. Verify unexpected access or changed instructions with the security team over a known channel. Follow any individually verified credential-reset directions; no public blanket reset instruction, CVE, attack indicator list or downloadable remediation is supplied in the filing. Do not treat an unfamiliar update or remote-support message as authenticated by this incident.
- title: Track follow-up disclosures and separate recovery from final scope
  hint: Reopen the DART disclosure and later company notices for restart scope and the investigation result; ask your usual company contact to resolve conflicting reports. SBS and Yonhap corroborate the company's 13-of-15 restart figure, but do not establish full recovery. Keep supplier contingency plans aligned with verified delivery information. The filing does not confirm ransomware, a ransom payment, customer-data theft, a final loss amount or compensation; do not handle alleged leaked datasets as part of routine verification.
sources:
- name: LG Energy Solution original December 7 DART production-suspension filing
  url: https://dart.fss.or.kr/report/viewer.do?rcpNo=20261207800244&dcmNo=11691833&eleId=0&offset=0&length=0&dtd=HTML
  primary: true
  says: Original Korean filing confirms December 6 external cyberattack detection, precautionary network shutdown and global production halt, response solutions applied, staged restarts after checks and unknown final impact. The 32.4% revenue figure is a domestic-entity historical comparison, not a loss estimate.
- name: Aju Press later partial-restart report
  url: https://www.ajupress.com/view/20261207230070970
  says: December 7 report attributes 10 of 15 facilities restarting to the company, with the remainder awaiting inspections. Exact recovery count is unverified here; this is not a directly obtained company recovery statement or proof of final remediation.
- name: SBS Korean report on 13 plants restarting
  url: https://news.sbs.co.kr/news/endPage.do?news_id=N1008882249
  says: December 8 report states the company had restored 13 of 15 plants by 08:00 Korean time and names the two still pending. Remaining restarts are forecasts, not completed recovery; the original Korean article was read alongside its English translation.
- name: Yonhap restart report carried by The Korea Times
  url: https://www.koreatimes.co.kr/amp/business/companies/20261208/lg-energy-resumes-operations-at-13-plants-after-cyberattack
  says: Independently reports the company press-release figure of 13 of 15 plants restarted after system checks, two in China and Indonesia pending, and an ongoing investigation. This is one Yonhap reporting origin, not independent of other Yonhap republications.
---

LG Energy Solution's **December 7 DART filing** confirms that it identified an external cyberattack early on December 6 and proactively blocked network systems to prevent further damage. Production stopped across **all domestic and overseas production facilities**, including Ochang 1 and 2. A company-confirmed attack causing this scale of industrial interruption supports L4. The shutdown does not prove that attackers took control of every production or safety system.

The original filing says cyber-response solutions have been applied across systems and that production will resume sequentially after security verification and facility safety inspections. It gives no restart date at filing time. **Later December 7 reporting by Aju Press** attributes a restart at **10 of 15 facilities** to the company. That exact count is **unverified here**: the original recovery statement and independently readable corroboration were not obtained. The report indicates partial recovery rather than every facility remaining stopped, but cannot establish each site's readiness or a completed investigation. Bare report times are kept as date-only.

**SBS and Yonhap now independently report the company's later figure of 13 of 15 plants restarted after checks**, as of **December 8 at 08:00 KST**, or **December 7 at 23:00 UTC**. The two remaining facilities are in Indonesia and China; SBS names Karawang's HLI Green Power and Nanjing No. 2. Their restart remains prospective. This corroborates partial operational recovery, without establishing full restoration or a final security conclusion. The original company recovery release was not obtained directly; the figure remains explicitly attributed through these reports.

The filing's **KRW 7,661,584,000,000** and **32.4%** figures describe 2025 domestic-entity revenue, including production and sales from Ochang, compared with 2025 consolidated revenue. They are **not a measured cyberattack loss, global revenue at risk or the share of factories compromised**. The company says the effect on financial performance is still being assessed. The historical revenue comparison cannot be used as an immediate loss estimate.

The attack mechanism, exploited software, detailed data impact, final financial effect and full restoration remain unresolved. The filing does not confirm ransomware, stolen customer records, ransom payment or an attacker identity. Treat operating recovery and final security conclusions separately, and obtain verified site-specific instructions before restoring dependent work.
