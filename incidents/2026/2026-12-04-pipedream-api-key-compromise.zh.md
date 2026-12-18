---
title: Pipedream 确认终端用户 API 密钥泄露，Perplexity 停用相关连接器
tags: [Pipedream, Perplexity, API 密钥, 供应链]
summary: Pipedream 在开发环境遭入侵后，又遭遇工作区邀请漏洞利用，部分用户的静态 API 密钥被盗。Connect 已恢复；Pipedream 恢复了导出工具，并提前停用 Workflows。通过受影响连接器提交过静态密钥的用户仍应轮换这些密钥。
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
- date: 2026年12月8日 04:32 UTC
  title: 修复复杂性使恢复估计进入重新评估
  body: Pipedream 称修复遇到额外复杂性，夜间工作将使团队能够确认或调整预期时间表。公司承诺于 12 月 8 日 12:00 PST（20:00 UTC）前公布时间进度，不是承诺在该时刻恢复。本条通知未重新确认此前 Connect 与 Workflows 的预计时间。
- date: 2026年12月8日 17:38 UTC
  title: 开始接收传入事件，订阅端投递仍暂停
  body: Pipedream 称自 15:58 UTC 起启动更多已部署触发器服务，现接收集成应用传入事件，但尚未向订阅的 webhook 或工作流发送事件。该通知不确认全面恢复、事件保留／重放保证或修订后的恢复期限。
- date: 2026年12月8日 20:46 UTC
  title: Connect 估计延至 PST 12 月 11 日，Workflows 时间另行通知
  body: Pipedream 现预计 Connect 于 12 月 11 日 17:00 PST，即 12 月 12 日 01:00 UTC 可用；Workflows 时间另行通知，此前随后 24 小时内的估计已被替代。额外架构、功能加固及验证延长了恢复过程；提供商仍认为被利用的问题已处置。这是估计，不代表服务恢复或凭据撤销完成。
- date: 2026年12月10日 18:48 UTC
  title: Pipedream 报告已预防性吊销凭据
  body: Pipedream 吊销了 Connect API 客户端密钥和 Pipedream 用户 API 密钥。公司称未发现这两类凭据在此次攻击中遭泄露的证据。
- date: 2026年12月10日 22:27 UTC
  title: Connect 恢复
  body: Pipedream 宣布 Connect 已可用，要求使用客户端密钥认证的客户轮换凭据。部分集成仍不可用或需要额外配置。
- date: 2026年12月14日
  title: Perplexity 将第三方连接器状态事件标为已解决
  body: 结案通知未说明各个由 Pipedream 提供支持的连接器是否重新启用。
- date: 2026年12月18日 00:06 UTC
  title: Pipedream 恢复 Workflows 导出并停用 Workflows
  body: 公司宣布恢复导出工具，将 Workflows 的停用时间从 2027 年 3 月 31 日提前，并称已发邮件告知 Workflows 客户后续步骤。
checklist:
- title: 在签发服务中轮换受影响的静态密钥
  hint: Perplexity 明确要求立即轮换通过 Pipedream 连接器提交的静态 API 密钥。使用签发服务的官方凭据管理功能吊销和替换密钥，再更新合法使用方。停用连接器不会使已复制的密钥失效。Pipedream 正要求供应商吊销受影响终端用户密钥；不能把提出要求视为吊销已完成。
- title: 核实通知并检查凭据使用记录
  hint: 使用既有 Pipedream 或 Perplexity 账户及联系渠道核实。Pipedream 已联系受影响客户；Perplexity 称已联系所有凭据受影响的客户。作为防御性后续措施，检查签发服务审计日志中异常的密钥使用，并向该服务报告发现。Pipedream 要求客户通知受影响终端用户，并正联系已知受影响供应商。若你运营相关集成，应将厂商通知与保存的终端用户密钥逐一核对，通过既有渠道通知用户，并确认签发服务已吊销密钥。未提供公开排查指标。
