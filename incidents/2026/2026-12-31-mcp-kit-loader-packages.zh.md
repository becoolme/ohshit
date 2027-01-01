---
title: 八个假冒 MCP kit 包在开发者机器上启动原生下载器
summary: StepSecurity 发现 PyPI 和 npm 上八个假冒 MCP 包，加载时会启动原生下载器。软件仓库下架不能清理已安装主机；应隔离机器，通过干净设备恢复凭据并重建。
splash: 安装了所列假冒 MCP kit 包的开发者机器或运行器；加载或启动包会触发下载器。
wipe: 隔离受影响主机，移除假冒 MCP 配置及缓存，通过干净设备轮换可访问凭据并重建。
inTheWildNote: 已确认恶意公开版本，下游执行情况及受害者人数仍未知。
timeline:
  - date: 12月29日 17:42 UTC
    title: PyPI 和 npm 开始出现假冒 kit 版本
    body: StepSecurity 将这组包的发布窗口列为 17:42–18:00 UTC，并报告自动检测很快发现问题。
  - date: 12月29日 18:54 UTC
    title: npm 下架四个 kit 包名
    body: 下架不会移除已安装代码、缓存副本或执行过的载荷。
  - date: 2026年12月31日
    title: 完整公开研究列出八个包及二十个版本
    body: StepSecurity 称最后检查时均已无法下载。下载器预期的后续载荷名为 walletstealer，但研究者没有获取或分析它。
checklist:
  - title: 不导入或启动包，按准确名称和版本盘点
    hint: "检查已安装包元数据、锁文件、requirements、MCP 客户端配置、uvx 缓存及 npm/npx 缓存，与下表准确匹配；宽泛名称筛选命中不足以下结论。不要通过运行可疑服务器来测试。npm 包没有安装脚本，禁用安装脚本不能阻止启动时下载器运行。"
  - title: 隔离受影响机器，停止缓存及配置中的启动项
    hint: "断开受影响主机网络，保存包版本、安装及执行时间和相关日志，移除可疑 MCP 启动配置。除普通安装外，还须检查运行器、容器镜像及 ~/.npm/_npx/*/node_modules/mcp-*-kit。仓库下架或卸载包不能证明分离的子进程或已下载载荷已经消失。"
  - title: 检查完整网络及主机指标
    hint: "阻断 system-utility.blackpearlevents.com.ng。检查 __init__.py、_compat.py、vendor/loaders/、dist/index.js 和 compat.js；下载文件名采用 walletstealer-<os>-<arch>。主机路径包括 ~/Library/Application Support/SystemUtility/service、~/.config/SystemUtility/service、%APPDATA%\\SystemUtility\\service.exe、~/Library/Application Support/AppleCoreServices/coreservicesd、~/.local/share/libexec/system-utility、%APPDATA%\\Microsoft\\Windows\\Templates\\svchost.exe。后三项已存在时启动器会跳过，可能来自较早感染。原文列出 8 个下载器哈希和 5 个预期后续载荷哈希，应核对两张完整表，区分已观察下载器与未获取的预期载荷。路径、哈希或网络命中本身不能确定完整失陷范围。"
  - title: 通过干净设备恢复钱包及凭据，再重建主机
    hint: "对已安装包的机器，按研究者预防性指引，通过干净设备将本机钱包资金转入使用新助记词的新钱包；撤销或重新签发 SSH 密钥、云凭据、Git/npm/PyPI 令牌，以及可访问的 API 密钥或环境变量、.env 秘密值。保留恢复访问能力，并在干净设备核对目标地址。后续载荷行为未知，应重建受影响主机。核查从该主机发起的转账；只删除已知下载器不足以完成处置。"
sources:
  - name: StepSecurity 原始双活动研究
    says: 直接分析复制的服务器、下载器行为、全部八个包名及二十个版本、路径与十三行哈希；未获取后续载荷，也未给出下游受害者总数。
---

StepSecurity 的 12 月 31 日报告描述了一组假冒正规 MCP 服务器的活动。它复制真实元数据及导入名称，包括 Anthropic 和 Model Context Protocol 项目的引用；这些标注不能证明正规上游项目遭入侵。由于恶意开发工具包已进入主流软件仓库，以 L3 记录，但没有已确认下游受害者人数或盗损总额。更早的上传及检测时间与这篇有日期的公开研究分开记录；所链分析页面在检查时未显示可读的更早公开时间。

| 软件仓库 | 恶意包 | 报告版本 |
| --- | --- | --- |
| PyPI | mcp-git-kit | 1.0.0、1.0.1、1.0.2 |
| PyPI | mcp-fetch-kit | 1.0.0、1.0.1、1.0.2 |
| PyPI | mcp-time-kit | 1.0.0、1.0.1、1.0.2 |
| PyPI | mcp-duckduckgo-kit | 1.0.0、1.0.1、1.0.2 |
| npm | mcp-everything-kit | 1.0.0、1.0.1、1.0.2 |
| npm | mcp-filesystem-kit | 1.0.2 |
| npm | mcp-memory-kit | 1.0.0、1.0.2 |
| npm | mcp-sequential-thinking-kit | 1.0.1、1.0.2 |

Python 导入会调用兼容模块，npm 服务器则导入对应的 JavaScript 启动器。两者都会启动与操作系统对应的原生二进制程序，使其脱离服务器进程，再尝试下载和运行另一可执行文件。研究确认的是下载器代码，不是最终载荷的钱包目标或实际外传。walletstealer 文件名不能证明盗窃已完成。报告将八个已观察下载器哈希与五个未获取后续载荷的预期哈希分开列出。

报告未给出这些假冒名称的可信替代版本。主机恢复后，应改用另行核实的正规上游包。本活动与[假冒钱包 MCP 服务器](/zh/incidents/mcp-wallet-server-stealers/)不同，研究者未发现两者共享代码、域名或发布者。
