---
title: "Docker Sandboxes 修复 agent kit 更新后沿用旧授权、重定向已存 API 密钥的问题"
summary: "Docker Sandboxes 0.43.0 至 0.55.0 之前的版本，可能在第三方 kit 改变凭据接收目标后沿用服务授权，使主机代理向新目标发送真实密钥。升级至 0.55.0，复核授权并轮换可能暴露的密钥；已读来源未报告真实攻击。"
splash: "本地 Docker Sandboxes 用户，曾为第三方 kit 批准服务，随后又启动使用该授权的修改版 kit"
wipe: "升级至 0.55.0 或更新版本，保留安全配置，移除不可信 kit 的授权，并轮换可能暴露的服务商密钥"
inTheWildNote: "研究者公开本地虚假密钥 PoC；所引来源未报告真实攻击"
cves:
  - name: "凭据目标授权被记录，却未在运行时执行"
    description: "Docker CNA 给出 CVSS 4.0 5.6（中危）；研究者给出 CVSS 3.1 8.2（高危）及 CVSS 4.0 6.9（中危），计入后续服务商系统影响。"
fixed:
  - status: "执行 API 密钥及 OAuth 的已批准目标限制；空目标授权不授予访问"
timeline:
  - date: 2026年9月21日
    title: "研究者向 Docker 报告问题"
    body: "Peyton Kennedy 将报告标为 ENDOR-VUL-2026-21091。这是私下报告日期，不是公开披露日。"
  - date: 2026年11月30日
    title: "Docker 发布 0.55.0，Endor Labs 公布复现"
    body: "研究者演示修改后的 kit 目标在本地 canary 服务器收到虚假凭据。Docker 发布说明确认已修复目标授权执行。"
  - date: 2026年12月1日
    title: "Docker CNA 发布 CVE 记录"
    body: "记录明确 macOS、Linux 和 Windows 上 0.43.0 至 0.55.0 之前版本受影响，需要操作员先前授权，随后再启动修改后的 kit。研究文章已于 11 月 30 日公开。"
checklist:
  - title: "升级本地 Sandboxes 安装及守护进程"
    hint: "安装 Docker Sandboxes 0.55.0 或更新版本，通过 sbx version 核对版本及构建 ID。升级前按发布说明完整映射，用 sbx settings set <key> <value> 迁移环境变量覆盖项。特别保留 kit.allowedSources、kit.allowLocalKits、kit.ignoreTransparencyLog、kit.requireSignature 和 kit.trustedSigners 策略；已有签名要求时，保存 sbx settings set kit.requireSignature true。没有已保存设置或管理员策略时，签名为可选，并允许本地 kit。重启构建不一致的守护进程。"
  - title: "复核并移除授予不可信第三方 kit 的授权"
    hint: "检查 ~/.config/sbx/credentials.yaml，Windows 为 %APPDATA%\\sbx\\credentials.yaml；复核前移除曾授予第三方 kit 的相关服务绑定。文件保存授权，不保存秘密本身。删除沙箱不会删除其授权。停止让不可信 kit 使用已存服务商凭据；修复版缺失或目标为空的授权不能被视为已获许可。"
  - title: "吊销并轮换可能交给修改版 kit 的密钥"
    hint: "若曾批准的第三方 kit 发生变化，应通过服务商官方控制界面吊销可能暴露的密钥、创建替代项，并更新 Sandboxes 保存的凭据。检查服务商用量及 GitHub 令牌活动、权限，排查未授权费用或仓库修改。sbx secret set 对服务商密钥默认使用全局范围；通过 --sandbox <name> 限定单个沙箱，并收紧服务商权限。缩小范围可限制影响，但不能替代升级。"
  - title: "核查具体 kit，保留证据，不只依赖策略日志"
    hint: "每次 sbx create 都检查 inject 域名及 permissions.network.allow；条件允许时固定不可变提交或经过审阅的本地副本，避免可变标签或分支。保留 kit 版本、授权配置及相关日志，不公开秘密。漏洞复现中 sbx policy log 只记允许连接，不记凭据注入。路径命中或异常域名本身不能证明失窃；报告的回环 canary、示例域名和虚假令牌是测试材料，不是攻击指标。"
  - title: "落实该版本的凭据迁移要求"
    hint: "接收主机凭据的外部端点应使用 HTTPS；0.55.0 不再向普通 HTTP 注入凭据。自定义秘密需检查 sbx secret ls，通过 sbx secret set-custom --placeholder <placeholder> --header <header> 绑定非标准请求头；限定沙箱时加入 --sandbox <name>，或使用 secret.custom.defaultHeaders。少于八个字符的自定义秘密不再被替换，需要更长值；内置服务商密钥不受此长度要求限制。使用没有显式请求头绑定的秘密前，重启 API 版本低于 0.53.0 的守护进程。完整升级动作见发布说明。"
