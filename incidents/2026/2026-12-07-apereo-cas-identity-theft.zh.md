---
title: Apereo CAS 三起入侵涉及 MFA 种子及签名密钥被盗
tags:
- Apereo CAS
- SSO
- 凭据窃取
- SpEL 注入
summary: CrowdStrike 披露三起 10 月 CAS 入侵，涉及目录凭据、签名密钥，以及一家保险公司的约 9,000 个 MFA 种子。研究人员将可能入口关联至 9 月已修复的未认证漏洞。受影响 CAS 7.3.x 应升级至 7.3.8.3 或更高版本，并调查身份资料暴露；补丁无法撤销已盗取的机密。
splash: 攻击者可访问登录端点的 CAS 7.3.x；无需认证、用户交互、自定义主题或可选模块。
wipe: 将 CAS 7.3.x 升级至 7.3.8.3 或更高版本；调查主机，并轮换或重新登记确认暴露的身份资料。
inTheWildNote: CrowdStrike 观察到三起入侵及再次利用；最初入口属于推断。
cves: []
fixed:
- status: 2026 年 9 月 8 日发布安全修复
timeline:
- date: 2026年9月8日
  title: Apereo 披露主题请求头未认证命令执行及修复
  body: 项目列出受影响 CAS 7.3.x，发布 7.3.8.3。这是较早的漏洞公告，与本次新披露的入侵活动区分。
- date: 2026年10月4日
  title: 物流公司的 CAS 容器遭入侵
  body: CrowdStrike 报告 LDAP 资料被盗、四个账户密码被改写，并生成六个下游应用的 SSO 票据。没有证据表明 Linux 容器逃逸尝试成功。
- date: 2026年10月5日
  title: 保险公司两台主机的认证资料被盗
  body: CrowdStrike 报告从一家保险公司的 MFA 数据库窃取约 9,000 个 TOTP 种子、Kerberos keytab 及 SAML／OAuth／JWT 签名资料。这不是三家机构的受影响人数合计。
- date: 2026年10月9日
  title: 保险公司三节点集群在 74 分钟内遭入侵
  body: 报告描述凭据解密、Active Directory 访问、Kerberoasting、LAPS 密码及 TLS 私钥被盗；本例未使用独立 C2 通道或持久化机制。
- date: 2026年12月7日
  title: CrowdStrike 发布三起入侵活动分析
  body: 未直接观察到最初利用。一次再次利用及 Java CAS 子进程指向 9 月的主题解析漏洞。LLM 辅助和具体模型使用属于评估，未归因至具名攻击者。
checklist:
- title: 用项目修复版本重建所有受影响 CAS overlay
  hint: 盘点生产、测试及集群中的 CAS 节点。在 overlay 根目录的 gradle.properties 中将 cas.version 设置为 7.3.8.3 或后续适用版本，按 README 运行 ./gradlew clean build（Windows 使用 gradlew.bat），部署并验证每个节点。检查可能覆盖上游修复的自定义 Java overlay。项目列出 7.3.x，不能据此推断停止维护的旧分支安全。来源未给入口漏洞分配 CVE，应核实版本，不仅依赖 CVE 扫描。
- title: 跨 CAS 进程、请求及全部集群节点排查
  hint: 清理前保留日志和主机证据。检查带 theme 请求头的登录请求、Java／Tomcat 意外派生的 Shell、BusyBox ssl_client、JShell 或 Python、SSH 密钥变化，以及下文列出的完整公开指标，并关联账户、票据和目录活动。单一匹配不证明入侵；未命中也不能排除，因为第三起事件没有 C2 或持久化。
- title: 确定调查发现暴露的身份资料范围并予以替换
  hint: 补丁封堵已知入口，却不会使被盗身份机密失效。确认暴露后，按实际涉及范围协调轮换 LDAP／AD 和应用凭据、Kerberos keytab、SAML／OAuth／JWT 签名密钥、LAPS 密码及 TLS 私钥；重新登记暴露的 TOTP 因子，并使受影响会话／令牌失效。检查下游信任方及异常 SSO 票据。这是基于暴露情况的响应建议，不是厂商声称所有 CAS 客户均丢失这些机密。
