---
title: "Six Apart 修复 Movable Type 四个漏洞，已观察到 Data API 漏洞遭利用"
tags: [Movable Type, Six Apart, CMS, Data API, 在野利用]
summary: "Six Apart 已观察到 Data API 信息泄露漏洞 CVE-2026-144980 遭利用。同批更新还修复三个漏洞。将 Movable Type 升级至 9.3.3、9.0.13 或 8.8.9，Premium 使用对应修复版。Six Apart 表示云版已修补。"
splash: "自行管理的 Movable Type 和 Premium 环境，包括 Advanced 与 AMI。受影响的停止支持版本也需要处置。"
wipe: "立即应用对应版本。暂不能升级时禁用 Data API，限制两个 CGI 入口的访问，并检查访问日志。"
inTheWildNote: "Six Apart 观察到 CVE-2026-144980 遭利用，其余三个漏洞的利用尚未获确认。"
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
checklist:
  - title: "安装对应版本的修复"
    hint: "从部署清单确认已安装的产品和版本分支。先备份数据库。Six Apart 强烈建议软件版安装到独立目录，避免覆盖现有安装。现有 AMI 实例按厂商升级手册操作。停止支持的系统应迁移至已修复版本，迁移前先隔离。"
  - title: "等待升级期间限制访问"
    hint: "在管理设置中禁用 Data API，并在服务器或网络边界限制访问 mt.cgi 和 mt-data-api.cgi。即使禁用 Data API，已通过身份验证的系统管理员仍能访问。确认非受信网络无法访问，并尽快安装修复。"
  - title: "检查日志并调查异常访问"
    hint: "软件版和 AMI 用户应保全 Web 与应用日志，排查对 mt-data-api.cgi 的可疑请求，并结合应用活动和实际可访问的数据判断。单条请求不足以证明入侵。托管云客户应查阅 Six Apart 通知，并通过平时使用的支持渠道核实。"
sources:
  - name: "Six Apart 日文安全更新"
    says: "确认一项漏洞遭利用、六个修复版本、旧版范围、缓解措施与云版和 AMI 的处置。"
  - name: "JPCERT/CC 12 月 22 日警报"
    says: "转述 Six Apart 的在野利用发现，并说明禁用 Data API 后系统管理员仍可访问。"
  - name: "JVN 协调披露公告"
    says: "列出四个 CVE、未认证攻击的影响、CVSS 评分和各产品的修复版本。"
---

Six Apart 表示已观察到 **CVE-2026-144980** 遭攻击者利用。该漏洞可能使未经身份验证的攻击者通过 Data API 读取隐藏信息。厂商尚未公布受影响的安装数量或攻击者取走了哪些信息。JVN 还列出同批另外三个无需身份验证即可触发的漏洞，其中包括一个 Perl 代码执行漏洞。更新涵盖全部四个漏洞。

受影响的软件版分支分别截至 **9.3.2**、**9.0.12** 和 **8.8.8**，Premium 分支分别截至 **9.3.2**、**9.0.12** 和 **2.20**，包括 Advanced 版本。Six Apart 还指出，Movable Type 5.1 起的部分停止支持分支，以及较早的 Premium 1.x 和 2.x 版本也受影响。厂商表示已在 12 月 22 日的云版维护中应用修复，包括已关闭自动更新的环境。厂商表示新镜像准备就绪后会发布至 AWS Marketplace。既有实例应按厂商的 [AMI 升级手册](https://www.movabletype.jp/documentation/mt9/installation/aws/update/)操作。

这批漏洞与 12 月 1 日的[安装向导漏洞](/incidents/movable-type-install-wizard/)属于不同批次。删除向导用于处置此前漏洞。12 月 22 日的更新与缓解措施针对新的 Data API 和列表框架漏洞。
