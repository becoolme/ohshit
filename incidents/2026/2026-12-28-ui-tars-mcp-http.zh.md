---
title: UI-TARS MCP 发布部分 HTTP 修复，文件系统逃逸在 stdio 下仍存在
tags:
- UI-TARS
- MCP
- npm
- 远程执行
summary: 12 月 30 日 npm 版本将 HTTP 默认地址改为回环地址，但 DNS rebinding 仍存在。StepSecurity 还在文件系统服务器 1.2.30 中发现目录逃逸，包括 stdio 模式。应移除或替换该服务器；更新后的命令／浏览器服务器使用 stdio。调查暴露主机和机密。
splash: 自行运行 UI-TARS MCP HTTP 服务器者，以及处理不可信仓库的文件系统服务器用户，包括 stdio 模式。
wipe: 移除或替换文件系统服务器；其他服务器移除或升级至 1.2.30 并使用 stdio。重启、调查逃逸并轮换暴露机密。
inTheWildNote: 仅 CVE-2026-81735 确认已利用；新增文件系统／重绑定缺陷为实验验证。
cves:
- name: 未认证 HTTP 命令执行及文件访问
  description: 网络可达客户端无需认证即可使用服务器用户权限。源码修复 c2ad42e3eb9b27830db41a3e6f51ca7179d9b168 将默认地址设为回环地址，现终于随 mcp-http-server 1.2.5 及命令／文件系统／浏览器服务器 1.2.30 发布；未修复 DNS rebinding 或文件系统逃逸。
- name: 尚未修复的 DNS rebinding 命令执行
  description: 标识符及 CVSS3.1 9.6 来自 Pluto 的私有报告。缺少 Host 校验，使 HTTP 服务器（包括绑定回环地址的已修正源码）仍受浏览器攻击路径影响。尚未确立公开 CVE 或已发布修复。
- name: 文件系统允许目录前缀绕过
  description: 分数采用 CNA 的 CVSS3.1；其受影响范围截至 1.2.29。StepSecurity 12 月 30 日在 1.2.30 中确认相同前缀缺陷及另一个符号链接逃逸，包括 stdio 模式。研究者未找到字节跳动包符号链接缺陷对应的 CVE；不能把 1.2.30 当作沙箱修复。
fixed:
- product: npm 上的 UI-TARS MCP HTTP 服务器软件包
  status: 无完整 HTTP 修复。库 1.2.5 和服务器 1.2.30 默认使用回环地址，但保留 DNS rebinding；移除或使用 stdio。
- product: 字节跳动 @agent-infra/mcp-server-filesystem
  status: 1.2.30 的目录逃逸在 stdio 下仍存在；移除或替换软件包。
timeline:
- date: 2026年6月8日
  title: Pluto 私下报告未认证访问
  body: 另一个 DNS rebinding 报告于 6 月 22 日提交；私下报告不是此次公开披露日期。
- date: 2026年7月1日
  title: 回环地址默认值源码修复合并
  body: PR1918 将默认值改为127.0.0.1；库仍为1.2.4，未向 npm 发布修复。
- date: 2026年8月27日
  title: VulnCheck 公布较早的 CVE
  body: CVE-2026-81735 早于此次十二月披露，不能说成十二月才发现原漏洞。
- date: 2026年11月9日
  title: 仓库归档
  body: GitHub 将仓库标为只读。
- date: 2026年12月17日
  title: 文件系统前缀绕过 CVE 发布
  body: CVE-2026-150238 覆盖至 1.2.29；该发布日期不同于 12 月 30 日研究确认 1.2.30 仍暴露的日期。
- date: 2026年12月28日
  title: 新 DNS rebinding 披露及利用警告
  body: Pluto 公开此前私有的 GHSA 报告及 npm／源码核查。VulnCheck 原始公告现链接旧 CVE 的 KEV 条目，不能据此认定第二个问题亦遭利用。
- date: 2026年12月30日
  title: npm 发布回环地址默认值，但文件系统逃逸仍存在
  body: 库 1.2.5 和命令／文件系统／浏览器服务器 1.2.30 发布默认绑定改动。StepSecurity 报告 DNS rebinding 暴露及文件系统前缀／符号链接逃逸，后者也适用于 stdio。实验结果不能证明文件系统缺陷已遭实际利用。
