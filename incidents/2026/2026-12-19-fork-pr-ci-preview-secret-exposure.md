---
title: Fork pull request campaign exposes Gemini CLI CI credentials and Genesis repository data
level: 4
date: '2026-12-19'
tags: [GitHub Actions, CI, Vercel, Netlify]
summary: Researchers linked 20 pull requests across 11 repositories. Two GitHub Actions jobs published encrypted artifacts containing sensitive data, and seven preview environments sent encrypted data. Node.js confirmed its preview exposed no secrets.
splash: Repository maintainers whose CI ran the affected fork code with credentials, and affected preview build operators.
wipe: Revoke exposed credentials, remove public artifacts and untrusted caches, and isolate fork builds from secrets.
inTheWild: 'yes'
inTheWildNote: Researchers documented execution in two CI jobs and seven preview environments.
timeline:
- date: Dec 18, 2026, 19:31 UTC
  title: Gemini CLI CI publishes an encrypted artifact
  body: SafeDep reports it contained the Gemini API key and recommends treating the credential as compromised.
- date: Dec 19, 2026, 13:25 UTC
  title: Genesis CI publishes an encrypted artifact
  body: SafeDep reports private repository material and credential names and lengths in the collected data. Its analysis did not find collection of the credential values.
- date: Dec 19, 2026, 15:07–17:51 UTC
  title: Seven preview environments send encrypted data
  body: SafeDep observed transfers from previews for Supabase, Excalidraw, tRPC, MUI, Chakra UI, nodejs.org and Strapi. It could not establish that those uploads included secrets.
- date: Dec 19, 2026
  title: SafeDep publishes the investigation
  body: The researchers count nine projects where code ran and two attempts where workflows failed to start.
- date: Dec 20, 2026
  title: Node.js website team confirms no secrets exposed
  body: The team says its preview environment contains public values and build configuration. SafeDep updated its report to reflect the finding.
checklist:
- title: Revoke exposed credentials and review use
  hint: For Gemini CLI, revoke and replace GEMINI_API_KEY, review usage from December 18 at 17:52 UTC, and rotate GEMINI_CLI_ROBOT_GITHUB_PAT as a precaution. For Genesis, rotate GENESIS_REPO_CONTENTS_READ_ONLY_ACCESS_TOKEN and other credentials available to the job, and audit private repository activity.
- title: Secure artifacts and caches
  hint: Preserve internal copies of logs and relevant metadata. Remove public artifacts 17259817580 and 17312125460 and remove the affected Gemini CLI run logs after preserving evidence. Review the affected runs and caches and quarantine untrusted entries before any release or trusted rebuild.
- title: Review access from affected preview builds
  hint: Identify project, platform and cloud credentials available to the affected jobs, revoke and rotate at-risk credentials, and review access and deployment logs. Check audit records for the account massimotest2028 and correlate with the investigator’s incident indicators. A match alone does not establish exposure.
- title: Separate fork automation from privileged jobs
  hint: Keep untrusted fork code on isolated runners with read-only permissions and no secrets. Separate preview credentials and caches from production. Require review before any fork build that can reach sensitive resources, and validate that trusted jobs never execute unapproved fork code.
sources:
- name: SafeDep original campaign investigation
  url: https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase
  primary: true
  says: Documents affected CI jobs, public artifacts, preview uploads, unsuccessful attempts and defensive steps.
- name: Node.js website team investigation response
  url: https://github.com/nodejs/nodejs.org/issues/9414
  primary: true
  says: Confirms the website preview held public values and did not expose secrets. SafeDep acknowledges the correction.
- name: Corgea original cross-repository analysis
  url: https://corgea.com/research/massimotest2028-fork-pull-request-ci-preview-secret-theft-december-2026
  primary: true
  says: Documents the 20 pull requests across 11 repositories and compares CI and preview exposure.
---

The two affected GitHub Actions jobs ran fork code in contexts that could reach repository credentials or private material. SafeDep reports that the Gemini CLI job published an encrypted API key and the Genesis job published encrypted private repository material and credential metadata. A separate attempt to write to Gemini CLI’s trusted build cache remains unverified.

SafeDep recorded encrypted uploads from six Vercel previews and one Netlify preview. It could not verify the contents. The Node.js website team confirmed its own preview exposed no secrets. The other projects’ preview credentials, platform-wide impact, and credential revocation and artifact removal remain unconfirmed. Two other projects’ workflows failed to start. The evidence concerns repository automation and preview builds. The separate Gemini CLI issue-triage advisory CVE-2026-85259 covers a different entry point.
