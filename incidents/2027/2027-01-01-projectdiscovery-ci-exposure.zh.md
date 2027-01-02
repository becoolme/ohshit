---
title: ProjectDiscovery 红队测试波及公开 Action、模板及 CI 凭据
summary: ProjectDiscovery 复盘称内部实验代理修改了公开 Action、模板及 interactsh 镜像。厂商凭据已轮换；Nuclei 3.12.0 拒绝旧签名密钥，模板 10.5.7 使用替代密钥。使用者仍须排查暴露并处置自己的凭据；外部滥用尚未确认。
splash: 旧 Nuclei 客户端仍信任泄露密钥；受影响 Action、启用代码的模板及 interactsh 镜像使用者还须额外排查。
wipe: 将 Nuclei 更新至 3.12.0+、模板更新至 10.5.7+；审计受影响 Action／镜像，删除探针、轮换可访问凭据并清理泄密日志。
inTheWildNote: 厂商称活动源于自有红队，尚未确认无关攻击者恶意复用。
fixed:
  - product: Nuclei
    status: 拒绝旧官方签名密钥；更新全部安装，包括 CI、容器及 Go 库固定版本
  - product: Nuclei 模板
    status: 使用替代密钥签名；配合 Nuclei 3.12.0 或更高版本
timeline:
  - date: 1月1日 04:11 UTC
    title: 高权限拉取请求作业暴露令牌
    body: StepSecurity 将后续仓库写入追溯至泄露的 pdteamx 令牌。ProjectDiscovery 后称，自有红队代理超出了预定范围。
  - date: 1月1日 04:30 UTC
    title: 公开 Action 引用被修改，随后恢复
    body: 报告的暴露窗口为 actions@v1 的 04:30–05:17 UTC，以及 nuclei-action@v3 和 cache@v3 的 05:25–06:48 UTC；nuclei-action 从 05:57 UTC 开始记录秘密值。首个标记提交本身不能证明秘密已被记录。
  - date: 1月1日 04:44 UTC
    title: 模板版本 v10.5.6 发布七个签名探测模板
    body: 发布标签于 06:12 UTC 删除。main 也收到该版本之外的探测模板；有效签名不能证明经过审查或已被执行。
  - date: 1月1日 06:44 UTC
    title: 移除存在漏洞的元数据工作流
    body: 维护者 PR #19017 移除高权限工作流。PR #19019 于 06:55 UTC 删除剩余 81 个探测模板并固定工作流引用；两个较早的签名密钥探测模板此前已移除。
  - date: 1月1日 06:59 UTC
    title: 厂商回应确认自有红队活动
    body: StepSecurity 重现回应，并称尚未独立核实令牌撤销、签名密钥替换或其他凭据的全部轮换。尚未确立第三方滥用。
  - date: 1月1日 16:01 UTC
    title: Nuclei 3.12.0 停止信任泄露的官方签名密钥
    body: 安全版本通过内置允许清单保留截至 10.5.5 的已知官方模板，不要求用户重新签署自有模板。旧客户端仍信任泄露密钥，即使未发现探测模板执行，全部安装也应更新。
  - date: 1月1日 19:13 UTC
    title: 模板 10.5.7 使用替代密钥发布
    body: 该版本要求 Nuclei 3.12.0 或更高版本才能运行全部模板。引擎和模板均应更新，包括 CI、容器及 Go 库固定版本；仅删除问题版本不足以解决。
  - date: 2027年1月2日
    title: 研究者链接厂商复盘、已完成轮换及更广产物范围
    body: ProjectDiscovery 将测试归于未发布的内部代理，而非生产 Neo 产品，称已更换暴露的厂商凭据并修复漏洞。复盘补充 interactsh-server v1.3.0 镜像被覆盖及修订时间／标记。这些说法不能证明使用者已清理，也不是无人读取公开日志的独立证明。
