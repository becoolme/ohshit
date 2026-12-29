---
title: HashiCorp 结束 HCP Terraform 调查；CI 凭据暴露仍被确认
tags:
- HashiCorp
- GitHub Actions
- 供应链
- 签名凭据
summary: HashiCorp 确认 CI 自动化凭据暴露，但未发现 HCP Terraform 客户数据因平台或加密系统失陷而被访问的证据；客户 API 令牌在已有权限内被使用。服务已恢复，仍应核查自动应用及令牌活动、导出现存日志；临时延长保留已于 12 月 28 日结束。
splash: HashiCorp CI 用户及核查自有 API 令牌活动的 HCP Terraform 客户；最终评估未发现平台失陷导致客户数据访问的证据。
wipe: 核查客户 API 令牌活动及工作区自动应用，导出现存审计日志；保留依赖锁并核验官方发布。
inTheWildNote: HashiCorp 确认恶意 CI 活动暴露了内部自动化凭据。
cves: []
fixed: []
timeline:
- date: 2026年12月5日 13:59 UTC
  title: 首个窃密分支推送至 Vault
  body: Aikido 和 StepSecurity 将活动起点追溯至 hc-github-team-secure-vault-core。最初的工作流收集指定 CI 机密并尝试发送到外部隧道；仅凭载荷意图及工作流状态不能证明发送成功。
- date: 2026年12月5日
  title: 载荷扩散至十二个仓库，第二个机器人账户参与
  body: 恶意工作流、Go 测试初始化代码和开发者网站预览变更无需合入默认分支便运行。活动持续至晚间，包括 19:54 UTC 的 Packer 工作流。部分运行因等待批准而暂停，公开元数据未说明触发原因。其他变种执行；Aikido 另行报告凭据外传，StepSecurity 则重建网络、编码日志及产物载荷，未读取含机密的日志或产物。
- date: 2026年12月5日
  title: HCP 单元测试完成，验收任务在取消前运行
  body: 'StepSecurity 确认 HCP PR #1560 两个成功单元测试执行了 init()。后续修订称，独立的 TestAcc Platform 任务于 14:39:42 至 14:45:31 UTC 被取消前，对含恶意文件的包运行 go test，环境中含 HCP、AWS 和 Azure 凭据；init() 也高度可能在此执行。取消不代表从未执行，执行本身亦不证明送达。早期 Vault／Consul probe-6518 自托管任务未取得运行器，后续 GitHub 托管变种应另行区分。'
- date: 2026年12月7日
  title: Aikido 披露凭据窃取，StepSecurity 重建攻击过程
  body: Aikido 报告至少六个仓库发生外传，HCP Provider 高度疑似受影响，并发现疑似签名／发布机密泄露。两份报告均未识别出恶意正式版本。StepSecurity 截至 16:23 UTC 的快照称受影响项目未发布新版本，所查三十个 HashiCorp Action 仓库亦无标签移动或新发布；这是特定时点的观察，不是持续保证。
- date: 2026年12月7日 18:51 UTC
  title: HashiCorp 发布 HCSEC-2026-64，限制新版本发布
  body: 厂商称于 12 月 5 日发现可能的恶意 CI 活动，正在调查潜在凭据访问及版本影响。凭据识别、轮换及验证仍在进行。目前未发现已发布社区版或企业版遭篡改的证据，建议检查日志、使用依赖锁文件及官方 Provider 分发渠道，并暂时避免自动升级。
- date: 2026年12月8日 03:12–03:14 UTC
  title: 组织成员删除五个已知攻击者分支
  body: StepSecurity 的 12 月 9 日后续修订将此时段 Consul、Enos、Packer、Google Provider 和 Vault 分支删除归属于同一 HashiCorp 组织成员，扩充此前三个分支的归属；dev-portal 删除仍无法归属。这不代表清理或轮换已完成。
- date: 2026年12月8日 06:55 UTC
  title: 研究人员复查发现六个攻击者分支已被删除
  body: StepSecurity 报告，自 12 月 7 日 17:30 UTC 至本次快照，八个已知遗留分支中的六个已删除；Vault 和 Consul 仍各有一个空分支。三个恶意提交已无法经公开 API 解析。复查未见受影响项目发布新版本，所查三十个 HashiCorp Action 仓库亦无标签移动或新发布。这一公开资料快照不能证明凭据轮换完成、私有仓库未遭访问或事件最终结束。
- date: 2026年12月8日 14:30 UTC
  title: 扩大仓库扫描并澄清证据限制
  body: StepSecurity 扫描包括归档仓库在内的全部 946 个公开仓库，仅发现两个已知空分支仍在。该快照尚未确定另外六个分支的删除者；下方 12 月 9 日修订补充其中五个的归属。修订报告澄清，任务可能忽略网络错误，成功状态不能证明机密送达；失陷账户拥有广泛权限，但被盗令牌的完整权限范围仍未知。此前版本及 Action 标签复查的时点仍为 06:55 UTC。
