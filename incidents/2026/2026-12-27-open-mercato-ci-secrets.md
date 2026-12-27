---
title: Open Mercato maintainer intrusion exposes CI publishing and signing secrets
level: 4
date: '2026-12-27'
tags: [Open Mercato, Cezar, GitHub Actions, npm, signing keys]
summary: StepSecurity reports a maintainer-account intrusion targeting six repositories. Workflows exposed 32 non-empty stored secret entries across four repos and a deployment SSH key elsewhere. Three Cezar previews were published; package malware is not confirmed. Pause updates pending credential rotation and release review. AWS and SSH attempts failed.
splash: Maintainers and users of Open Mercato, Cezar or Loredesk npm packages and Cezar desktop updates; package malware is unconfirmed.
wipe: Pause automatic updates, avoid the identified previews, revoke exposed credentials at their issuers and require reviewed, protected publishing workflows.
inTheWild: 'yes'
inTheWildNote: StepSecurity confirms hostile workflows exposed stored CI entries in public logs.
timeline:
- date: Dec 26, 2026, 15:24–16:03 UTC
  title: Evals and infrastructure workflows target cloud and server access
  body: Short-lived PRs alter workflows, expose a deployment SSH key and attempt AWS OIDC access. Direct pushes and dispatched jobs make 17 verified AWS attempts, all denied; the SSH connection also fails. The PRs close and branches are deleted.
- date: Dec 26, 2026, 16:12–16:14 UTC
  title: Three repositories run workflows that print stored entries
  body: Open Mercato, Cezar and Loredesk PRs run changed workflows before review, then close within about two minutes. The logs remain available after branch deletion.
- date: Dec 26, 2026, 16:19–16:28 UTC
  title: Cezar CI publishes three previews from the attacker's PR
  body: cezar-cli, cezar-run and @open-mercato/cezar receive 0.22.0-pr3162.8764 with npm provenance. The PR diff changes a workflow, not package source; published artifacts have not been fully audited.
- date: Dec 26, 2026, 18:58 UTC
  title: StepSecurity raises its first incident alert
  body: The alert covers activity in five repositories. Detection does not itself revoke credentials or remove public logs.
- date: Dec 26, 2026, 19:45–19:46 UTC
  title: A sixth repository runs a changed payload
  body: official-modules PR 66 uses different log markers and a third-party runner, then closes unmerged. StepSecurity raises a second alert at 21:30 UTC.
- date: Dec 26, 2026, 21:32 UTC
  title: A separate Loredesk release is published
  body: StepSecurity identifies release 0.8.3 from the normal release workflow with routine-looking source changes, while expressly leaving the published files unaudited.
- date: Dec 27, 2026
  title: StepSecurity publishes its investigation and containment guidance
  body: Evidence cutoff is 00:55 UTC. At 00:52, attack-run logs from all six repositories were still downloadable by signed-in GitHub users. Rotation and downstream misuse remain unconfirmed.
