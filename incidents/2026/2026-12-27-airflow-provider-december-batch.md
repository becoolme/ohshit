---
title: Apache Airflow fixes eleven flaws across nine provider packages
level: 3
date: 2026-12-27
tags:
  - Airflow
  - Python
  - credentials
  - RCE
ecosystems:
  - python
summary: Eleven provider flaws can expose credentials, overgrant Keycloak access, inject SQL or SSH commands, or let Celery workers reach scheduler code execution. Update the nine affected packages separately and rebuild existing Keycloak permissions.
splash: Airflow deployments using affected providers, connection settings, task inputs or Keycloak permission provisioning.
wipe: Upgrade nine providers; use Keycloak 0.15.0 and rerun create-permissions. Keep Celery hostname checks enabled; review failover lists.
inTheWild: unknown
inTheWildNote: Apache’s advisories do not report confirmed exploitation or affected organizations.
cves:
  - id: CVE-2026-146890
    name: Kafka connection can disclose a Google token
    description: An editor of a Kafka connection can direct Google OAuth credentials to a controlled broker when SASL_SSL/OAUTHBEARER and a broker name containing both managedkafka and cloud.goog are used; access follows the service account permissions until token expiry.
  - id: CVE-2026-146871
    name: RabbitMQ TLS does not verify the broker hostname
    description: With ssl_active enabled for an AMQP broker, an attacker on the network path with a trusted-CA certificate can impersonate the broker and obtain scheduler/worker broker credentials; with ssl_cacert empty, any publicly trusted certificate suffices. The fix defaults hostname checking on, but excludes semicolon-separated failover lists.
  - id: CVE-2026-146869
    name: Worker-controlled results can reach scheduler code execution
    description: "A Celery task author able to overwrite its own result entry can cross into the scheduler: database results are unpickled; Redis/file results can cause module imports and, in some deployments, DAG-code execution. Scheduler-only signing keys and database credentials can be exposed."
  - id: CVE-2026-146883
    name: UI-saved null disables ClickHouse TLS verification
    description: A TLS-enabled connection saved in the UI with the certificate switch untouched can store verify as null, which is interpreted as false. An active network attacker without an Airflow account can impersonate ClickHouse and receive login credentials.
  - id: CVE-2026-137658
    name: Refresh cookie is not bound to the signed-in identity
    description: An authenticated Airflow user who already holds another user’s Keycloak refresh token can take over that session after access-token expiry. The earlier CVE-2026-76186 fix did not cover this cookie.
  - id: CVE-2026-137445
    name: Single-team default roles overgrant sensitive reads
    description: With single-team Keycloak auth, permissions provisioned by create-all/create-permissions and AFFIRMATIVE decisions, Viewer can read audit logs, Variables and Connection details. Upgrade and rerun create-permissions; the earlier CVE-2026-92228 team-only repair was incomplete for this mode.
  - id: CVE-2026-149385
    name: Source object names escape an Azure destination prefix
    description: A source GCS/S3 bucket writer can supply parent-path segments to GCSToAzureBlobStorageOperator or S3ToAzureBlobStorageOperator. Execution can write beyond the intended blob prefix, including other containers permitted by the Azure connection.
  - id: CVE-2026-149384
    name: Backslashes bypass the earlier Samba traversal fix
    description: A source GCS bucket writer can use backslash-separated parent paths in object names to make GCSToSambaOperator write beyond destination_path on the SMB share. Version 4.12.6, issued for CVE-2026-49818, does not close this variant.
  - id: CVE-2026-149386
    name: Backslash-containing filenames permit SQL injection
    description: Someone controlling filenames passed to CopyFromExternalStageToSnowflakeOperator, including via templated run configuration, can inject SQL under the Snowflake connection privileges. The CVE-2025-50213 repair did not handle backslashes.
  - id: CVE-2026-149383
    name: Templated tdload arguments allow remote command injection
    description: A user allowed to trigger a DAG and control run configuration rendered into tdload_options or the job name can run commands as the SSH connection user. This requires TdLoadOperator execution on a remote SSH host.
  - id: CVE-2026-146884
    name: YDB login can transmit a password without TLS
    description: The hook omits TLS settings from the driver login configuration even for a documented grpcs:// host. An attacker on the worker-to-cluster network path needs no Airflow account to read the transmitted password.
