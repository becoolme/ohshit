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
summary: Socket confirms credential-harvesting hooks in bex-co/bex emitted encoded secrets into public GitHub Actions logs. Hourly workflows can rerun them. Stop affected jobs and remove implants before rotating cloud, OpenBao, backup and application keys; deleting logs cannot recall disclosed secrets.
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
checklist:
- title: Stop affected scheduled workflows and remove implants before rotation
  hint: For the affected repository, stop deploy.yml and alerting-heartbeat.yml scheduled jobs while removing the hooks in scripts/lib/ssh-hostkey.sh, scripts/cluster-diagnose.sh and scripts/restore-openbao.sh, plus the bypass in scripts/lib/public_log.py. Inspect every caller before resuming. The shared shell library can execute merely when sourced in GitHub Actions with HCLOUD_TOKEN present; do not assume no manual build means no exposure. Rotating while the implants run can disclose replacements on the next hourly execution.
- title: Revoke and reissue secrets in dependency order
  hint: After stopping collection, rotate OpenBao root/unseal keys and current/previous age backup private keys first, then SSH private keys and Hetzner HCLOUD_TOKEN, then Terraform-state and Cloudflare credentials, then OIDC client secrets and application signing/encryption keys. Re-key all Kubernetes Secrets in bex-system, bex-capi and secrets, including bex-system/bex-agent-platform-model, and audit downstream services. Use the report’s complete credential-variable list to inventory every exposed workflow secret and verify old credentials are invalid. Public-log deletion cannot recover copies already retrieved.
- title: Preserve logs and hunt the complete indicator set
  hint: 'The report has seven commit IDs, seven file/probe paths, one network endpoint plus a request-header name and five marker entries; its complete list and credential names are at https://socket.dev/blog/bex-compromise. Generation-one endpoint is hxxp://109.238.87[.]4:46001/i126 with header X-I126-Tag. Hunt EXFILB64::, i126_exfil, i126, # --- exfil hook (assessment) --- and # --- i126 temporary diagnostic hook ---. Check i126-probe.txt, scripts/lib/ssh-hostkey.sh, scripts/cluster-diagnose.sh, scripts/restore-openbao.sh, scripts/lib/public_log.py and reverted scripts/fetch-app-kubeconfig.sh / scripts/restore-keyvalue.sh. Do not visit the endpoint or reproduce leaked credentials in public tickets. Correlate code, jobs and logs: an isolated marker, path or IP match alone is not proof of compromise. The live log channel needs no outbound connection, so an absent IP hit does not clear it.'
- title: Audit infrastructure access and reconcile repository pushes
  hint: 'Review Hetzner API activity, control-plane SSH logins, OpenBao audit logs, Terraform-state bucket access and GitHub audit logs from December 15 09:26 UTC onward. Reconcile GitHub audit logs and Events API with reachable history: deleted branches or rewritten/unreachable commits may be missing from an ordinary clone. Investigate the maintainer account and sessions without treating author metadata as proof of identity. Protect branches with server-enforced review/signing requirements; a locally installed pre-push hook cannot enforce access control.'
- title: Validate real recovery before restoring automation
  hint: 'Review retained runner/host state and downstream changes with incident responders, and rebuild compromised execution environments from trusted sources where needed. Test actual backup restoration: the malicious restore-openbao.sh emits secrets then exits successfully without restoring. Review redaction changes, limit secrets per workflow and monitor unexpected encoded public-log output. No vendor-confirmed safe release or completed recovery is established by Socket’s analysis-time snapshot.'
sources:
- name: Socket original Bex CI compromise investigation
  url: https://socket.dev/blog/bex-compromise
  primary: true
  says: Full researcher analysis of seven commits, execution gates, redactor bypass, confirmed public-log output, complete indicators/credential-variable list and ordered response. Maintainer-account compromise is an assessment; AI involvement is only a suggestion.
---

Socket’s December 15 investigation finds credential-harvesting modifications in **bex-co/bex**, an open-source self-hosted deployment platform. The researcher confirms **encoded credential output in public GitHub Actions logs**, including run **49515784779**. That direct observation supports L4; it is not a finding that every Bex installation or every downstream cloud account was compromised. No CVE or fixed release is published in the report.

Seven analyzed commits span **09:26:14–10:13:28 UTC**. Early hooks POST compressed/Base64 environment and kubeconfig data to an IP endpoint and are quickly reverted. Later hooks in three scripts print encoded secrets as **EXFILB64::** chunks, while a modification to the project’s log redactor allows those lines through. Compression/encoding defeats literal secret masking. The later collection channel is the public build log itself and needs no network callback.

Execution is conditional on **GitHub Actions and available credentials**: HCLOUD_TOKEN for the sourced SSH library, KUBECONFIG for cluster diagnostics, or AGE_BACKUP_PRIVATE_KEY for OpenBao restore. Two hourly workflows source the shared library, so manual action is unnecessary. Cluster-capable hooks read kubeconfig and Secrets in **bex-system, bex-capi and secrets**, specifically requesting **bex-system/bex-agent-platform-model**; Socket did not retrieve that object and cannot confirm its contents. Treat credentials reachable by the executed workflows as disclosed, without inventing a count of victims or accessed downstream systems.

Socket says the later hooks remained in main at analysis commit **1e5110fa**; this is an analysis-time observation, not an assertion of current repository state. It assesses maintainer-account compromise as likely based on authenticated push activity and interleaving with ordinary work, but does not allege the account holder performed the operation. Suggested AI orchestration is unproven. One probe commit is unreachable, and the report cannot distinguish rewritten main from a short-lived deleted branch without audit logs.

Stop automated collection and remove the hooks **before replacing secrets**, then rotate in dependency order and audit downstream use. Deleting public logs cannot recall disclosed keys. The malicious restore script returns success without doing the restore, so a green backup drill is not proof of recoverability. The hunting step includes the sole network endpoint and points to the complete indicator and credential lists; paths, markers and metadata require contextual investigation.
