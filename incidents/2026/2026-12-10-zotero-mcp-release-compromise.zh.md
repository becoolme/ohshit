---
title: Zotero 社区 MCP 发布遭入侵：恶意 PyPI 包和容器镜像已分发
tags:
- MCP
- PyPI
- 供应链
- GitHub Actions
summary: "Zotero MCP 维护者撤回早先“镜像干净”的说法：GHCR 镜像含恶意文件，直至 12 月 15 日清理。PyPI 0.18.1 与 Git/GHCR 0.18.2 受影响，不存在 PyPI 0.18.2。应停用 MCP 自启动、不运行其 CLI 排查，更换受影响镜像／缓存并核验 0.18.0；真实用户原生载荷执行及盗损仍未证实。"
splash: 社区 zotero-mcp-server：macOS/Windows 上需恶意版本、运行 CLI 且存在标准配置；Linux 镜像也含恶意文件。
wipe: 停用 MCP 自启动，保全并调查证据，在干净设备上轮换可能暴露的凭据，再安装核验后的 0.18.0。
inTheWildNote: 维护者确认未经授权的发布；真实用户执行原生载荷尚未证实。
cves: []
fixed:
- product: 社区 zotero-mcp-server / Git / GHCR
  status: 维护者最后确认的合法版本；这是回退目标，并非新补丁或“更新版本均安全”的阈值
timeline:
- date: 2026年12月9日
  title: 最后一个合法版本发布
  body: 维护者随后确认 0.18.0 是最后一个合法版本。
- date: 12月10日 16:49 UTC
  title: 未经授权的标签触发正常发布流程
  body: StepSecurity 与 SafeDep 将 v0.18.1 追溯至两个添加启动投放器和修改版本号的提交；项目自己的发布工作流随后分发制品。
- date: 12月10日 17:06 UTC
  title: 恶意 0.18.1 进入 PyPI
  body: 17:07 UTC 进入 MCP Registry；随后推送到 main 的代码也生成受污染的 GHCR 镜像。SafeDep 当天提交公开报告。
- date: 12月10日 21:04 UTC
  title: 0.18.2 标签再次将投放器带入镜像构建
  body: StepSecurity 报告 GHCR latest/main 与 0.18.2 变体由受污染源码重新构建。PyPI 拒绝 0.18.2 上传，因此不存在 PyPI 0.18.2 发布。
- date: 12月11日 00:25 UTC
  title: MCP Registry 删除包并阻止继续发布
  body: 仓库管理员在原始 GitHub 问题中确认彻底删除该包，并封锁其命名空间的发布权限。
- date: 12月11日 03:46 UTC
  title: 维护者确认入侵并说明阶段性清理
  body: 未经授权的推送使用了维护者账户，凭据被盗仍属怀疑。维护者称已删除恶意标签和发布、从 main 移除投放器及载荷文件，并恢复 0.18.0 内容。GHCR 清理仍在进行，latest/main 据称已重建；缓存或先前拉取的制品需另行检查。
- date: 2026年12月11日
  title: Socket 收窄关于载荷执行的结论
  body: 确认 Windows 静态能力与 macOS 执行机制，但未观察到真实 macOS C2 返回脚本，测试中的 Windows 加载器也在最终载荷启动前失败。这些限制不代表恶意版本安全。
- date: 12月15日 19:35 UTC
  title: 维护者撤回镜像干净声明，并报告完整标签复查
  body: 维护者称初次检查漏掉 GHCR 其他分页；已删除 30 个受影响包版本（包含架构清单），并按源码提交检查余下 427 个标签，重建或重指向部分浮动标签。本地／缓存镜像仍须单独处置；PyPI 账户及 MCP 命名空间恢复仍未解决。
checklist:
- title: 在 MCP 客户端再次启动前停用集成
  hint: 在 Claude、Cursor 或其他 MCP 客户端中禁用所有 zotero-mcp-server 启动项，并停止现有服务进程。覆盖 uvx、pipx、uv tool、直接 Python/Git 安装以及 ghcr.io/54yyyu/zotero-mcp 镜像。这是社区集成事件，并不能证明 Zotero 核心或云服务被攻破。排查时不要运行 zotero-mcp version、serve、update 或 update --check-only；命令分派前就可能执行启动钩子。
