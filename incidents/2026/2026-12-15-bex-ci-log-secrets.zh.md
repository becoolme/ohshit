---
title: Bex CI 植入物通过公开构建日志泄露云及 Kubernetes 凭据
summary: Socket 新确认 beancount-io 窃密任务已完成，并发现组织范围 App 滥用及痕迹删除。应审计组织全部仓库、停止植入物、撤销推送／App 凭据并轮换暴露的签名及发布秘密；尚未确认已发布构建被投毒。
splash: 持有 HCLOUD_TOKEN、KUBECONFIG 或 AGE_BACKUP_PRIVATE_KEY 的 Bex GitHub Actions，以及 bex-co[bot] 可访问的组织仓库。
wipe: 停止受影响定时任务，移除收集钩子和脱敏绕过，保全证据，再按依赖顺序撤销／重签凭据。
tags:
- Bex
- GitHub Actions
- 供应链
- Kubernetes
inTheWildNote: Socket 确认公开 Actions 日志存在编码后的凭据输出。
cves: []
fixed: []
timeline:
- date: 12月15日 09:26–09:37 UTC
  title: 出现探测及短暂网络外传钩子
  body: Socket 重建一次探测及随后两个将环境／kubeconfig 发往 IP 端点的钩子；两钩子均被回退。分析时探测提交无法从 main 到达，普通历史审查会漏掉。
- date: 12月15日 10:11–10:13 UTC
  title: 植入公开日志收集钩子及脱敏绕过
  body: '三个钩子收集名称类似凭据的环境变量，并在有权限时读取 kubeconfig 及 Kubernetes Secrets。脱敏器放行 EXFILB64:: 行，后续提交恢复可执行位。Socket 确认公开运行 49515784779 中存在编码输出。'
- date: 12月15日 11:03–11:48 UTC
  title: GitHub App 在两个仓库推送短暂窃密分支
  body: StepSecurity 识别 bex-co[bot] 在 bex-co/bex 和 bex-co/beancount-io 的活动，从测试工作流扩展到含 268 个秘密名称的字典。StepSecurity 较早的 API 快照查不到八个 App 提交的运行；Socket 后续从 beancount-io 留存历史确认窃密任务已完成，因此空 API 结果不能证明未执行。字典出现其他项目名称不证明这些项目失陷。
- date: 12月15日 14:23 UTC
  title: 定时生产存活检查输出凭据标记
  body: StepSecurity 记录运行 49562161847 于 14:23:15 UTC 输出 EXFILB64::，没有推送或人工触发。其 16:02:39 UTC、main 提交 6891292baf 的快照仍包含四个被改文件；均不是更晚当前状态的断言。
- date: 12月15日
  title: 同级仓库留存历史确认窃密任务已完成
  body: Socket 报告 bex-co[bot] 在组织范围滥用临时分支工作流并清理痕迹。beancount-io 留存运行确认任务在持有移动应用发布凭据的环境中完成；这不证明发布物被投毒或所有请求秘密均泄露。
checklist:
- title: 轮换前停止受影响定时工作流并移除植入物
  hint: 在受影响仓库停止 deploy.yml 和 alerting-heartbeat.yml 定时任务，同时移除 scripts/lib/ssh-hostkey.sh、scripts/cluster-diagnose.sh、scripts/restore-openbao.sh 的收集钩子及 scripts/lib/public_log.py 的绕过；恢复前检查所有调用方。共享 shell 库在 GitHub Actions 中被 source、且存在 HCLOUD_TOKEN 时即可执行，不能因没有手动构建就排除暴露。植入物仍运行时轮换，可能在下次每小时执行时泄露新凭据。 新报告识别十三个调用工作流，包括 ssh-edge-liveness.yml；应暂停所有受影响调用方，而不止最初两项定时任务。安全保全证据后限制／删除泄露日志或运行，减少继续暴露；删除不能收回副本。
- title: 按依赖顺序撤销并重新签发秘密
  hint: 停止收集后，先轮换 OpenBao root／unseal 密钥及当前／上一把 age 备份私钥，再换 SSH 私钥和 Hetzner HCLOUD_TOKEN，然后是 Terraform 状态及 Cloudflare 凭据，最后是 OIDC 客户端秘密及应用签名／加密密钥。重新签发 bex-system、bex-capi 和 secrets 命名空间全部 Kubernetes Secrets，包括 bex-system/bex-agent-platform-model，并审计下游服务。按报告完整凭据变量清单盘点每个暴露的工作流秘密，确认旧凭据失效。删除公开日志无法收回已被取走的副本。 对实际执行任务可访问的秘密，按扩充来源清单纳入已配置 Hetzner Robot、SMTP、Expo、应用及模型服务商密钥。仅在尝试工作流的 268 名字典中出现，不证明该密钥存在或已泄露。