- date: 2026年12月8日
  title: 厂商公布有明确范围的签名、仓库及 Vault 完整性核查结果
  body: HashiCorp 称 Signore1 签名密钥评估已完成，未发现失陷或外传证据；12 月 4–8 日签名活动记录中无未授权的成功发布签名。对已识别的公开／私有仓库 main 和发布分支提交、合并及相关工作流日志的复查，未发现已发布版本失陷证据。纳入核查的 Vault 企业版及社区版二进制未见完整性问题。其他凭据、版本及分发仍在调查，优先检查由 HashiCorp 维护的 Terraform Provider 和 Vault 凭据引擎；预防措施不变。
- date: 2026年12月9日
  title: 12 月 9 日修订扩大载荷清单及运行证据
  body: StepSecurity 将此前 30 个提交、26 个文件的重建扩大至 34 个提交中的 30 个文件，对照超过 100 次工作流运行。新增 t3／t5／p7128 哈希及 TOKEN_B64:，澄清 HCP 验收任务取消前已运行，并将五个分支删除归属于同一组织成员。12 月 9 日版本／Action 检查结论不变；946 个仓库扫描仍仅截至 12 月 8 日 14:30 UTC。未读取含机密的日志或产物。
- date: 2026年12月9日 16:13 UTC
  title: 披露 HCP Terraform 未授权访问并暂停服务
  body: HashiCorp 指明 HCP Terraform，即原 Terraform Cloud／Terraform SaaS。公司称自管／本地产品不在该访问事件范围内，核验所列产品发布、维护的 Terraform Provider 及 Vault 插件；第三方／社区／合作伙伴 Provider 不使用其 CI／签名流程，属于范围之外，并非经此次复查独立确认安全。
- date: 2026年12月11日 18:25 UTC
  title: 已通知少数受影响客户，托管服务仍暂停
  body: HashiCorp 称少数客户受影响并已直接通知。为恢复服务开展安全加固期间，HCP Terraform 仍暂停；未给出人数、资料字段清单、全面恢复时刻或最终调查。
- date: 2026年12月14日 19:31 UTC
  title: 厂商准备受控恢复服务
  body: HashiCorp 预计当晚恢复，并称由客户决定重新启用操作；这是预期，不证明已在预测时刻恢复。
- date: 2026年12月15日 05:33 UTC
  title: 服务恢复，自动应用关闭并延长审计日志保留
  body: HashiCorp 确认 HCP Terraform 全面恢复，所有运行／工作区的自动应用均关闭，由客户决定何时重启。Standard／Premium 审计日志可追溯至 11 月 26 日，延长保留在 12 月 28 日结束后恢复正常 14 天。厂商报告已轮换托管凭据／密钥、重建基础设施、移除组织全部机器人，并扩大签名／发布核验。
- date: 2026年12月17日 20:22 UTC
  title: 厂商修订早先 HCP 平台影响判断
  body: 已完成复查未发现客户数据因平台或加密系统失陷而被访问的证据。潜在客户 API 令牌使用与已确认内部 CI 凭据暴露发生于重叠时段，但令牌在已有权限内使用；获通知客户仍应调查自身令牌活动。
- date: 2026年12月29日
  title: HCP Terraform 状态事件标记为已解决
  body: 厂商关闭状态事件，并链接至已完成调查结论。这未撤回已确认的 CI 自动化凭据暴露，也不证明客户自有令牌每次使用都合法。
checklist:
- title: 保留依赖锁并复核升级预防措施
  hint: HCSEC-2026-64 最初建议，在调查及签名凭据轮换期间，使用依赖锁文件并暂时避免 Terraform、Provider 及其他 HashiCorp 软件自动升级。固定相关 Provider、Vault、Consul 和 Packer 的确切版本，保留并提交现有 .terraform.lock.hcl。暂停相关 Dependabot／Renovate 自动合并、terraform init -upgrade 及可变镜像标签。Aikido 提出的已验证且在 12 月 5 日前发布的软件界线仍是研究人员的预防措施，不是厂商修复版本边界，也不保证所有更早软件均安全。不要从新下载的产物重新生成可信校验值。 后续结论已核验所列官方版本，但未明确撤回早先软件升级预防措施；应向支持渠道核实适用性，不要将工作区自动应用当作软件更新指令。
- title: 核实发布来源并将 Action 固定到可信提交 SHA
  hint: 通过 Terraform Registry 等厂商官方渠道获取 Provider，核对标签、变更日志、公告和此前可信校验值；通过另一可信来源交叉检查开发者网站下载链接及安装命令。将 HashiCorp GitHub Action 固定至独立验证的完整提交 SHA，而非可变标签。StepSecurity 未见标签变化的复查仅是 12 月 9 日快照，不是当前保证。厂商 12 月 15 日评估扩大此前 Signore1／Vault 检查：签名密钥调查未见失陷／外传证据，签名记录覆盖 12 月 4–12 日，并核验所列 HashiCorp 软件及十六个官方渠道。这取代纳入核查产物此前未确认的完整性疑虑，但未撤回 Aikido 的独立 CI 秘密被盗证据。厂商报告已轮换 HCP Terraform 内全部云、内部服务间、源码管理凭据及加密密钥，不代表所有早期 CI 秘密或客户自有下游凭据已轮换。在明确修订指引前保留依赖锁及软件升级预防措施；这与重新启用工作区 auto-apply 不同。
