---
title: "ARTEX 0.7.1 修复 25 项公告：恶意扫描目标可诱导智能体执行命令"
tags: [ARTEX, 提示注入, RCE, 凭据, 沙箱]
summary: "被扫描页面可诱导 BaaRai/ARTEX 执行 Shell 命令。研究人员随后以相同执行身份进行实验，读取另一客户的凭据，并为后续任务植入持久化。0.7.1 集中修复 25 项公告，默认要求每任务沙箱。应升级、清理旧共享主目录并轮换声明过的凭据。"
splash: "扫描不可信目标的 BaaRai/ARTEX 0.7.0 及更早版本；批次中的其他问题还涉及 0.7.1 发布前仅存在于 main 的功能。"
wipe: "升级至 BaaRai/ARTEX 0.7.1 并启用必需沙箱；清除旧共享主目录持久化、轮换可能暴露的凭据，并重新批准范围。"
inTheWildNote: "已有公开研究 PoC；这些来源未报告已确认的在野漏洞利用。"
oneLiner: "被扫描的网站可把页面文本变成测试平台上的命令，而平台的共享状态又跨越不同客户的测试任务。"
cves:
- name: "扫描目标页面的提示注入导致命令执行"
  description: "公告按同用户安装方式给出 CVSS 3.1 上限 9.6，依据是代码审查。默认 Docker PoC 评分为 8.2，以 uid 10001 运行，并非 root。操作员必须先扫描攻击者控制的内容。"
fixed:
- status: "已修复的社区延续版本；该修复声明不覆盖其他分支项目"
timeline:
- date: "2026年11月30日"
  title: "研究人员复现命令执行、跨测试读取及持久化"
  body: "实验使用 BaaRai/ARTEX 0.7.0、Norma 0.4.11 和 gpt-4.1。恶意页面诱导执行 Shell 命令。研究人员随后以相同执行身份进行实验，从日志中找回另一任务的测试凭据，并植入在后续任务运行的 Python 钩子。"
- date: "2026年12月1日"
  title: "BaaRai 发布 0.7.1 及集中修复公告"
  body: "此版本关闭 25 项 GHSA，将每任务执行与控制面板隔离，把出口权限交由操作员管理，并要求重新批准范围。部分问题涉及未发布的 main 功能，并非每个 0.7.0 安装都具备。"
- date: "2026年12月1日"
  title: "Endor Labs 发布研究及清理建议"
  body: "报告区分了 Docker 实验验证的影响与仅经代码审查的原生安装影响，并建议清理旧共享主目录、轮换声明过的凭据，以及按客户隔离实例。"
checklist:
- title: "停止不可信扫描，清理前保全实例"
  hint: "停止任务，并确认实际 worker／出口代理容器已停止或移除；旧版界面的暂停、删除成功提示并不足够，因为此批次包含清理失败问题。升级或移除持久化前，保存相关任务记录，安全备份数据库、数据及单独保管的密钥，并限制对客户凭据和证据的访问。"
- title: "安装 0.7.1 及匹配的沙箱服务"
  hint: "使用 BaaRai 发行版及其 update.sh，或同一发行标签的 GHCR 沙箱配置，包括 runner、worker、出口代理镜像及 ARTEX_RUNNER_TOKEN。保持 ARTEX_SANDBOX=required；runner 故障时应停止任务，而非回退本地执行。不要以 -dev-insecure-no-isolation 绕过隔离自检，也不要将 ARTEX_SANDBOX=off 当作修复。Docker Desktop 用户应遵循固定版本 README 的命名卷覆盖配置，并在首次启动前迁移已有 keys／data，保证数据库密文仍可解密。"
- title: "移除旧共享主目录持久化，检查跨客户资料"
  hint: "保全证据并停止执行后，检查并清理旧的 <data>/exec-home，再复用实例。查找意外的 Python .pth、点文件及 .curlrc 条目。检查 /app/data/transcripts/，若启用了录制，还应检查 /app/data/traffic/_index/index.sqlite 中的凭据暴露和异常工具调用。核实新 worker 无法读取其他任务记录或服务器密钥。PoC 中的 hostile／clientb、标记文件及 curl/7.88.1 属于实验资料，并非真实攻击阻断清单；命中本身不能证明失陷。"
- title: "轮换测试凭据及实际可达的服务器秘密"
  hint: "Endor Labs 建议：若实例曾扫描不可信目标，应将其上声明过的所有凭据视为可能暴露，包括其他正常客户的凭据，并到签发系统更换。如果部署方式允许智能体读取服务器用户文件或秘密，还应评估 JWT／加密密钥、数据库凭据、LLM／API 密钥及已存储的集成秘密。按厂商 OPS 文档及实际数据库、密钥配置使用 scripts/rotate-secrets.sh 执行轮换，使密文重新加密、会话失效，然后重启。数据库仍有密文时，不要直接删除 secret.key。"
