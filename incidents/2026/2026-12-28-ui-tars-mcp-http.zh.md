---
title: UI-TARS MCP 新披露未修复的 DNS rebinding 问题，旧 HTTP 漏洞已被利用
tags:
- UI-TARS
- MCP
- npm
- 远程执行
summary: Pluto 披露尚未修复的 UI-TARS MCP DNS rebinding 问题，同时 VulnCheck 已将旧的未认证 HTTP 漏洞列为已利用。GitHub 的回环地址默认值修复未发布到 npm；改用 stdio 或移除可避开这两条网络路径。仅看版本号或绑定 localhost 均不够。
splash: 自行以 HTTP 模式运行 UI-TARS MCP 服务器者；绑定回环地址的已修正源码仍存在浏览器介入问题。
wipe: 停止 HTTP 监听；移除 --port／--host 后使用 stdio，或移除服务器。调查曾可被访问的主机并轮换机密。
inTheWildNote: VulnCheck 将 CVE-2026-81735 列为已利用；重绑定攻击仍未获确认。
cves:
- name: 未认证 HTTP 命令执行及文件访问
  description: 命令与文件系统入口未提供认证中间件；网络可达客户端可使用服务器用户权限。源码界限是 c2ad42e3eb9b27830db41a3e6f51ca7179d9b168 提交，不是软件包版本升级。
- name: 尚未修复的 DNS rebinding 命令执行
  description: 标识符及 CVSS3.1 9.6 来自 Pluto 的私有报告。缺少 Host 校验，使 HTTP 服务器（包括绑定回环地址的已修正源码）仍受浏览器攻击路径影响。尚未确立公开 CVE 或已发布修复。
fixed:
- product: npm 上的 UI-TARS MCP HTTP 服务器软件包
  status: 未核实到已发布 npm 修复；使用 stdio 或移除。源码的回环地址改动未修复 DNS rebinding。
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
- date: 2026年12月28日
  title: 新 DNS rebinding 披露及利用警告
  body: Pluto 公开此前私有的 GHSA 报告及 npm／源码核查。VulnCheck 原始公告现链接旧 CVE 的 KEV 条目，不能据此认定第二个问题亦遭利用。
checklist:
- title: 停止 HTTP 监听，切换 stdio 或移除软件包
  hint: 检查 MCP 客户端启动配置和运行进程中的 mcp-server-commands、mcp-server-filesystem、mcp-server-browser。移除 --port 和 --host 以使用 stdio；用 lsof -nP -iTCP -sTCP:LISTEN 核实旧 Node 监听已经消失。修改配置中的参数不会停止已经运行的服务器。
- title: 检查安装副本及 npx 缓存，不只看版本号
  hint: '寻找 node_modules/mcp-http-server/package.json，包括 npx 缓存副本；检查 dist/startServer.js 的 HOST 默认值。Pluto 指出受影响 npm 库为1.2.0—1.2.4，命令／文件系统服务器为1.2.0—1.2.29；所见 latest 分别为1.2.4／1.2.29／1.2.29。HTTP 模式下默认 :: 会监听全部接口。已修正源码同样标为1.2.4，需核对源码提交。UI-TARS v0.3.1 修复的是另一个 Agent TARS 组件，不是这些 npm 服务器。'
- title: 必须使用 HTTP 时，将回环绑定视为部分遏制
  hint: 明确设置 --host 127.0.0.1，隔离访问，拒绝不认识的 Host；拒绝带 Origin 的请求，确需浏览器客户端时只允许精确批准的来源，并通过自定义中间件或封装层要求认证令牌。这些服务器没有内置令牌开关，这是需要实现的工程缓解措施，不是已有选项。Pluto 发现仅检查 Host 无法阻止获准访问的恶意扩展。仅升级 MCP SDK（包括1.24.0或1.32.3）不会为本服务器启用缺失的检查，尚未确立已发布的完整修复。