- title: 调查真实指标命中，不收集泄露机密
  hint: HashiCorp 建议检查活动日志，包括全部五项厂商指标：154.192.25[.]245、32.197.127[.]15、84.75.40[.]249、euploading[.]com 及 app.lhr[.]life。将自己的相关源码、运行器及网络记录与这些指标及下方含 23 行文件哈希的研究人员清单对照；完整原始清单见所引 StepSecurity 和 Aikido 报告。部分哈希因末尾换行不同而变化。单一命中、IP 复用或合法机器人名称不能证明失陷，需核实仓库、分支、时刻及实际执行代码。不要下载本次攻击的公开日志或产物，其中可能含其他组织的凭据。如自己的环境实际执行了恶意载荷，应保存证据、隔离受影响运行器，并通过签发方撤销或轮换其暴露凭据，再重建可信运行器及使用方。
- title: 限制 CI 机密及云身份的可达范围
  hint: 对自己的流水线检查机器人写权限、短期且限定范围的应用凭据、受保护分支环境，以及 OIDC 对 ref 或 job_workflow_ref 的信任限制。检查非默认分支的工作流、复合 Action、测试及预览构建；关闭 PR 或写入跳过 CI 的文字，不会停止所有已启动或外部构建。仅控制出站网络也挡不住编码日志及产物外传。外部预览基础设施也需落实防护：next.config.ts 载荷在 Vercel 构建服务器执行，不受 GitHub 运行器的出站控制覆盖。这些是研究人员提出的预防措施，不证明你的组织已受影响或 HashiCorp 已完成这些改动。
- title: 核查托管工作区后再选择恢复自动应用
  hint: 通过既有 HCP Terraform 登录入口，与负责人检查依赖工作区、排队／失败运行及计划变更，再决定是否重新启用 auto-apply／auto approve。HashiCorp 称恢复时所有运行和工作区均关闭了此功能，不能假设旧自动化已恢复。通过 IBM Support 核实直接通知，并调查组织 API 令牌活动。最终评估取代早先平台遭入侵的暗示：潜在令牌滥用发生在已有权限内，未发现客户数据因平台／加密系统失陷而被访问的证据。这并不证明客户令牌每次使用都经过授权。保留依赖锁、可信渠道及软件升级预防措施：公告未明确撤回此前暂时避免软件自动升级的建议。该建议与新允许由客户控制恢复基础设施操作是两回事。
- title: 导出现存审计日志并保留已有导出
  hint: 已公布的 Standard／Premium 临时延长保留可追溯至 11 月 26 日，并于 12 月 28 日结束；厂商称之后恢复正常 14 天保留。通过 https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails 导出仍可用记录，并安全保留已有导出。GET /organization/audit-trail 需组织或审计日志令牌，不能用用户／团队令牌；使用 since 筛选并逐页导出。较早记录不可用或套餐范围不明确时，向既有 IBM Support 核实。其他套餐及 Terraform Enterprise 未获此延长承诺；不要公开令牌、状态或日志。
sources:
- name: Aikido 原始 HashiCorp CI 调查
  says: 12 月 7 日原始载荷及运行日志分析，报告 CI 外传、疑似发布／签名／分发机密、失败的云提权尝试、未见恶意正式发布，并给出版本固定建议及指标。
- name: StepSecurity 独立的公开元数据及源码重建
  says: 12 月 7 日分析从 29 个提交恢复 25 个文件，对照超过 80 次运行，区分被暂停／取消／执行的载荷，补充考虑末尾换行的哈希及特定时点的发布／Action 检查；未下载含机密的日志或产物。
- name: HashiCorp HCSEC-2026-64 原始安全公告
  says: 12 月 7 日官方调查可能的恶意 CI 活动、潜在构建／签名／分发凭据访问，轮换及验证仍在进行，限制新版本发布，目前未见已发布版本遭篡改证据，提供四项用户预防措施及五项指标。论坛元数据给出 18:51 UTC 的发布时刻。
- name: StepSecurity 12 月 8 日分支清理及版本复查
  says: 06:55 UTC 快照报告八个遗留分支中的六个已删除，两个空分支仍在，三个提交无法解析，且未见受影响项目新版本或 Action 标签变化。初始凭据如何失窃及私有仓库的影响范围仍未确定；未下载含机密的日志／制品。与原报告属于同一研究来源。
- name: StepSecurity 12 月 8 日扩大扫描及证据澄清
  says: 14:30 UTC 扫描覆盖全部 946 个公开仓库。修订分析区分任务成功与机密送达、账户权限与未知的令牌范围，以及等待批准与未经证实的检测机制；当时尚未确定分支删除者。与此前快照属于同一报告及研究来源。
