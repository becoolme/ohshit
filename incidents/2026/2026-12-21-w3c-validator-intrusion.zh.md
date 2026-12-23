---
title: W3C 因 Nu HTML Checker 遭入侵而重置账户密码
tags: [W3C, Nu HTML Checker, RCE, 凭据]
summary: W3C 确认攻击者通过公共 HTML 检查服务入侵，密码哈希和内部记录暴露，已重置账户密码并暂停验证服务。向不可信请求开放的自托管 Nu HTML Checker 26.12.22 之前版本应升级并检查凭据；独立 CLI 使用的影响条件不同。
splash: W3C 账户持有人，以及向不可信请求开放 26.12.22 之前版本 Nu HTML Checker 服务的运维人员。
wipe: 重置 W3C 及复用密码；将暴露的检查服务升级至 26.12.22，调查访问、轮换可读取凭据并隔离服务。
inTheWildNote: W3C 确认攻击者利用检查服务漏洞进入其基础设施。
cves:
- name: Nu HTML Checker 处理请求提供的 schema
  description: 未认证请求可让有漏洞的检查服务以服务用户身份执行命令或读取文件。命令执行取决于 Saxon 版本；Maven 声明的 Saxon-HE 仍可读取文件。
fixed:
- product: Nu HTML Checker 服务（包括 nu.validator:validator 和 vnu-jar）
  status: 上游修复版；安装补丁不能清除已有入侵
timeline:
- date: 2026年12月19日
  title: 攻击者进入验证服务
  body: W3C 报告攻击者随后在约 32 小时内使用服务器凭据横向移动。
- date: 2026年12月20日 16:40 UTC
  title: 最后观察到攻击者活动
  body: W3C 当天发现入侵并切断访问；此观察不代表调查完成。
- date: 2026年12月21日
  title: W3C 发布事件说明
  body: 密码哈希及内部记录暴露，账户密码已重置，验证服务已暂停。
- date: 2026年12月22日
  title: 上游发布安全公告及修复版本
  body: 公告指出 26.12.22 已修复，并区分服务、Saxon 及 CLI 的影响条件。W3C 事件状态仍报告验证服务暂停。
checklist:
- title: 更换 W3C 及复用密码，核实财务请求
  hint: 独立打开 https://www.w3.org/account/recover/ 设置独有密码；在复用该密码的其他服务中同步更换。对意外付款或银行资料变更请求，通过已建立的语音／联系渠道核实，真实会话细节不能证明身份。W3C 不会通过邮件索取密码。
- title: 升级或限制有漏洞的检查服务
  hint: 盘点 nu.validator.servlet.Main、vnu.war、Docker，以及将不可信 schema URL 交给 CLI 或 SimpleDocumentValidator 的服务，升级至 26.12.22。暂不能升级时，移除不可信访问，或拒绝所有非空且不与 presets 文件值完全匹配的 schema／preset 值，覆盖查询字符串及 POST 请求体，包括 multipart 字段。普通独立 CLI 使用本身不受影响。Maven 使用声明的 Saxon-HE 时可避开 Java 命令执行路径，但仍可读取文件；捆绑的 Saxon 9.1、Saxon-PE 和 Saxon-EE 可触发命令执行路径。
- title: 调查暴露的主机，更换可读取的秘密
  hint: 将此前可访问的有漏洞服务视为可能失陷。保存并检查日志中不属于 presets 文件的 schema／preset 值，注意普通访问日志往往不记录 POST 请求体。轮换检查服务用户能够读取的所有凭据，调查相关账户及系统。单独命中参数不能证明失陷，URL 日志干净也不能排除入侵。限制检查服务访问内部服务；仅升级软件不会使已复制凭据失效。
- title: 将 W3C 恢复进度与软件修复分开跟踪
  hint: 查看 https://status.w3.org/incidents/rldclvrkyfxb 及事件报告。暂停的验证服务包括 CSS、国际化、Feed、RDF 及链接检查。不能因为 26.12.22 发布就认定 W3C 已恢复这些服务。相关疑问发送至 sysreq@w3.org，完整调查仍待公布。
sources:
- name: W3C 原始事件报告
  says: 12 月 21 日披露漏洞利用、密码哈希复制、内部暴露、遏制及用户建议；完整报告待公布。
- name: Nu HTML Checker 上游安全公告
  says: 列出 26.12.22 之前的受影响版本、修复版、CVSS 9.8、Saxon／CLI 条件、临时过滤及调查建议。公告尚无 CVE。
- name: W3C 事件状态详情
  says: 12 月 22 日监控更新仍报告密码重置和验证服务暂停，没有宣布恢复。
- name: Nu HTML Checker 26.12.22 官方发行版
  says: 公告指定的修复版本的上游原始发行。
---

W3C 报告攻击者复制了账户凭据目录，并接触到会员／参与者数据库、部分员工及董事会邮箱、内部文件／工单，以及源码／配置仓库。W3C 将可读取信息视为已暴露，尚未给出受影响人数。W3C 未发现财务信息被滥用或通过其系统发送邮件的证据，并核实已发布规范／文档未被修改。已确认的入侵及资料暴露支持 L4。

W3C 撤销了遭滥用的密钥、令牌及会话，锁定被接管账户，并开始更大范围的凭据更换和系统重建。这些措施及上游补丁不代表恢复已完成。公告针对远程暴露的检查服务，并不表示每次本地 HTML 检查或每个 Maven 部署都能被用于执行命令。