- title: 保全日志并排查完整指标集
  hint: '报告含七个提交 ID、七个文件／探测路径、一个网络端点及请求头名称、五项标记；完整清单及凭据名见 https://socket.dev/blog/bex-compromise 。第一代端点为 hxxp://109.238.87[.]4:46001/i126 ，请求头 X-I126-Tag。排查 EXFILB64::、i126_exfil、i126、# --- exfil hook (assessment) --- 及 # --- i126 temporary diagnostic hook ---。检查 i126-probe.txt、scripts/lib/ssh-hostkey.sh、scripts/cluster-diagnose.sh、scripts/restore-openbao.sh、scripts/lib/public_log.py，以及已回退的 scripts/fetch-app-kubeconfig.sh／scripts/restore-keyvalue.sh。不要访问端点，也不要在公开工单复现泄露凭据。结合代码、任务和日志判断；单个标记、路径或 IP 命中不能证明失陷。当前日志通道不需要出站连接，因此没有 IP 命中不能排除影响。 StepSecurity 补充 28 行分组指标，含两个仓库十五个提交 ID；完整表见 https://www.stepsecurity.io/blog/bex-co-bex-compromise 。唯一外传端点仍为 hxxp://109.238.87[.]4:46001/i126 。新增标记为 I174_／I180_ 配合 _BEGIN、_END；.HEX=、.REV=、.DOT=；PYEXFIL；I164_、HELLO_I164、BEGIN_T2、JSON_HEX=、JSON_GZB64=。排查 ops/i<NNN>-*、i126-probe 分支，restore-i126-a 调度输入，以及 .github/workflows/i174-p1-exfil.yml／i180-e2-exfil.yml（blob 9e4ffae20782aafd0905da12197f96396dcb2e5a）。同级仓库早期工作流文件为 .github/workflows/ 下的 i164c-exfil.yml、i164t-trivial.yml、i164t2.yml、i180-e1-exfil.yml。保全来源中的提交／运行标识，包括定时运行 49562161847；命中仍需上下文，不能证明执行或数据访问。'
- title: 审计基础设施访问并核对仓库推送
  hint: '检查 12 月 15 日 09:26 UTC 起的 Hetzner API 活动、控制平面 SSH 登录、OpenBao 审计、Terraform 状态桶访问及 GitHub 审计日志。将 GitHub 审计和 Events API 与可达历史核对：已删除分支及被改写／不可达提交可能不在普通克隆中。调查维护者账户及会话，但不能将作者元数据当作身份证明。采用服务端强制审查／签名的分支保护；本地 pre-push 钩子无法强制访问控制。 StepSecurity 现将探测重建为已删除的侧分支，解决此前歧义。按其操作标签分析的预防性建议，将两个仓库的组织审计追溯至少至 04:00 UTC；这不是已确认攻击起点。撤销维护者推送凭据（PAT、SSH 密钥、OAuth 授权及活动会话），重生 bex-co[bot] GitHub App 私钥，检查安装权限、令牌创建、运行删除及部署环境规则／审查人。App 具有 environments: write，不能假设分支限制未被更改。通过泄露 Kubernetes 凭据取得 App 身份仍是假设，未确认因果。'
- title: 恢复自动化前验证实际恢复结果
  hint: 与响应团队检查保留的 runner／主机状态及下游改动，必要时从可信来源重建失陷执行环境。实际测试备份恢复：恶意 restore-openbao.sh 输出秘密后即成功退出，并未恢复。审查脱敏代码改动、按工作流限制秘密，并监测异常编码公开日志输出。Socket 分析时快照未确立厂商确认的安全版本或已完成恢复。将审计扩展到组织全部仓库，依据审计／runner 记录核对临时分支、被删运行及环境访问。针对 beancount-io 已完成任务，盘点并轮换可触及的移动应用发布、软件包发布、签名／公证及 App 凭据；恢复发布前审计发布渠道使用并验证已分发产物。这是针对凭据暴露的遏制措施，不代表发现恶意发布物。
sources:
- name: Socket 原始 Bex CI 失陷调查
  says: 完整研究分析七个提交、执行条件、脱敏绕过、已确认公开日志输出、完整指标／凭据变量清单及有顺序的处置；后续补充组织范围 App 滥用、痕迹删除及 beancount-io 移动应用发布环境中已完成的窃密任务；维护者账户失陷属研究判断，AI 参与仅是推测。
- name: StepSecurity 独立的 Bex 三阶段 CI 调查
  says: 完整独立报告确认四次早期日志输出、后续定时执行、十三个调用方及探测侧分支历史；识别两个仓库的 App 分支及较早的零运行 API 快照；Socket 后续留存运行证据缩小了该不确定性。提供 28 行分组指标、扩充凭据清单及推送／App 密钥撤销、环境和审计指引；网络送达属间接证据，不是已验证服务器收讫。
---

