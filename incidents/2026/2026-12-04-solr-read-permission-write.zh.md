---
title: Solr 只读角色可触达索引写入及破坏性复制操作
tags: [Apache Solr, 授权, 搜索]
summary: Solr 基于规则的授权把两个可写处理器错误地映射为 read 权限。受影响部署须使用预定义 read 权限并存在只读角色；提取路径还需启用相应模块和处理器。Apache 建议升级至 9.11.0 或 10.1.0。所引公告尚未证实在野攻击。
splash: 使用 RuleBasedAuthorizationPlugin 及只读角色的 Solr 6.0.0–9.10.1 或 10.0.0；提取路径还需启用相应处理器。
wipe: 升级至 Solr 9.11.0 或 10.1.0；暂时仅向完全可信用户授予预定义 read 权限，并验证实际授权。
inTheWildNote: Apache 描述可复现的授权失败，未确认正在发生的攻击。
cves:
  - name: read 权限可执行写操作
    description: 错误权限映射使只读角色可修改复制状态，或通过已启用的提取处理器写入索引。
fixed:
  - product: Apache Solr 9.x
  - product: Apache Solr 10.x
timeline:
  - date: 2026年12月4日 23:08 UTC
    title: Apache 发布 oss-security 公告
    body: 邮件列出受影响版本、三个授权前提及两条问题记录；时间戳明确给出 UTC 偏移。
  - date: 2026年12月5日
    title: Apache 网站列出修复版本
    body: 安全页面建议 9.11.0 和 10.1.0，Apache CNA 记录亦于当日发布；晚于 12 月 4 日的公开邮件通知。
checklist:
  - title: 检查授权配置及可访问的处理器
    hint: 由具有 security-edit 权限的管理员打开 Admin UI > Security，检查 Security Settings、Roles 和 Permissions。核对是否使用 RuleBasedAuthorizationPlugin、权限列表是否依赖预定义 read 权限，以及是否有角色仅获 read 而无 update 或 collection-admin-edit；Apache 公告要求三者同时成立。单独检查 /solr/{core}/replication，不能以 Collections API 的结果代替。提取路径另需启用 extraction 模块，并在 core 上配置 /update/extract；仅看到 /update 被拒绝，不能证明提取路径也受保护。
  - title: 升级受影响部署
    hint: 将实际部署版本与 6.0.0 至 9.10.1、10.0.0 的受影响范围比较，按部署情况规划升级至 9.11.0 或 10.1.0。版本取自当前厂商安全页面，不能把较早的问题解决日期或较晚的 CVE 发布日期当作修复版本。
  - title: 升级准备期间收紧 read 权限
    hint: Apache 的临时方案是调整权限列表，仅向完全可信用户授予预定义 read 权限；若业务刻意区分不完全可信的读者，此方案可能难以实施。在 Security > Permissions 中明确保留可信角色分配；角色留空会在允许匿名访问时把权限授予匿名用户。改动后逐一验证相关角色和处理器的实际访问；只撤销更高权限，仍会留下错误的 read 映射。
  - title: 不损坏生产数据地验证写入限制
    hint: 在隔离测试 core 上验证，修复后只读角色不能改变复制状态或通过 /update/extract 写入索引，预期写入者仍能正常工作。问题记录描述索引覆盖、快照删除、复制中断和文档注入，不要在真实索引或备份上执行破坏性命令。这些是能力验证，不是已公布的攻击指标，也不能证明已经被入侵。
sources:
  - name: Apache Solr 安全公告及修复版本
    says: 12 月 5 日条目列出受影响版本、三个授权前提、9.11.0／10.1.0 修复及仅向可信用户授权的临时措施。
  - name: Apache 原始 oss-security 邮件
    says: 公开邮件时间为 12 月 4 日 23:08:58 +0000，涉及相同 CVE 和问题批次、版本及缓解措施。
  - name: Apache SOLR-18225 复制授权问题
    says: per-core 复制将状态修改命令映射为 read，与 Collections API 不同；描述索引覆盖、快照删除和复制中断。问题创建及解决日期不作公开披露日期。
  - name: Apache SOLR-18228 提取授权问题
    says: 提取处理器允许只读用户写索引；需开启认证／授权、提取模块和处理器。无模式配置可通过模式修改放大影响。
  - name: Apache CNA 记录
    says: 12 月 5 日发布，确认版本范围及 important 严重性，未给出数值 CVSS；引用厂商邮件。
  - name: Apache Solr Security UI 参考指南
    says: 给出管理员 Security Settings、Roles 和 Permissions 面板；角色留空会把权限授予匿名用户，除非已禁止匿名访问。
---

CVE-2026-48963 涉及 Apache Solr 的两个错误授权映射。读者可执行修改状态的复制命令，或在提取处理器开启时注入索引文档。复制问题描述了覆盖真实索引、删除快照及停止复制的能力。主流搜索平台的授权失效支持评为 L3；所引来源未证实在野利用或受害者人数。

影响取决于权限配置，不能仅凭 Solr 服务可访问便认定受影响。Apache 要求使用 RuleBasedAuthorizationPlugin、依赖其预定义 read 权限，并存在仅获 read 而无更高写入／管理权限的角色。提取案例还需相应模块及 per-core 处理器，无模式配置另可能改变 schema；这不代表未认证远程代码执行。

公开邮件通知日期为 12 月 4 日，网站及 CNA 发布日期为 12 月 5 日。问题记录中较早的创建和解决日期属于开发元数据，不能证明记录在那些日期已公开。本次升级及临时权限限制适用于同一 CVE 批次，两条问题记录不拆为两个事件。
