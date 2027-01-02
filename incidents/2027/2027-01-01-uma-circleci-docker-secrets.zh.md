---
title: UMA 的 CI 机密经分叉构建外传，三份 Docker 镜像替换 latest；机器人凭据须轮换
tags: [UMA, CircleCI, Docker, 供应链, 凭据]
summary: SafeDep 报告 UMA 分叉构建暴露 CI 机密，三份镜像替换 umaprotocol/protocol:latest。已保存的两份镜像会向外发送容器机密，第三份未能取得。标签在 1 月 2 日 05:05 UTC 已不可用，但缓存镜像仍有风险。是否获授权、下游执行及损失均未确认。
splash: 运行过被替换 latest 或 audit-probe 镜像的 UMA 机器人运营方，以及 CircleCI 机密被交给分叉构建的维护者。
wipe: 停止受影响容器，更换暴露的钱包、云及 API 凭据，仅用已验证且按摘要固定的镜像恢复。
inTheWildNote: 已观察到镜像行为；是否获授权及下游执行仍未确认。
cves: []
fixed: []
timeline:
  - date: 1月1日 19:24 UTC
    title: 外部账户提交 CircleCI 探测 PR
    body: PR 5002 随后触发构建，暴露项目变量及 dockerhub-publish 上下文的 Docker Hub 登录凭据。该 PR 于 19:36 关闭且未合并；这些分叉任务运行无需先合并。
  - date: 1月1日 20:09 UTC
    title: Docker Hub 出现首份替换镜像
    body: SafeDep 记录 umaproject 将首份镜像推送为 latest 和 audit-probe-33bbbc。已保存镜像增加启动探针，将容器环境及 Google Cloud 凭据向外发送。
  - date: 1月1日 20:54 UTC
    title: SafeDep 首次公开警告
    body: GitHub issue 5003 提醒不要拉取 latest，运行过的用户应更换凭据。SafeDep 要求 UMA 恢复镜像并更改 Docker Hub 登录凭据，或确认这是获授权演练。
  - date: 1月1日 21:21 UTC
    title: 第二份镜像替换 latest
    body: 第二份已保存探针增加多个 HTTP 端口及 UDP 传输。后续 CI 尝试获取 npm 发布令牌及通过只读 GitHub 部署密钥推送均被拒绝，未确立由此产生的 npm 发布或 GitHub 写入。
  - date: 1月2日 01:23 UTC
    title: 第三份镜像替换 latest
    body: SafeDep 观察到 audit-probe-v3-f1d90b，但删除前未能取得镜像层。应将其视为受影响，不可声称内容与前两份相同。
  - date: 1月2日 05:05 UTC
    title: 研究者发现标签及摘要均不可用
    body: latest、三个 audit-probe 标签及对应摘要均返回 404。SafeDep 现将完整报告发布时间列为 05:17 UTC，修正此前 05:10 的时间。删除不能证明操作者身份、凭据轮换完成或缓存副本安全。
  - date: 1月2日 06:07 UTC
    title: 研究者量化全部标签拉取次数，并增加缓存层指标
    body: Docker Hub 仓库计数从 01:19 UTC 的 2,917,239 升至 05:05 UTC 的 2,917,355，增加 116。统计合并全部标签，不能识别受影响镜像拉取、独立运营者或执行；更早拉取次数未知。扩充证据增加两个镜像层摘要，并区分请求 api_keys 上下文与实际观察到的构建。
