---
title: Pipedream 确认终端用户 API 密钥泄露，Perplexity 停用相关连接器
tags: [Pipedream, Perplexity, API 密钥, 供应链]
summary: Pipedream 报告 12 月 2 日开发环境／代码遭访问，另一个邀请漏洞于 3 日被用于窃取静态密钥及调用第三方系统。公司正要求吊销密钥，目标于 12 月 9 日 01:00 UTC 恢复 Connect，随后 24 小时内恢复 Workflows；OAuth Heartbeat 已重启。Perplexity 确认 Slack 密钥遭访问：Slack 已恢复，Pipedream 连接器仍停用。应轮换受影响静态密钥。
splash: 通过受影响 Pipedream 客户集成保存 API 密钥的终端用户，包括 Perplexity Computer 连接器用户。
wipe: 在密钥签发服务中轮换通过受影响连接器提交的静态 API 密钥，核实通知并检查凭据活动。
inTheWildNote: Perplexity 检测到存放在 Pipedream 的静态密钥被恶意使用。
cves: []
fixed: []
timeline:
- date: 2026年12月2日
  title: 攻击者访问开发环境及代码副本
  body: 12 月 5 日初步报告将检测、遏制及第一个漏洞的缓解均定在当天。
- date: 2026年12月3日
  title: 另一个邀请漏洞暴露工作区密钥
  body: Pipedream 称攻击者加入少量工作区，提取部分静态 API 密钥，并代表部分终端用户调用第三方系统。公司称当日缓解漏洞、移除已知攻击访问、阻断请求、大范围轮换凭据并聘请外部取证专家。
- date: 2026年12月4日
  title: 停用服务并披露 API 密钥泄露
  body: Pipedream 于 17:27 UTC 公开事件，21:37 UTC 确认终端用户密钥被攻破。Perplexity 于 18:40 UTC 报告静态密钥被恶意使用，要求立即轮换，并停用 Pipedream 连接器。
- date: 2026年12月4日 23:59 UTC
  title: Perplexity 确认 Slack 密钥遭访问
  body: 少量客户的 Slack API 密钥遭访问。Perplexity 正与 Slack 协作，Slack for Computer 仍停用；这并非恢复完成公告。
- date: 2026年12月5日 02:03 UTC
  title: Perplexity 称已联系受影响客户
  body: 第三方连接器更新称，已联系所有凭据受影响的客户。Pipedream 连接器仍停用。
- date: 2026年12月5日 20:22 UTC
  title: 初步调查区分两个漏洞，并要求吊销密钥
  body: Pipedream 说明 12 月 2、3 日入侵、12 月 4 日额外可疑尝试、持续停用，以及要求客户通知受影响终端用户、要求供应商吊销相关终端用户密钥。恢复及更广泛修复仍未完成。
- date: 2026年12月6日 17:49 UTC
  title: Pipedream 公布恢复目标，并继续加固
  body: 公司称已修复被利用的外围安全问题，但更广泛修复及架构调整仍在进行。Connect 目标于 12 月 8 日 17:00 PST（12 月 9 日 01:00 UTC）恢复，Workflows 随后 24 小时内恢复。这些是预计时间，不是恢复完成公告。
- date: 2026年12月6日 18:01 UTC
  title: Perplexity 公布 Slack 恢复及工作区操作指引
  body: Perplexity 称 Slack 于美国东部时间 12 月 4 日晚重新启用其应用，Slack for Computer 及 Slack 连接器现已可用。部分工作区需重装、恢复频道或重新登录；Pipedream 连接器仍单独停用。
- date: 2026年12月6日 18:10 UTC
  title: 供应商公告 OAuth Heartbeat 已于更早时刻重启
  body: 公司现已明确实际重启时刻为 12 月 6 日 02:41 UTC，早于本条通知。Pipedream 称维护、刷新及验证 OAuth 连接的服务已重新运行，集成应用将再次收到来自 Pipedream 系统的请求。公司重申 Connect 及 Workflows 恢复目标；这不代表全面恢复或密钥吊销全部完成。
- date: 2026年12月6日 20:42 UTC
  title: 内部用量报告及追踪日志服务重启
  body: Pipedream 称已重启为 Connect 客户提供用量报告及追踪日志的内部服务。公司重申 Connect 目标于 12 月 8 日 17:00 PST／12 月 9 日 01:00 UTC 恢复，Workflows 随后 24 小时内恢复。这是部分服务恢复，不是 Connect 全面可用或历史日志完整性的声明。
- date: 2026年12月7日 04:19 UTC
  title: 继续恢复支持 Connect 操作执行的后端服务
  body: Pipedream 称正将更多支持 Connect 操作执行的后端服务上线。Connect 仍目标于 12 月 8 日 17:00 PST／12 月 9 日 01:00 UTC 恢复，Workflows 随后 24 小时内恢复。这是进一步部分恢复，不是面向客户的 Connect 重新开放。