fixed:
  - product: apache-airflow-providers-apache-kafka
    version: 3.2.0
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-celery
    version: 4.1.0
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-clickhousedb
    version: 2.0.0
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-keycloak
    version: 0.15.0
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-microsoft-azure
    version: 15.6.0
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-samba
    version: 4.15.0
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-snowflake
    version: 6.22.1
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-teradata
    version: 3.7.3
    status: Minimum version covering this December 27 batch
  - product: apache-airflow-providers-ydb
    version: 2.6.2
    status: Minimum version covering this December 27 batch
timeline:
  - date: Dec 27, 2026
    title: Apache publishes eleven provider advisories
    body: Nine separately versioned packages need updates. Two Keycloak issues require different minimums; 0.15.0 covers both, with permission regeneration required for existing realms.
checklist:
  - title: Inventory provider packages in every runtime image
    hint: Run python -m pip list --format=freeze in the scheduler, API server, workers and relevant task images. Compare each apache-airflow-providers-* package with the nine versions below; a core Airflow upgrade alone does not establish provider remediation. Rebuild compatible pinned images, deploy them and verify the running versions.
  - title: Rebuild Keycloak permissions after upgrading
    hint: Use keycloak 0.15.0 or later for both issues, then rerun airflow keycloak-auth-manager create-permissions in existing realms. Review Viewer/User/Op access with single-team mode and AFFIRMATIVE decisions; test that audit logs, Variables and Connection details are restricted. The refresh-cookie attack additionally requires an authenticated user already possessing another user’s refresh token; if token theft is suspected, revoke affected sessions and investigate its source.
  - title: Restore scheduler and broker trust boundaries
    hint: Upgrade celery to 4.1.0 or later. Restrict worker writes to result backends and review unexpected scheduler module imports, DAG execution and access to scheduler-only secrets. With RabbitMQ TLS, keep ssl_check_hostname enabled; the fix excludes semicolon-separated broker failover lists, so review those separately and restrict network access rather than assuming the upgrade covers them.
  - title: Check Kafka, ClickHouse and YDB credential exposure
    hint: "Restrict Kafka connection editors and review bootstrap.servers with SASL_SSL/OAUTHBEARER: the vulnerable hook accepts names containing both managedkafka and cloud.goog without proving Google ownership. Editing the Kafka connection can leak google_cloud_default even without permission to read that connection. Check Google Cloud audit logs for unexpected service-account activity. Review UI-saved ClickHouse verify:null settings, enforce certificate checks, and verify YDB login uses TLS after upgrading. If interception or disclosure is suspected, rotate the corresponding broker, database or Google credentials and review access; these are exposure checks, not proof that credentials were stolen."
  - title: Constrain transfer sources and destination privileges
    hint: "Pause affected GCS/S3-to-Azure and GCS-to-Samba transfers until the provider is patched or untrusted object creation is blocked. Review object names and transfer logs for parent-path segments, including backslashes for SMB; inspect unexpected destination writes. Limit Azure container/share permissions. Samba 4.12.6 is insufficient: use 4.15.0 or later. A suspicious object name alone does not prove a successful write."
  - title: Remove untrusted SQL and SSH command inputs
    hint: Inspect CopyFromExternalStageToSnowflakeOperator files and TdLoadOperator tdload_options/job names for run-configuration templating. Restrict who can trigger these DAGs and set those values until patched. Review Snowflake query history and remote-host SSH/process logs using the connection account’s permissions as the impact boundary. Preserve evidence and rotate exposed secrets when misuse is suspected; the earlier Snowflake repair also needs this update.