- title: 限制 CAS 出站连接及非必要执行工具
  hint: CrowdStrike 建议出站白名单、监控 Java CAS 异常子进程、使用最小化容器，并在业务不需要时限制 JShell／Python。执行限制前测试正常认证及集成依赖。出站限制属于纵深防护：项目称入口漏洞无需出站连接，第三起入侵也没有独立 C2 通道。
sources:
- name: CrowdStrike 12 月 7 日三起入侵原始调查
  says: 观察到 10 月 4–9 日入侵、身份资料被盗、可能入口及明确失败／不确定步骤；评估人工引导的 LLM 辅助，发布指标并建议修补、出站限制和进程监控。
- name: Apereo 9 月 8 日原始 CAS 漏洞公告
  says: CAS 7.3.x 受影响，公开登录端点的恶意 theme 请求头可未经认证，以 CAS 服务权限执行命令。无需自定义主题／模块、用户交互或出站连接；修复为 7.3.8.3，提供 overlay 构建步骤及自定义 Java 注意事项。
---

CrowdStrike 的 **12 月 7 日**报告公开了 **10 月 4 日、5 日和 9 日**针对三家机构 Apereo CAS 单点登录部署的攻击活动，受害者为一家物流公司及两家保险公司，未披露名称。已观察到入侵和认证资料被盗，支持评为 L4。约 **9,000 个 TOTP 种子**来自其中一家保险公司的 MFA 数据库，不是整个活动的受害者总数，也不代表所有 CAS 部署均遭入侵。

可能入口是 Apereo 于 **9 月 8 日**披露的主题解析漏洞，影响 **CAS 7.3.x**，修复版本为 **7.3.8.3**。发送至公开登录端点的恶意 `theme` 请求头可触发 Spring 表达式求值，以 CAS 服务权限执行命令。无需认证、用户交互、自定义主题、可选模块、可写文件或出站访问。CrowdStrike 未直接观察到最初入口，但观察到 CAS 进程派生的命令，以及一次与该漏洞一致的再次利用。报告另述的 Linux 提权尝试没有成功证据，也不是 CAS 入口漏洞。

不同受害者丢失的资料不同：各案例涉及 LDAP 记录和凭据、MFA 种子、Kerberos keytab、SAML 和 OAuth／JWT 签名资料、LAPS 密码及通配 TLS 私钥。最后一起入侵只用现有工具，没有独立 C2 或持久化机制。CrowdStrike 对 LLM 辅助及人工介入作出评估；对自定义或微调模型的中等置信度判断，不能确定具体模型或自主攻击。未确认具名攻击者或已完成的勒索软件攻击。

### 公开排查指标及痕迹

- C2：`84.75.40[.]95`；报告描述 TLS Shell 端口 **8443／8444**、对 **22／443** 的探测，以及通过 **443** 发起、使用本地反向端口变量 **2223** 的反向 SSH 尝试。代理连接很可能失败，Python TLS 代理连接是否成功仍不明确。
- 恢复的利用程序 SHA-256：`a69d65015a03d12c92875baf311ff000f7937089aeda55165d17fc1208dacc6b`。
- 路径／痕迹：`/tmp/poc`、`/tmp/poc.log`、`/tmp/.x2`、`/root/.ssh/authorized_keys`、`/home/tomcat/.ssh/authorized_keys`、`/home/tomcat/.ssh/tun` 和 `/home/tomcat/.ssh`；密钥注释 `root@blackfyre`、输出标记 `KEYON_` 及命令令牌 `KANAL-TEST-blackfyre`。
- 公开 SSH 公钥资料：`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAEY+WUPsMyS9EJR46mPQiHcnUf6fTZZvS0TBtH/UCAs`（来源隐去注释），以及 `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJ4S761MS692NFtPpDpzTws6XRwwLNg9wBPpxDPhCXRr root@blackfyre`。

应与行为及身份日志关联；孤立命中不证明入侵。排查时保留来源的完整案例分析。升级本身无法撤销被盗种子、密钥、凭据或票据，响应范围必须包括信任受影响 CAS 部署的服务。
