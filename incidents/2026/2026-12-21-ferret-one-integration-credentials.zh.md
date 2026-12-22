---
title: "ferret One 集成凭据失窃，部分客户的外部服务遭未授权访问"
tags: [ferret One, Basic, Salesforce, SaaS, 凭据窃取]
summary: "Basic 确认 106 个 ferret One 客户站点的集成凭据被取走，部分客户接入的外部服务遭访问。Basic 还确认，其自身 Salesforce 环境中的个人信息被读取。"
splash: "在 ferret One 注册外部服务凭据的客户，以及个人信息存放在 Basic 自身 Salesforce 环境中的人员。"
wipe: "在接入的外部服务中撤销受影响的凭据并审计访问，按照 Basic 的指引恢复 Salesforce 集成。"
inTheWildNote: "Basic 确认集成凭据失窃，接入的外部服务遭未授权访问。"
timeline:
  - date: 2026年11月27日至12月17日
    title: "入侵者获取用于连接外部服务的凭据"
  - date: 2026年12月17日
    title: "入侵者访问部分客户的外部服务，Salesforce 暂停集成应用"
  - date: 2026年12月18日
    title: "Basic 封堵遭滥用的途径并部署修复"
  - date: 2026年12月21日
    title: "Basic 公布事件并向日本隐私监管机构报告"
    body: "Basic 表示有 106 个客户站点的凭据被取走，数量可能随调查调整。"
checklist:
  - title: "在接入的外部服务中撤销受影响的凭据"
    hint: "梳理 ferret One 登记的集成凭据，查看 Basic 发给客户的通知。在签发凭据的服务中撤销或轮换受影响的密钥或授权。等待官方发布恢复和重新授权指引，再重新接入 Salesforce。"
  - title: "核查已连接环境中的活动"
    hint: "保留授权和访问日志。检查 11 月 27 日以来特别是 12 月 17 日的异常登录、数据读取及更改。Basic 自身 Salesforce 环境遭访问的时段仍在调查。"
  - title: "核实个人信息泄露通知"
    hint: "通过官方事故公告列出的专用邮箱 basic_20261218@basicinc.jp 核实通知。不要打开陌生链接或附件，独立核实索要个人信息的请求。"
sources:
  - name: "Basic 关于 ferret One 集成凭据失窃的首份公告"
    says: "确认集成凭据被取走、外部服务遭访问及 Salesforce 数据被读取，列出初步站点数及处置措施。"
---

Basic 表示，入侵者利用 ferret One 中的缺陷，在 11 月 27 日至 12 月 17 日之间取得登记在系统中的外部服务集成凭据。Basic 的公告没有披露缺陷细节。初步确认 **106 个客户站点的集成凭据被取走**。Basic 确认部分客户接入的外部服务于 12 月 17 日遭访问，正在与各服务提供商核查范围。站点数无法说明多少外部服务环境遭访问。

Basic 自身也使用 ferret One。入侵者利用其中存储的集成凭据访问 Basic 的 Salesforce 环境，读取电子邮件、活动和咨询记录、销售线索等信息，其中含客户、潜在客户和员工的个人信息。Basic 尚未发现数据遭更改或删除，仍在调查访问时段和受影响人数。Basic 尚未确认存放在 ferret One 自身环境中的客户销售线索数据外泄。

Salesforce 于 12 月 17 日预防性暂停 Basic 的集成应用。Basic 表示已于 12 月 18 日封堵遭滥用的途径并部署修复，正在联系受影响客户，请其在接入的服务中使相关凭据失效，并计划通知个人信息在 Salesforce 环境中被读取的人员。公告发布时，Salesforce 集成功能仍不可用。Basic 另有[一份关于 10 月事件的报告](https://ferret-one.com/notice/20261104)，涉及 ferret One 账户和存储的数据。