checklist:
- title: Pause updates and inventory affected package channels
  hint: Check project lockfiles, global CLI installations and desktop-app versions for @open-mercato/*, cezar-cli, cezar-run and loredesk. Pause automatic updates and use previously reviewed, pinned versions. Avoid cezar-cli, cezar-run and @open-mercato/cezar at 0.22.0-pr3162.8764, tagged pr-3162, pending maintainer review. Hold Cezar desktop/Homebrew updates through open-mercato/homebrew-tap until publishing and signing credentials are contained. Provenance or a signature alone does not prove code review or safety.
- title: Contain the account and revoke credentials at their issuers
  hint: Maintainers should revoke involved sessions, personal access tokens and OAuth grants, cancel hostile runs, disable changed workflows and review all organizations the account can write to. Revoke npm/container publishing tokens, cloud/deployment credentials, the release GitHub App key, Apple/SignPath/Tauri signing secrets and the deployment SSH key as applicable. Replace and delete the old App private key; revoking the maintainer session alone does not invalidate it. Review every credential affected jobs could read. Identifiers and empty secret entries are not credentials to rotate.
- title: Hunt across all six repositories and eight commit indicators
  hint: Review open-mercato/open-mercato PR 14416 (fa3daa19c83d5359c19223accbb87f86b59ed761), open-mercato/cezar PR 3162 (de196e6108e187f6551861840a32bef6ab9b4fed), loredesk/loredesk PR 223 (ee238a749279082f750e27804a2e7a2df4335e9e), open-mercato/official-modules PR 66 (61cfed02a2b01847350234345cc44aee75904f75), open-mercato/open-mercato-infra PR 4 (b7ae1515edcbbc509781a1c5426466155665f29a) and open-mercato/open-mercato-evals PR 5 and direct pushes (34897e40951f4de47146ee79b9ef5193b34258ba, 6ef1c916d4638e1b534b5bf7b2010e8f1fbf6663, 7def3dd496fbd2e04d16993d455e416979cff56c). Search the compromised maintainer account pat-lewczuk as a victim identity, not attacker attribution. A match alone does not establish downstream compromise.
- title: Check deleted workflows, branches and behavior markers
  hint: Inspect .github/workflows/ci-metrics.yml (ci metrics, repo_metrics, collect), .github/workflows/ci-runner-check.yml, evals.yml and preview.yml; branches ci/metrics-check, ci/evals-runner-env-check and ci/preview-runner-env-check; and tag ci-ref-check. Search markers S_<NAME>|len=, |b64=, |hex=, ZL R_<NAME> len=, enc=, DIAG_END, GZ=, HOSTDIAG_BEGIN, HOSTDIAG_END, CLAIMS, sts_rc= and assume_outcome=, plus AWS session patterns ci-runner-check-<run_id> and ci-check-<run_id>-<job>. The late runner was blacksmith-4vcpu-ubuntu-2404. Compare against authorized activity; legitimate uses and no-match results do not establish an all-clear.
- title: Include all published commit and pull-request text in hunting
  hint: 'Commit messages include Add ci metrics workflow and add ci metrics workflow; ci: log runner environment in evals workflow; ci: include workflow context and token diagnostics; ci: add secret metadata diagnostics; ci: log runner environment in preview workflow; ci: collect host diagnostics during preview run; ci: add temporary runner identity check; and ci: temporary runner identity check (evals ref). PR titles include ci: add metrics workflow, ci: verify evals workflow environment configuration and ci: verify preview workflow environment configuration. Treat these strings as correlation leads, not proof that every matching job is hostile.'
- title: Review releases and close the workflow trust boundary
  hint: Review npm previews, ordinary releases, signing requests, deployments and GitHub App activity from December 26 onward. Do not install suspect versions to inspect them. Preserve evidence under restricted access, revoke exposed credentials, then remove affected public workflow runs; deleting a branch or log does not undo copies. Move publish/signing secrets into protected environments restricted to intended branches/tags with independent approval and self-review disabled. Remove old repository/organization copies and separate preview publishing from release authority. Default-branch protection and read-only GITHUB_TOKEN permissions alone did not prevent these same-repository PR workflows from reading stored secrets.
sources:
- name: StepSecurity original Open Mercato incident investigation
  url: https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm
  primary: true
  says: Published December 27 with a 00:55 UTC evidence cutoff; confirms 32 non-empty stored entries across four repositories, an additional infrastructure SSH-key exposure, six targeted repositories, three preview publications, failed AWS/SSH attempts, full indicators and containment guidance. Does not confirm malicious package contents or completed credential rotation.
---

StepSecurity reports that an account with write access to Open Mercato was used to run hostile GitHub Actions workflows in **six repositories on December 26**. Same-repository pull requests ran changed workflows with named stored secrets before review or merge. Closing the PRs and deleting their branches did not remove the public job logs. Confirmed CI exposure of publishing and signing material supports L4; downstream package or desktop malware has not been established.

The reported **32 non-empty stored secret entries** were spread across **four repositories**, not 32 confirmed usable credential keys in all six. Some entries were account IDs, usernames or bucket names. Two targeted Cezar entries were empty. The infrastructure repository separately exposed a deployment SSH key. Materials included npm publishing tokens, a release GitHub App private key, Apple/SignPath/Tauri signing material, Cloudflare and GitHub Container Registry tokens, and deployment/API configuration. Whether others copied these logs or used the credentials is unknown. StepSecurity verified **17 denied AWS OIDC attempts** and a failed SSH connection; these findings do not establish successful cloud or server access.

The account could publish **99 npm packages**, a potential authority scope rather than a count of malicious packages. Three previews of **cezar-cli, cezar-run and @open-mercato/cezar at 0.22.0-pr3162.8764** were published by ordinary CI from the hostile PR, with provenance. The reviewed PR changed workflow code, with no package-source change in that diff; this is not a full audit of published artifacts. The previews did not move the npm latest tag. StepSecurity also identifies a normal-workflow **Loredesk 0.8.3** release with routine-looking source changes, while leaving its published files unaudited. No universal safe replacement version is confirmed.

Provenance shows where a package was built; it does not prove review. Exposed App and signing keys also need revocation at their issuers, independently of the stolen account's sessions. Signing-key exposure is not proof that a malicious signed desktop update was distributed. StepSecurity says open-mercato/homebrew-tap had not changed since December 16 at its check time.

The report was published December 27 and covers evidence through **00:55 UTC**. At **00:52 UTC**, logs from attack runs in all six repositories remained available to signed-in GitHub users, with one additional official-modules run unavailable. The initial account-compromise method, credential rotation, complete access scope and downstream misuse remain unresolved. Similarity to the earlier Adoptium CI technique does not establish a common attacker; the researcher found no shared account, infrastructure or marker linking them.