- title: 更新 Pipedream 凭据并核对集成状态
  hint: 在工作区的 API Clients 页面为使用客户端密钥认证的 Connect 客户端选择 Rotate secret，并在使用该客户端的每个环境中替换 PIPEDREAM_CLIENT_SECRET。旧版 REST API 用户需在账户设置中重新生成用户 API 密钥并替换旧值。CLI 可用后，对默认配置运行 pd login，对各命名配置分别运行 pd login -p <profile>，也可手工替换配置中的 api_key。使用私钥 JWT 的 Connect 客户端无需为此次吊销轮换。对照恢复指南检查客户端权限范围和各应用重新连接的要求。保留签发服务的审计日志及可用的 Connect 追踪记录。依赖 include_credentials 的应用应检查能否改用 Connect 代理。
- title: 导出 Workflows，并核对漏收或未投递的事件
  hint: 通过供应商提供的导出工具逐个项目下载 ZIP，检查 manifest.json 的警告，以及从未部署或超出导出限制而被跳过的工作流。导出指南规定每份归档最多包含 500 个工作流或 256 MB 内容。另行保存仍可取得的事件历史、数据和文件。在替代平台重建工作流、重新连接账户并输入新凭据。向事件源查询 12 月 4 日至 8 日间未到达的事件。对于此后由 webhook 触发器收到但未自动投递的事件，调用列出触发器事件的端点。每个触发器最多保留最近 100 条、最长 30 天。重放前核对下游状态，避免重复处理。
- title: 按 Perplexity 完整指引恢复 Slack 工作区访问
  hint: 若 Computer 无响应，由 Slack 管理员通过 https://www.perplexity.ai/rest/slackbot/install 重装。重装不会恢复频道成员关系。恢复单个频道时，可用 /invite @Computer、从频道应用标签添加，或在任务中提及 @Computer 后批准 Slack 提示。恢复多个频道时，在与 Computer 的私信中仅发送 !restore-channels，等待频道列表及预计耗时，再回复 OK 或说明排除哪些频道；回复前不会添加频道。系统每分钟最多添加 30 个频道，并报告成功及失败情况。每个人需自行恢复其所属频道，且须在 Perplexity 的 Connectors 下连接 Slack。若提示，应重新登录或在连接器设置中重新连接 Slack。受影响密钥仍需另行轮换。
sources:
- name: Pipedream 完整原始安全事件历史
  says: 12 月 4 日公开，12 月 5 日 20:22 UTC 发布初步发现，包括 12 月 2 日开发环境／代码访问、12 月 3 日另一个工作区邀请漏洞被利用、遏制、轮换及通知／吊销要求；12 月 6 日 17:49／18:10 UTC 补充 Connect／Workflows 预计恢复时间、继续加固及 OAuth Heartbeat 重启；20:42 UTC 重启内部 Connect 用量报告和追踪日志服务，全面恢复估计不变；12 月 7 日 04:19 UTC 继续恢复 Connect 操作执行后端，18:20 UTC 称订阅 webhook 仍未收到事件。12 月 8 日 04:32 UTC 将恢复时间置于重新评估，并承诺于 12 月 8 日 12:00 PST（20:00 UTC）前公布时间进度，不是恢复完成。
- name: Perplexity 第三方连接器完整事件历史
  says: 静态密钥恶意使用、立即轮换建议、已联系受影响客户及连接器停用，并区分保存在 Perplexity 的凭据和 OAuth 令牌。页面显示时刻已本地化，公开页面元数据提供 UTC 发布时间。
- name: Perplexity Slack 完整事件历史
  says: 公开页面元数据标明 12 月 4 日 23:59 UTC 确认部分客户的 Slack API 密钥遭访问，当时连接器停用；12 月 6 日 18:01 UTC 元数据标明 Slack 恢复通知，包含完整重装／频道／登录步骤。与另一公告同属 Perplexity 来源。
- name: Pipedream 12 月 8 日传入事件恢复更新
  says: 17:38 UTC 发布；15:58 UTC 起启动更多已部署触发器服务，现接收应用传入事件，但向订阅 webhook 和工作流发送事件仍暂停。与首项来源属于同一提供商及事件记录；未给出新恢复期限或保留／重放保证。