checklist:
- title: 移除或替换字节跳动文件系统服务器，停止旧进程
  hint: 从 MCP 配置中移除 @agent-infra/mcp-server-filesystem，包括 stdio 配置。StepSecurity 测试的上游 @modelcontextprotocol/server-filesystem 2.6.0 阻止了这些逃逸；注册表要求 Node.js 24 或更高版本，允许目录采用位置参数，不是 --allowed-directories。审查替代服务权限、固定所选版本并重启 AI 客户端。两种软件包使用相同进程名，应确认实际运行的包路径。命令／浏览器服务器应移除，或明确安装 1.2.30、移除 --port 和 --host 以使用 stdio 后重启。用 lsof -nP -iTCP -sTCP:LISTEN 确认旧监听已停止。
- title: 检查安装副本及 npx 缓存，不只看版本号
  hint: '寻找 node_modules/mcp-http-server/package.json 及 @agent-infra/mcp-server-* 副本，包括 npx 缓存、容器、CI 镜像和共享主机。旧 HTTP 默认值影响库 1.2.0—1.2.4 及至 1.2.29 的服务器；12 月 30 日 latest 为库 1.2.5 和命令／文件系统／浏览器服务器 1.2.30。检查 dist/startServer.js：:: 监听全部接口，127.0.0.1 仅限制网络暴露。需更新旧版本固定值和锁文件；npm audit 正常不能排除这些缺陷，npm audit fix --force 可能降级到另一个脆弱版本。Agent TARS CLI 0.3.1 修复的是另一组件，不是这些文件系统逃逸。'
- title: 必须使用 HTTP 时，将回环绑定视为部分遏制
  hint: 明确设置 --host 127.0.0.1，隔离访问，拒绝不认识的 Host；拒绝带 Origin 的请求，确需浏览器客户端时只允许精确批准的来源，并通过自定义中间件或封装层要求认证令牌。这些服务器没有内置令牌开关，这是需要实现的工程缓解措施，不是已有选项。Pluto 发现仅检查 Host 无法阻止获准访问的恶意扩展。仅升级 MCP SDK（包括1.24.0或1.32.3）不会为本服务器启用缺失的检查，尚未确立已发布的完整修复。
- title: 考虑浏览器及扩展对本地服务器的访问
  hint: Pluto 实验中 Chrome159 和 Firefox162／153ESR 阻止来自公网页面的重绑定，却允许来自私网页面的请求；Firefox152 和 WebKitGTK2.52 两种均允许。获准访问回环地址的扩展在 Chrome159 也成功。这是实验矩阵，不是所有浏览器均可排除风险；回环绑定不能解决私网或扩展路径。
- title: 调查历史 HTTP 暴露及不可信文件系统活动
  hint: 清理前保全启动配置、软件包／源码副本、监听端口、进程树和可用 MCP 日志。检查不可信仓库中指向允许目录外的符号链接及与允许路径共享前缀的相邻目录；检查 ~/.zshrc、~/.bashrc、~/.ssh/authorized_keys 的未授权改动，以及日志中的 symlink target outside allowed directories。该错误可能伴随成功逃逸，不代表请求已拦截。调查 MCP 服务器异常子进程。文件系统逃逸可访问其操作系统用户有权读写的文件，超出配置目录。使用干净机器通过签发服务轮换该用户可读取的 SSH 密钥、云凭据和令牌。未公布攻击 IP／域名／哈希集或受害者数量。匹配本身不能证明失陷，正常快照不能排除历史暴露。
sources:
- name: Pluto 12 月 28 日原始研究披露
  says: 原始研究公开此前私有的 DNS rebinding 报告，测试浏览器／扩展路径，说明 npm／源码差异，并提供 stdio、HTTP 隔离与校验、事件响应建议。下载量／星标不是受害者人数。
- name: VulnCheck 原始 CVE 公告及 KEV 状态
  says: 8 月 27 日公告确认 CVE 范围、CVSS4.0 10.0、源码提交界限及不变的1.2.4版本。当前页链接 VulnCheck KEV，不能当作 CISA KEV。
