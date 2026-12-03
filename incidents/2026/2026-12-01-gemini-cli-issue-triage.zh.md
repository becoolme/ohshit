---
title: Gemini CLI 旧版 issue 分流工作流可因恶意 issue 在 runner 执行代码
tags:
- Gemini CLI
- GitHub Actions
- CI
- 提示注入
summary: Google 披露 Gemini CLI 与 run-gemini-cli 旧版 issue 分流工作流漏洞 CVE-2026-85259。特制公开 issue 可导致 runner 执行命令或读取敏感文件。必须同步更新复制的工作流和工具、清除保留凭据并轮换暴露密钥；尚无已确认的在野利用。
splash: 使用 5 月 12 日前 Gemini 自动分流配置的 GitHub Actions：不可信 issue 内容可接触 runner 工具或凭据。
wipe: 暂停旧版分流，使用加固后的工作流、action 和 CLI，禁用 checkout 凭据保留并轮换 runner 密钥。
inTheWildNote: CISA 在 12 月 2 日的补充记录中标注未见利用；未公布受害者人数。
oneLiner: 本应用于选择标签的 issue 文本，可影响在携带凭据的 CI 机器上运行的智能体，从不可信数据跨入高权限工具。
cves:
- name: Gemini 自动分流代码注入
  description: Google 对旧版 Gemini CLI 与 run-gemini-cli 工作流中特制 issue 导致命令执行或敏感文件访问的漏洞给出 CVSS 4.0 10.0；同一漏洞也编号 GHSA-g6vw-c6rx-j9ph。
fixed: []
timeline:
- date: 2026年5月11日
  title: run-gemini-cli 的 checkout 加固变更合并
  body: 'PR #518 调整六个工作流文件，其中四个本已使用带引号的 false 禁用凭据保留；对应修改是 YAML 规范化，并非新引入防护。'
- date: 2026年5月12日
  title: Gemini CLI 的 checkout 加固变更合并
  body: 'PR #26897 为 33 个工作流加入 persist-credentials: false。这是配置修改，不是公布的 npm 修复版本。'
- date: 2026年12月1日 20:22 UTC
  title: Google 公布漏洞及处置指引
  body: CNA 记录描述未认证代码注入、按日期定义的 5 月 12 日前受影响范围，以及四项处置措施。GHSA 记录于当天稍晚发布。
- date: 2026年12月2日
  title: CISA 补充记录标注未见利用
  body: 当天的 SSVC 评估标注未见利用、攻击可自动化，但这不能证明每个已部署工作流都安全。
- date: 2026年12月3日
  title: StepSecurity 分析历史触发条件及凭据路径
  body: 分析解释了为何评论作者检查不能保护新建 issue 触发路径，以及清空 GITHUB_TOKEN 变量为何不能清除 checkout 已在磁盘保留的凭据。
checklist:
- title: 检查全部执行路径期间，停用旧版公开 issue 分流
  hint: 在已跟踪的 .github、.gemini 文件、包清单和锁文件中搜索 google-github-actions/run-gemini-cli 或 @google/gemini-cli，同时检查其他分支、复用工作流和 runner 镜像。分别核对 opened/reopened issue 与评论事件：评论的协作者检查不能授权公开 issue 内容。配置匹配本身不是遭利用的证据。
- title: 同步更新复制的工作流配置、action 与 CLI
  hint: '遵循 Google CNA 指引及两份上游加固 PR，检查实际 YAML，将已审查 action 版本固定到完整提交 SHA。为各相关 actions/checkout 步骤设置 persist-credentials: false。受影响截止是 2026 年 5 月 12 日这一日期，不是语义化包版本；升级 CLI 依赖不会改写复制的旧工作流。'
- title: 去掉不必要工具，隔离高权限操作
  hint: 限制 coreTools，不要为不可信 issue／PR 分析开放不受限的 run_shell_command 或 --yolo。收紧 GitHub 权限与云身份，同时检查显式令牌、API 密钥和 checkout 认证。清空 GITHUB_TOKEN 环境变量不能清除 .git/config 凭据。将打标签等写操作放入单独授权、使用经验证输出的任务；同一 runner 上的后续步骤不构成隔离边界。
- title: 轮换受影响 runner 可访问的密钥，调查历史运行
  hint: Google 明确要求轮换这些 runner 上存在的仓库密钥，包括 GEMINI_API_KEY 与 APP_PRIVATE_KEY。历史示例的 App 密钥名为 PRIVATE_KEY，应检查自身工作流实际使用的名称。清点实际暴露给任务的 GitHub App 私钥、已签发令牌和云身份，通过签发方吊销或轮换，并保留相关配置运行期间的工作流及审计日志。更新 YAML 无法吊销已被复制的密钥；引用记录未公布恶意域名、哈希或受害者清单。