sources:
  - name: "Endor Labs 原始研究及本地复现"
    says: "11 月 30 日披露、虚假密钥测试、授权持久化、共用服务路径、攻击前提、研究者评分、限制及授权复核和密钥轮换措施。"
  - name: "Docker CNA CVE 记录"
    says: "12 月 1 日发布；macOS、Linux、Windows 上 0.43.0 至 0.55.0 之前版本受影响，0.55.0 修复，列出必要用户动作和厂商 CVSS 4.0 5.6。CISA ADP 将利用状态记为无。"
  - name: "Docker Sandboxes 0.55.0 发布说明"
    says: "11 月 30 日版本确认 API 密钥及 OAuth 的目标授权限制，并给出设置、HTTPS 及自定义秘密的迁移要求。"
  - name: "Docker 凭据配置文档"
    says: "说明主机侧替换、全局及沙箱凭据范围、授权文件位置，以及独立的 API 密钥与 OAuth 已批准域名。"
---

agent kit 可以在首次获批时保持正常，再于重新获取时转为恶意。Endor Labs 11 月 30 日报告披露，本地 **Docker Sandboxes** 的 `sbx` CLI 及 `sandboxd` 存在 **CVE-2026-136998**。操作员先批准一个服务商服务及显示的目标；同一 kit 引用的后续版本改变凭据注入域名，还能添加对应网络权限。漏洞版本看到已有服务绑定后，不会要求重新决定，主机代理便将保存的真实密钥替换进发往新目标的请求。

前提是先有授权，之后再执行修改后的第三方 kit。攻击者无需先控制开发者主机，但这不是对全部 Docker 安装都适用的未认证远程攻击。microVM 隔离边界不必失效，真实密钥也不必进入来宾系统。问题在于主机授权向哪里发送凭据；授权会在沙箱销毁后保留。研究者实际演示了版本替换；更广泛的跨 kit 复用是根据设计推断，没有单独演示。

公开测试在 macOS 15.6 arm64 的 0.43.0 上，使用限定沙箱的**虚假 Anthropic 凭据**和回环 canary，没有窃取真实密钥或联系外部受害者。研究者指出十三项内置服务共用代码路径：anthropic、copilot、cursor、devin、droid、github、google、groq、mistral、nebius、openai、openrouter 和 xai。只实际演示了 anthropic，其余十二项没有分别测试。Docker CNA 列出 macOS、Linux 和 Windows，影响范围从 0.43.0 起，至 0.55.0 之前；不能据此认为 0.43.0 之前版本对其他凭据风险也安全。

**升级至 0.55.0 或更新版本。** Docker 11 月 30 日发布说明确认，API 密钥及 OAuth 注入现在会执行已批准目标限制，并将没有目标的绑定视为缺失。当前文档将 API 密钥和 OAuth 域名授权分开。升级前保留现有安全配置：该版本不再读取多项旧环境变量，包括 kit 签名、允许来源及本地 kit 控制，还要求外部凭据替换使用 HTTPS，并增加自定义秘密请求头和长度要求。应结合以上具体迁移步骤和完整发布映射，避免无意丢掉既有策略。

对于可能被修改的第三方 kit，应移除其授权，并吊销、轮换有关服务商凭据；升级不会使已经泄露的密钥失效。服务商密钥默认全局共用，多个沙箱可能使用同一暴露密钥。影响取决于凭据：模型用量可能产生费用，GitHub 令牌权限则决定潜在仓库访问。服务商侧审计及用量记录很重要，因为漏洞复现中的策略日志没有记录凭据注入。来源未给出真实攻击基础设施、受害者人数或损失。

因开发平台已有公开复现，本事件评为 L3，而不是已确认遭利用。Docker CNA 给出 **CVSS 4.0 5.6（中危）**；研究者给出 **CVSS 3.1 8.2（高危）**及 **CVSS 4.0 6.9（中危）**，计入后续系统影响。这是不同评估，不能互换。所引来源没有报告真实攻击。较早的文件复制问题 **CVE-2026-103916** 已于 0.51.0 修复，属于另一个漏洞，不能修复本次问题。