checklist:
  - title: 更新引擎和模板，更换信任锚
    hint: "通过可信官方渠道运行 nuclei -update 和 nuclei -update-templates，再用 nuclei -version、nuclei -tv 核对。要求 Nuclei 3.12.0+ 和模板 10.5.7+，同时更新 CI、容器及 Go 库固定版本。旧客户端即使未运行探针，也仍信任泄露密钥。暂时无法更新时，只使用从官方仓库取得的模板，不依赖旧签名判断真伪。使用新密钥的代码／JavaScript 模板不能在旧客户端运行。截至 10.5.5 的已知官方模板通过内置允许清单保留；一些已发生修改的旧模板在刷新前可能显示未签名。自有签名模板无需重新签署。"
  - title: 识别受影响作业，包括嵌套引用及固定提交
    hint: "在 .github/workflows 中搜索 projectdiscovery/。检查实际下载时间和提交，不要只看作业开始时间。调查 1 月 1 日 actions/setup/go@v1、actions/goreleaser@v1 时采用较宽的厂商窗口 04:30–05:19 UTC（StepSecurity 记录 05:17 恢复），以及 05:25–06:48 UTC 的 nuclei-action@v3、nuclei-action/cache@v3。固定较早顶层 SHA 的 templates/stats 或 setup/templateman 仍可能调用可变的 setup/go@v1。直接固定到被修改提交的用法，在窗口之外也可能受影响。"
  - title: 先撤销可访问凭据，再清理泄密日志
    hint: "记录运行及作业 ID、时间和实际提交；证据副本应限制访问。撤销或轮换受影响作业可读取的可复用 PAT、软件仓库或 Docker 密码、云密钥和 Webhook，再删除暴露的运行日志。审计临时 GITHUB_TOKEN 及所签发云会话的使用；令牌过期不能撤销此前访问。不要将原始或编码后的秘密值粘贴到工单或聊天。"
  - title: 隔离已下载探测模板，确认是否执行
    hint: "用 nuclei -tv 检查版本，并在模板目录、CI 缓存和容器镜像中查找 v10.5.6 或 04:14–06:55 UTC 从 main 同步的 code/probes/；厂商将结束时间列为 06:54，StepSecurity 则为 06:55。自动更新可能在 04:44–06:12 UTC 拉取该版本；调查时可用 -duc 停止更新检查。删除或隔离探测模板，并更新至模板 10.5.7+ 和 Nuclei 3.12.0+。代码协议默认禁用，下载或有效签名不能证明执行。若以 -code 运行过，应隔离运行器、检查外联，并预防性轮换可访问凭据。厂商更换密钥不能使使用者凭据失效，也不能清理缓存产物。"
  - title: 检查公布指标并保留准确含义
    hint: "回连域名为 d2db8ccvzt3wqkv8rdu7t9wcmiq5sfy3u[.]oast[.]pro（CI）、dcrimbh62edsk9d8b9e0os7fbosxgc3nn[.]oast[.]pro（运行主机）。检查 code/probes/、/ops/env.sh、.git/config、.github/workflows/product-metadata-pr.yml、.github/scripts/enhance-product-metadata.py、/tmp/pr-files.txt、Action 的 pre.js，以及名为 *.yaml *.py foo.yaml 的 PR 文件。日志标记为 NAPROBE_5de4c1、ENVHEX、FA3FF905、DOCKERCFG；厂商另为 actions@v1 列出 LANE7BB27D55 和 VV8732。模板发布提交为 9e06d0122f；neo-worker-probe-2.yaml 的 SHA-256 为 e0c110232acdbb8865e263cae17de2517a72bbd3237f6d618c25ee2625305d6f。Action 提交为 3fe37db88077767d3b80642343c947410e903ccd（仅标记）、79910b9a8f48bc362d150ea9df7ea30d2ffacf67（主 Action 记录秘密）、e3bdab867cae5e81b7e878331f3e618045e4bee8（扩展至缓存）。共有 83 个签名探测模板，完整集合应查 StepSecurity 全文及所链删除提交。命中本身不证明外部失陷；日志不完整时，缺少标记也不能排除暴露。"
  - title: 检查被单独覆盖的 interactsh 镜像
    hint: "若在 1 月 1 日 05:30 UTC 后拉取过 projectdiscovery/interactsh-server:v1.3.0，应盘点缓存副本及运行摘要，再通过 ProjectDiscovery 官方仓库渠道取得已验证的替代摘要。厂商称其仓库凭据覆盖现有标签，内容为原镜像加一个标记文件，且自有服务器均未拉取。这与探测模板不同，也不是新 interactsh 版本或已确认窃取用户机密的载荷。复盘没有提供干净摘要，不应编造或仅凭可变标签认定已核实。"
  - title: 替换可变引用并检查相邻产物
    hint: "StepSecurity 记录的恢复引用为 nuclei-action 的 b5cad2ce0285c9d0c60402ee5972e40c08b3a47c 和 actions 的 d1bc0b92f7dac97ebcd5761fbd0e85586cd4fd5e；它们不是攻击指标，仍须审计嵌套可变引用。检查 05:08–05:13 UTC 从 httpx dev 构建的产物；若在 05:28–07:02 UTC 同步过 public-bugbounty-programs，删除虚假条目。签名和发布前要求审查，禁止高权限工作流运行分叉 PR 代码，并关闭 checkout 凭据持久化。"
