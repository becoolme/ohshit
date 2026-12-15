---
title: Bex CI 植入物通过公开构建日志泄露云及 Kubernetes 凭据
summary: Socket 确认 bex-co/bex 的凭据收集钩子将编码后的秘密输出到公开 GitHub Actions 日志，小时级工作流可重复执行。应先停止任务、移除植入物，再轮换云、OpenBao、备份及应用密钥；删除日志无法收回已泄露秘密。
splash: 运行过受影响脚本、且可读取云、备份或 Kubernetes 凭据的 bex-co/bex main 工作流及部署。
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
checklist:
- title: 轮换前停止受影响定时工作流并移除植入物
  hint: 在受影响仓库停止 deploy.yml 和 alerting-heartbeat.yml 定时任务，同时移除 scripts/lib/ssh-hostkey.sh、scripts/cluster-diagnose.sh、scripts/restore-openbao.sh 的收集钩子及 scripts/lib/public_log.py 的绕过；恢复前检查所有调用方。共享 shell 库在 GitHub Actions 中被 source、且存在 HCLOUD_TOKEN 时即可执行，不能因没有手动构建就排除暴露。植入物仍运行时轮换，可能在下次每小时执行时泄露新凭据。
- title: 按依赖顺序撤销并重新签发秘密
  hint: 停止收集后，先轮换 OpenBao root／unseal 密钥及当前／上一把 age 备份私钥，再换 SSH 私钥和 Hetzner HCLOUD_TOKEN，然后是 Terraform 状态及 Cloudflare 凭据，最后是 OIDC 客户端秘密及应用签名／加密密钥。重新签发 bex-system、bex-capi 和 secrets 命名空间全部 Kubernetes Secrets，包括 bex-system/bex-agent-platform-model，并审计下游服务。按报告完整凭据变量清单盘点每个暴露的工作流秘密，确认旧凭据失效。删除公开日志无法收回已被取走的副本。
- title: 保全日志并排查完整指标集
  hint: '报告含七个提交 ID、七个文件／探测路径、一个网络端点及请求头名称、五项标记；完整清单及凭据名见 https://socket.dev/blog/bex-compromise 。第一代端点为 hxxp://109.238.87[.]4:46001/i126 ，请求头 X-I126-Tag。排查 EXFILB64::、i126_exfil、i126、# --- exfil hook (assessment) --- 及 # --- i126 temporary diagnostic hook ---。检查 i126-probe.txt、scripts/lib/ssh-hostkey.sh、scripts/cluster-diagnose.sh、scripts/restore-openbao.sh、scripts/lib/public_log.py，以及已回退的 scripts/fetch-app-kubeconfig.sh／scripts/restore-keyvalue.sh。不要访问端点，也不要在公开工单复现泄露凭据。结合代码、任务和日志判断；单个标记、路径或 IP 命中不能证明失陷。当前日志通道不需要出站连接，因此没有 IP 命中不能排除影响。'
- title: 审计基础设施访问并核对仓库推送
  hint: 检查 12 月 15 日 09:26 UTC 起的 Hetzner API 活动、控制平面 SSH 登录、OpenBao 审计、Terraform 状态桶访问及 GitHub 审计日志。将 GitHub 审计和 Events API 与可达历史核对：已删除分支及被改写／不可达提交可能不在普通克隆中。调查维护者账户及会话，但不能将作者元数据当作身份证明。采用服务端强制审查／签名的分支保护；本地 pre-push 钩子无法强制访问控制。
- title: 恢复自动化前验证实际恢复结果
  hint: 与响应团队检查保留的 runner／主机状态及下游改动，必要时从可信来源重建失陷执行环境。实际测试备份恢复：恶意 restore-openbao.sh 输出秘密后即成功退出，并未恢复。审查脱敏代码改动、按工作流限制秘密，并监测异常编码公开日志输出。Socket 分析时快照未确立厂商确认的安全版本或已完成恢复。
sources:
- name: Socket 原始 Bex CI 失陷调查
  says: 完整研究分析七个提交、执行条件、脱敏绕过、已确认公开日志输出、完整指标／凭据变量清单及有顺序的处置；维护者账户失陷属研究判断，AI 参与仅是推测。
---

Socket 于 12 月 15 日调查发现，开源自托管部署平台 **bex-co/bex** 被加入凭据收集逻辑。研究人员确认 **公开 GitHub Actions 日志存在编码后的凭据输出**，包括运行 **49515784779**。这项直接观察支持 L4，但不代表所有 Bex 安装或下游云账户均失陷。报告未公布 CVE 或修复版本。

分析的七个提交跨越 **09:26:14–10:13:28 UTC**。早期钩子通过 POST 向 IP 端点发送压缩／Base64 编码后的环境及 kubeconfig，随后很快回退；后期三个脚本中的钩子以 **EXFILB64::** 分块输出秘密，同时修改项目日志脱敏器，放行这些行。压缩编码绕过字面秘密匹配；后期收集通道就是公开构建日志，不需要网络回连。

执行前提是 **GitHub Actions 中存在相应凭据**：被 source 的 SSH 库需 HCLOUD_TOKEN，集群诊断需 KUBECONFIG，OpenBao 恢复需 AGE_BACKUP_PRIVATE_KEY。两个每小时执行的工作流会加载共享库，因此无需人工操作。具备集群权限的钩子读取 kubeconfig 及 **bex-system、bex-capi、secrets** 命名空间 Secrets，并专门请求 **bex-system/bex-agent-platform-model**；Socket 未取回该对象，不能确认其内容。应将已执行工作流可触及的凭据视为泄露，不虚构受害者或遭访问下游系统数量。

Socket 称分析时 main 提交 **1e5110fa** 仍含后期钩子；这是分析时观察，不是当前仓库状态断言。其根据认证推送记录及与正常开发交错的活动判断维护者账户可能失陷，并未指控账户持有人实施攻击；AI 编排仍未获证实。一个探测提交不可达，没有审计日志无法区分 main 历史改写与短暂分支删除。

应先停止自动收集、移除钩子，**再更换秘密**，按依赖顺序轮换并审计下游使用。删除公开日志无法收回已泄露密钥。恶意恢复脚本会未执行恢复就返回成功，备份演练显示绿色不能证明可恢复。排查步骤列出唯一网络端点，并链接完整指标及凭据清单；路径、标记和元数据须结合上下文调查。
