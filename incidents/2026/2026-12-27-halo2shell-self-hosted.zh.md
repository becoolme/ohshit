---
title: Halo2Shell 已用于攻击自托管 HaloPSA；仅安装补丁不足以排除历史入侵
summary: Halo 确认部分未修补的自托管实例遭利用。应升级至稳定版 2.250.115 或测试版 2.264.9，并检查补丁前入侵；厂商称托管实例均已修补，暂未发现失陷证据。曾在未修补时暴露公网的服务器需隔离、保全证据并调查后再恢复连接。
splash: 低于稳定版 2.250.115 或测试版 2.264.9 的自托管 Halo／HaloPSA；MSP 集成凭据暴露可能危及客户。
wipe: 将暴露实例下线，保全证据，安装对应渠道修复版本，完成入侵排查后再恢复连接。
inTheWildNote: Halo 确认自托管实例遭利用；Huntress 观察并遏制了一家受影响组织。
cves:
- name: 无需认证的 HaloPSA 工单导入认证绕过
  description: CISA 将 /api/Tickets 中的问题识别为经替代路径绕过认证，可通过应用数据库登录权限执行可信导入及 SQL 操作，包括创建管理员 API 访问。
fixed:
- product: Halo 稳定版
  status: 修复后的稳定版；仍须调查补丁前暴露
- product: Halo 测试版
  status: 修复后的测试渠道版本；仍须调查补丁前暴露
timeline:
- date: 2026 年 12 月 27 日约 20:35 UTC
  title: 无需登录的公开利用链披露
  body: Huntress 将 Halo2Shell 公开披露时间记为此时；其报告尚未列出已分配的 CVE。
- date: 2026 年 12 月 27 日 21:39 UTC
  title: Halo 确认 API 安全问题
  body: 厂商为托管环境施加防火墙限制，随后将实例下线，并评估更多发现。
- date: 2026 年 12 月 28 日 06:25 UTC
  title: 托管实例修补后恢复，自托管修复文件可用
  body: 范围包括试用及非生产托管实例。匿名及无需认证的功能仍作为预防措施保持禁用；恢复服务不代表自托管服务器已排除入侵。
- date: 2026 年 12 月 28 日
  title: 观察到实际利用，隔离及排查要求扩展
  body: Huntress 于 08:47 UTC 首次观察到利用，报告一家受影响组织。Halo 于 15:58 UTC 确认利用，18:50 UTC 要求即使已修补也须排查，并警示当日 08:00 UTC 后仍未修补且公开可访问的实例。
- date: 2026年12月31日
  title: CISA 将认证绕过加入 KEV
  body: CISA 将 CVE-2026-160777 列为已利用漏洞，给出 2027 年 1 月 3 日的 FCEB 修复期限，并要求取证分诊。该条目识别工单导入认证绕过，不是为公开链条中每个后续代码执行阶段分别分配编号。
checklist:
- title: 隔离暴露并在升级前保全证据
  hint: 将未修补的自托管实例下线，包括测试及 UAT。Halo 还特别指出 12 月 28 日 08:00 UTC 后仍未修补且公开可访问的实例。修补前复制 IIS 日志及 SentItems 文件夹、代理／防火墙日志、Windows／终端日志并备份数据库，保留较早备份。疑似失陷时同时断开互联网和内网连接，删除证据前联系 Halo Support。
- title: 安装对应渠道修复版本并维持预防设置
  hint: 通过 Halo 正常渠道取得稳定版 2.250.115 或测试版 2.264.9，各渠道更早版本均受影响。按厂商后续指引前继续禁用匿名／无需认证功能。Huntress 列出的门户设置要求访问门户、知识库及批准／拒绝审批和报价时登录。按 Halo 建议检查所用 SQL 登录账户，移除 sysadmin 角色并禁用 xp_cmdshell。补丁不会使攻击者创建的访问方式失效。