sources:
  - name: Apache Airflow — CVE-2026-146890
    url: https://airflow.apache.org/security/cve-2026-146890/
    primary: true
  - name: Apache Airflow — CVE-2026-146871
    url: https://airflow.apache.org/security/cve-2026-146871/
    primary: true
  - name: Apache Airflow — CVE-2026-146869
    url: https://airflow.apache.org/security/cve-2026-146869/
    primary: true
  - name: Apache Airflow — CVE-2026-146883
    url: https://airflow.apache.org/security/cve-2026-146883/
    primary: true
  - name: Apache Airflow — CVE-2026-137658
    url: https://airflow.apache.org/security/cve-2026-137658/
    primary: true
  - name: Apache Airflow — CVE-2026-137445
    url: https://airflow.apache.org/security/cve-2026-137445/
    primary: true
  - name: Apache Airflow — CVE-2026-149385
    url: https://airflow.apache.org/security/cve-2026-149385/
    primary: true
  - name: Apache Airflow — CVE-2026-149384
    url: https://airflow.apache.org/security/cve-2026-149384/
    primary: true
  - name: Apache Airflow — CVE-2026-149386
    url: https://airflow.apache.org/security/cve-2026-149386/
    primary: true
  - name: Apache Airflow — CVE-2026-149383
    url: https://airflow.apache.org/security/cve-2026-149383/
    primary: true
  - name: Apache Airflow — CVE-2026-146884
    url: https://airflow.apache.org/security/cve-2026-146884/
    primary: true
---

Apache published eleven advisories on December 27 for nine independently released Airflow provider packages. This is one disclosure batch, not eleven confirmed attacks. L3 reflects a mainstream orchestration platform with credential and execution trust boundaries at risk; Apache rates the individual issues Low or Moderate and does not report confirmed exploitation, a victim count or a loss figure.

Exposure depends on the provider and workflow. Kafka needs connection-editing access and the described Google OAuth settings; Keycloak session takeover needs an already obtained refresh token. The single-team permission issue requires CLI-provisioned permissions and the AFFIRMATIVE strategy. Celery’s scheduler issue needs worker-controlled result data. ClickHouse, RabbitMQ and YDB issues involve network interception conditions. Transfer and SQL/SSH issues require control over the specific source objects or templated task inputs; these are not blanket unauthenticated takeovers of every Airflow installation.

Package names below have the prefix `apache-airflow-providers-`. Bounds are Apache’s reported ranges. The Keycloak 0.14.0 fix only addresses the refresh-cookie issue; use 0.15.0 for both and regenerate permissions. Providers have independent versions and deployment prerequisites.

| Provider suffix | Affected versions | Fix for this CVE | CVE |
| --- | --- | --- | --- |
| apache-kafka | 1.8.0–<3.2.0 | 3.2.0 | CVE-2026-146890 |
| celery | 3.3.0–<4.1.0 | 4.1.0 | CVE-2026-146871 |
| celery | 3.3.0–<4.1.0 | 4.1.0 | CVE-2026-146869 |
| clickhousedb | 1.0.0–<2.0.0 | 2.0.0 | CVE-2026-146883 |
| keycloak | 0.10.0–<0.14.0 | 0.14.0 | CVE-2026-137658 |
| keycloak | 0.7.2–<0.15.0 | 0.15.0 | CVE-2026-137445 |
| microsoft-azure | <15.6.0 | 15.6.0 | CVE-2026-149385 |
| samba | <4.15.0 | 4.15.0 | CVE-2026-149384 |
| snowflake | <6.22.1 | 6.22.1 | CVE-2026-149386 |
| teradata | 3.4.0–<3.7.3 | 3.7.3 | CVE-2026-149383 |
| ydb | 1.0.0–<2.6.2 | 2.6.2 | CVE-2026-146884 |

Several announcements repair incomplete earlier fixes: Keycloak CVE-2026-76186/CVE-2026-92228, Samba CVE-2026-49818 and Snowflake CVE-2025-50213. Installing their earlier fixes does not close the newly described variants. The advisories publish no attack infrastructure indicators; hunt for the relevant credential use, queries, writes and scheduler/SSH execution in your own environment. An anomalous log entry alone does not prove compromise.

Read the eleven linked Apache advisories for the condition matching your deployment. The checklist’s containment, log-review and conditional credential-rotation steps are defensive recommendations derived from those exposure paths, not a claim that Apache ordered a universal credential reset.