- name: 字节跳动源码修复 PR1918
  says: 7 月 1 日合并，仓库于 11 月 9 日归档；源码合并不能证明 npm 收到修复版本。
- name: npm 当前 mcp-http-server 发布元数据
  says: 12 月 30 日注册表标明最新库 1.2.5，其发布的 dist/startServer.js 默认使用 127.0.0.1；这不是完整的 HTTP 安全边界。
- name: npm 当前命令服务器发布元数据
  says: 12 月 30 日元数据标明命令服务器 1.2.30，依赖 mcp-http-server 1.2.5。
- name: npm 当前文件系统服务器发布元数据
  says: 12 月 30 日元数据标明文件系统服务器 1.2.30，依赖 mcp-http-server 1.2.5；其发布的路径检查保留了 StepSecurity 描述的前缀及符号链接问题。
- name: CVEProject 中 VulnCheck 的 CNA 记录
  says: CVE 记录于 8 月 27 日发布，CNA 的 datePublic 为 7 月 1 日；确定源码提交界限及分数，两者均不是新的 DNS rebinding 披露日期。
- name: CISA 原始已知利用漏洞目录数据
  says: 12 月 28 日目录含1870条，未列 CVE-2026-81735；VulnCheck 收录是独立的利用情报来源。
- name: StepSecurity 12 月 30 日文件系统逃逸原始研究
  says: 测试已发布的 1.2.30，确认 stdio 文件系统逃逸及持续存在的 HTTP Host 暴露，并提供替换、重启、盘点、排查和凭据轮换指引。实验结果不是确认受害者人数。
- name: VulnCheck 的 CVE-2026-150238 CNA 记录
  says: 12 月 17 日发布，CNA 的 datePublic 为 12 月 15 日；前缀绕过受影响范围截至 1.2.29。CVSS3.1 为 6.7，不同于 CVSS4.0 的 7.4。新研究测试将实际影响范围扩展至 1.2.30。
- name: npm 浏览器服务器发布元数据
  says: 12 月 30 日最新版本为 1.2.30，依赖 mcp-http-server ^1.2.5。
- name: npm 上游文件系统替代包元数据
  says: 12 月 30 日最新版本为 2.6.0，要求 Node.js >=24。研究测试的是这个独立的上游软件包，不是已修复的字节跳动版本。
---

Pluto **12 月 28 日**报告公开此前私有的 **GHSA-h392-jwjc-v348**，同时提醒较早的 **CVE-2026-81735** 已进入 VulnCheck KEV。CVE 记录在 **8 月 27 日**发布，CNA 将更早公开日期列为 7 月 1 日；本条记录此次新的成对研究披露及利用警告，并非声称十二月才发现旧 CVE。研究者依据公开追踪将 KEV 加入日期列为 12 月 26 日；原始公告可直接确认当前已收录，但未给出该日期。12 月 28 日 CISA 目录不含此 CVE。

旧暴露要求**自行运行 HTTP MCP 工具服务器**，不是每位 UI-TARS 用户或每次下载。网络可达客户端可使用服务器用户权限。12 月 30 日研究新增另一影响前提：允许目录内存在不可信仓库，且智能体打开或编辑其文件。符号链接或目录边界失效可暴露该目录外的文件，即使用 stdio 也如此。研究者在实验中使用预置的测试机密直接调用工具，不能据此认定客户真实 SSH 密钥已遭盗取。文件系统缺陷及 DNS rebinding 均未确认在野利用。旧 HTTP 漏洞仍是评为 L4 的依据。

原始默认绑定修正定位为 **c2ad42e3eb9b27830db41a3e6f51ca7179d9b168**，于 **12 月 30 日**随库 **1.2.5** 和命令／文件系统／浏览器服务器 **1.2.30** 发布到 npm，更新了 12 月 28 日尚未发布的状态。注册表元数据及发布的库确认默认使用回环地址，但已发布文件系统服务器仍保留有问题的路径检查。这只是部分遏制：DNS rebinding 仍存在，stdio 也不能阻止文件系统逃逸。应移除或替换字节跳动文件系统包并调查历史暴露。仓库仍已归档；不能将这些版本视为完整修复或恢复安全维护周期。
