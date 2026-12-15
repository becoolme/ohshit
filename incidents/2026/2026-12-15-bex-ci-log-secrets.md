---
title: Bex CI implants expose cloud and Kubernetes secrets through public build logs
level: 4
date: '2026-12-15'
tags:
- Bex
- GitHub Actions
- supply chain
- Kubernetes
ecosystems: []
summary: StepSecurity confirms further Bex CI log dumps and GitHub App pushes in two repositories. A scheduled job still emitted credentials at 14:23 UTC. Remove hooks, revoke push credentials, regenerate the App key and rotate exposed secrets; third-stage workflow execution remains unresolved.
splash: bex-co/bex main workflows or deployments that ran affected scripts with cloud, backup or Kubernetes credentials available.
wipe: Stop affected scheduled jobs, remove hooks and redactor bypass, preserve evidence, then revoke/reissue secrets in dependency order.
inTheWild: 'yes'
inTheWildNote: Socket confirms encoded credential output in public Actions logs.
cves: []
fixed: []
timeline:
- date: Dec 15, 09:26–09:37 UTC
  title: Probe and short-lived network-exfiltration hooks appear
  body: Socket reconstructs a probe followed by two hooks sending environment/kubeconfig data to an IP endpoint; both hooks are reverted. At analysis time the probe is unreachable from main, so ordinary history review misses it.
- date: Dec 15, 10:11–10:13 UTC
  title: Public-log harvesting hooks and redactor bypass are installed
  body: 'Three hooks collect credential-shaped environment variables and, where authorized, kubeconfig and Kubernetes Secrets. A redactor change passes EXFILB64:: lines; a follow-up restores an executable bit. Socket confirms encoded output in public run 49515784779.'
- date: Dec 15, 11:03–11:48 UTC
  title: GitHub App pushes short-lived secret-dumping branches in two repositories
  body: StepSecurity identifies bex-co[bot] activity in bex-co/bex and bex-co/beancount-io, escalating from test workflows to a 268-secret-name wordlist. Public APIs show zero runs for eight App commits; nonexecution or deleted runs remain possible. Foreign project names in the wordlist are not evidence those projects were compromised.
- date: Dec 15, 14:23 UTC
  title: Scheduled production liveness job emits a credential marker
  body: 'StepSecurity records run 49562161847 emitting EXFILB64:: at 14:23:15 UTC without a push or manual dispatch. Its 16:02:39 UTC main snapshot at 6891292baf still contains all four modified files; neither is a claim about a later current state.'
checklist:
- title: Stop affected scheduled workflows and remove implants before rotation
  hint: For the affected repository, stop deploy.yml and alerting-heartbeat.yml scheduled jobs while removing the hooks in scripts/lib/ssh-hostkey.sh, scripts/cluster-diagnose.sh and scripts/restore-openbao.sh, plus the bypass in scripts/lib/public_log.py. Inspect every caller before resuming. The shared shell library can execute merely when sourced in GitHub Actions with HCLOUD_TOKEN present; do not assume no manual build means no exposure. Rotating while the implants run can disclose replacements on the next hourly execution. The new report identifies thirteen workflow callers, including ssh-edge-liveness.yml; pause every affected caller, not only the two initially named schedules. After preserving evidence securely, restrict/delete exposed logs or runs to limit further disclosure; removal does not recall copies.
- title: Revoke and reissue secrets in dependency order
  hint: After stopping collection, rotate OpenBao root/unseal keys and current/previous age backup private keys first, then SSH private keys and Hetzner HCLOUD_TOKEN, then Terraform-state and Cloudflare credentials, then OIDC client secrets and application signing/encryption keys. Re-key all Kubernetes Secrets in bex-system, bex-capi and secrets, including bex-system/bex-agent-platform-model, and audit downstream services. Use the report’s complete credential-variable list to inventory every exposed workflow secret and verify old credentials are invalid. Public-log deletion cannot recover copies already retrieved. Include configured Hetzner Robot, SMTP, Expo, application and model-provider keys from the expanded source list where exposed to executed jobs. A name in the 268-name attempted-workflow wordlist alone is not proof that key exists or was disclosed.
