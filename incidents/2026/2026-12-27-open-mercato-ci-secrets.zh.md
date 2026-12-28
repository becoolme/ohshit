---
title: Open Mercato CI 入侵扩展至 GitHub App，凭据撤销仍未获确认
summary: StepSecurity 将 App 活动关联至七个库。首日四库暴露 32 项非空条目，另有 SSH 密钥；AWS／SSH 尝试失败。三项 Cezar 预览已发布，恶意代码尚未确认。工作流修改不证明凭据已撤销，应暂停更新并停用相关 App 安装。
splash: Open Mercato、Cezar、Loredesk 的维护者及用户，以及安装了 open-mercato-builder-stage 的代码库。
wipe: 停用相关 App 安装，撤销旧 App 密钥及暴露凭据；在遏制及发布审查获确认前暂停更新。
inTheWildNote: StepSecurity 确认恶意工作流将 CI 存储条目暴露到公开日志。
timeline:
  - date: 2026年12月26日 15:24–16:03 UTC
    title: Evals 及基础设施工作流尝试访问云和服务器
    body: 短暂 PR 修改工作流、暴露部署 SSH 密钥并尝试 AWS OIDC。直接推送及手动任务产生 17 次已核实 AWS 尝试，全部被拒绝；SSH 连接也失败。随后 PR 关闭、分支删除。
  - date: 2026年12月26日 16:12–16:14 UTC
    title: 三个代码库运行打印存储条目的工作流
    body: Open Mercato、Cezar 和 Loredesk 的 PR 在审查前运行修改后的工作流，约两分钟内关闭。分支删除后日志仍可访问。
  - date: 2026年12月26日 16:19–16:28 UTC
    title: Cezar CI 从攻击者 PR 发布三项预览版本
    body: cezar-cli、cezar-run 和 @open-mercato/cezar 发布带 npm provenance 的 0.22.0-pr3162.8764。PR diff 修改工作流而非包源码；发布产物尚未获完整审计。
  - date: 2026年12月26日 18:58 UTC
    title: StepSecurity 发出第一项事件警报
    body: 警报覆盖五个代码库的活动。检测本身不会撤销凭据或移除公开日志。
  - date: 2026年12月26日 19:45–19:46 UTC
    title: 第六个代码库运行变更后的载荷
    body: official-modules PR 66 使用不同日志标记及第三方运行器，随后未合并即关闭。StepSecurity 于 21:30 UTC 发出第二次警报。
  - date: 2026年12月26日 21:32 UTC
    title: 另有 Loredesk 正常发布
    body: StepSecurity 确认 0.8.3 来自正常发布工作流，源码变化看似常规开发，但明确尚未审计发布文件。
  - date: 2026年12月27日
    title: StepSecurity 发布调查及遏制建议
    body: 证据截止时间为 00:55 UTC。00:52 时六个代码库的攻击运行日志仍可由已登录 GitHub 用户下载。凭据轮换及下游滥用尚未确认。
  - date: 2026年12月27日 04:21–04:26 UTC
    title: GitHub App 活动触及第七个代码库
    body: open-mercato-builder-stage 向一个未公开名称的贡献者代码库推送工作流。读取完整机密上下文的尝试未启动任务；两项逐一指定名称的运行各有三项任务：无环境、integration 和 production；后两者均未受保护。一项请求 114 个名称，另一项请求八个重叠名称，其 production 日志对八项均显示 HIT；不能算作 122 个独立凭据。
  - date: 2026年12月27日
    title: 维护者确认收到报告并合并工作流修改
    body: StepSecurity 报告已收到确认，open-mercato 和 cezar 合并了可信发布及环境调整。机密迁移、删除旧副本和 npm 配置尚未确认完成；Cezar 预览发布改为默认试运行，可由仓库设置开启，而该设置未获检查。
  - date: 2026年12月28日 00:20 UTC
    title: 研究更新区分部分清理与访问撤销
    body: StepSecurity 补充 App 活动及维护者响应。open-mercato-infra 和 open-mercato-evals 返回 404，open-mercato 攻击运行已删除。cezar、loredesk、official-modules 及未命名 App 目标库的已登录日志检查仍返回下载重定向。凭据轮换和 App 访问方式仍未确认；资源消失不会撤销已复制的机密。