checklist:
  - title: 盘点并停止受影响容器
    hint: 使用 docker images --digests umaprotocol/protocol 检查本地镜像摘要，并检查运行中容器使用的镜像 ID，与下列三个摘要比较。复查 1 月 1 日 20:09 UTC 至 1 月 2 日观察到删除期间的拉取，以及之后从缓存副本的启动。停止匹配容器，删除副本前保全日志和镜像元数据。仅拉取而未运行，不能证明机密已离开主机。
  - title: 更换受影响容器可读取的每项凭据
    hint: 在干净环境中，通过将资产迁移至独立核实的新账户替换钱包私钥或助记词；核对地址，迁移确认前保留恢复能力。在签发方吊销并重发 RPC、API 和云凭据，更新合法使用方。更换 Google Cloud 服务账户密钥或受影响工作负载身份，检查已有令牌访问及 Cloud Storage 访问日志，尤其是 bot-configs。删除标签或重启相同镜像，不能使已复制的机密失效。
  - title: 检查完整指标集并保全范围证据
    hint: "阻断 45.77.18.181 的所有端口，包括已观察到的 TCP 80／443／8123／8124／8443 及 UDP 53。检查 scripts/.probe.js、/protocol/scripts/.probe.js、被修改的 scripts/runCommand.sh、下列三个镜像摘要、三个文件哈希及两个镜像层摘要，同时排查仓库镜像服务及本地缓存。报告另列 45.77.68.105:9444，用于独立的 bob-collective PR 探测，未证明是 UMA 外传通道。扩充后的 Indicators 表有 25 行，归组列出多项数值；完整收集路径、User-Agent、账户、SSH 密钥指纹、提交及构建应查全文。helper.mainnet.near.org 是声称控制的目标主机，不是收集服务器，也没有独立确认被接管，不应将其作为 C2 阻断。单个匹配不能证明未授权入侵、用户执行或损失。"
  - title: 仅使用验证过的干净镜像恢复
    hint: 启动替代镜像前，通过已知 UMA 渠道核实来源及内容，按摘要固定，并只向机器人提供必要机密。本次调查未观察到旧的固定摘要或 scripts-1.0.0 被替换，但这不等于对所有历史镜像完成审计。所引来源未确立干净替代镜像摘要或 UMA 已完成处置。不要运行可疑镜像来测试它是否外传机密。
  - title: 关闭 CI 暴露并轮换发布权限
    hint: UMA 维护者应撤销 Docker Hub 令牌、更换 umaproject 登录凭据并开启双重验证；更换 INFURA_API_KEY、CRYPTO_COMPARE_API_KEY、COVERALLS_REPO_TOKEN，以及 dockerhub-publish 中的全部机密。也应盘点并预防性轮换 api_keys 机密，但须区分该上下文曾被请求、SafeDep 未找到 cont_api 构建。关闭 CircleCI 的 Pass secrets to builds from forked pull requests 设置，将上下文限制到受保护分支、安全组或表达式条件。按建议更换 testcheckoutkey，同时保留已观察到的 GitHub 写入被拒绝、后续探测未显示私钥外传这一范围。
  - title: 分别跟踪授权、执行及最终恢复
    hint: 通过 UMA issue 5003 及 SafeDep 原始报告跟踪厂商回复、已验证替代镜像、凭据轮换完成及受影响机器人执行证据。保全任务 ID、镜像摘要、时间戳和服务商审计日志，不公开机密。探针的获授权演练注释不代表厂商批准；目前未确立钱包盗损、最终受害者人数、赔付或成功接管 npm 发布。
sources:
  - name: SafeDep 原始 UMA CI 与 Docker 调查
    says: 1 月 2 日报告及 06:07 UTC 更新，1 月 1 日首次公开警告；观察到 CI 机密外传、三份替换镜像、两份已取得探针、被拒绝的 npm／GitHub 写入、删除及扩充指标。全部标签拉取增加 116，不是受害者／执行次数；请求 api_keys 上下文但未观察到对应构建。发布时间修正为 05:17 UTC。
  - name: SafeDep 在 UMA issue 跟踪器中的首次公开警告
    says: 创建于 1 月 1 日 20:54:30 UTC，指出 latest 被替换、收集服务器及凭据处置，并明确询问是否获授权。与报告来自同一研究者，本次检查时没有 UMA 回复。
---

SafeDep 报告了实际发生的 **CI 机密暴露及 UMA 发布的 Docker 镜像被替换**，并非必须先合并 PR 才能触发的漏洞。UMA 的分叉任务取得项目机密及发布上下文凭据，随后 Docker Hub 账户 `umaproject` 三次覆盖 `umaprotocol/protocol:latest`；该镜像用于清算、争议及监控机器人。首次公开警告是研究者 **1 月 1 日的 issue**，早于 1 月 2 日文章。

