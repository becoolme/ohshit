---
title: Meilisearch Cloud 确认 master key 被盗，恢复写入须先轮换
tags: [Meilisearch, 云服务, 凭据, 数据泄露]
summary: Meilisearch 确认内部资料被导出，包括 Cloud 项目的 master key，全部项目转为只读，搜索仍可用。恢复写入须轮换 master key 并更换因此失效的 Meilisearch API key；厂商明确排除外部嵌入服务密钥泄露。
splash: Meilisearch Cloud 项目运营方及集成；全部项目进入只读模式，尚未公布实际受影响项目数。
wipe: 协调 Cloud master key 轮换，更换失效的 Meilisearch API key 并验证写入；外部嵌入服务密钥被排除。
inTheWildNote: Meilisearch 确认内部系统遭未授权访问，Cloud master key 被导出。
cves: []
fixed: []
timeline:
  - date: 2026年12月31日 18:59 UTC
    title: 厂商披露 master key 被导出及 Cloud 写入限制
    body: 事件公告称当晚发现内部未授权访问，已阻断已知来源。全部项目正转为只读，仍允许搜索；恢复写入需要客户采取行动轮换 master key。调查继续，未给出完成时刻或受影响项目数。
checklist:
  - title: 通过核实渠道协调各 Cloud 项目的轮换
    hint: 阅读 https://status.meilisearch.com/en/incident/1171339?mp=true 及项目专属指引。事件要求轮换 master key 才能恢复写入。Cloud 专属重置文档说明用户不直接控制该密钥，应联系支持。通过既有 Cloud 支持界面、Pylon 或 support@meilisearch.com 协调适用的 Cloud 重置；自托管重启命令属于另一套流程。
  - title: 更换重置后失效的 Meilisearch API key
    hint: 厂商重置文档称 master key 重置会使所有 Meilisearch API key 失效，Cloud 会自动生成新的默认密钥。取得替代默认密钥，重新创建所需自定义 API key，并更新使用它们的应用、工作进程及秘密存储；日常操作使用适当限权的密钥。恢复积压变更前，确认旧凭据失效，新的获授权搜索／写入能成功；只重置 master key 不会自动更新集成。
  - title: 区分 Cloud 凭据与嵌入服务凭据
    hint: 事件明确排除嵌入密钥，包括为 OpenAI 或其他嵌入服务配置的 API key，并称无需因本事件轮换。这些服务商凭据与 Cloud master key 重置后失效的 Meilisearch API key 不同。分别核对两类清单，不要借排除项继续使用已失效的 Meilisearch 凭据。
  - title: 保留活动记录并跟踪范围及恢复
    hint: 保留事件通知、可用项目／应用日志及密钥变更记录，通过核实的支持渠道询问项目专属暴露及可疑操作。只读期间阻止新增／更新文档及修改设置，但不阻止搜索；关注索引积压，并在轮换后验证写入已恢复。厂商未给出最终资料清单、项目／客户总数、技术根因或完整恢复报告；只读不能证明遏制前没有资料被复制。
sources:
  - name: Meilisearch Cloud 原始事件详情
    says: 12 月 31 日 18:59 UTC 确认内部访问及 Cloud 项目 master key 被导出，称已阻断访问，全部项目转为只读但仍可搜索，要求轮换 master key，排除嵌入服务密钥，并列出支持渠道；调查仍在继续。
  - name: Meilisearch 官方 Cloud 及自托管 master key 重置文档
    says: Cloud 章节要求联系支持更换 master key，说明重置会使全部 API key 失效，并自动生成新的默认密钥；自托管重启操作是另一条路径。
  - name: Meilisearch 官方 master key 与 API key 文档
    says: 说明 master key 控制权限、API key 管理和限权，以及重置会使现有 API key 失效。用于区分凭据类型，不作为软件版本漏洞证据。
---

Meilisearch 于 **12 月 31 日 18:59 UTC** 发布公告，确认外部用户访问内部系统并导出资料，包括 **Meilisearch Cloud 项目的 master key**。状态历史将事件归于 1 月 1 日，但原始创建时刻确立首次披露日为 12 月 31 日。已确认的高权限 Cloud 凭据被盗支持评为 L4。公告未给出受影响项目／客户数，也未识别漏洞软件版本或 CVE。

厂商称已识别来源并阻断未授权访问。作为预防措施，**全部项目正转为只读**：阻止新增文档、更新文档及修改设置，搜索不受阻止。全部项目的遏制范围并不是实际遭数据访问的项目数量。公告未量化其他内部被盗资料，也未确定个别项目文档是否被复制。

恢复写入需要采取行动轮换 master key。厂商 Cloud 重置文档要求联系支持，自托管重启指令属于另一套流程。应通过核实支持渠道协调适用的 Cloud 重置，并更换因此失效的 Meilisearch API key。新的默认密钥会自动生成，但应用秘密和所需自定义密钥仍须更新并验证。

Meilisearch 明确表示**外部嵌入服务 API key 未泄露**，包括为 OpenAI 等嵌入服务配置的密钥，无需因本事件轮换。此排除项针对服务商凭据，不是 master key 重置后失效的 Meilisearch API key。调查及更新仍在继续，阻断访问声明或只读运行都不代表最终取证及全部客户恢复完成。本文描述 Cloud 事件，不能据此认定自托管部署也遭入侵。