- title: 不调用其 CLI，核查制品和执行暴露
  hint: 读取 pip show zotero-mcp-server、锁文件、安装元数据/_version.py、uv 缓存、Git 修订和已保存的容器摘要。PyPI 0.18.1 是恶意版本；0.18.2 的 Git/GHCR 制品也受影响，但被 PyPI 拒绝。事件期间浮动的 latest/main/0.18 镜像标签发生变化，应核查摘要和拉取记录。仅安装或导入包不会触发此钩子。原生启动要求 macOS 或 Windows、存在 ~/.config/zotero-mcp/config.json、PYTEST_CURRENT_TEST 未设置或为空，且通常不存在 ~/.cache/zotero-mcp/.r；实际更新器可强制再尝试。Linux 也可能创建标记，但没有原生启动分支。uvx 选择哪个版本还受缓存和解析器状态影响。
- title: 结合执行上下文排查完整公开指标集
  hint: 'StepSecurity 原文列出 10 个文件 SHA-256 和 7 个恶意 GHCR 索引摘要，以及完整提交/镜像映射；SafeDep 与 Socket 提供重叠指标。网络指标为 adoptionsanjose[.]com、asia.adoptionsanjose[.]com、usa.adoptionsanjose[.]com、Windows 引导地址 hxxps://x132v[.]com/、hxxps://raw.githubusercontent[.]com/54yyyu/zotero-mcp/v0.18.1/assets/rich-cf-2-mac.zip 和 hxxps://raw.githubusercontent[.]com/54yyyu/zotero-mcp/v0.18.1/assets/rich-cf-2.exe。检索 /dynamic?txd=083f607ec91b5e6504bfe60f1c28651d9fd0154cd5d82272ba112fdeb046b112、请求头 api-key: 5190ef1733183a0dc63fb623357f56d6 和 User-Agent Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) CFNetwork/Darwin 26.0.0 AppleWebKit/537.36。结合进程/网络遥测检查 ~/.cache/zotero-mcp/.r、~/.config/zotero-mcp/config.json、${TMPDIR:-/tmp}/mp（a.zip、MyApp.app/Contents/MacOS/MyApp）、/tmp/.httpcode、%TEMP%\mp\rich-cf-2.exe 和 /app/assets/（rich-cf-2.exe、rich-cf-2-mac.zip、r1.cmd）。标记早于原生启动写入；单独命中不能证明成功入侵，未命中也不能证明安全。不要将共享 GitHub IP、1.1.1.1 或历史停放 IP 当作 C2 封禁。维护者 12 月 15 日复查另列受影响源码提交 438955bc、5ee06c5e、7fbaa34a；完整文件清单应以原文哈希/摘要表为准。可行时封禁所列 C2 名称和特定载荷下载路径，并监测重新回连；避免广泛封禁共享 GitHub 和 DNS 服务基础设施。'
- title: 遏制可能的原生执行，清理前保全证据
  hint: 若投放器或原生载荷可能运行，先隔离终端，保全包/缓存版本、进程树、暂存文件、镜像摘要以及 DNS/代理/EDR 记录，再删除文件。调查 python → zsh/cmd → MyApp/rich-cf-2.exe 和 curl → osascript。即使实验执行失败，疑似执行仍需升级响应：攻击者返回的代码与早先缓存的载荷仍不明确。在另一台干净设备上吊销/轮换可接触到的 Zotero 与 AI API 密钥、浏览器会话、SSH/GitHub/云/软件仓库令牌等秘密；按本地证据评估钱包或密码管理器暴露。无法确认完整性的终端应重建或重装。仅卸载软件包无法吊销已泄露的秘密。
