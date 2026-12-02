---
title: React2Keys 利用未修复的 React2Shell 服务器窃取云与 AI 凭据
tags:
- React
- Next.js
- 凭据窃取
- 云
summary: CloudSEK 披露，React2Keys 利用未修复的 React2Shell 服务器窃取凭据、植入 SSH 持久化入口，并借助云身份扩大访问。研究人员估计涉及超过 5 万条凭据和 1.9 万台主机，规模尚未获独立核实；安装补丁不能撤销已被窃取的访问权限。
splash: 可从互联网访问、尚未修复的 React Server Components；报告中的活动针对 Next.js。
wipe: 部署当前 RSC／框架安全更新，撤销暴露的凭据和会话，并清除持久化入口。
inTheWildNote: CloudSEK 获取了外传日志、按受害者整理的记录及攻击工具。
oneLiner: 攻击者通过无需认证的服务器请求执行代码，再把应用可读取的凭据转化为对云、AI 等服务的访问。
cves:
- name: React2Shell
  description: React Server Components 请求解码过程中的未认证远程代码执行漏洞。
- name: Next.js 下游 React2Shell 公告
  description: 记录同一上游漏洞对 Next.js App Router 版本的影响，并非另一个独立利用漏洞。
fixed:
- product: RSC 软件包 19.0.x
  status: 2026年1月26日后续安全更新基线；应使用当前已修复版本
- product: RSC 软件包 19.1.x
  status: 2026年1月26日后续安全更新基线；应使用当前已修复版本
- product: RSC 软件包 19.2.x
  status: 2026年1月26日后续安全更新基线；应使用当前已修复版本
timeline:
- date: 2025年12月3日
  title: React2Shell 披露，首批 RCE 补丁发布
  body: React 和 Next.js 发布底层漏洞公告，比本次攻击活动报告早近一年。
- date: 2026年1月26日
  title: React 发布进一步的 RSC 安全修复
  body: 后续拒绝服务修复落在 19.0.4、19.1.5 和 19.2.4。这些版本处理其他漏洞，并非报告称原始 RCE 补丁遭绕过。
- date: 2026年11月9日 18:21 UTC
  title: 攻击活动开始编排扫描
  body: CloudSEK 获取的时间线显示，同日 19:07 UTC 开始收集环境信息。
- date: 2026年11月9日至18日
  title: 持续利用漏洞并收集凭据
  body: 获取的材料包含 782,643 个扫描输出文件；文件数量不能当作唯一失陷主机数。
- date: 2026年11月19日 04:56 UTC
  title: 记录到针对性后续活动
  body: 时间线显示攻击者关注 SSH、私有 Git 和加密资产相关主机。转储最后一次可见写入发生在 06:39 UTC；这不代表攻击已被遏制或活动已结束。
- date: 2026年11月30日
  title: CloudSEK 公开 React2Keys 调查
  body: 报告称活动窃取超过 5 万条凭据，涉及与超过 400 家组织有关的基础设施及超过 1.9 万台主机。这些为研究人员估计，尚未获独立核实。
checklist:
- title: 隔离疑似失陷主机并保留证据
  hint: 限制受影响源站的外部访问，在使用可信镜像重建前保留应用、代理、SSH 和云日志，以及相关磁盘／容器证据。从干净系统执行恢复与凭据变更。
- title: 修复实际部署的 RSC 栈并重新部署
  hint: 清点 react-server-dom-webpack、react-server-dom-parcel 和 react-server-dom-turbopack，包括框架内置副本。遵循框架当前安全指引，核对已部署的锁文件与镜像。React 1 月 26 日的安全基线为 19.0.4／19.1.5／19.2.4；旧版 19.0.1／19.1.2／19.2.1 只修复原始 RCE。WAF 规则和登录重定向不能替代补丁。
- title: 撤销失陷应用可访问的全部凭据
  hint: 将环境变量、.env* 与非标准 .env.* 文件、云凭据文件、SSH 私钥及 Kubernetes 服务账户令牌视为已暴露。吊销或轮换云、AI、数据库、支付、域名注册商、消息、代码仓库及密钥管理服务网关凭据；同时评估通过仓库和密钥库可继续获取的凭据。使用各服务的控制机制使相关会话和刷新令牌失效。
- title: 调查临时云身份
  hint: 审查 Kubernetes 服务账户使用、IRSA 与 EKS Pod Identity、AWS 角色会话、Azure 托管身份令牌及 GCP 服务账户活动。删除静态 API 密钥不能终止临时或可刷新的访问；使用云厂商对应的撤销机制，并收紧角色权限。
