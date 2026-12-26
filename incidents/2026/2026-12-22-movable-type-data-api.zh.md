---
title: "Movable Type RCE 与 Data API 漏洞均已遭攻击"
tags: [Movable Type, Six Apart, CMS, Data API, 在野利用]
summary: "Six Apart 现确认 CVE-2026-139968 RCE 与 CVE-2026-144980 Data API 信息泄露均遭利用。12 月 22 日更新另修复两个漏洞。Movable Type 应升级至 9.3.3、9.0.13 或 8.8.9，Premium 使用对应修复版；厂商称云版已修复。"
splash: "未修复的 Movable Type／Premium，包括 Advanced、AMI 及受影响的 EOL 版本；RCE 和 Data API 漏洞均无需登录。"
wipe: "立即应用对应版本。暂不能升级时禁用 Data API，限制两个 CGI 入口的访问，并检查访问日志。"
inTheWildNote: "Six Apart 确认 CVE-2026-139968 和 CVE-2026-144980 遭利用，另两个尚未确认。"
cves:
  - name: 列表框架代码执行
    description: "未经身份验证的远程攻击者可能执行任意 Perl 代码。JVN 给出的 CVSS 3.0 评分为 9.8。"
  - name: Data API 信息泄露
    description: "未经身份验证的远程攻击者可能读取隐藏信息。JVN 给出的 CVSS 3.0 评分为 7.5。"
  - name: 密码重置邮件内容篡改
    description: "未经身份验证的远程攻击者可能篡改密码重置邮件内容。JVN 给出的 CVSS 3.0 评分为 5.3。"
  - name: 内容字段列表 SQL 注入
    description: "未经身份验证的远程攻击者可能执行任意 SQL。JVN 给出的 CVSS 3.0 评分为 7.3。"
fixed:
  - { product: Movable Type 9.3.x }
  - { product: Movable Type 9.0.x }
  - { product: Movable Type 8.8.x }
  - { product: Movable Type Premium 9.3.x }
  - { product: Movable Type Premium 9.0.x }
  - { product: Movable Type Premium 2.x }
timeline:
  - date: 2026年12月22日
    title: "Six Apart 发布修复，并确认观察到针对信息泄露漏洞的攻击"
    body: "JPCERT/CC 发布警报。Six Apart 修补云版，包括已禁用自动更新的实例，并表示已联系疑似遭攻击的客户。"
  - date: 2026年12月23日
    title: CISA 将已利用漏洞加入 KEV
    body: "CISA 列入 CVE-2026-144980，目录到期日为 12 月 26 日。此目录条目未标记取证分诊，但不能据此认定部署干净。"
  - date: 2026年12月24日
    title: 厂商也确认列表框架 RCE 遭攻击
    body: "Six Apart 补充确认 CVE-2026-139968 遭利用。修复仍为 12 月 22 日的版本；公告未确认另外两个漏洞遭攻击。"
checklist:
  - title: "安装对应版本的修复"
    hint: "从部署清单确认已安装的产品和版本分支。先备份数据库。Six Apart 强烈建议软件版安装到独立目录，避免覆盖现有安装。现有 AMI 实例按厂商升级手册操作。停止支持的系统应迁移至已修复版本，迁移前先隔离。"
  - title: "等待升级期间限制访问"
    hint: "在管理设置中禁用 Data API，并在服务器或网络边界限制访问 mt.cgi 和 mt-data-api.cgi。即使禁用 Data API，已通过身份验证的系统管理员仍能访问。确认非受信网络无法访问，并尽快安装修复。"
  - title: "检查日志并调查异常访问"
    hint: "软件版和 AMI 用户应保全 Web 与应用日志，排查对厂商要求限制的两个入口 mt-data-api.cgi、mt.cgi 的可疑请求，并关联应用活动及异常进程、文件、账户或暴露凭据等主机证据；不能假定仅禁用 Data API 就能遏制 RCE。单条请求不足以证明入侵。托管云客户应查阅 Six Apart 通知，并通过平时使用的支持渠道核实。"
  - title: 核实 KEV 处置并保存调查证据
    hint: "CISA 于 12 月 23 日列入 CVE-2026-144980，目录到期日为 2026 年 12 月 26 日。此 Data API 目录条目未标记分诊，但不代表主机干净，也不覆盖另一个已确认遭利用的 RCE。应用完整更新时，应保存日志并调查可疑活动。受约束的联邦机构应依据所链接 BOD 26-04 指引，判定按风险及暴露情况适用的要求；目录日期并非所有读者的统一期限。"
sources:
  - name: "Six Apart 日文安全更新"
    says: "12 月 24 日补充后确认两个漏洞遭利用，并列出六个修复版本、旧版范围、缓解措施及云版／AMI 处置。"
  - name: "JPCERT/CC 12 月 22 日警报"
    says: "转述 Six Apart 的在野利用发现，并说明禁用 Data API 后系统管理员仍可访问。"
  - name: "JVN 协调披露公告"
    says: "列出四个 CVE、未认证攻击的影响、CVSS 评分和各产品的修复版本。"
  - name: CISA 原始已知在野利用漏洞目录
    says: "CVE-2026-144980 于 12 月 23 日入列、12 月 26 日目录到期日及各条目的取证分诊标记。"
  - name: CISA BOD 26-04 实施指引
    says: "机构分诊指引包括界定范围、可行时先取证再变更、打补丁、遏制、分析及升级响应；步骤目标时间是建议，并非单独的强制期限。"
---

Six Apart 表示已观察到 **CVE-2026-144980** 遭攻击者利用。该漏洞可能使未经身份验证的攻击者通过 Data API 读取隐藏信息。厂商尚未公布受影响的安装数量或攻击者取走了哪些信息。JVN 还列出同批另外三个无需身份验证即可触发的漏洞，其中包括一个 Perl 代码执行漏洞。更新涵盖全部四个漏洞。

受影响的软件版分支分别截至 **9.3.2**、**9.0.12** 和 **8.8.8**，Premium 分支分别截至 **9.3.2**、**9.0.12** 和 **2.20**，包括 Advanced 版本。Six Apart 还指出，Movable Type 5.1 起的部分停止支持分支，以及较早的 Premium 1.x 和 2.x 版本也受影响。厂商表示已在 12 月 22 日的云版维护中应用修复，包括已关闭自动更新的环境。厂商表示新镜像准备就绪后会发布至 AWS Marketplace。既有实例应按厂商的 [AMI 升级手册](https://www.movabletype.jp/documentation/mt9/installation/aws/update/)操作。

这批漏洞与 12 月 1 日的[安装向导漏洞](/zh/incidents/movable-type-install-wizard/)属于不同批次。删除向导用于处置此前漏洞。12 月 22 日的更新与缓解措施针对新的 Data API 和列表框架漏洞。

**12 月 24 日更新：** Six Apart 进一步确认列表框架 Perl 代码执行漏洞 **CVE-2026-139968** 已遭攻击。同一批版本修复全部四个漏洞；公告仍未确认 CVE-2026-150519 和 CVE-2026-154040 遭利用，未给出受害者总数或资料获取范围。