- date: 2026年12月7日 18:20 UTC
  title: 触发器后端较早启动，订阅 webhook 仍未收到事件
  body: Pipedream 称，部分支持触发器调用和事件发出的后端服务自 12 月 6 日 03:12 UTC 开始上线，但仍未向订阅的 webhook 发出这些事件。Connect 和 Workflows 目标不变；本条公告不是客户侧触发器恢复通知。
checklist:
- title: 在签发服务中轮换受影响的静态密钥
  hint: Perplexity 明确要求立即轮换通过 Pipedream 连接器提交的静态 API 密钥。使用签发服务的官方凭据管理功能吊销和替换密钥，再更新合法使用方。停用连接器不会使已复制的密钥失效。Pipedream 正要求供应商吊销受影响终端用户密钥；不能把提出要求视为吊销已完成。
- title: 核实通知并检查凭据使用记录
  hint: 使用既有 Pipedream 或 Perplexity 账户及联系渠道核实。Pipedream 已联系受影响客户；Perplexity 称已联系所有凭据受影响的客户。作为防御性后续措施，检查签发服务审计日志中异常的密钥使用，并向该服务报告发现。Pipedream 要求客户通知受影响终端用户，并正联系已知受影响供应商。若你运营相关集成，应将厂商通知与保存的终端用户密钥逐一核对，通过既有渠道通知用户，并确认签发服务已吊销密钥。未提供公开排查指标。
- title: 确认恢复后再恢复依赖任务
  hint: 跟踪下方原始事件页面。Pipedream 目标于 12 月 9 日 01:00 UTC 恢复 Connect，随后 24 小时内恢复 Workflows；应确认实际可用后，再按正常恢复流程重试失败任务。OAuth Heartbeat 已重启，来自 Pipedream 系统的请求可能是预期活动，但不代表所有请求均正常或密钥已吊销。Perplexity 的 Pipedream 连接器仍停用，Slack 则有独立恢复流程。网页及应用中的 Computer 核心服务仍可用。Pipedream 的 20:42 UTC 更新称，支持 Connect 用量报告和追踪日志的内部服务已重启；可将现有记录与密钥签发服务审计日志结合检查，但不能假定历史记录完整或 Connect 已全面恢复。12 月 7 日 04:19 UTC 更新补充操作执行后端恢复，但全面恢复目标不变；应等待明确可用通知后再恢复依赖任务。 12 月 7 日 18:20 UTC 公告称，触发器调用／事件发出后端于 12 月 6 日 03:12 UTC 开始上线，但仍未向订阅 webhook 发出事件。不能将后端启动视为 webhook 已交付，也不能据此在核实恢复公告及下游状态前重放任务。
- title: 按 Perplexity 完整指引恢复 Slack 工作区访问
  hint: 若 Computer 无响应，由 Slack 管理员通过 https://www.perplexity.ai/rest/slackbot/install 重装。重装不会恢复频道成员关系。恢复单个频道时，可用 /invite @Computer、从频道应用标签添加，或在任务中提及 @Computer 后批准 Slack 提示。恢复多个频道时，在与 Computer 的私信中仅发送 !restore-channels，等待频道列表及预计耗时，再回复 OK 或说明排除哪些频道；回复前不会添加频道。系统每分钟最多添加 30 个频道，并报告成功及失败情况。每个人需自行恢复其所属频道，且须在 Perplexity 的 Connectors 下连接 Slack。若提示，应重新登录或在连接器设置中重新连接 Slack。受影响密钥仍需另行轮换。
sources:
- name: Pipedream 完整原始安全事件历史
  says: 12 月 4 日公开，12 月 5 日 20:22 UTC 发布初步发现，包括 12 月 2 日开发环境／代码访问、12 月 3 日另一个工作区邀请漏洞被利用、遏制、轮换及通知／吊销要求；12 月 6 日 17:49／18:10 UTC 补充 Connect／Workflows 预计恢复时间、继续加固及 OAuth Heartbeat 重启；20:42 UTC 重启内部 Connect 用量报告和追踪日志服务，全面恢复估计不变；12 月 7 日 04:19 UTC 继续将支持 Connect 操作执行的后端服务上线，目标时间不变。
- name: Perplexity 第三方连接器完整事件历史
  says: 静态密钥恶意使用、立即轮换建议、已联系受影响客户及连接器停用，并区分保存在 Perplexity 的凭据和 OAuth 令牌。页面显示时刻已本地化，公开页面元数据提供 UTC 发布时间。