- title: 排查已公布的 SSH 入口及其他持久化机制
  hint: 检查所有账户中以 /.ssh/authorized_keys 结尾的路径，查找 AAAAC3NzaC1lZDI1NTE5AAAAINiNfAw552VRo+E3mBu/MHaVsRDcN0BMGuVCjgIyHbb3；攻击脚本使用注释 bluelocale-foothold。同时检查 .hermes/skills 引用、cron 任务、陌生 SSH 密钥和 SSH 登录历史。保留证据后清除未授权入口，必要时重建。命中本身不能证明失陷；.hermes/skills 路径仅是工具线索。
- title: 追踪下游访问和未经授权的资源开销
  hint: 将应用请求、文件写入与 AWS CloudTrail、其他云审计日志、数据库／仓库访问及 AI 用量关联。调查新增 IAM 用户、Bedrock 模型访问变更、意外实例或 Lambda 工作程序、令牌刷新和账单异常；撤销未授权资源和访问。
- title: 缩小暴露面并验证恢复
  hint: 确保源站处于预期访问控制之后，以非 root 权限运行应用，隔离各应用凭据并避免共用主机。复查干净部署，监测重复访问。CloudSEK 报告提供暴露查询入口；查询无结果不能证明主机或凭据安全。
sources:
- name: CloudSEK TRIAD：React2Keys 调查
  says: 11 月 30 日攻击活动报告、获取的日志与工具、时间线和规模数字、凭据横向访问、SSH 指标及处置建议。数量和受影响组织关联均为研究人员发现，并非经过独立核对的总量。
- name: React：原始 React2Shell 公告
  says: 2025 年 12 月 3 日 RCE 首次披露、受影响 RSC 软件包与不受影响的配置；升级说明包含后续安全更新。
- name: Next.js：下游 React2Shell 公告
  says: App Router 受影响版本范围、首批 RCE 修复，以及升级和轮换凭据的要求。首批补丁清单是历史记录，不代表当前已免受所有漏洞影响。
- name: React：1 月 26 日更新的后续 RSC 漏洞公告
  says: 额外的拒绝服务／源码暴露漏洞，以及 19.0.4／19.1.5／19.2.4 安全基线；原始 React2Shell RCE 补丁仍然有效。
---

CloudSEK 于 2026 年 11 月 30 日公开 React2Keys，描述了 11 月针对未修复 Next.js 服务器的凭据窃取活动。这是新披露的利用活动，并非新发现的 React2Shell 漏洞。研究人员获取的外传记录和持久化工具支持在野利用及严重事件的判断。

研究人员估计涉及超过 5 万条凭据、与超过 400 家组织有关的基础设施，以及超过 1.9 万台主机；图表具体标为 19,043 台存在漏洞的 Next.js 主机。这些规模尚未获独立核实，也不代表研究人员提到的每家组织都确认发生泄露。扫描文件、目标清单条目、凭据、主机和组织是不同统计单位。另有 1,483,686 行目标清单，不能视为新增的已确认失陷数量。

攻击需要能够访问存在漏洞的 RSC 服务器路径。React 公告列出的原始 RCE 受影响版本为 react-server-dom-webpack、react-server-dom-parcel 和 react-server-dom-turbopack 的 19.0.0、19.1.0、19.1.1 和 19.2.0。即使应用没有显式定义 Server Function 端点，也可能暴露。纯客户端 React，以及不使用支持 RSC 的服务器／框架的应用，不在该漏洞影响范围内。Next.js 列出受影响的 App Router 15.x／16.x，以及从 14.3.0-canary.77 起的版本；13.x／14.x 稳定版、Pages Router 和 Edge Runtime 不受此 RCE 影响。

Next.js 首批 RCE 修复为 15.0.5、15.1.9、15.2.6、15.3.6、15.4.8、15.5.7 和 16.0.7，canary 修复为 15.6.0-canary.58 与 16.1.0-canary.12。受影响的 14.x canary 用户当时被要求回到 14.x 稳定版。这些是历史 RCE 修复门槛，不是当前升级目标。应选择当前受支持的框架安全版本，并覆盖后续 RSC 修复；不要以为仅升级顶层 React 依赖就能修复框架内置副本。上表记录的是 React 1 月 26 日后续安全更新基线，不保证免受此后所有漏洞影响。

CloudSEK 描述了运行时凭据收集、临时云身份窃取、仓库完整历史外传及密钥管理服务横向访问。即使原服务器已安装补丁，被盗凭据仍可能可用，新增 SSH 密钥也提供另一条访问路径。攻击者使用 AI 服务辅助处理和验证被盗凭据，有时直接从受害者基础设施发起；这不能证明这些 AI 或云厂商本身被攻破。工具按能否转移资金对加密资产凭据分类，但报告没有确认加密资产损失总额，也没有确认交易所平台遭入侵。含 74 个条目的 SSH 横向访问清单同样不能证明独立的后续阶段实际执行。

可见转储记录截止 11 月 19 日；该时间和 11 月 30 日的公开日期都不代表攻击已被遏制。应结合补丁、持久化排查、暴露与下游凭据撤销，以及持续使用监测来处置。