- title: 考虑浏览器及扩展对本地服务器的访问
  hint: Pluto 实验中 Chrome159 和 Firefox162／153ESR 阻止来自公网页面的重绑定，却允许来自私网页面的请求；Firefox152 和 WebKitGTK2.52 两种均允许。获准访问回环地址的扩展在 Chrome159 也成功。这是实验矩阵，不是所有浏览器均可排除风险；回环绑定不能解决私网或扩展路径。
- title: 调查服务器曾可被访问的主机
  hint: 清理前保全启动配置、软件包／源码副本、监听端口、进程树及可用访问日志。排查 MCP 服务器的异常子进程；通过签发服务轮换其用户可读取的 SSH 密钥、云凭据和令牌。命令以该用户权限运行，文件系统工具限于配置允许的目录。来源未公布攻击 IP／域名／哈希集或受害者数量。可疑进程本身不能证明失陷，当前进程快照正常也不能排除历史暴露。
sources:
- name: Pluto 12 月 28 日原始研究披露
  says: 原始研究公开此前私有的 DNS rebinding 报告，测试浏览器／扩展路径，说明 npm／源码差异，并提供 stdio、HTTP 隔离与校验、事件响应建议。下载量／星标不是受害者人数。
- name: VulnCheck 原始 CVE 公告及 KEV 状态
  says: 8 月 27 日公告确认 CVE 范围、CVSS4.0 10.0、源码提交界限及不变的1.2.4版本。当前页链接 VulnCheck KEV，不能当作 CISA KEV。
- name: 字节跳动源码修复 PR1918
  says: 7 月 1 日合并，仓库于 11 月 9 日归档；源码合并不能证明 npm 收到修复版本。
- name: npm 当前 mcp-http-server 发布元数据
  says: 只读注册表元数据标明最新库版本1.2.4；版本号不能区分已修正源码与有漏洞的发布字节。
- name: npm 当前命令服务器发布元数据
  says: 元数据标明命令服务器1.2.29，依赖 mcp-http-server1.2.4。
- name: npm 当前文件系统服务器发布元数据
  says: 元数据标明文件系统服务器1.2.29，依赖 mcp-http-server1.2.4。
- name: CVEProject 中 VulnCheck 的 CNA 记录
  says: CVE 记录于 8 月 27 日发布，CNA 的 datePublic 为 7 月 1 日；确定源码提交界限及分数，两者均不是新的 DNS rebinding 披露日期。
- name: CISA 原始已知利用漏洞目录数据
  says: 12 月 28 日目录含1870条，未列 CVE-2026-81735；VulnCheck 收录是独立的利用情报来源。
---

Pluto **12 月 28 日**报告公开此前私有的 **GHSA-h392-jwjc-v348**，同时提醒较早的 **CVE-2026-81735** 已进入 VulnCheck KEV。CVE 记录在 **8 月 27 日**发布，CNA 将更早公开日期列为 7 月 1 日；本条记录此次新的成对研究披露及利用警告，并非声称十二月才发现旧 CVE。研究者依据公开追踪将 KEV 加入日期列为 12 月 26 日；原始公告可直接确认当前已收录，但未给出该日期。12 月 28 日 CISA 目录不含此 CVE。

影响前提是**自行运行 HTTP MCP 工具服务器**，不是每位 UI-TARS 用户或每次下载。网络可达客户端可使用服务器用户权限执行命令，或在允许目录内使用文件工具。GitHub 默认绑定修正限制了直接网络可达性，但保留此次新披露的浏览器介入问题。尚未确立第二个问题遭实际利用。旧漏洞的实际利用状态支持 L4；项目热度及下载总数不等于受害者群体。

原始公告将源码修正定位为 **c2ad42e3eb9b27830db41a3e6f51ca7179d9b168**。npm 仍提供库 **1.2.4** 以及命令／文件系统服务器 **1.2.29**，已修正源码的库版本号也未改变，不能给出安全 npm 版本阈值。项目已归档，应使用 stdio 或移除监听，并调查历史暴露，不能认为源码已合并或绑定 localhost 即代表完整处置结束。