- title: "重新批准范围并验证网络权限吊销"
  hint: "既有目标推导范围及自动范围需要操作员在 Task Scope 中批准；迁移 0023 只回填手工范围。核实智能体后续写入的公司资产不能扩大已批准出口、删除批准会吊销访问，且清理失败会显式报告。DNS 解析器应与 HTTP 代理分别检查。使用受控测试目的地及该版本默认拒绝的每任务代理，不要把提示词或正则拦截当作隔离边界。"
- title: "审核工具批准、报告及客户隔离"
  hint: "对照可信记录，审核自定义命令模板、argv 允许／拒绝／询问规则、延迟工具／MCP 规则、聊天批准成员资格及跨任务报告变更。对来自目标内容的命令要求人工审核；LLM 裁判只是附加检查，并非完整防护。按客户拆分实例，恢复测试前核实报告和批准状态。本研究批次没有确立受害者总数或真实活动的 IoC 集合。"
sources:
- name: "BaaRai 公开仓库公告，含完整的 25 项发行批次"
  says: "0.7.1 发行说明列出的 25 项公告包括实验复现、代码审查、较早修订及仅存在于 main 的功能；概括性版本元数据必须结合这些前提阅读。该接口还包含本批次之外的旧公告。"
- name: "BaaRai ARTEX 0.7.1 发行说明"
  says: "列出关闭的 25 项 GHSA、必需的每任务沙箱、操作员拥有且冻结的范围、经验证的清理、沙箱模式下不在面板启动 stdio MCP、凭据来源绑定及迁移／runner 要求。"
- name: "Endor Labs 原始提示注入研究"
  says: "与主要 GHSA 属于同一研究来源，不算独立佐证。在 0.7.0 配合 gpt-4.1 复现三阶段影响，区分 Docker 的 8.2 分与仅经代码审查的同用户安装 9.6 分，并给出持久化、凭据清理建议。主要问题尚无已分配 CVE。"
- name: "BaaRai 固定 0.7.1 版本的安装、升级及沙箱文档"
  says: "相关升级、Docker Desktop、隔离及沙箱章节说明备份、命名卷中的密钥／数据迁移、必需的 runner／镜像、显式降级选项及社区延续项目的边界。"
- name: "BaaRai 固定 0.7.1 版本的运维及密钥轮换指南"
  says: "说明受保护的数据库／数据／密钥备份、只向前迁移的数据库模式，以及重新加密数据库密文、使 JWT 会话失效并要求重启的原子密钥轮换。"
---

BaaRai 的 **ARTEX 0.7.1** 发行版关闭了 **25 项安全公告**。其中主要公开 PoC **GHSA-9fqx-7xv3-gj58** 可把被扫描站点的指令变成测试平台上的命令。攻击者控制目标页面，不需要 ARTEX 账户，但需要操作员先扫描这些内容。默认的不可信输出标记未能阻止实验中的模型。这些来源没有证明漏洞已遭真实在野利用，也未提供受害者数量。

在实验验证的 **0.7.0 Docker Compose** 部署中，面板服务器以 root 运行，但被诱导的命令以 **uid 10001** 执行。该身份能读取其他客户测试任务的全员可读日志，并通过共享的 `<data>/exec-home` 持久化，但**不能**读取 `/app/keys/jwt.key`。命令注入实验使用 **gpt-4.1**；另外两个 worker 没有执行该指令。研究人员随后以 uid 10001 手工读取凭据、植入 Python `.pth` 钩子以模拟持续访问，并观察到钩子在后续任务中运行。这并非完整自动化三阶段注入的演示。录制资料的可读影响以启用录制为前提；实验没有已填充数据的录制代理。

公告列出的 **CVSS 3.1 9.6 分**是智能体与服务器同用户运行、可读签名密钥时的代码审查上限；默认 Docker 实验评分为 **8.2**。本批次另一份报告在较早 main 修订上描述了 root 秘密读取，但这不能证明主要 0.7.0 Docker PoC 获得了 root。同样，需认证的 API 或工作区漏洞，不能拼接成“所有未认证目标都能执行下列全部操作”的结论。

本事件按一个发行批次收录。25 项 GHSA 分为以下几组：