- name: Pipedream 12 月 8 日修订恢复估计
  says: 20:46 UTC 通知将 Connect 估计改为 12 月 11 日 17:00 PST，Workflows 时间另行通知。架构／功能改进及验证延长时间表；认为已处置被利用的问题，不等于已恢复服务。与此前通知属于同一提供商事件记录。
- name: Pipedream 12 月 18 日状态记录
  says: 结构化事件记录注明 Connect 恢复、凭据吊销、Workflows 导出恢复及提前停用的时间。
- name: Pipedream 服务恢复指南
  says: 说明凭据轮换、应用限制和触发器事件的补救措施。
- name: Pipedream Workflows 导出指南
  says: 说明按项目导出、清单警告以及不会随 ZIP 导出的内容。
---

Perplexity 确认集成凭据遭恶意使用。Pipedream 确认部分客户的终端用户密钥被攻破，未公布客户或终端用户人数。大范围的故障组件清单不能视为已证实的凭据窃取清单。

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

**12 月 8 日 04:32 UTC**，Pipedream 称修复遇到额外复杂性，夜间工作将使团队能够**确认或调整预期时间表**。公司承诺于 **12 月 8 日 12:00 PST（20:00 UTC）**前公布时间进度。这是下一次更新的期限，不是新的恢复期限，也不是确认延误至某个更晚时刻。此前 Connect 与 Workflows 的估计仍作为历史目标保留，等待重新评估；受影响密钥仍需轮换，恢复状态仍需核实。

**12 月 8 日 17:38 UTC**，Pipedream 报告自 **15:58 UTC** 起启动更多已部署触发器服务，现已**接收集成应用传入的事件**，但**尚未向订阅的 webhook 或工作流发送这些事件**。这是部分恢复，不代表触发器已端到端投递、保证事件保留或重放、公布新恢复期限，或已完成凭据撤销。承诺在 20:00 UTC 前提供的时程更新是另一事项；仍应轮换受影响密钥，并在重放任务前核实下游状态。

**12 月 8 日 20:46 UTC**，Pipedream 将此前 Connect 估计改为 **12 月 11 日 17:00 PST（12 月 12 日 01:00 UTC）**，并称 **Workflows 时间另行通知**；此前 Connect 后 24 小时内恢复 Workflows 的预期已不是当前计划。提供商称进一步架构及功能改进与验证延长了时间表，同时仍认为被利用的问题已处置。这是时间指引更新，不代表恢复完成、订阅事件已投递或每项被复制静态密钥已撤销。应继续轮换密钥，并确认实际可用后再恢复任务。

**Connect 与凭据恢复：** Pipedream 于 12 月 10 日 22:27 UTC 宣布 Connect 已恢复，早于此前预计时间。公司出于预防吊销了 Connect API 客户端密钥和 Pipedream 用户 API 密钥，并称未发现这两类凭据在此次攻击中遭泄露的证据。使用私钥 JWT 认证的 Connect 客户端无需为此次吊销轮换。仍需在各签发服务轮换经受影响连接器提交的静态密钥。Perplexity 于 12 月 14 日将其第三方连接器状态事件标为已解决，但结案通知未说明各个 Pipedream 连接器是否重新启用。

**Workflows 导出与迁移：** Pipedream 于 12 月 18 日 00:06 UTC 宣布恢复 [Workflows 导出工具](https://connect.pipedream.com/@/workflows-export)，将 Workflows 的停用时间从 2027 年 3 月 31 日提前。[此前的停用说明](https://pipedream.com/docs/workflows)称工作流会运行到 3 月底，实际恢复安排以最新事件公告为准。公司称已向 Workflows 客户发送后续步骤。导出文件保存已部署工作流的结构。迁移时需重新连接账户并输入新凭据，因为导出不含密钥值、已连接账户的凭据或 OAuth 令牌。

**补查投递：** 恢复指南称，约从 12 月 4 日 17:03 UTC 到 12 月 8 日 16:00 UTC，传入事件未到达 Pipedream。应查事件源的投递记录。之后由 webhook 触发器收到的事件不会自动补发，可按触发器查询仍保留的事件。
