---
title: Leafwell 称 Metabase 入侵事件泄露患者及账户资料
tags: [Leafwell, Metabase, 医疗, 数据泄露]
summary: Leafwell 称，入侵者于 8 月从其 Metabase 环境获取数据。俄勒冈州备案列出 441,079 名受影响者。可能暴露的数据因人而异，包括医疗资料、身份号码和账户密码。
splash: Leafwell 或其服务的三家医疗机构在受影响的 Metabase 数据中持有资料的人员。
wipe: 按核实后的通知操作，更换受影响及重复使用的密码，并核实信用监控服务资格。
inTheWildNote: Leafwell 的调查确认入侵者从其环境获取了数据。
timeline:
  - date: 2026 年 8 月 10 日
    title: 入侵者从 Leafwell 的 Metabase 环境获取数据
    body: Leafwell 调查认定数据于 8 月 10 日被获取。俄勒冈州备案列出的事件日期为 8 月 10 日至 11 日。
  - date: 2026 年 9 月 10 日
    title: Leafwell 获悉 Metabase 安全事件
    body: Leafwell 在外部网络安全专家协助下展开调查。
  - date: 2026 年 10 月 19 日
    title: Leafwell 确认数据包含个人和健康信息
    body: Leafwell 确认受影响数据包含个人资料和受保护的健康信息。
  - date: 2026 年 12 月 17 日
    title: 开始发送个人通知
    body: Leafwell 开始通知能够取得联系方式、且可能受影响的人员。
  - date: 2026 年 12 月 18 日
    title: 俄勒冈州备案列出 441,079 名受影响者
    body: Leafwell 在公开声明中列出可能涉及的数据类别，并称尚未获悉滥用情况。
checklist:
  - title: 查看个人通知所列的数据类别
    hint: 通过独立打开的 Leafwell 渠道核实通知。公司公布的事件热线为 1-844-603-9117，服务时间为美国东部时间工作日 08:00 至 20:00，节假日除外。
  - title: 更换受影响的密码
    hint: 自行打开账户网站。凡重复使用受影响密码的账户都应更换，并尽可能启用多因素认证。
  - title: 查询信用监控资格并留意欺诈
    hint: 对驾照号码或社会安全号码可能受影响的人员，Leafwell 提供 TransUnion 服务。加州通知样本提供 12 个月的信用监控，要求在信件日期起 90 天内登记。以个人通知所列期限和步骤为准，并保护专属开通码。
sources:
  - name: Leafwell 12 月 18 日声明
    says: 由 Leafwell 发布，说明数据遭获取、调查经过、通知时间及援助措施。
  - name: Leafwell 向加州总检察长提交的通知
    says: 通知样本列出调查日期、信用监控详情及 90 天登记期限。
  - name: 俄勒冈州司法部数据泄露登记册
    says: 12 月 18 日的 Leafwell 备案列出 441,079 名受影响者，并将事件日期列为 8 月 10 日至 11 日。
---

Leafwell 为 Leafwell Providers, P.A.、Leafwell Providers NJ, P.C. 和 Gavin Moreland MD, P.C. 提供技术与行政服务。公司称，入侵者利用漏洞从其 Metabase 环境获取了数据。Leafwell 尚未公布 CVE，也未确认其他 Metabase 客户受到影响。

Leafwell 称，涉及的字段因人而异，可能包括姓名、出生日期、美国社会安全号码、驾照号码、医疗资料、电子邮箱及账户密码。俄勒冈州登记册的受影响人数字段为 441,079，未按州或数据类型拆分。Leafwell 称，截至 12 月 18 日披露时未收到滥用报告。公司已向联邦执法部门报告，并称已采取措施加强 Metabase 环境的安全。