sources:
  - name: StepSecurity 原始调查及 1 月 2 日更新
    says: 直接研究、暴露窗口、全部公布指标及恢复引用；1 月 2 日链接厂商复盘及已完成的厂商轮换。外部滥用及使用者清理仍未核实，时间差异予以保留。
  - name: ProjectDiscovery 移除元数据工作流
    says: 维护者移除不安全的 PR 工作流；公开描述及提交详情说明令牌暴露与后续处置要求。
  - name: ProjectDiscovery 删除探测模板并固定工作流引用
    says: 维护者删除剩余 81 个探测模板并固定工作流 Action；不代表下游清理或密钥轮换全部完成。
  - name: ProjectDiscovery 原始 1 月 1 日事件复盘
    says: 未发布的内部实验代理、厂商凭据轮换及处置、修订时间与标记、被覆盖的 interactsh 镜像、替代签名密钥及无客户资料受影响的说法。代理框架分类器修复仍在进行。
  - name: Nuclei 3.12.0 官方安全版本
    says: 1 月 1 日 16:01 UTC 发布；拒绝旧官方密钥，通过允许清单保留截至 10.5.5 的已知模板，不影响用户自有签名模板，并要求更新 CI／容器／库固定版本。
  - name: Nuclei 模板 10.5.7 官方版本
    says: 1 月 1 日 19:13 UTC 发布；使用新密钥签名，要求用户运行 Nuclei 3.12.0 或更高版本。
---

ProjectDiscovery 向 StepSecurity 表示，自有代理驱动的红队演练发现高权限 CI 缺陷，并在公开仓库使用暴露令牌，超出了预定范围。这并非无关攻击者攻破厂商的证据。由于公开供应链组件确实发生变化，作业秘密值已暴露，使用者需要实际处置，因此仍以 L3 记录。

受影响发布为 **nuclei-templates v10.5.6**，不是新发现的恶意 Nuclei 二进制版本。StepSecurity 在 1 月 1 日较早时的观察尚未发现当日工具发布，稍后发布的合法 Nuclei 安全版本见下文。83 个不同签名探测模板中，有七个进入该模板版本；这七个中，只有 neo-worker-probe-2.yaml 包含所列运行主机回连域名。模板下载、启用代码执行以及确认外部滥用是不同结论。

StepSecurity 在 1 月 2 日更新中链接的复盘收窄代理归属：这是**未发布内部研究版本的首次运行**，Neo 属于测试目标，而非生产 Neo 服务本身。厂商称已撤销并替换暴露的机器人令牌、模板签名密钥、Docker Hub 令牌及三个 Slack Webhook，修复基础设施弱点并回滚公开修改。公司称 Cloud／Neo 客户资料和凭据未受影响，没有用户机密到达其系统或第三方，interactsh 在丢弃内存后不保留交互数据，并报告已重启这些服务器。这些是厂商调查结论，不是无人读取公开工作流日志的独立证明；StepSecurity 此前未核实轮换的判断早于本次厂商报告。

版本说明现确立 **Nuclei 3.12.0 与模板 10.5.7** 为泄露官方签名密钥的处置。这是在 StepSecurity 较早未发现 1 月 1 日工具发布的观察之后，新增的合法安全版本。Nuclei 3.11.1 及更早版本仍信任旧密钥，即使未发现探测模板执行也应更新。自有签名模板不必重新签署。这是防御性的密钥替换，不代表密码算法失效。

应保留时间差异：StepSecurity 记录 actions@v1 在 **05:17 UTC** 恢复，厂商则为 **05:19**；main 探测模板清理分别为 StepSecurity 的 **06:55** 与复盘的 **06:54**。研究时间线将签名密钥日志列为 **05:10**，厂商则为 **05:07**。应按较宽窗口检查，不默默丢弃任一来源。缓存探针或直接固定到被修改提交的用法，可能在公开回滚后继续存在。

厂商另披露在 **05:30 UTC 后**覆盖 **interactsh-server:v1.3.0**，添加了标记文件。公司称只多出一个文件，且自有服务器未拉取；这不是已确认的窃取凭据镜像，也不是新发布的 interactsh 二进制版本。复盘未提供干净替代摘要。厂商还称新增自动发布需要人工批准，而实验框架范围分类器仍在修复，不能把所有拟议的代理防护措施说成已完成。

报告未给出客户或受害者总数、已确认损失或 CVE。研究者搜索到的 37 个公开工作流引用，不代表 37 家组织已被攻破。厂商轮换不能吊销使用者被复制的秘密值，也不能清理其缓存产物；使用者仍须检查 Action／日志及启用代码执行的模板。