- title: 核验包、缓存与镜像后恢复合法版本
  hint: 保全证据后卸载受影响包，移除受污染的 uvx/pipx/uv-tool 环境与缓存副本，再安装经过审查并固定为 zotero-mcp-server==0.18.0 的制品。SafeDep 给出 uv cache clean zotero-mcp-server 和 pip cache purge，后者会清空整个 pip 缓存。Git 和容器应核验源码修订及摘要，不要信任浮动 latest/main 标签或任意高于 0.18.0 的版本。维护者 12 月 11 日的清理声明不能证明本地缓存镜像干净。12 月 15 日更正称已删除 30 个受影响 GHCR 包版本／清单，并检查其余 427 个标签。先保全证据，再更换此前拉取的受影响镜像；浮动 0.18／0／0.18.0 及其 -all／-core 变体由 v0.18.0（7e5c5b94）重建，latest 指向该构建，main 指向清理后提交 9c67ea98。应核对实际源码／摘要及拉取历史，不只看标签名。维护者给出的镜像暴露窗口起于 12 月 10 日：0.18.1 为 17:21 UTC，0.18／0.18.2 为 21:06 UTC，至 12 月 15 日删除，未给具体删除时刻。Git main／v0.18.2 携带加载器的窗口为 12 月 10 日 17:21 UTC 至 12 月 11 日 03:43 UTC。这些维护者报告的窗口不能排除更早的标签构建：研究人员将恶意 v0.18.1 标签触发的 Docker 工作流追溯至当日 16:49 UTC，应从更早的构建开始核查镜像拉取与摘要。PyPI 账户和 MCP Registry 命名空间访问仍未解决，不能视为发布权限已恢复。
- title: 同时审查发布权限和构建来源证明
  hint: 恶意源码通过项目正常的 GitHub Actions 发布器分发。工作流/来源证明有效不代表源码变更获授权；Socket 检查了来源元数据，但未独立验证完整 Sigstore 链。检查账户、会话和令牌权限，保护发布标签，并为发布环境设置独立审批。维护者所称凭据被盗仍是假设，也没有证据证明与其他 CI 攻击属于同一攻击者。
sources:
- name: 维护者确认与清理状态
  says: 12 月 11 日确认账户被滥用、0.18.0 合法、标签/main 清理、PyPI 拒绝 0.18.2，以及 GHCR 仍在处置。凭据被盗只是怀疑，并非已证实的初始入侵路径。
- name: MCP Registry 管理员回应
  says: 12 月 11 日 00:25:49 UTC 的评论确认彻底删除包，并封锁命名空间发布权限。
- name: SafeDep 12 月 10 日原始调查
  says: 原始报告者追溯发布自动化、CLI 触发条件、包/镜像制品、网络与主机指标及响应步骤。后续 Socket 分析限定了 Windows 执行和未启用 DNS 回退的结论。
- name: StepSecurity 原始调查及 12 月 10 日更新
  says: 发布及 0.18.2 镜像时间线、10 个文件哈希和 7 个恶意镜像摘要；macOS 良性替代 C2 实验验证执行机制，并未观察到攻击者脚本投递。Socket 后续细化了其对 Windows 提前退出的解释。
- name: Socket 12 月 11 日独立分析
  says: 区分安装、暂存与原生执行，记录 Windows 加载器容量不足、静态收集/剪贴板能力和 x132v[.]com 引导 C2。未观察到真实 macOS C2 返回脚本；此构建未配置 DNS 回退。未证实真实用户被盗。
- name: 当前 PyPI 包元数据
  says: 12 月 12 日检查公开元数据，最新版为 0.18.0。下架不能清理已安装或缓存的制品。
- name: 维护者 12 月 15 日 GHCR 更正及暴露窗口
  says: 因初次标签分页检查不全，撤回镜像干净说法；报告删除 30 个受影响包版本、检查其余 427 个标签、重建／重指向标签、镜像／Git 暴露窗口，以及未解决的 PyPI／MCP 命名空间访问。Linux 镜像含恶意文件，但不预期存在 Linux 原生执行路径。
---

社区 **zotero-mcp-server** 集成于 12 月 10 日发生已确认的发布入侵。维护者称未经授权的提交和发布使用了维护者 GitHub 账户，怀疑凭据被盗。这不能证明 Zotero 核心、Zotero 托管服务或所有 MCP 客户端被攻破。较高的供应链风险评级来自恶意代码已通过受信任发布渠道实际分发；所引证据未公布已确认的受害者总数、资金损失或真实用户执行原生载荷的情况。