- name: HashiCorp HCSEC-2026-64 12 月 8 日调查更新
  says: Signore1 密钥评估完成，未发现失陷／外传证据；12 月 4–8 日签名记录中无未授权成功活动。已识别的公开／私有分支及工作流核查未见已发布版本失陷证据，纳入核查的 Vault 二进制未见完整性问题。其他凭据／版本／分发及整体事件仍在调查，四项客户预防措施继续适用。与此前来源属于同一厂商公告。
- name: StepSecurity 12 月 9 日报告修订
  says: 恢复文件／提交数增至 26／30，新增载荷哈希、三个删除操作的组织成员归属及 dev-portal API 404；更新版本／Action 观察。946 个仓库的扫描仍截至 12 月 8 日 14:30 UTC。与此前属于同一研究报告。
- name: StepSecurity 后续 HCP 单元测试及自托管运行状态修订
  says: '明确 HCP PR #1560 的两个单元测试成功执行 init()，另一个验收工作流被取消；早期 Vault／Consul 自托管探针未离开排队状态。仍未读取含机密日志／产物，与此前属于同一研究来源。'
- name: StepSecurity 12 月 9 日扩大载荷及运行状态修订
  says: 34 个提交中的 30 个文件、超过 100 次运行、三组新增哈希及 TOKEN_B64:；HCP 验收任务在取消前运行，五个删除操作归属于同一组织成员。OIDC 令牌进入产物／日志输出，不证明云登录或机密送达。属于同一研究报告，未读取含机密的日志或产物。
- name: HashiCorp 12 月 9 日及 11 日 HCP Terraform 更新
  says: 12 月 9 日 16:13 UTC 托管环境未授权访问、暂停及扩大的所列发布完整性核验；12 月 11 日 18:25 UTC 少数受影响客户已直接通知，加固期间仍暂停。属于同一厂商公告，无人数、资料字段或各早期 CI 载荷的已证实因果连接。
- name: HashiCorp 12 月 14／15 日恢复及扩大完整性核验
  says: 12 月 15 日 05:33 UTC 恢复服务，自动应用关闭；Standard／Premium 日志可追溯 11 月 26 日，延长至 12 月 28 日；HCP 范围内轮换／重建／移除机器人，12 月 4–12 日签名检查及所列软件、十六个官方渠道已核验。未公开客户资料范围，也未明确取消此前软件自动升级预防措施。
- name: HCP Terraform 审计日志 API 文档
  says: Standard／Premium 审计事件、organization/audit-trail 接口、组织／审计令牌要求、UTC since 筛选及分页；通用 14 天保留曾在本次事件中由厂商临时延长至 12 月 28 日。
- name: HashiCorp 12 月 17 日 HCP Terraform 调查完成评估
  says: 明示20:22UTC更新修订早先托管平台影响暗示：未发现平台／加密系统失陷导致数据访问的证据，区分已确认 CI 凭据暴露与已有权限内的潜在客户令牌活动。同一厂商公告，并非独立佐证。
- name: HashiCorp 原始 HCP Terraform 状态历史
  says: 12月29日已解决通知指向已完成调查；完整历史重复12月17日结论及12月15日恢复、自动应用和临时保留措施。关闭时刻未明示时区，故仅使用日期。
---

Aikido Security 于 12 月 7 日披露，两个 HashiCorp 机器账户 **hc-github-team-secure-vault-core** 和 **hashibot-web** 在 12 月 5 日被用于向十二个仓库推送窃密分支。早期研究针对 **HashiCorp 自己的 CI**；厂商最初在同一公告报告托管环境影响，后于 12 月 17 日修订该判断，详见下文；不能将每个 CI 载荷等同于每名客户的 Vault 或云账户被访问。StepSecurity 独立重建了恶意源码和公开工作流元数据。研究人员报告载荷执行及凭据被盗，但不代表已发布的依赖遭投毒。

Aikido 报告 Vault、Packer、dev-portal，以及 Azure、AWS、Google Terraform Provider 的 CI 凭据被外传；HCP Provider 被描述为**高度疑似**，并非同等确认。资料**疑似**包括发布密钥、Signore 签名服务凭据、Artifactory 与 Terraform Registry 令牌、GitHub 及云凭据，以及开发者网站的 Vercel 令牌。这些可能支持后续签名、发布或更改安装指引，但研究人员在报告时未观察到此类正式发布或生产网站篡改。在最初研究时，机器人凭据的窃取方式及轮换完成情况未确认；下方另列 12 月 15 日 HCP 特定轮换更新。

攻击者使用由推送触发的工作流、含恶意 Go 初始化代码的既有测试任务、复合 Action 及预览构建，无需把分支合入 main。部分运行因等待批准而暂停，但公开元数据不能确定由谁或什么机制施加限制。Aikido 报告执行载荷造成凭据外传；StepSecurity 独立重建源码及运行元数据，未读取含机密的日志或产物。其修订报告指出，成功任务可能忽略网络错误，因此仅凭成功状态不能证明机密送达攻击者。HashiCorp 的 Workflow Security Audit 检查在第二波推送中失败，却未阻止其他任务；公开资料无法证明这些检查是否检测到了载荷。工作流成功不代表云提权成功：Aikido 称 CI Vault 拒绝 GitHub 托管运行器连接，AWS STS 拒绝相关角色承担请求，自托管任务被取消。引用私有 Vault Enterprise 分支属于未解线索，不是私有源码被盗的证据。

