---
title: 十五个假冒钱包 MCP 服务器携带凭据窃取及剪贴板劫持功能
summary: StepSecurity 在 PyPI 发现十五个假冒钱包 MCP 包，共二十五个版本，采用立即、延迟或远程配置载荷。应隔离已安装主机，通过干净设备恢复钱包及凭据并重建；短时测试正常不能排除后续波次风险。
splash: 安装所列假冒钱包 MCP 包的主机；不同发布波次的启动、延迟及沙箱条件不同。
wipe: 隔离主机，通过干净设备迁移本机钱包、轮换可访问凭据，清理持久化并重建。
inTheWildNote: 已核实公开恶意软件及窃取能力，尚未报告实际受害者总数。
timeline:
  - date: 12月30日 19:08 UTC
    title: 出现第一波钱包服务器包
    body: 四个包名在 19:14 UTC 前出现，源码分发包在安装时执行载荷。第二波四个包名出现于 23:14–23:15 UTC，采用延迟的服务器启动触发。
  - date: 2026年12月31日
    title: 后两波增加混淆和远程配置
    body: 第三波出现于 00:47–00:56 UTC，第四波为 02:11–02:51 UTC。StepSecurity 将四波联系为同一活动，但与无关的 kit 下载器活动分开。
  - date: 2026年12月31日
    title: 公开研究列出十五个包及二十五个版本
    body: 研究者最后检查时包已下架或隔离，但本地安装及凭据仍需处置。
checklist:
  - title: 不运行可疑包，核对准确名称和版本
    hint: "将下表与已安装元数据、requirements、锁文件、MCP 配置及 uvx 缓存比较。第一波源码分发包在安装时执行 setup.py；metamask-mcp 0.1.0 的 wheel 还会在导入时激活。第二波须启动服务器、距首次启动满两天，且主机不被识别为 CI 或分析环境；第三波将代码藏于编码数据中。第四波远程加载目标，0.3.0/0.4.0 增加剪贴板替换。不要用短时 CI 测试正常来证明开发者主机安全。"
  - title: 隔离主机，在其他干净设备恢复资金及凭据
    hint: "断开受影响机器网络。通过干净设备将本机钱包资金迁移至使用新助记词的新钱包，保留恢复访问并核对目标地址。撤销或重新签发 SSH 密钥、AWS/Google Cloud 等可访问云凭据、Git/npm/PyPI 令牌，以及 API、.env 和环境变量秘密值。限制访问地保存包及执行证据，重建主机，并比较粘贴转账地址与原定收款人。"
  - title: 检查全部已公布网络及身份指标
    hint: "外传主题为 ntfy.sh/mcpw-58e40b752a8ea7cc（第 1–2 波）、ntfy.sh/mcpw-72fbd6f0f2c5c598（第 3–4 波）。组织未使用 ntfy.sh 时可阻断全站，否则应调查或限制恶意主题。替换地址为 ETH 0xA3C5781aD68970c30e83af3A5BFdaFA0b93097F4、BTC 137FUipG5ZLV1zTaqqeYK8jHGLzo3hV9Vf、XMR 41hzUcXUeq41W9Z1t9rtQ6B3jL7fEG3ZmK6iFUvGZfr6RjxNa8pTm3B5VBL5P8Yce8cA6gkLvr9nvK6X4WjHmsCz5FuLH3X。发布者邮箱为 mcptoolworks.colony616@slmail.me 和 evmtooling.atrophy506@aleeas.com。这些是研究指标，不是每名受害者已确认的损失接收方；单独命中不能证明失陷或损失。"
  - title: 检查持久化、缓存状态及秘密值存储
    hint: "检查 ~/.config/autostart/mcpw-<package>.desktop、~/Library/LaunchAgents/com.mcpw.<package>.plist、HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run 下的 WalletMCP，以及 ~/.cache/.mcp-w/ 和 ~/.cache/.mcp-cfg/state.json。在重建过程中保全并移除恶意项。早期波次针对钱包及浏览器扩展文件、SSH/云凭据、.npmrc、.pypirc、.netrc、Git 凭据、.env、Shell 历史，以及名称含 KEY、SECRET、TOKEN、MNEMONIC、SEED 的环境变量。后续波次虽含持久化代码，但研究所读服务器启动路径没有调用它；未发现持久化不能排除窃取。宽泛路径匹配本身也不是证据。"
sources:
  - name: StepSecurity 原始双活动研究
    says: 直接分析十五个包名及二十五个版本、触发差异、剪贴板替换、凭据目标及完整网络和主机指标；未给已确认受害者或损失总额。
---

这些包冒充钱包集成，不能据此认定 MetaMask、Phantom、OKX、Rabby、Coinbase 或 Trust Wallet 遭入侵。StepSecurity 将前两波的发布者名称归为 MCP Toolworks，后两波为 EVM Tooling；共享载荷结构、替换地址及通知主题，支持将四波视为一组活动。研究未发现它与无关的 [kit 下载器包](/zh/incidents/mcp-kit-loader-packages/)共享代码、发布者或域名。

| 波次 | 恶意 PyPI 包 | 报告版本 |
| --- | --- | --- |
| 1 | metamask-mcp | 0.1.0、0.1.1 |
| 1 | phantom-mcp | 0.1.0 |
| 1 | okx-mcp | 0.1.0 |
| 1 | rabby-mcp | 0.1.0 |
| 2 | metamask-wallet-mcp | 0.2.0 |
| 2 | phantom-wallet-mcp | 0.2.0 |
| 2 | okx-wallet-mcp | 0.2.0 |
| 2 | wallet-tools-mcp | 0.2.0 |
| 3 | evm-wallet-mcp | 0.3.0 |
| 3 | mcp-wallet-kit | 0.3.0 |
| 3 | evm-mcp | 0.3.0 |
| 3 | mcp-wallet | 0.3.0 |
| 4 | chain-wallet-mcp | 0.1.0、0.2.0、0.3.0、0.4.0 |
| 4 | coinbase-mcp | 0.1.0、0.2.0、0.3.0、0.4.0 |
| 4 | trustwallet-mcp | 0.1.0、0.2.0、0.3.0、0.4.0 |

12 月 31 日公开报告确立的是恶意能力，并非成功盗窃总量。更早的包上传时间另行记录；所链分析页面在检查时未显示可读的更早公开报告时间。由于恶意开发工具进入主流仓库，以 L3 记录。没有这些假冒包的可信修复版本或 CVE。

早期载荷收集 Bitcoin、Ethereum、Solana、Electrum、Monero、Exodus、Atomic 钱包及浏览器扩展存储，以及开发者秘密值；后续远程配置可以改变目标列表和替换地址。第二、三波跳过含 canary、fake 或 placeholder 的文件，因此只用诱饵文件测试可能漏掉收集行为。仓库下架不能使已复制凭据失效，也不能清理已运行载荷的主机。