checklist:
  - title: 暂停更新并盘点相关包渠道
    hint: 在项目锁文件、全局 CLI 安装及桌面版本中检查 @open-mercato/*、cezar-cli、cezar-run 和 loredesk。暂停自动更新，保留此前已审查并固定的版本。维护者审查完成前，避开 cezar-cli、cezar-run 和 @open-mercato/cezar 的 0.22.0-pr3162.8764（标签 pr-3162）。在发布及签名凭据得到遏制前，暂停经 open-mercato/homebrew-tap 更新 Cezar 桌面应用。Provenance 或签名本身不证明代码已审查或安全。
  - title: 遏制账户并在签发方撤销凭据
    hint: 维护者应撤销相关会话、个人访问令牌及 OAuth 授权，停用相关 GitHub App 安装，取消恶意运行、禁用修改后的工作流，并检查该账户可写的所有组织。按实际暴露情况撤销 npm／容器发布令牌、云及部署凭据、发布 GitHub App 密钥、Apple／SignPath／Tauri 签名材料及部署 SSH 密钥。替换 App 私钥并删除旧钥；仅撤销维护者会话不会使其失效。应检查受影响任务能够读取的所有凭据。标识符及空条目不是需要轮换的凭据。
  - title: 核查六个已命名代码库及新增 App 安装
    hint: 核查 open-mercato/open-mercato PR 14416（fa3daa19c83d5359c19223accbb87f86b59ed761）、open-mercato/cezar PR 3162（de196e6108e187f6551861840a32bef6ab9b4fed）、loredesk/loredesk PR 223（ee238a749279082f750e27804a2e7a2df4335e9e）、open-mercato/official-modules PR 66（61cfed02a2b01847350234345cc44aee75904f75）、open-mercato/open-mercato-infra PR 4（b7ae1515edcbbc509781a1c5426466155665f29a），以及 open-mercato/open-mercato-evals PR 5 和直接推送（34897e40951f4de47146ee79b9ef5193b34258ba、6ef1c916d4638e1b534b5bf7b2010e8f1fbf6663、7def3dd496fbd2e04d16993d455e416979cff56c）。被盗维护者账户 pat-lewczuk 是受害身份，不能据此归因攻击者。单个匹配不足以确认下游失陷。
  - title: 检查已删除工作流、分支及行为标记
    hint: 检查 .github/workflows/ci-metrics.yml（ci metrics、repo_metrics、collect）、.github/workflows/ci-runner-check.yml、evals.yml、preview.yml，分支 ci/metrics-check、ci/evals-runner-env-check、ci/preview-runner-env-check，以及标签 ci-ref-check。搜索标记 S_<NAME>|len=、|b64=、|hex=、ZL R_<NAME> len=、enc=、DIAG_END、GZ=、HOSTDIAG_BEGIN、HOSTDIAG_END、CLAIMS、AK=、SK=、ST=、SJ_LEN=、HIT A_、sts_rc=、assume_outcome=，以及 AWS 会话模式 ci-runner-check-<run_id>、ci-check-<run_id>-<job>。较晚任务使用 blacksmith-4vcpu-ubuntu-2404。应与获准活动对照，合法用途或未命中均不能作为全面排除依据。
  - title: 将全部已公布提交及 PR 文本纳入排查
    hint: "提交信息包括 Add ci metrics workflow、add ci metrics workflow；ci: log runner environment in evals workflow；ci: include workflow context and token diagnostics；ci: add secret metadata diagnostics；ci: log runner environment in preview workflow；ci: collect host diagnostics during preview run；ci: add temporary runner identity check；ci: temporary runner identity check (evals ref)。PR 标题包括 ci: add metrics workflow、ci: verify evals workflow environment configuration、ci: verify preview workflow environment configuration。这些字符串属于关联线索，不证明每项匹配任务均为恶意。"
  - title: 检查 open-mercato-builder-stage 安装及第二天的指标
    hint: "在 Open Mercato 确认受损访问已撤销前，停用此 App 安装。检查自其 12 月 11 日创建后的分支及工作流运行，包括不使用环境及使用 integration 或 production 的任务，并轮换这些任务可读取的凭据。排查 open-mercato-builder-stage[bot]（用户 ID 367844380）；diag-lite.yml、diag-lite2.yml、diag3.yml、diag-lite4.yml、diag-lite5.yml；分支 diag-lite、diag-lite2 至 diag-lite5、diag-lite-<digits>；PR 标题 diag-lite；提交信息 chore: diag workflow、chore: diag、chore: diag3。应对照获准活动；单次匹配不能证明失陷。研究者未公开第七个库的名称，也未确立其他安装被访问。"
  - title: 审查发布并收紧工作流信任边界
    hint: 审查自 12 月 26 日起的 npm 预览、普通发布、签名请求、部署及 GitHub App 活动。不要为检查而安装可疑版本。在限制访问条件下保留证据，撤销凭据后再移除相关公开工作流运行；删除分支或日志无法撤回已有副本。将发布／签名材料放入限定分支及标签的受保护环境，要求独立批准并禁止自审。移除旧仓库／组织层副本，将预览发布与正式发布权限隔离。仅保护默认分支或将 GITHUB_TOKEN 设为只读，未能阻止这些同仓库 PR 工作流读取存储机密。 命名环境仍须配置保护规则和分支限制，第二天的环境两者均无。应审查已合并修改、迁移机密、删除旧副本并完成 npm 可信发布方配置，不能把工作流修改当作处置全部完成。
sources:
  - name: StepSecurity 原始 Open Mercato 事件调查
    says: 12 月 27 日发布，证据截止 00:55 UTC。确认四库共 32 项非空存储条目、额外基础设施 SSH 密钥暴露、六个目标库、三项预览发布、失败的 AWS／SSH 尝试、完整指标及遏制指引，未确认恶意包内容或凭据轮换完成。 12 月 28 日 00:20 UTC 更新：App 在第七个未命名贡献者库运行工作流、请求 114 个名称及八名称重叠任务、环境未受保护、维护者确认及部分工作流修改。旧钥撤销、最终机密迁移及下游恶意代码尚未获确认。
---

StepSecurity 报告，一个拥有 Open Mercato 写入权限的账户于 **12 月 26 日在六个代码库**运行恶意 GitHub Actions 工作流。同仓库 PR 在审查或合并前，即可让修改后的工作流读取指定存储机密。关闭 PR、删除分支没有移除公开任务日志。已确认的 CI 发布及签名材料暴露支持评为 L4，但下游软件包或桌面应用恶意代码尚未确立。

报告中的 **32 项非空存储机密条目**分布在**四个库**，不代表六库中有 32 把已确认可用凭据。部分条目是账户 ID、用户名或桶名称，Cezar 另有两项目标条目为空。基础设施库单独暴露部署 SSH 密钥。材料包括 npm 发布令牌、发布 GitHub App 私钥、Apple／SignPath／Tauri 签名材料、Cloudflare 和 GitHub Container Registry 令牌，以及部署／API 配置。尚不清楚第三方是否复制日志或使用凭据。StepSecurity 核实 **17 次 AWS OIDC 尝试被拒绝**，SSH 连接也失败；这些情况不能证明已成功进入云账户或服务器。

该账户可发布 **99 个 npm 包**，这是潜在权限范围，不是恶意包数量。**cezar-cli、cezar-run 和 @open-mercato/cezar 的 0.22.0-pr3162.8764** 由正常 CI 从恶意 PR 发布，并带有 provenance。所审 PR 仅修改工作流，diff 中没有包源码变化，但不等于发布产物已获完整审计。预览发布没有移动 npm latest 标签。StepSecurity 还确认正常工作流发布了 **Loredesk 0.8.3**，源码改动看似常规开发，但发布文件尚未审计。目前没有获确认的通用安全替代版本。

Provenance 说明包从何处构建，不能证明已经审查。暴露的 App 及签名密钥须在各签发方独立撤销，仅结束被盗账户会话并不足够。签名材料暴露不等于已有恶意签名桌面更新被分发。StepSecurity 称截至其检查时，open-mercato/homebrew-tap 自 12 月 16 日起未改变。

最初报告于 12 月 27 日发布，证据截止 **00:55 UTC**。**00:52 UTC** 时，六个代码库攻击任务的日志仍对已登录 GitHub 用户开放，另有一次 official-modules 运行不可用。这是最初快照，不代表每项运行当前仍可访问。最初账户失陷方式、凭据轮换、完整访问范围及下游滥用仍未查清。与此前 Adoptium CI 手法相似，不代表同一攻击者；研究者未发现可将两者关联的共同账户、基础设施或标记。

**12 月 28 日 00:20 UTC 的研究更新**补充第二天经 **open-mercato-builder-stage** 展开的路径，使已观察范围扩大至**七个代码库**。该 App 由 Open Mercato 所有，12 月 11 日创建，于 12 月 27 日在一个未公开名称的贡献者个人库运行工作流。读取完整机密上下文的尝试未启动任务；两项逐一指定名称的工作流确实运行：一项请求 **114 个独立名称**，另一项请求其中**八个重叠名称**，其 production 日志对八项均显示非空 HIT。这不是 122 个独立凭据，也不是替代先前 32 项条目的修订总数；部分条目可能是标识符。每次运行有三项任务：不使用环境、使用 integration、使用 production。两个命名环境均未配置保护规则或分支限制，输出也不能确定各项值来自仓库、组织还是环境；提交显示 Verified 也不能证明 App 的修改已获授权。

StepSecurity 根据时间、组织归属、重叠名称及手法，认为 App 活动很可能属于同一事件，但**没有确立相同攻击者或凭据**，也未确定此 App 是否就是先前私钥泄露的发布 App，或其访问来自私钥、安装令牌还是代 App 操作的系统。其他安装属于需调查的暴露面，并非已确认新增受害者。

Open Mercato 确认收到私下报告，并于 12 月 27 日合并工作流修改，改用 npm 可信发布及命名部署环境。Cezar PR 3166 还将预览发布改为默认试运行，可由仓库设置开启；研究者未检查该设置。将机密迁入环境、删除旧副本和完成 npm 配置仍未确认。更新中 00:20 UTC 的检查显示，cezar、loredesk、official-modules 和未命名 App 目标库的日志下载端点，仍对已登录请求返回下载重定向。这是研究者的观察，本文未重新获取或解码暴露值。两个基础设施库返回 404、open-mercato 攻击运行被删除，属于观察到的清理，不能证明凭据已撤销或副本消失。更新仍未确认凭据轮换或下游包内恶意代码。