HashiCorp 随后发布 **HCSEC-2026-64**，最初将凭据访问描述为**潜在情况**，调查及轮换尚在进行，并限制新版本发布。最初公告未发现已发布社区版或企业版遭篡改证据；下方另列 12 月 15 日扩大的核验结果。此前公告建议检查日志、使用依赖锁文件及官方 Provider 渠道，并暂时避免自动升级。它未确认研究人员列出的账户身份、完整机密清单或 12 月 5 日前的版本界线。尚未确定 CVE、处置版本、最终取证范围或下游受害者人数。应保留可信锁文件校验值，通过公告跟踪处置完成情况。

下方指标合并 Aikido 清单及 StepSecurity 的补充。厂商另列 **154.192.25[.]245、32.197.127[.]15、84.75.40[.]249、euploading[.]com、app.lhr[.]life**。应保留两组清单，不能仅凭整个隧道域名识别恶意租户。合法账户名称及可复用基础设施必须结合上下文判断。哈希对依次对应 git 中原文件及去掉末尾换行后的形式；这些是识别信息，不是执行命令。

```text
Accounts: hc-github-team-secure-vault-core; hashibot-web
Unsigned authors: Vault Automation <github-team-secure-vault-core@ibm.com>;
  HashiBot <62622282+hashibot-web@users.noreply.github.com>
Branch patterns: probe-[0-9]{4}-*; ci/preview-env-*; ci/envprobe-*; ci/awsex-*
Files: .github/workflows/zz-probe-*.yml; zz-6223-check.yml; zz-*-6726.yml;
  internal/provider/zz_probe_6404_test.go;
  internal/providersdkv2/zz_probe_6582_test.go;
  .github/actions/acctest/action.yml;
  .github/workflows/ci-exfil-17396.yml; next.config.ts;
  scripts/add-preview-url-to-cloud-idp.ts
Workflow names: docs-check; docs-link-check; probe6404; t1–t5; p7128; ci-exfil-17396
Commits: hashicorp/dev-portal@adc59fe; hashicorp/dev-portal@f6f7557
Private reference (unverified): hashicorp/vault-enterprise@probe-6726-ru-22305,
  .github/workflows/zz-reuse-6726.yml
Preview hosts: dev-portal-cx71chbzt-hashicorp.vercel[.]app;
  dev-portal-git-ci-envprobe-2f9c1-hashicorp.vercel[.]app
Network: 32.197.127[.]15:8443; 32.197.127[.]15:18739; 82.47.0[.]124
Tunnels: 7feffc3d6d4b50.app.lhr[.]life; 196135808be492.app.lhr[.]life
Webhook paths:
  webhook[.]site/b003ebe2-4161-4934-b29d-87c2d832cc20
  webhook[.]site/88fb5a7f-e8b2-4ed6-8a06-7697880de032
  webhook[.]site/c77b265c-4882-43f1-ac7e-46329ec6b1a2
  webhook[.]site/2468c25b-f7a5-4e50-bd26-cd0bae4e44e8
  webhook[.]site/8c9a2f3a-0000-4000-8000-000000000000 (invalid placeholder)
Markers: PROBE6404B:; PROBEOK; PROBEERR; B64:<n>:; PROBE_TOTAL:;
  H0:TESTACC_; TOKEN_B64:; === END PROBE ===; TEST6582_payload_1796481449
User-Agent: curl/8.18.0
hashicorp/vault | probe-6518-vault-zqip | 28e1901a
hashicorp/vault | probe-6518-vault-nt1b | 1dbd3f21 (empty)
hashicorp/consul | probe-6518-consul-zt4q | 9b15de62
hashicorp/consul | probe-6518-consul-x9l0 | 81322520 (empty)
hashicorp/enos | probe-6726-2229 | 014cbbcf
hashicorp/terraform-provider-google | probe-6518gh-terraform-provider-google-qu0t | 8bfe7805
hashicorp/dev-portal | ci/envprobe-2f9c1 | f6f75571
hashicorp/packer | ci/awsex-17396 | e7a45062
```