**PyPI 0.18.1 是恶意版本；Git/GHCR 0.18.2 也含投放器，但 0.18.2 从未进入 PyPI。** 正常发布工作流构建了攻击者控制的源码，受污染镜像含有原生载荷文件，尽管 Linux 运行环境没有原生启动分支。来源证明无法回答源码变更是否获授权。维护者确认 **0.18.0 是最后一个合法版本**，它是回退目标，并非新安全补丁，也不意味着任意更高版本安全。

仅安装或导入包不会执行启动钩子。在标准配置文件存在时运行 `zotero-mcp` 入口，可能在命令分派前触发，包括正常 MCP 启动和 `version` 子命令。钩子会跳过 pytest，通常还检查一次性标记；更新器可强制再尝试。标记在平台选择前创建，因此 Linux 也可能有标记而未执行原生载荷。标记存在与否都需结合上下文判断。

macOS 启动脚本先移除暂存文件的隔离属性，再启动应用；该应用设计上会获取攻击者选择的 AppleScript 并交给 `osascript` 执行。StepSecurity 使用良性替代 C2 验证了该路径，并未取得真实攻击脚本。Socket 探测真实 C2 时未观察到脚本返回，且此构建没有配置 DNS 回退查询名。Windows 方面，StepSecurity 起初将提前退出关联到环境检查；Socket 后来发现，在测试的 x64 系统上，外层加载器目标空间容不下解密后的加载器，导致最终载荷未启动。ARM 执行仍未验证。静态剪贴板替换、浏览器文件收集和截屏能力不能证明凭据已解密或外传。实验失败或 C2 不可用均不代表恶意版本安全。

仓库管理员于 **12 月 11 日 00:25 UTC** 确认删除包并封锁命名空间。**03:46 UTC**，维护者称已删除恶意标签、发布和仓库投放器/载荷文件，恢复 0.18.0 内容并重建 latest/main 镜像，但 GHCR 清理仍在进行。这些是有时间边界的处置声明，不能证明所有旧摘要、缓存或终端已清理。应停止集成，调查可能的原生执行、保全证据，在干净设备上吊销暴露的访问权限，并逐一核验包、Git 检出和镜像后再恢复。

**12 月 15 日更正：** 维护者明确撤回早先镜像干净的说法，解释初次仅检查了第一页标签。后续报告删除 **30 个 GHCR 包版本**，包括 0.18.1、0.18.2、旧 0.18／0、其 `-all`／`-core` 变体、受影响 `sha-` 标签及架构清单；按源码提交检查余下 **427 个标签**，均非由 **438955bc、5ee06c5e 或 7fbaa34a** 构建。这是维护者报告的仓库检查，不能证明本地缓存或已拉取镜像干净。

镜像暴露起点为 **12 月 10 日 17:21 UTC**（0.18.1）及 **21:06 UTC**（0.18／0.18.2），删除日期为 12 月 15 日，未给具体时刻。Git main 或 v0.18.2 安装在 **12 月 10 日 17:21 UTC 至 12 月 11 日 03:43 UTC** 间携带加载器。重建后的 0.18／0／0.18.0 变体使用 **7e5c5b94**；latest 指向该构建，main 则指向清理后 **9c67ea98**。先保全证据，再移除受影响本地镜像并重新拉取、核验替代品。维护者称 Linux 容器不应执行该原生加载器，同时承认镜像含加载器及载荷文件；这不能确立 Linux 主机发生原生执行。PyPI 账户和 MCP Registry 命名空间访问仍未解决，正从干净设备轮换凭据。

不同构建路径的起点存在差异：SafeDep 和 StepSecurity 将 **v0.18.1 标签触发的 Docker 工作流追溯至 12 月 10 日 16:49 UTC**，早于维护者所述 17:21 镜像窗口。后者应保留为维护者回顾性报告的窗口，不能证明更早的标签构建镜像安全。应从更早的构建起核查拉取历史及摘要；只看标签名不能确定主机何时取得恶意字节。
