---
title: Meilisearch Cloud confirms master-key theft and requires rotation to restore writes
level: 4
date: 2026-12-31
tags: [Meilisearch, cloud, credentials, data breach]
summary: Meilisearch confirms internal data exfiltration including Cloud project master keys, and puts all projects in read-only mode while search remains available. Restore writes through master-key rotation and replace invalidated Meilisearch API keys; the vendor excludes external embedding-provider keys from this leak.
splash: Meilisearch Cloud project operators and integrations; all projects enter read-only mode, with no published affected-project count.
wipe: Arrange Cloud master-key rotation, replace invalidated Meilisearch API keys and verify writes; external embedding-provider keys are excluded.
inTheWild: 'yes'
inTheWildNote: Meilisearch confirms unauthorized internal access and Cloud master-key exfiltration.
cves: []
fixed: []
timeline:
  - date: Dec 31, 2026, 18:59 UTC
    title: Vendor discloses master-key exfiltration and Cloud write restrictions
    body: The incident notice says unauthorized internal access was detected that evening and the known source was blocked. All projects are being put in read-only mode; search requests remain allowed. Restoring writes requires customer action to rotate the master key. Investigation continues, without a completion time or affected-project count.
checklist:
  - title: Arrange rotation for each Cloud project through a verified channel
    hint: Read https://status.meilisearch.com/en/incident/1171339?mp=true and your individual project instructions. The incident requires master-key rotation to restore writes. The Cloud-specific reset guide directs users to support because users do not directly control this key. Use your existing Cloud support interface, Pylon or support@meilisearch.com to coordinate the applicable Cloud reset; self-hosted restart commands are a separate procedure.
  - title: Replace Meilisearch API keys invalidated by the reset
    hint: The vendor reset guide says a master-key reset invalidates all Meilisearch API keys and Cloud automatically generates new default keys. Obtain the replacement default keys, recreate required custom API keys and update applications, workers and secret stores that use them. Use appropriately restricted keys for normal operations. Confirm old credentials fail and new authorized search/write operations work before resuming queued changes; a master-key reset alone does not update your integrations.
  - title: Separate Cloud credentials from embedding-provider credentials
    hint: The incident expressly excludes embedding keys, including API keys configured for OpenAI or other embedding providers, and says they need no rotation for this incident. Those provider credentials are different from the Meilisearch API keys invalidated by a Cloud master-key reset. Reconcile both inventories without treating the exclusion as a reason to keep invalidated Meilisearch credentials.
  - title: Preserve activity records and track scope and recovery
    hint: Retain your incident notice, available project/application logs and key-change records; ask verified support about project-specific exposure and suspicious operations. Adding/updating documents and updating settings are blocked during read-only mode, while searches are not blocked. Monitor indexing backlogs and verify restored writes after rotation. The vendor gives no final data inventory, project/customer total, technical root cause or completed recovery report; read-only mode does not establish that no data was copied before containment.
sources:
  - name: Meilisearch Cloud original incident detail
    url: https://status.meilisearch.com/en/incident/1171339?mp=true
    primary: true
    says: December 31 at 18:59 UTC, confirms internal access and exfiltrated Cloud project master keys, claimed access blocking, all-project read-only mode, allowed searches, required master-key rotation, embedding-provider-key exclusion and support routes. Investigation remains ongoing.
  - name: Meilisearch official Cloud and self-hosted master-key reset guide
    url: https://www.meilisearch.com/docs/resources/self_hosting/security/resetting_master_key
    primary: true
    says: The Cloud section directs users to support for master-key changes, says resetting invalidates all API keys and Cloud generates new default keys. Self-hosted restart instructions are a separate path.
  - name: Meilisearch official master-key and API-key documentation
    url: https://www.meilisearch.com/docs/resources/self_hosting/security/master_api_keys
    primary: true
    says: Explains master-key control, API-key management and limited API-key permissions; a reset invalidates existing API keys. Used for credential distinctions, not as evidence of a software-version vulnerability.
---

Meilisearch's **December 31, 18:59 UTC** notice confirms that an external user accessed internal systems and exfiltrated data including **Meilisearch Cloud project master keys**. The status history groups the event under January 1, but the original creation timestamp establishes the December 31 disclosure date. Confirmed theft of these powerful Cloud credentials warrants L4. The notice gives no affected-project or customer count and does not identify a vulnerable software version or CVE.

The vendor says it identified the source and blocked unauthorized access. As a precaution, it is putting **all projects in read-only mode**: adding documents, updating documents and changing settings are blocked; searches are not. The all-project containment scope is not a count of projects whose data was accessed. The notice does not quantify other internal data taken or establish whether particular project documents were copied.

Restoring write access requires action to rotate the master key. The vendor's Cloud reset guide directs customers to support; its self-hosted relaunch instructions are a separate procedure. Coordinate the applicable Cloud reset through verified support and replace the Meilisearch API keys it invalidates. New default keys are generated automatically, but application secrets and required custom keys still need attention and validation.

Meilisearch explicitly says **external embedding-provider API keys were not leaked**, including keys configured for OpenAI or other embedding providers, and need not be rotated for this incident. That exclusion concerns provider credentials, not the Meilisearch API keys invalidated by a master-key reset. Investigation and updates continue; neither the containment claim nor read-only operation establishes final forensics or completed customer recovery. This entry covers the Cloud incident and does not establish a breach of self-hosted deployments.
