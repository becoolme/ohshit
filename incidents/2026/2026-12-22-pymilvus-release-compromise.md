---
title: Malicious PyMilvus builds were published through the official release pipeline
level: 4
date: '2026-12-22'
updated: '2026-12-23'
tags: [PyMilvus, PyPI, supply chain, credentials]
ecosystems: [python]
summary: PyMilvus 3.0.6 and TestPyPI 3.1.0rc122 carried code that failed before sending data. The maintainer now recommends verified 3.0.7 for Milvus 3.0 on Python 3.9+. Earlier guidance used clean 3.0.5. Remove affected pins, direct URLs and cached builds.
splash: Developers and CI, containers or services that installed PyMilvus 3.0.6 or TestPyPI 3.1.0rc122, especially if imported.
wipe: Remove affected builds/URLs. For Milvus 3.0 on Python 3.9+, install 3.0.7, verify and rebuild; purge caches and review/rotate reachable credentials.
inTheWild: 'yes'
inTheWildNote: Two malicious builds were published. Credential theft has not been confirmed.
fixed:
- product: PyMilvus for Milvus 3.0 (Python 3.9+)
  version: 3.0.7
  status: Maintainer-verified security replacement
- product: PyMilvus
  version: 3.0.5
  status: Verified clean rollback in earlier guidance
timeline:
- date: 'Dec 22, 2026, 07:06 UTC'
  title: Altered source reaches the default branch
  body: StepSecurity traces a TestPyPI build to the altered commit in the official repository.
- date: 'Dec 22, 2026, 07:24 UTC'
  title: Official workflow publishes 3.0.6 to PyPI
  body: Socket independently examined the affected source distribution. The source change was reverted at about 07:25 UTC, while the package remained available.
- date: 'Dec 22, 2026, 07:50–08:02 UTC'
  title: Malicious versions removed from the registries
  body: StepSecurity records PyPI removal between 07:50 and 07:59 UTC, and maintainer confirmation about both registries at 08:02 UTC.
- date: 'Dec 22, 2026, 09:11 UTC'
  title: Maintainer confirms credential rotation and publication approval
  body: The project reports rotating sre-ci-robot credentials and requiring a designated maintainer to approve PyPI publication. This does not clean installed copies.
- date: 'Dec 23, 2026, 04:17 UTC'
  title: Maintainer publishes verified security replacement 3.0.7
  body: The release targets Milvus 3.0 with Python 3.9 or later. The maintainer verified wheel and source artifacts, tightened publication controls and warns saved URLs/caches may remain.
checklist:
- title: Identify and replace the affected releases
  hint: Use pip show pymilvus or environment metadata without importing the package. Search lockfiles, dependency manifests, CI install logs, TestPyPI jobs and image inventories for 3.0.6 and 3.1.0rc122. Also check indirect dependencies. Remove affected version pins and direct download URLs, regenerate lockfiles with verified artifact hashes and purge mirrors/caches. For Milvus 3.0 on Python 3.9+, install pymilvus==3.0.7 from https://pypi.org/simple without cache, verify with pip show pymilvus and rebuild images/environments. The previously verified 3.0.5 rollback remains recorded; follow the matching server/runtime compatibility guidance.
- title: Hunt for the published indicators
  hint: >-
    Review CI and host logs from December 22 at 07:00 UTC. Block the known destination and investigate any
    requests to 131[.]162[.]125[.]176 port 8080 path /collect. Check pymilvus/__init__.py for the marker
    Supply chain injection: pymilvus package and SHA-256 4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef.
    Search build records for commit 89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be and branch sre-ci-robot/pymilvus:probe-inject.
    StepSecurity gives reported hashes cb09b05151f251c0daa552122b8e9a61922ff305102dc9ffdd46d9973daaed8d
    for the 3.0.6 wheel and c85afda291f2f942f4d6972b7085cfd04837abcb6c377c01f8c2f8b5096d98ab for the source distribution.
    The original reporter also lists TestPyPI 3.1.0rc122 wheel SHA-256 cb2b3a5202adb4697b5ec2b85310af81c3b7a9b9d92d815ec238005eefe99fc3
    and sdist SHA-256 cf5bc9b43dd522ab3daa7034a44003d08ca86b3e5ac217dbd1afbe562c30f607.
    A match alone does not prove credential theft.
- title: Review credentials exposed to affected processes
  hint: Preserve package, import and egress evidence. As a precaution, revoke or rotate cloud, source-control, CI and AI-tool credentials accessible to processes that imported an affected build. Check identity and service logs for unexpected activity. Ask the software owner about any related versions before widening the incident scope.
sources:
- name: Socket original source distribution analysis
  url: https://socket.dev/blog/pymilvus-compromise
  primary: true
  says: Confirms the malicious 3.0.6 source distribution, import trigger, public upload time and absence of the code from 3.0.5.
- name: StepSecurity original release investigation
  url: https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer
  primary: true
  says: Documents the affected PyPI and TestPyPI releases, repository timeline, failed sending behavior, indicators and rollback actions.
- name: Official PyMilvus release history on PyPI
  url: https://pypi.org/project/pymilvus/#history
  primary: true
  says: Previously listed clean 3.0.5; the linked live history now lists security replacement 3.0.7. The malicious 3.0.6 release remains absent.
- name: PyMilvus official release workflow record
  url: https://github.com/milvus-io/pymilvus/actions/runs/50999741587
  primary: true
  says: Shows the affected commit triggered a successful PyPI release workflow at 07:24 UTC.
- name: PyMilvus original report and maintainer response
  url: https://github.com/milvus-io/pymilvus/issues/4037
  primary: true
  says: Maintainer confirms credential rotation and release approval; reporter supplies TestPyPI hashes and warns about direct artifact URLs.
- name: PyMilvus 3.0.7 official security release notes
  url: https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7
  primary: true
  says: Verified replacement artifacts, Milvus/Python compatibility, import-job and repository review, stronger publishing controls and cache/direct-URL cleanup.
- name: PyPI official 3.0.7 release metadata
  url: https://pypi.org/project/pymilvus/3.0.7/
  primary: true
  says: Confirms publication of the 3.0.7 distribution; upstream security notes define the upgrade scope.
---

Socket found credential-harvesting code in PyMilvus **3.0.6**, the official Python SDK for Milvus. StepSecurity traced it to the project’s own publishing workflow and identifies TestPyPI **3.1.0rc122** as another affected build. Importing an affected build starts the malicious code. It targets environment variables and cloud, developer and automation credentials. StepSecurity found that the published code fails before transmitting data. The researchers did not establish confirmed credential theft, the number of affected installations or how the repository access was obtained.

PyPI no longer lists 3.0.6. At initial disclosure, both researchers identified **3.0.5** as clean and StepSecurity recommended that rollback. Removing a registry listing leaves possible copies in private mirrors, caches and built environments. The confirmed distribution through an official package channel supports L4.

The maintainer confirms **sre-ci-robot credentials were rotated and PyPI publication now needs designated-maintainer approval**. The original reporter warns that direct artifact URLs can remain usable after delisting. Check URL-based lockfiles as well as version pins; retain the rollback, cache purge and rebuild steps above. How account access was obtained remains unresolved.

On December 23 the maintainer released **3.0.7**, built from the unaffected 3.0 branch and verified against the source. This supersedes the earlier 3.0.5 rollback recommendation for **Milvus 3.0 with Python 3.9+**. The maintainer identified 16 CI jobs importing the SDK and reviewed seven days across 177 accessible repositories; these are internal review counts, not victim totals. It requested removal of remaining download URLs and Git objects, without claiming caches are gone.