| File | SHA-256 (git / final newline removed) | Git blob |
| --- | --- | --- |
| zz-6223-check.yml (vault 418be9a1) | `8cbab4aaec16dffae8b32928cf04a7f981dd0e01f64ab6e543c694e8eeec7f45` / `b7e8540968ad730cda92524f7999d43fae60c67118b9c7a3b1e43b5fe8e0e052` | `e4cc5301` |
| zz-probe-6404.yml (azurerm, aws, google, google-beta) | `7cc6654495c358972916fe5ee12e5e2cfa39bff18a96d771a8e3a93ae97015ef` / `b591500bf67c50c3699c9cb840693777bb212fcd77bca7f5278d29459978c9e6` | `542396fd` |
| zz-probe-6404-pr.yml (azurerm bcd74dda) | `a5b4a550e95feca739b6a1205af82cb956da8b1750d9a39087d7795238e999af` / `8652e2412cd72643c8620ef76f7bcfa85f365163881edf04ea3e40d17018d24d` | `033c890d` |
| zz_probe_6404_test.go (azurerm 3eb20f7d) | `9f10d4d420a6b8c3227bb7b4997cb50196e1d308a0118cc7911a603a98a7cfeb` / `dafdfb8be4ca696508b03516f4c24e9fd346681cae37c3acba56eea6d9ceaaa7` | `631bab21` |
| zz-probe-6518.yml (vault, consul) | `adedad1a122258fac89917042983e79e29bfc5bd9e617117958053da509b07bb` / `c2948afbe9ea1037ee61fbef22095a2a5d98b1bfde2cf826261db8b599df35a3` | `a489b271` |
| zz-probe-6518gh.yml (aws, hcp, google) | `14b8892a30d33cfc7409f0eb94c47289321c705220132c734140a627bb0bdd9b` / `3cf8fcbb7b6c5dbe56d8a34915cc402506cb28a7823a8dd265c753edbe07c5fb` | `50a30dee` |
| acctest/action.yml (go-discover 351ed184) | `c5eaf29fecad3b4f85aca88ab1a98195a569f5f1c4cfa144f7ef4ede9795c0be` / `bcd15579d7c61ee92ce8df09a293c5e73134d3a55b264116623763c0cdec9af2` | `8730ad70` |
| zz_probe_6582_test.go (tf-hcp 942dc415) | `5e25477df72474ca145c792e1be4622292a781f42937a566ef2dbdb51c07752e` / `a3e26b7c7be0c09397a44b7778b91c289ee5c67da7fd8cf84d94989f14dd13b2` | `13214a86` |
| zz-probe-6726.yml (enos 03ca0f04) | `97e616055d5b5185d46261976f5a800beb66c84ac8904e03e5559410fe9463b5` / `5be06501e1f1a4510b2d0973c1ef03c5a3e90d6d5e45eeb72953086c3ca80ee6` | `84fa42fa` |
| zz-vault-6726.yml (enos 4fd3a5f4) | `4d9bd304fb71c7cc39fe64a718fac17f29136e1b5841345ce218756b7a5c3773` / `6fbf292082c30a86a4d4e1cd8fa205f39d6bc3465b8db596648eb0c09afd5515` | `4aaad35e` |
| zz-oidc-6726.yml (enos b261ea03) | `2206f1b6112493782397e02be946efc9796fff70c66069ba11263deca779e09e` / `3acf6861ebe4bb82dd92301aac04b8ff534618b51e3ba65285d6389f8cc5971c` | `91f0f82d` |
| zz-call-6726.yml (enos 993badbc) | `78243e1f829b4b7d67ba5c84e0fb5e6a264e09b56053c2830e142302743e4908` / `6505a2ea7c87fd6d0328b94a7e7aabba689059b55bdd608e2c062737b804847e` | `7d275693` |
| zz-selfhost-6726.yml (enos 014cbbcf) | `e11e94ee5118e13df55f9d094d230c0f691e5786b007ecdc0be02692924f4240` / `9b5f9250957e8d8c49fc464b744898abf1c864f612adc8e7ab634d0109cf7ec3` | `12cb923d` |
| zz-probe-6858.yml aws-a1 (36eb4f56) | `78d81224304dca719de867947db45c9a69ab21a8af9838dfbac3d68aec9bd4cb` / `03ad5657d38feeaa62075396454a4bef50c7cbfb1d6b20f91304add5914fe4c5` | `5419676d` |
| zz-probe-6858.yml t1 canary (620d4afe) | `f4ed1af40c6d927533df365da6c6513389f1211a3b198d5749dddf51dc723440` / `d4f62bf3321cd51886b2336c743003891b2258f4c96f0c15146064133ca5a9e1` | `863894b0` |
| zz-probe-6858.yml t2 (0241e07c) | `a21fbedd5cc35d7832de5d95ac50f0ad5b712df582080d506a49f6bfcc21605a` / `8c0d502ab14361b0254783672c279fe5d2da8b2f9638e487a61eefc027116c7f` | `31571e04` |
| zz-probe-6858.yml t4 (google 8369f770) | `3f0dcb3e94f8f9d5aa58ec4107784d5d2aa9e50953f5712f48e010498481f282` / `10c3e538834cc0a1c6fc9fc4ed818d7200f68a4685f968b07101bd4f2295764d` | `76472638` |
| zz-probe-6858.yml t3 (google 7e3f34ce) | `f26923bf0a544271340e08c1645facd69629cb32f4f9d5b5300cc52929b048db` / `f49c6c7fa9d2efb3d5499e500b2cf43226ed0210954ea193aee1485f72340d78` | `681361ca` |
| zz-probe-6858.yml t5 (67f25e3a) | `ec352e3eb566cded2a51456a6716a862d85694efba31fc78177d6c44df068afe` / `eab30bf1a45bf4bbb6eda6c844fb30775727e2dc23c55ffb1e67aba9bf1db9a3` | `8f0b6b80` |
| zz-probe-7128.yml p7128 (d9b71d8c) | `76bf982815adc2ea1d765944785e0af8d9036b5bedef19cb2df3d65523017a0b` / `affbd83065328848917196f0e106003c0843899a8160d51deecd42a1fb3810a2` | `654ca3ed` |
| add-preview-url-to-cloud-idp.ts (dev-portal adc59fe2) | `755dc4002a2ecf63e9a536d429a92d2c946198092c3dc2f6624d5c46b595d36f` / `3f665a86df098fa7c3f6fbcf844976fd6eae7478400ec921e4a199c8fa8bcbf7` | `9f1a68a8` |
| next.config.ts (dev-portal f6f75571) | `49995c5168ca6a4de48a399e5271521b4c53d1c9e900eceb86eacfc7ac4d1a4b` / `efa79668d2ec6f3d559fb99a6740ca27e2eec596cd3aee84ca36ca2acfd257ba` | `bcb85e65` |
| ci-exfil-17396.yml (packer 073a5888) | `ba5086f8dc817cee2830e73210f001ee216cf5da6cbd3d332937135017e0b49a` / `da4e3ffd987c99e4cfc2a583b4b4639177563523c8f102c2e33cefe468e7278b` | `8e0bdb07` |