- title: 恢复外部触发前验证替代配置
  hint: 使用测试仓库及虚拟凭据，确认正常分流、每类触发的授权、实际解析的 CLI／action 版本、受限工具行为及输出校验后，再授予写权限。有历史网络或进程证据时一并检查，但单次 shell 调用或 GitHub 连接本身不能证明遭到入侵。
sources:
- name: Google CNA 漏洞记录及处置指引
  says: GoogleCloud 记录于 12 月 1 日 20:22:16 UTC 发布：按日期定义的影响范围、CVSS 4.0 10.0、特制 issue 输入、工具限制、checkout 凭据保留及密钥轮换。12 月 2 日 CISA 补充记录标注未见利用。
- name: GitHub 公告别名记录
  says: 12 月 1 日发布、尚未审查的 GHSA 对应同一 CVE。未提供受影响包版本映射或修复包版本，并非另一项漏洞。
- name: 'Gemini CLI checkout 加固 PR #26897'
  says: 原始元数据及 diff 显示 5 月 12 日合并，为 33 个工作流加入禁用 checkout 凭据保留的配置。这份通用公开 PR 早于 12 月的安全披露。
- name: 'run-gemini-cli checkout 加固 PR #518'
  says: 原始元数据及 diff 显示 5 月 11 日合并，调整六个工作流文件；其中四项将带引号的 false 改成布尔 false。任一 PR 单独实施都不是完整的智能体工作流修复。
- name: 历史 Gemini 自动 issue 分流工作流
  says: 完整加固前配置包括不同的 issue／评论触发条件、未禁用凭据保留的 checkout v5、issue_context.md、read_file／受限 echo 工具、空 GITHUB_TOKEN、Gemini API 与工作负载身份输入，以及后续打标签凭据。此示例还受仓库名称和现有标签条件限制。
- name: StepSecurity 历史工作流分析
  says: 12 月 3 日对历史配置、checkout 认证保留、具体工作流影响前提及分层处置的原始分析，未声称观测到受害者遭利用。
---

Google 于 12 月 1 日披露 CVE-2026-85259，影响使用 Gemini CLI 和 run-gemini-cli GitHub Action 的自动分流工作流。特制 GitHub issue 输入可让未认证远程攻击者在 runner 上执行命令或读取敏感文件。同一漏洞也编号 GHSA-g6vw-c6rx-j9ph。Google 给出 CVSS 4.0 10.0；现有记录未确认实际攻击或受害者，因此评为 L3，而非已确认的在野利用事件。

是否受影响取决于工作流，不是只看是否安装 Gemini。Google 按日期将 2026 年 5 月 12 日前的旧版自动分流配置列为受影响范围。新建仓库仍可能复制旧工作流；使用 Gemini 但没有这条不可信输入、工具与凭据路径的仓库，不会自动受影响。没有公布 npm 修复版本或完整支持分支包范围，仅升级依赖或检查版本号并不足够。

历史 Gemini CLI 分流工作流对 opened/reopened issue 与评论请求分别处理。评论要求作者具有授权关联，但这一检查不覆盖新建 issue 路径；该具体示例还受仓库名称和现有 area 标签条件限制。工作流先通过环境变量将 issue 内容写入 issue_context.md，再让智能体使用 read_file 和受限 echo shell 工具读取。准备步骤通过环境变量传值，避免了直接将表达式插入 shell，但不能把 issue 文本变成可信指令。这是工作流信任边界问题，不代表所有调用都允许不受限 shell 访问。

Gemini 分析步骤清空 GITHUB_TOKEN，但此前 checkout v5 仍在同一工作区的 .git/config 保留 Git 认证。即使一个环境变量为空，可读取的凭据仍可能存在。任务还带有 Gemini API 与云工作负载身份输入，后续打标签步骤也使用凭据。5 月加固 PR 禁用了 checkout 凭据保留，但不能吊销显式提供给智能体的凭据，也不能替代其他工具、触发和权限控制。

Google 要求更新加固后的工作流及工具，或停用旧版分流，并禁用 checkout 凭据保留、限制工具、轮换受影响 runner 上存在的密钥。应审计每类触发，将不可信分析与经过严格授权的写操作分离，调查暴露时保留历史运行及签发方审计证据。CISA 的 12 月 2 日补充记录标注未见利用，不能将其写成部署安全保证。这些来源未公布攻击 IoC 或已确认损失总额。