Socket 于 12 月 15 日调查发现，开源自托管部署平台 **bex-co/bex** 被加入凭据收集逻辑。研究人员确认 **公开 GitHub Actions 日志存在编码后的凭据输出**，包括运行 **49515784779**。这项直接观察支持 L4，但不代表所有 Bex 安装或下游云账户均失陷。报告未公布 CVE 或修复版本。

分析的七个提交跨越 **09:26:14–10:13:28 UTC**。早期钩子通过 POST 向 IP 端点发送压缩／Base64 编码后的环境及 kubeconfig，随后很快回退；后期三个脚本中的钩子以 **EXFILB64::** 分块输出秘密，同时修改项目日志脱敏器，放行这些行。压缩编码绕过字面秘密匹配；后期收集通道就是公开构建日志，不需要网络回连。

执行前提是 **GitHub Actions 中存在相应凭据**：被 source 的 SSH 库需 HCLOUD_TOKEN，集群诊断需 KUBECONFIG，OpenBao 恢复需 AGE_BACKUP_PRIVATE_KEY。两个每小时执行的工作流会加载共享库，因此无需人工操作。具备集群权限的钩子读取 kubeconfig 及 **bex-system、bex-capi、secrets** 命名空间 Secrets，并专门请求 **bex-system/bex-agent-platform-model**；Socket 未取回该对象，不能确认其内容。应将已执行工作流可触及的凭据视为泄露，不虚构受害者或遭访问下游系统数量。

Socket 称分析时 main 提交 **1e5110fa** 仍含后期钩子；这是分析时观察，不是当前仓库状态断言。其根据认证推送记录及与正常开发交错的活动判断维护者账户可能失陷，并未指控账户持有人实施攻击；AI 编排仍未获证实。一个探测提交不可达；Socket 最初报告无法区分 main 历史改写与侧分支删除，下文 StepSecurity 后续重建已解决此歧义。

应先停止自动收集、移除钩子，**再更换秘密**，按依赖顺序轮换并审计下游使用。删除公开日志无法收回已泄露密钥。恶意恢复脚本会未执行恢复就返回成功，备份演练显示绿色不能证明可恢复。排查步骤列出唯一网络端点，并链接完整指标及凭据清单；路径、标记和元数据须结合上下文调查。

**12 月 15 日独立调查补充：** StepSecurity 观察到 **四次早期运行**输出编码日志，合计约 **264,000 个字符（含时间戳前缀）**；这是输出量，不是秘密数、用户数或被盗字节数。三个更早的任务执行网络钩子，日志无传输错误；这是较强间接送达证据，不是接收服务器确认。其 **14:23:15 UTC** 的 `ssh-edge-liveness.yml` 定时运行 **49562161847** 也输出标记，确认自动执行，而不只是识别可能的每小时路径。更晚 **16:02:39 UTC**、提交 **6891292baf** 的快照仍含四处改动；观察均限于各自时点。

研究人员解决此前探测历史歧义：`i126-probe` 是随后删除的侧分支；另识别 **bex-co[bot]** App 在 **bex-co/bex 与 bex-co/beancount-io** 的活动。八个 App 提交向短暂分支加入窃密工作流，扩展至 **268 个请求秘密名**。已验证 web-flow 签名说明提交经 API 创建，不证明内容可信。字典出现其他项目名称及未定义秘密的抓取残留，不能证明那些项目失陷。

StepSecurity 较早的公开 API 查询对这八个 App 提交返回 **零工作流运行**，无法区分未执行与运行被删除。**Socket 在 12 月 15 日后续更新中，从 beancount-io 留存历史确认窃密任务已完成**，包括持有移动应用发布凭据的环境。报告还发现失陷 **bex-co[bot]** 身份在组织范围滥用临时分支，并删除分支、工作流及运行日志。因此空 API 或干净克隆不能排除该活动。同级仓库已完成任务，不证明所有请求秘密均存在，也不证明每个被针对仓库均泄露数据。发布／签名权限带来发布物被投毒的风险，但报告未确认此类发布物。GitHub App 凭据最初取得路径仍未确定；经泄露集群秘密取得身份仅是假设，平台已有代理路径也是另一可能。

处置现需补充 **撤销维护者推送凭据及活动会话、重生 GitHub App 私钥、检查安装权限及环境规则**，并预防性检查两个仓库至少 **04:00 UTC** 起的审计。轮换已执行任务可访问的秘密，不能仅凭请求名称认定泄露。限制／删除公开日志减少继续暴露前先保全证据。排查步骤覆盖扩充来源指标表及全部网络指标。

将处置扩展至最初检查的两个仓库之外：核对组织审计记录、临时分支及被删运行，盘点已完成任务可触及的凭据。轮换受影响的移动应用发布、软件包发布及签名／公证凭据，恢复发布前检查发布渠道活动和已分发产物。组织公开仓库规模不是受害者或失陷安装数量。