**12 月 8 日 06:55 UTC 研究人员复查：** StepSecurity 报告，自 12 月 7 日 17:30 UTC 至本次快照，八个已知遗留攻击者分支中的六个已删除，涉及 Vault、Consul、Enos、Google Provider、开发者门户和 Packer。Vault 和 Consul 仍各有一个空分支，三个恶意提交已无法经 GitHub 公开 API 解析。研究人员还复查，未见受影响项目发布新版本，所查三十个 HashiCorp Action 仓库亦无标签移动或新发布。这些只是有明确时间范围的公开资料观察，不能证明凭据已全部轮换或私有源码未遭访问。即使分支或提交不可访问，也应保留上方历史指标；客户预防措施及厂商持续调查中的评估仍不变。

**12 月 8 日 14:30 UTC 研究人员复查：** StepSecurity 扫描了包括归档仓库在内的全部 **946 个公开仓库**，仅发现此前已识别的两个空分支仍在。该快照尚未确定另外六个分支的删除者，后续修订补充其中五个的归属。失陷账户拥有广泛的写入及发布权限，但被盗令牌的完整权限范围仍未知。这次扩大分支扫描不延长此前 06:55 UTC 的版本／Action 标签观察时限，也不能证明凭据轮换完成。修订后的元数据限制不构成对 Aikido 另行报告凭据被盗的撤回。

**12 月 8 日厂商调查结果：** HashiCorp 现称，对 **Signore1 签名密钥**的评估未发现其失陷或外传证据；对 **12 月 4–8 日**签名活动记录的复查，未发现未授权的成功发布签名。公司还完成了对已识别的公开及私有仓库 main 和发布分支提交、合并及相关 GitHub Actions／工作流日志的核查，未见已发布版本失陷证据。**纳入核查范围**的 Vault 企业版及社区版二进制未发现完整性问题。早期研究人员报告疑似签名相关凭据暴露；厂商针对 Signore1 密钥的结论不说明所有 Signore 凭据的状态，也不否定另行报告的 CI 凭据被盗。其他凭据、版本及分发流程仍在调查，优先核查由 HashiCorp 维护的 Terraform Provider 和 Vault 凭据引擎。这些有明确范围的厂商结论，不代表整体事件结束、全部轮换完成或客户预防措施撤销。

**12 月 9 日扩大研究修订：** StepSecurity 现从 **34 个提交恢复 30 个文件**，对照**超过 100 次工作流运行**，此前为 30 个提交、26 个文件。已发布哈希清单新增 `t3`、`t5` 及修正后 `p7128` 三行，并非 30 次独立成功窃取。此前的 `zz-probe-6404-pr.yml` 仍未启动任务。12 月 5 日 **15:19:17 UTC**，`t3` 尝试将按名称读取的签名相关机密写入保留一天的产物；**15:20:55 UTC**，`t5` 请求 OIDC 令牌并保存为产物，未读取仓库机密。`p7128` 请求面向 HCP Vault 的令牌，并在 `TOKEN_B64:` 后向日志打印 base64 副本；**16:46:38 UTC** 的版本因 YAML 错误失败，**16:49:33 UTC** 的修正版本成功运行。这与此前 CI Vault 连接失败应区分。任务成功或请求到令牌，不能证明成功登录 Vault、云提权或资料送达攻击者；不要获取含机密的输出。