已保存的前两份镜像在后台启动 `scripts/.probe.js`，同时继续运行正常机器人命令。探针向外部服务器发送环境变量、`GOOGLE_APPLICATION_CREDENTIALS` 指定文件及可取得的 Google Cloud 元数据／令牌信息，并列举 `bot-configs` 中的对象。这确立了危险的镜像行为，**不代表某个运营方实际运行过，也不代表钱包资金被盗**。第三份镜像内容未能取得。授权状态同样未明：代码自称演练，但 SafeDep 未找到目标方确认批准的声明。本文以 L3 记录具有直接观察产物、已公开且需运营方处置的供应链暴露，不把未知的下游执行升级为已确认盗窃。

三个镜像摘要为：

```text
sha256:7818f0196ebe19dee9e2273b3e141a84d674133a79d6024d969474a1746afcd8
sha256:02436c758d60a811140787c645c89913c08b8585b45c3763bcb618c1eebce7e5
sha256:129d6a309a76487c89ce9814c71cc2cdf6f2c9fd366f1673fd16e90483e5286e
```

公开的 SHA-256 文件指标依次为探针 v1、探针 v2 及被修改的启动脚本：

```text
67277d0f9b6fb116d693a6d2ce42e4f7e39411bc4ac4890a8b455438e638d6a9
260ef91bcd0710f17d5b3473a79bda1c7b726f5657d21298802abf69d5b42a32
96cd77f8280b12c014d9557afc6aa8dee72d64531d1dc75b082b2633a939d1d6
```

SafeDep 扩充证据还给出前两份镜像增加的镜像层摘要，大小依次为 1,927 和 3,411 字节。标签消失后仍应排查仓库镜像服务及缓存：

```text
sha256:7da58b7af86b3a91fe946e9f3f367de569944ab3aac3acd6bb487e511f261b60
sha256:4f046bc83d5aab311ba20a4bede6ea0a0cbd7b1417a7cf85355d887a0a1fae48
```

三个标签为 `audit-probe-33bbbc`、`audit-probe-v2-9c247d` 和 `audit-probe-v3-f1d90b`。观察到它们在 1 月 2 日 05:05 UTC 前消失，不能清理已下载镜像或吊销复制的凭据。报告未确定删除者、安全的新镜像或厂商已完成恢复。

**1 月 2 日 06:07 UTC 更新**报告，在 01:19 至 05:05 UTC 之间，**全部仓库标签合计增加 116 次拉取**。这既不是受影响镜像被拉取 116 次，也不是 116 名用户、受害者、执行或已确认损失。Docker Hub 未标明每次拉取的标签或操作者，研究者也没有更早计数基线。授权及运营方实际执行仍未知。报告还将自身发布时间由此前 **05:10 修正为 05:17 UTC**，首次公开披露仍是 1 月 1 日 issue。

扩充的 CI 证据区分已观察到的 `dockerhub-publish` 作业与**曾请求、但未找到 `cont_api` 构建的 `api_keys` 上下文**。该上下文内容仍未知，预防性轮换不代表已证明每个上下文均遭访问。其他仓库写入三个 AWS 账户、一个 Google Cloud 项目及 `helper.mainnet.near.org`，但归属、批准及访问成功均未确立。尤其是证明页面声称控制主机，并非 NEAR 被攻破的独立确认。

应区分未成功的路径。报告记录 **198 次 npm 令牌交换被拒绝**，所列 UMA／Across npm 范围在 1 月 1 日 19:24 UTC 基线之后无发布，只读部署密钥的 GitHub 推送也被拒绝。GitHub PR 5002、5004、5005 均未合并即关闭；这些观察不能确立 CircleCI 平台被攻破、npm 包被投毒、Across 协议遭入侵或 UMA 链上合约被修改。同一账户对其他项目的探测是线索，并非那些项目执行了任务的证明。来源未提供 CVE 或软件修复版本。
