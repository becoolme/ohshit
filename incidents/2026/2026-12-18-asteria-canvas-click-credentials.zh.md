---
title: Asteria 确认 Platio Canvas 与 Click 的登录资料及 API 密钥泄露
tags: [Asteria, Platio Canvas, Click, 凭据泄露]
summary: Asteria 确认 Platio Canvas 和 Click 的客户登记及认证资料遭窃，包括密码哈希、两步验证恢复码和部分集成 API 密钥。公司已强制重置账户凭据。两份公司通告对 Click API 密钥的数量记载不同。
splash: Platio Canvas 和 Click 用户，以及 Asteria 确认为密钥受影响的外部集成运营方。
wipe: 重置受影响的密码和两步验证。在签发服务中撤销泄露的集成密钥并更换。
inTheWildNote: Asteria 确认两项产品遭未授权访问及资料窃取。
timeline:
  - date: 2026年12月17日
    title: Platio Canvas 和 Click 遭未授权访问
    body: Asteria 确认入侵导致客户登记和认证资料泄露。
  - date: 2026年12月18日
    title: Asteria 披露入侵和账户重置措施
    body: 公司公告列出 Platio Canvas 的 231 条及 Click 的 35,940 条登记和认证记录。问答与公司公告所列 Click 集成密钥数量不同。
  - date: 2026年12月29日至2027年1月4日（计划）
    title: Asteria 计划暂停新用户注册
    body: 公司公告列出两项产品在维护期间暂停新用户注册的安排。
checklist:
  - title: 重置受影响的登录凭据
    hint: 自行打开产品页面或 Asteria 安全问答。按照厂商指引设置独立密码，重新配置两步验证并生成新的恢复码。即使已经停用受影响的产品，也应更换在其他服务上重复使用的密码。如找不到重置通知，请检查登记的邮箱和垃圾邮件文件夹，再通过 Asteria 安全问答所列渠道联系厂商。
  - title: 撤销并更换泄露的集成密钥
    hint: 收到 Asteria 的密钥通知后，应在签发密钥的外部服务中撤销它，即使已经停用 Platio Canvas 或 Click。签发替代密钥，更新并测试集成配置，再检查签发服务的审计日志中是否有异常 API 活动。
  - title: 核实事件通知
    hint: 通过 Asteria 安全问答所列的联系方式核实影响范围，或报告可疑 API 活动。避开意外消息里的登录链接及附件。
sources:
  - name: Asteria 与 Asteria Canvas 联合公司公告
    says: 确认入侵，并列出 Platio Canvas 的 231 条记录和两把集成密钥，以及 Click 的 35,940 条记录和 61 把集成密钥。
  - name: Asteria 于 12 月 18 日更新的安全问答
    says: 两项产品的记录数和 Platio Canvas 的两把密钥与公司公告一致，Click 列为 31 把密钥，并提供重置及撤销指引。
---

Asteria 与子公司 Asteria Canvas 披露，12 月 17 日的入侵导致 **Platio Canvas 的 231 条记录**及 **Click 的 35,940 条记录**中的登记和认证资料泄露。数字按记录计。列出的资料包括电子邮件地址、用户名、公司名称、密码哈希和两步验证恢复码。公司公告排除信用卡资料，并表示调查尚未确认客户自建应用内存储的业务数据泄露。

公司确认外部服务的 API 密钥泄露。两份来源均列出 **两把 Platio Canvas 密钥**。联合公告列出 **61 把 Click 密钥**，Asteria 的问答则列出 **31 把**。Asteria 尚未公开解释数量差异。客户应以收到的个别密钥通知为准。

Asteria 已阻断未授权访问、修复程序缺陷、加强监测，并强制重置密码和两步验证。公司公告称旧密码和恢复码均已失效。问答表示已联系受影响客户，并要求客户使泄露的集成密钥失效。Asteria 已向日本个人信息保护委员会报告。公告未提供 CVE、修复版本或入侵前提。同一问答也记录了合同管理系统及 Handbook 的早期事件。联合公告记载了 12 月 17 日针对 Platio Canvas 和 Click 的另一次入侵，未证实与早期事件存在技术关联。