- title: Preserve logs and hunt the complete indicator set
  hint: 'The report has seven commit IDs, seven file/probe paths, one network endpoint plus a request-header name and five marker entries; its complete list and credential names are at https://socket.dev/blog/bex-compromise. Generation-one endpoint is hxxp://109.238.87[.]4:46001/i126 with header X-I126-Tag. Hunt EXFILB64::, i126_exfil, i126, # --- exfil hook (assessment) --- and # --- i126 temporary diagnostic hook ---. Check i126-probe.txt, scripts/lib/ssh-hostkey.sh, scripts/cluster-diagnose.sh, scripts/restore-openbao.sh, scripts/lib/public_log.py and reverted scripts/fetch-app-kubeconfig.sh / scripts/restore-keyvalue.sh. Do not visit the endpoint or reproduce leaked credentials in public tickets. Correlate code, jobs and logs: an isolated marker, path or IP match alone is not proof of compromise. The live log channel needs no outbound connection, so an absent IP hit does not clear it. StepSecurity adds 28 grouped indicator rows, including fifteen commit IDs across both repositories; its full table is at https://www.stepsecurity.io/blog/bex-co-bex-compromise. The only exfiltration endpoint remains hxxp://109.238.87[.]4:46001/i126. Additional markers are I174_ / I180_ with _BEGIN and _END; .HEX=, .REV=, .DOT=; PYEXFIL; I164_, HELLO_I164, BEGIN_T2, JSON_HEX= and JSON_GZB64=. Hunt branches ops/i<NNN>-* and i126-probe, dispatch input restore-i126-a, and .github/workflows/i174-p1-exfil.yml / i180-e2-exfil.yml (blob 9e4ffae20782aafd0905da12197f96396dcb2e5a). Earlier sibling workflow files are i164c-exfil.yml, i164t-trivial.yml, i164t2.yml and i180-e1-exfil.yml under .github/workflows/. Preserve source-linked commit/run identifiers, including scheduled run 49562161847. Matches still require context and are not proof of execution or data access.'
- title: Audit infrastructure access and reconcile repository pushes
  hint: 'Review Hetzner API activity, control-plane SSH logins, OpenBao audit logs, Terraform-state bucket access and GitHub audit logs from December 15 09:26 UTC onward. Reconcile GitHub audit logs and Events API with reachable history: deleted branches or rewritten/unreachable commits may be missing from an ordinary clone. Investigate the maintainer account and sessions without treating author metadata as proof of identity. Protect branches with server-enforced review/signing requirements; a locally installed pre-push hook cannot enforce access control. StepSecurity now reconstructs the probe as a deleted side branch, resolving the earlier ambiguity. Extend both repositories’ organization audit-log review back to at least 04:00 UTC as a precaution suggested by its operation-tag analysis, not a confirmed attack start. Revoke the maintainer push credential (PATs, SSH keys, OAuth grants and active sessions), regenerate bex-co[bot] GitHub App private keys, and inspect installation permissions, token creation, run deletions and deployment-environment rules/reviewers. The App has environments: write; do not assume branch protection stayed unchanged. Exfiltrated Kubernetes credentials as the route to the App identity is a hypothesis, not confirmed causation.'
- title: Validate real recovery before restoring automation
  hint: 'Review retained runner/host state and downstream changes with incident responders, and rebuild compromised execution environments from trusted sources where needed. Test actual backup restoration: the malicious restore-openbao.sh emits secrets then exits successfully without restoring. Review redaction changes, limit secrets per workflow and monitor unexpected encoded public-log output. No vendor-confirmed safe release or completed recovery is established by Socket’s analysis-time snapshot.'
sources:
- name: Socket original Bex CI compromise investigation
  url: https://socket.dev/blog/bex-compromise
  primary: true
  says: Full researcher analysis of seven commits, execution gates, redactor bypass, confirmed public-log output, complete indicators/credential-variable list and ordered response. Maintainer-account compromise is an assessment; AI involvement is only a suggestion.
- name: StepSecurity independent Bex three-stage CI investigation
  url: https://www.stepsecurity.io/blog/bex-co-bex-compromise
  primary: true
  says: Full independent report confirms four early log-output runs, later scheduled execution, thirteen callers and probe side-branch history; identifies App branches in two repositories and unresolved third-stage execution. Gives28 grouped indicator rows, expanded credential inventory, push/App-key revocation and environment/audit guidance. Network delivery is indirect evidence, not verified server receipt.
