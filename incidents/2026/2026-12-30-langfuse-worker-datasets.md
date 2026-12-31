---
title: Langfuse dataset editors can run code in a shared worker; both release branches have fixes
level: 3
date: '2026-12-30'
tags: [Langfuse, worker, dataset, tenant isolation]
ecosystems: [node]
summary: Authenticated dataset editors can use crafted mappings and schemas to execute code in a shared Langfuse worker and expose other tenants’ data. Self-hosters should upgrade to 3.227.3 or 4.106.0 on the applicable branch; exploitation is not established.
splash: Langfuse deployments in affected versions where an attacker has dataset-editing permission; shared workers put other tenants at risk.
wipe: Upgrade the deployment to 3.227.3 or 4.106.0 on its branch, recreate workers and verify running versions; restrict dataset editors meanwhile.
inTheWild: unknown
inTheWildNote: The CNA reports a vulnerability; its CISA assessment records no observed exploitation.
cves:
  - id: CVE-2026-160460
    score: 9.4
    name: Shared worker code execution
    description: Dataset-editing access can cross project and organization boundaries through a shared worker.
fixed:
  - { product: Langfuse 3.x, branch: '3', version: 3.227.3, status: Patch release }
  - { product: Langfuse 4.x, branch: '4', version: 4.106.0, status: Patch release }
timeline:
  - date: Dec 27, 2026
    title: Field-mapping fixes ship on both branches
    body: Releases 4.106.0 and 3.227.3 include the upstream change and its v3 backport. Their release notes describe a field-mapping update without naming this CVE.
  - date: Dec 30, 2026
    title: ClickHouse publishes the security impact and affected ranges
    body: The CNA publishes CVE-2026-160460 with a CVSS 4.0 score of 9.4 and links both releases. CISA’s same-day assessment records exploitation as none, not proof that every deployment is clean.
checklist:
  - title: Upgrade both web and worker services
    hint: Check deployed images against the affected ranges below. Select 3.227.3 or 4.106.0, or a later release on that branch, for the Langfuse web and worker images. Follow the linked deployment guide to pull and recreate containers; verify the images actually running, including every worker replica. Updating an SDK or only restarting an old image is insufficient.
  - title: Preserve data and follow the correct upgrade path
    hint: Back up Postgres, ClickHouse and object storage before changes, together with the deployment configuration and .env containing ENCRYPTION_KEY and SALT; keep these secret backups secure and retain persistent volumes. The vendor’s Compose update uses docker compose up -d --pull always after stopping containers; never add -v to docker compose down when retaining data. Startup applies database migrations. A 3.x deployment can take its backport; moving to 4.x requires the separate major-version migration guide and compatible infrastructure.
  - title: Limit dataset editing until the upgrade is verified
    hint: Review organization and project access and temporarily remove dataset-editing rights from users who do not need them. This is a precaution to reduce exposure, not a vendor-confirmed workaround. After upgrading, test legitimate bulk dataset mappings and schema references: the upstream change deliberately applies stricter handling that can affect unusual keys or references.
  - title: Investigate suspicious activity separately from patching
    hint: Preserve available application, worker and access logs and review unexpected dataset/schema changes with the service owner. Escalate suspected access to other tenants’ data and rotate any secrets found exposed during that investigation. The cited sources publish no attack-specific IoCs, victim count or completed Cloud incident report; successful upgrades do not establish whether earlier access occurred.
sources:
  - name: ClickHouse CNA record and CISA enrichment
    url: https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/160xxx/CVE-2026-160460.json
    primary: true
  - name: Langfuse 3.227.3 release
    url: https://github.com/langfuse/langfuse/releases/tag/v3.227.3
    primary: true
  - name: Langfuse 4.106.0 release
    url: https://github.com/langfuse/langfuse/releases/tag/v4.106.0
    primary: true
  - name: Upstream field-mapping change
    url: https://github.com/langfuse/langfuse/pull/22972
    primary: true
  - name: Langfuse upgrade and migration guidance
    url: https://langfuse.com/self-hosting/upgrade
    primary: true
  - name: Langfuse Docker Compose deployment and upgrade guidance
    url: https://langfuse.com/self-hosting/deployment/docker-compose
    primary: true
---

The CNA lists **3.140.0 through 3.227.2 inclusive** and **4.0.0 through 4.105.0 inclusive** as affected. It identifies prototype pollution and requires an authenticated user with dataset-editing permission; this is not an unauthenticated entry point. L3 reflects a confirmed code-execution flaw in an AI observability platform, with cross-tenant consequences, rather than a confirmed mass breach.

The patch hardens nested field mapping and schema validation. Use the complete release rather than manually editing one mapping function. The cited disclosure does not establish a customer-data theft, a Langfuse Cloud compromise or its remediation status. December 30 is the public security-disclosure date; the maintenance releases preceded it on December 27.