- name: Perplexity Slack 完整事件历史
  says: 公开页面元数据标明 12 月 4 日 23:59 UTC 确认部分客户的 Slack API 密钥遭访问，当时连接器停用；12 月 6 日 18:01 UTC 元数据标明 Slack 恢复通知，包含完整重装／频道／登录步骤。与另一公告同属 Perplexity 来源。
---

已确认的集成凭据恶意使用支持评为 L4。Pipedream 确认部分客户的终端用户密钥被攻破，未公布客户或终端用户人数。大范围的故障组件清单不能视为已证实的凭据窃取清单。

Perplexity 称保存在自身平台的数据及凭据未被攻破，目前没有迹象表明用户 OAuth 令牌受影响。这些说明不能否定 Pipedream 中静态密钥遭滥用。Pipedream 的初步调查现已描述两个入口，但完整范围及最终修复仍在调查，尚未公布 CVE、干净发布版本或赔付。

Pipedream 的 12 月 5 日初步报告，在此前“12 月 3 日获悉工作区事件”的叙述之外，补充了更早的开发环境入侵。公司将开发环境及部分代码副本遭访问定为 **12 月 2 日**，并称当天发现、遏制及缓解该漏洞。**另一个 Workspace Invitation 邀请漏洞**让攻击者于 12 月 3 日加入少量工作区，窃取部分静态 API 密钥，并代表部分终端用户调用第三方系统。Pipedream 称既有日志帮助识别了具体受影响客户。公司没有称代码副本直接导致第二次入侵，也没有说所有工作区或密钥均遭暴露。

针对 12 月 3 日，Pipedream 称已缓解邀请漏洞、从这些工作区移除全部已知攻击访问、阻断可疑请求，并大范围轮换凭据。12 月 4 日又发现试图恢复访问的可疑活动，随后预防性停用服务以实施更广泛修复。公司认为攻击速度、规模和手法与使用智能体框架的攻击一致；这是其判断，不是对具体框架或攻击者的识别。

Pipedream 已联系已知受影响客户及供应商，要求客户通知受影响终端用户，并主动要求供应商吊销相关终端用户 API 密钥。这些要求不能证明每位终端用户均已收到通知，或每把被复制的密钥均已吊销。完整服务恢复仍未完成，更广泛修复仍在进行；已报告的缓解不等于最终安全验证。

**12 月 6 日恢复更新：** Pipedream 于 17:49 UTC 称，攻击者利用的外围安全问题已修复，但继续处理其他威胁并调整架构。Connect 的恢复目标是 **12 月 8 日 17:00 PST，即 12 月 9 日 01:00 UTC**，Workflows 随后 24 小时内恢复。18:10 UTC，公司报告已重启维护、刷新及验证 OAuth 连接的 **OAuth Heartbeat**。来自 Pipedream 系统的请求因此可能再次出现；这既非全面恢复，也不能证明已复制的静态密钥已失效。

Perplexity 的 **12 月 6 日 18:01 UTC** Slack 通知称，Slack 已于美国东部时间 12 月 4 日晚重新启用其应用。Slack for Computer 及 Slack 连接器已恢复，但部分工作区需重装、恢复频道，并重新登录或重新连接。应遵循上方完整步骤。这与 Perplexity 仍停用的 Pipedream 连接器不同，也不取代静态密钥轮换或证明最终取证已完成。

**12 月 6 日 20:42 UTC**，Pipedream 报告已重启支持 **Connect 用量报告及追踪日志**的内部服务，Connect 及 Workflows 恢复估计不变。这是另一项部分恢复进展，不能证明面向客户的 Connect 已全面可用、历史追踪记录均完整，或凭据吊销和取证已完成。

**12 月 7 日 04:19 UTC**，Pipedream 称正将更多支持 **Connect 操作执行**的后端服务上线。Connect 仍目标于 **12 月 8 日 17:00 PST／12 月 9 日 01:00 UTC** 恢复，Workflows 随后 24 小时内恢复。这是另一项后端恢复进展，不是面向客户的 Connect 或每个依赖连接器均重新开放的公告；受影响静态密钥仍需吊销。

供应商已明确，OAuth Heartbeat 实际于 **12 月 6 日 02:41 UTC** 重启；**18:10 UTC** 是公告时刻。对照自己的日志核实预期 OAuth 维护活动时，应使用较早的实际时刻，并继续调查无关的可疑请求。这不代表全面恢复或静态密钥吊销完成。

**12 月 7 日 18:20 UTC**，Pipedream 称，部分支持触发器调用及事件发出的后端自 **12 月 6 日 03:12 UTC** 开始上线，但**仍未向订阅的 webhook 发出这些事件**。Connect 及 Workflows 恢复目标不变。后端启动不等于实际 webhook 交付，重放任务前应核实最新恢复公告及下游状态。