updated: '2026-12-15'
---

Socket’s December 15 investigation finds credential-harvesting modifications in **bex-co/bex**, an open-source self-hosted deployment platform. The researcher confirms **encoded credential output in public GitHub Actions logs**, including run **49515784779**. That direct observation supports L4; it is not a finding that every Bex installation or every downstream cloud account was compromised. No CVE or fixed release is published in the report.

Seven analyzed commits span **09:26:14–10:13:28 UTC**. Early hooks POST compressed/Base64 environment and kubeconfig data to an IP endpoint and are quickly reverted. Later hooks in three scripts print encoded secrets as **EXFILB64::** chunks, while a modification to the project’s log redactor allows those lines through. Compression/encoding defeats literal secret masking. The later collection channel is the public build log itself and needs no network callback.

Execution is conditional on **GitHub Actions and available credentials**: HCLOUD_TOKEN for the sourced SSH library, KUBECONFIG for cluster diagnostics, or AGE_BACKUP_PRIVATE_KEY for OpenBao restore. Two hourly workflows source the shared library, so manual action is unnecessary. Cluster-capable hooks read kubeconfig and Secrets in **bex-system, bex-capi and secrets**, specifically requesting **bex-system/bex-agent-platform-model**; Socket did not retrieve that object and cannot confirm its contents. Treat credentials reachable by the executed workflows as disclosed, without inventing a count of victims or accessed downstream systems.

Socket says the later hooks remained in main at analysis commit **1e5110fa**; this is an analysis-time observation, not an assertion of current repository state. It assesses maintainer-account compromise as likely based on authenticated push activity and interleaving with ordinary work, but does not allege the account holder performed the operation. Suggested AI orchestration is unproven. One probe commit is unreachable, and the report cannot distinguish rewritten main from a short-lived deleted branch without audit logs.

Stop automated collection and remove the hooks **before replacing secrets**, then rotate in dependency order and audit downstream use. Deleting public logs cannot recall disclosed keys. The malicious restore script returns success without doing the restore, so a green backup drill is not proof of recoverability. The hunting step includes the sole network endpoint and points to the complete indicator and credential lists; paths, markers and metadata require contextual investigation.


**December15 expanded independent investigation:** StepSecurity observes **four early runs** with encoded log output totaling about **264,000 characters, including timestamp prefixes**; this is an output-volume measure, not a count of secrets, users or stolen bytes. Three earlier jobs execute the network hook with no logged transport error. That is strong indirect delivery evidence, not confirmation from the receiving server. Its **14:23:15 UTC** scheduled `ssh-edge-liveness.yml` run **49562161847** also emits a marker, confirming automatic execution rather than merely identifying a possible hourly path. A later **16:02:39 UTC** snapshot at **6891292baf** still has all four modifications. Those observations are bounded to their timestamps.

The researcher resolves the earlier probe-history ambiguity: `i126-probe` was a side branch subsequently deleted. It also identifies **bex-co[bot]** App activity in **bex-co/bex and bex-co/beancount-io**. Eight App commits add secret-dumping workflows to short-lived branches, expanding to **268 requested secret names**. Their verified web-flow signatures establish API-created commits, not trustworthy content. Foreign-project names and undefined-secret scrape artifacts in the wordlist do not establish compromise of those projects.

Public API queries return **zero workflow runs for those eight App commits**. The report favors failure to start, but cannot exclude later run deletion; existing environment restrictions could also prevent production-secret access on side branches. Keep that attempted third stage separate from the confirmed log disclosure through trusted main workflows. Initial GitHub App credential acquisition is unresolved; a route through dumped cluster secrets is only a hypothesis, with an existing platform agent path as an alternative.

Response now includes **revoking the maintainer push credential and active sessions, regenerating the GitHub App private key, reviewing installation permissions and environment rules**, and checking audit logs for both repositories from at least **04:00 UTC** as a precaution. Re-key secrets accessible to executed jobs; merely requested names do not prove disclosure. Preserve evidence before restricting/deleting public logs to limit further exposure. The expanded source indicator table and all network indicators are covered in the hunting step; no leaked credential values were retrieved for this incident write-up.
