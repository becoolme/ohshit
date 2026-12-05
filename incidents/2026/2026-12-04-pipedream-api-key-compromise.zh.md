---
title: Pipedream 确认终端用户 API 密钥泄露，Perplexity 停用相关连接器
tags: [Pipedream, Perplexity, API 密钥, 供应链]
summary: Pipedream 确认部分客户的终端用户 API 密钥被攻破，服务仍停用。Perplexity 检测到所存静态密钥被恶意使用，要求立即轮换，并确认部分客户的 Slack 密钥遭访问；完整范围及恢复仍待确认。
splash: 通过受影响 Pipedream 客户集成保存 API 密钥的终端用户，包括 Perplexity Computer 连接器用户。
wipe: 在密钥签发服务中轮换通过受影响连接器提交的静态 API 密钥，核实通知并检查凭据活动。
inTheWildNote: Perplexity 检测到存放在 Pipedream 的静态密钥被恶意使用。
cves: []
fixed: []
timeline:
- date: 2026年12月3日
  title: Pipedream 获悉事件
  body: 后续声明称启动响应、遏制及外部取证；未披露入侵起点。
- date: 2026年12月4日
  title: 停用服务并披露 API 密钥泄露
  body: Pipedream 于 17:27 UTC 公开事件，21:37 UTC 确认终端用户密钥被攻破。Perplexity 于 18:40 UTC 报告静态密钥被恶意使用，要求立即轮换，并停用 Pipedream 连接器。
- date: 2026年12月4日 23:59 UTC
  title: Perplexity 确认 Slack 密钥遭访问
  body: 少量客户的 Slack API 密钥遭访问。Perplexity 正与 Slack 协作，Slack for Computer 仍停用；这并非恢复完成公告。
- date: 2026年12月5日 02:03 UTC
  title: Perplexity 称已联系受影响客户
  body: 第三方连接器更新称，已联系所有凭据受影响的客户。Pipedream 连接器仍停用。
checklist:
- title: 在签发服务中轮换受影响的静态密钥
  hint: Perplexity 明确要求立即轮换通过 Pipedream 连接器提交的静态 API 密钥。使用签发服务的官方凭据管理功能吊销和替换密钥，再更新合法使用方。停用连接器不会使已复制的密钥失效。
- title: 核实通知并检查凭据使用记录
  hint: 使用既有 Pipedream 或 Perplexity 账户及联系渠道核实。Pipedream 已联系受影响客户；Perplexity 称已联系所有凭据受影响的客户。作为防御性后续措施，检查签发服务审计日志中异常的密钥使用，并向该服务报告发现。未提供公开排查指标。
- title: 确认恢复后再恢复依赖任务
  hint: 跟踪下方原始事件页面。Pipedream 仍离线，Perplexity 的 Pipedream 及 Slack Computer 连接器仍停用。按正常恢复流程检查失败的工作流和连接器任务后再重试。Perplexity 称网页及应用中的 Computer 核心服务仍可用。
sources:
- name: Pipedream 完整原始安全事件历史
  says: 12 月 3 日获悉，12 月 4 日公开及确认终端用户密钥被攻破；遏制、取证、客户联系及持续停用。
- name: Perplexity 第三方连接器完整事件历史
  says: 静态密钥恶意使用、立即轮换建议、已联系受影响客户及连接器停用，并区分保存在 Perplexity 的凭据和 OAuth 令牌。页面显示时刻已本地化，公开页面元数据提供 UTC 发布时间。
- name: Perplexity Slack 完整事件历史
  says: 公开页面元数据标明 12 月 4 日 23:59 UTC 确认部分客户的 Slack API 密钥遭访问，连接器持续停用；与另一公告同属 Perplexity 来源。
---

已确认的集成凭据恶意使用支持评为 L4。Pipedream 确认部分客户的终端用户密钥被攻破，未公布客户或终端用户人数。大范围的故障组件清单不能视为已证实的凭据窃取清单。

Perplexity 称保存在自身平台的数据及凭据未被攻破，目前没有迹象表明用户 OAuth 令牌受影响。这些说明不能否定 Pipedream 中静态密钥遭滥用。完整范围、入侵方式及最终修复仍在调查，尚未公布 CVE、干净发布版本或赔付。