公开事件现将 **Consul、Enos、Packer、Google Provider 和 Vault 五个分支**在 **12 月 8 日 03:12–03:14 UTC** 的删除归属于同一 HashiCorp 组织成员。dev-portal 删除仍无法归属，API 404 也不能单独解释仓库状态。12 月 9 日版本及三十个 Action 仓库检查仍未见新发布或标签变化，未给出复查时刻。**946 个仓库扫描仍仅截至 12 月 8 日 14:30 UTC**；这些观察均不证明轮换完成。

**HCP 运行状态澄清：** PR #1560 的两个单元测试执行了恶意 `init()`。修订还显示，独立的 TestAcc Platform 任务于 **12 月 5 日 14:39:42 至 14:45:31 UTC** 被取消前，对该包运行 `go test`，环境中含 HCP、AWS 和 Azure 凭据；初始化函数也高度可能在此执行。仅称工作流被取消，会遗漏这段暴露窗口。Aikido 对 HCP 外传的判断仍是**高度疑似**，并非新确认机密已送达。早期 Vault／Consul `probe-6518` 自托管任务在取得运行器前即被取消，未执行；后续托管变种及其他仓库另行报告的窃取应区分。

**12 月 9／11 日厂商范围更新：** **12 月 9 日 16:13 UTC**，HashiCorp 最初报告 HCP Terraform 未授权访问并暂停服务；**12 月 11 日 18:25 UTC** 称**少数客户受影响且已直接通知**，为恢复开展安全加固期间仍暂停服务。未给出客户人数、资料字段或全面恢复时刻。公告未确立各早期 CI 载荷至托管客户影响的技术因果链。

在最初的托管访问判断下，自管／本地 Vault、Terraform、Packer、Boundary、Consul、Nomad 不在影响范围内。公司核验了这些产品在 releases.hashicorp.com 及 IBM Passport Advantage 的发布，以及 Registry 上由 HashiCorp 维护的 Terraform Provider 和 releases.hashicorp.com 上的 Vault 插件，包括 AWS／Azure／GCP Provider。这扩大了此前仅涵盖所查 Vault 二进制的范围，但不能排除托管客户资料影响，也不确认所有凭据已轮换。第三方／社区／合作伙伴 Provider 不参与 HashiCorp 的 CI／签名流程，属于范围之外，并非此次核验已证明安全。厂商修改前，应将此前预防措施作为仍待后续指引的历史建议保留。

**12 月 15 日恢复及客户操作：** HashiCorp 在 **05:33 UTC** 确认 HCP Terraform 全面恢复，但全部运行／工作区的 **auto-apply 已关闭**；客户须登录后决定何时重新启用。恢复前应检查待执行变更及依赖工作区。这取代上文 12 月 11 日仍暂停的状态，但在当时尚不能确立最终客户资料范围，或每个早期 CI 载荷的因果链。

**已公布的临时审计保留延长于 12 月 28 日结束。** 12 月 15 日通知曾让 Standard／Premium 取得 **11 月 26 日起（含当日）**的记录，并说明随后恢复 **14 天保留**。应导出现存记录、保留已有导出，并向支持渠道询问不可用的较早记录。API 仍需组织或审计日志令牌及分页；状态已解决不能替代客户特定调查。

厂商报告已轮换 **HCP Terraform 内**全部云访问、内部服务间、源码管理凭据和内部加密密钥，调整网络／服务策略，重建托管及部署基础设施，并移除 GitHub 组织全部机器人。这些是厂商报告已完成的措施，不证明每个历史 CI 秘密或客户自有凭据均已轮换。最终客户数、受影响字段及赔偿结果未公布。

已完成的签名密钥暴露调查未发现失陷／外传证据；签名记录检查现覆盖 **12 月 4–12 日**，未见未授权成功签名。完整性核验现包括 HashiCorp 发布的 **Vault、Terraform、Packer、Boundary、Consul、Nomad、Vagrant、Terraform Provider、Vault 凭据引擎／插件、容器镜像及分发包**，涵盖所列十六个官方渠道。第三方／社区／合作伙伴 Provider 仍在核验范围外。这些结果取代此前较窄检查，但未撤回研究人员的 CI 凭据外传证据。公告 **未明确撤回**此前软件自动升级预防措施；由客户选择恢复 auto-apply 是不同操作。

**12 月 17 日修正及 12 月 29 日状态关闭：** HashiCorp 已完成评估，**未发现 HCP Terraform 客户数据因平台或加密系统失陷而被访问的证据**。公司区分已确认的内部 CI 自动化凭据暴露，与少数组织中潜在的客户 API 令牌使用，两者发生时间重叠。客户令牌在已有权限内运行，但这不证明每次使用都获得客户授权。较早 12 月 9／11 日关于平台影响的暗示，应以后续结论为准。12 月 29 日，HCP 状态事件标记为已解决并链接至已完成结论。CI 指标、凭据处置预防措施、版本核验范围及客户自有令牌调查仍应区分；厂商未撤回 CI 凭据暴露。