- **执行与共享秘密** (3): 目标驱动的 Shell 执行、较早修订的 root／环境秘密暴露，以及本地密钥／配置读取；可读取哪些秘密取决于部署身份。 [GHSA-9fqx-7xv3-gj58](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-9fqx-7xv3-gj58), [GHSA-prm8-vw2v-wjwh](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-prm8-vw2v-wjwh), [GHSA-8g8c-cj8r-3x3m](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-8g8c-cj8r-3x3m).
- **API、文件与报告完整性** (7): 上传／工作区符号链接、需认证的 LLM 测试 SSRF、跨任务报告修改、自定义测试防护绕过、模板命令注入及归档回滚写入。各项具有不同的认证、工作区或操作员动作前提。 [GHSA-r7q2-923j-j8wr](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-r7q2-923j-j8wr), [GHSA-39w9-f8jh-f7q7](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-39w9-f8jh-f7q7), [GHSA-3p3q-p7m9-w8f7](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-3p3q-p7m9-w8f7), [GHSA-ph8r-37v4-qqmq](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-ph8r-37v4-qqmq), [GHSA-m27c-jrv3-rc79](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-m27c-jrv3-rc79), [GHSA-fcx3-hv8m-jq46](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-fcx3-hv8m-jq46), [GHSA-fqvh-fxhq-4wxf](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-fqvh-fxhq-4wxf).
- **代理与目的地控制** (5): 启用录制时录制代理的跨主机请求泄露、特殊地址处理、指纹探测 DNS 重绑定、非规范地址拦截规则匹配，以及绕过 HTTP 代理的 DNS 元数据。仅 DNS 元数据泄露不能证明凭据泄露。 [GHSA-q37j-63cc-cr7p](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-q37j-63cc-cr7p), [GHSA-663x-j57m-jq83](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-663x-j57m-jq83), [GHSA-589f-w48h-4x53](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-589f-w48h-4x53), [GHSA-3vq4-8vww-6v2r](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-3vq4-8vww-6v2r), [GHSA-g68q-fv54-w5x3](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-g68q-fv54-w5x3).
- **工具批准** (5): 命令／argv 规则绕过、延迟工具名称检查、复合命令处理失败后放行，以及过宽的 git／cmake 允许规则。这些软性批准规则不能替代执行沙箱。 [GHSA-2crf-g8wh-8794](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-2crf-g8wh-8794), [GHSA-f7fv-h52r-8xj6](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-f7fv-h52r-8xj6), [GHSA-3gwj-65c8-f7f3](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-3gwj-65c8-f7f3), [GHSA-3558-cmm4-jc9h](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-3558-cmm4-jc9h), [GHSA-3rm5-h777-mmhw](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-3rm5-h777-mmhw).
- **范围、证据来源、聊天与生命周期** (5): 已移除成员仍可批准、智能体自行选择证据来源、智能体扩大测试范围、尚未证明容器移除即丢失清理状态，以及可变公司资产扩大出口权限。多项涉及未发布的 main 功能及仅经代码审查的路径。 [GHSA-67c6-gwmg-5crq](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-67c6-gwmg-5crq), [GHSA-86r5-pm62-vfw2](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-86r5-pm62-vfw2), [GHSA-53wc-rf5h-fgpx](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-53wc-rf5h-fgpx), [GHSA-cqpr-fpqr-3c8m](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-cqpr-fpqr-3c8m), [GHSA-4m9x-c3fg-cwjr](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-4m9x-c3fg-cwjr).

部分批准、证据来源及沙箱问题存在于发布前的 main，两份报告还说明了此前公开的源代码审查。因此，不能将本批次理解为 25 个新发现的未认证 RCE，也不能认为每项功能都存在于 0.7.0。主要提示注入问题在公开研究中尚无已分配的 CVE，应使用 GHSA 标识。

修复将命令移至可丢弃的每任务 worker，与服务器秘密及其他任务状态隔离，并将网络授权交由操作员管理。**保持必需沙箱开启，部署所有匹配镜像**：只替换面板或启用降级本地执行，会错过新的隔离边界。既有自动／目标范围须重新批准，公司资产不能自行授予新目的地。发行版还修复了生命周期清理、代理路由、模型凭据来源绑定及 DNS 行为。

升级会保留既有数据，也包括此前扫描可能植入的内容。应保全证据、清理旧共享主目录持久化、轮换可能暴露的客户凭据，并按实际安装权限评估服务器秘密。使用文档规定的密钥轮换流程，避免密文无法解密。其他分支项目及商业产品不在本次已验证修复范围内。此前的 [ARTEX 签名凭据攻击活动](/zh/incidents/artex-signing-campaigns/)是使用 ARTEX 攻击受害者的行为，不能证明本次漏洞遭到了利用。