- title: 按厂商及响应方完整指标清单排查
  hint: 公开指标及痕迹超过十项，完整文件及数据库检查见两份原始指引。网络指标：213.218.161.200、95.139.171.96、69.8.133.250、103.77.192.145；出站 TCP 4444；User-Agent 为 Halo2Shell/1.0、Halo2Shell-probe/1.0、python-requests/2.28.1 和 curl/7.88.1, Mozilla/5.0 (halo-fp)；raven-<hex>@halopsa-lab.invalid 是合成地址记录线索。搜索全部保留的 IIS 日志，默认 C:\inetpub\logs\LogFiles，查找 /Attachments/SentItems/ 及相互关联的 POST /api/Tickets、/api/EmailStore、/api/EmailTemplate/preview，也检查 /api/kbarticle/vote 和 bulkresponse=true。检查报告目录与 API 站点的 Attachments\SentItems\<number> 下是否有 web.config（X-Raven-Child-Config）、t-<hex>.rxt、p-<hex>.rxt、w-<hex>.js、h-<hex>.exe、r-<hex>.ps1。检查全部 API 应用，不只匹配 HALOPSA-OP-*／HALOPSA operator temporary API key；另查 HALOPSA_OP_SQL、RAVEN-WKHTML-、===OUTER_PRIVESC_DONE=== 记录、密码重置及设置变更。检查 w3wp.exe → wkhtmltoimage.exe → cmd.exe → powershell.exe、新账户／服务／计划任务及陌生出站连接。匹配仅是线索，不是失陷证明；痕迹可被改名或删除，日志也可能缺失，干净结果不能排除入侵。
- title: 处置确认的入侵并评估下游访问
  hint: 联系事件响应团队及 Halo Support。从干净设备撤销／更换受影响 HaloPSA 存储的密码、API 密钥及其他机密，包括 Microsoft 365 和 RMM 集成；更新合法使用方，检查相关服务的登录、授权及管理活动。MSP 客户应询问供应商的暴露情况，对意外密码重置、收款变更及安装请求，通过已知独立渠道核实。恢复前重复排查，不能推断每家连接客户均遭入侵。
- title: 跟踪 KEV 期限及取证分诊要求
  hint: CISA 于 12 月 31 日加入 CVE-2026-160777，要求美国联邦文职行政部门机构在 2027 年 1 月 3 日前处置，并按链接中的 BOD 26-04 指引进行取证分诊。应同时执行 Halo 的隔离、证据保全、补丁和入侵响应步骤；其他暴露运维方不应因联邦期限而延迟行动。CISA 将勒索软件活动使用情况列为未知，而非确认没有。
sources:
- name: Halo 原始 API 安全事件时间线
  says: 12 月 27—28 日时间线、托管修复与恢复、确认自托管利用、持续限制匿名功能，以及证据保全、SQL 预防与隔离要求。
- name: Halo 原始 Halo2Shell 入侵排查指引
  says: 指引明确标注截至 12 月 28 日，列出两个渠道修复版本、完整 IIS／文件／数据库／进程检查、四个来源地址及清理局限；无关的 Reviewed 页脚不用于确定事件日期。
- name: Huntress 原始 Halo2Shell 调查及 12 月 28 日更新
  says: 披露时间、一家被观察及遏制的组织、三个地址发出的 223 次请求、额外 User-Agent、排查及下游凭据处置。较新更新优先于旧的未见利用段落；所观察个案未确认已执行 SYSTEM 阶段。
- name: CISA 已知被利用漏洞目录
  says: 2026 年 12 月 31 日加入 HaloPSA 工单导入认证绕过 CVE-2026-160777，处置期限为 2027 年 1 月 3 日，forensicTriage 为 Yes，勒索软件活动使用情况为 Unknown；链接 Halo 状态／排查指引和 BOD 26-04 取证要求。

---

Halo 于 12 月 28 日确认，部分未修补的自托管实例遭到实际利用。无需认证的 Halo2Shell 利用链可取得应用管理员访问并进一步执行 Windows 代码。MSP 存储的集成机密和可信工单身份可能危及下游，支持 L4；这不代表每家 MSP 客户均已失陷。

Huntress 报告一家受影响组织及三个地址发出的 223 次请求，但称在提权前遏制了事件，当前未发现该个案进入代码执行阶段或产生出站连接的证据。该页较旧的“未观察到利用”段落应以此更新为准。这些观察不是全球受害者总量，也不能证明该个案已执行 SYSTEM 阶段。

Halo 称，包括试用实例在内的托管环境已于 12 月 28 日 06:25 UTC 前修补恢复，暂未发现托管失陷证据。自托管运维方须安装对应渠道修复版本，并调查补丁前暴露。厂商继续禁用匿名功能并计划提供后续指引；预计的更新或根因报告期限不代表调查已经完成。

CISA 于 **12 月 31 日**将 **CVE-2026-160777** 加入 KEV，识别的是无需认证的工单导入认证绕过，可利用应用数据库权限取得管理员 API 访问，不能理解为另给后续每个文件写入或代码执行阶段分配了同一编号。该信息更新此前报告尚无 CVE 标识的情况，不改变厂商的稳定／测试渠道修复版本。CISA 对 FCEB 的处置期限为 **2027 年 1 月 3 日**，并要求按其链接指引进行取证分诊，勒索软件使用字段仍为未知。KEV 收录强化了既有入侵响应要求，安装补丁不代表历史访问已被清除。
