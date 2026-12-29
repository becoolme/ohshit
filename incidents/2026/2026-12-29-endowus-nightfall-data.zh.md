---
title: Endowus 确认客户文件经 Nightfall 供应商权限被下载
tags: [Endowus, Nightfall, 数据泄露, 第三方访问]
summary: Endowus 表示，未经授权者于 12 月 24 日利用 Nightfall 的访问权限下载内部文件，其中包含部分客户个人信息。目前未发现应用、网站或客户账户被非法访问的迹象，文件中也没有密码或 OTP。受影响人数及各客户涉及的具体字段尚未公布。
splash: 个人信息出现在被下载内部文件中的 Endowus 客户；具体范围需直接向平台确认。
wipe: 向 Endowus 核实通知、检查账户活动，拒绝主动索要密码、OTP 或要求转账的联系。
inTheWildNote: Endowus 确认含客户信息的内部文件被未经授权者下载。
cves: []
fixed: []
timeline:
- date: 2026年12月24日
  title: 未经授权者通过 Nightfall 权限下载 Endowus 文件
  body: Endowus 后续公告称，Nightfall 当天禁用了被使用的访问密钥。公告未确定入侵起始时间。
- date: 2026年12月29日
  title: Endowus 披露事件及客户通知情况
  body: 公司表示，此后已撤销 Nightfall 的其他访问权限，通知 MAS 和 PDPC，并正与 Nightfall 全面复查。网站横幅称已直接通知客户；公告正文仍描述正在联系，未量化完成进度。
checklist:
- title: 直接核实通知及个人受影响情况
  hint: 自行拨打 +65 3138 9167 或发送邮件至 support@endowus.com，询问你的信息是否出现在被下载文件中，以及涉及哪些字段。公开公告未给出客户人数或完整字段清单，不要从其他客户收到的消息推断自己的范围。
- title: 拒绝主动发来的账户安全操作指令
  hint: 自行打开官方 Endowus 应用或输入 https://endowus.com。Endowus 表示，不会索要密码或 OTP、要求向另一账户转账、引导至其他网站，或在平台外开户或进行投资交易。知道你的姓名或邮箱不能证明来电或消息真实。
- title: 通过既有渠道报告异常活动
  hint: 检查 Endowus 账户，发现异常活动或消息时联系 +65 3138 9167 或 support@endowus.com。公司称未发现账户、投资或现金被非法访问的迹象，文件中也没有密码或 OTP；这些调查结果不能排除后续冒充诈骗。
sources:
- name: Endowus 12 月 29 日 Nightfall 事件原始公告
  says: 确认 12 月 24 日下载、密钥禁用、后续权限撤销、监管通知、目前的账户访问调查结果，以及直接联系客户的安全指引。
- name: Endowus 12 月 4 日 UOBKH 事件原始澄清
  says: 将 Endowus 账户、资产和技术系统排除于另一起券商事件的影响范围之外，并区分直接开立的 UTRADE 账户。
---

Endowus 表示，未经授权者利用其安全供应商 **Nightfall** 的访问权限，从 Endowus 内部存储下载了文件。Nightfall 用于检测和保护内部敏感信息，部分被下载文件含客户个人信息。已确认的非法数据访问支持按实际入侵评为 L4；公告未确定大规模受害人数或财务损失。

内部文件存储与客户管理投资的应用、网站相互独立。Endowus 称，未发现此次事件导致这些服务被非法访问的迹象，包括客户账户、投资或现金。调查未在文件中发现客户密码或 OTP；公司表示，仅凭其中信息不足以访问账户、交易或提款。这些是 Endowus 在持续复查期间的当前调查结果。

Nightfall 于 12 月 24 日禁用了被使用的访问密钥。Endowus 此后撤销其余权限，通知 MAS 和 PDPC，并表示正复查供应商访问权限、加强文件存储控制，继续完善监控。公告未提供入侵方式、CVE、补丁版本、完整数据字段清单、受影响客户人数或赔偿安排。

此次事件不同于此前的 [UOB Kay Hian 数据泄露](/zh/incidents/uob-kay-hian-client-data/)。当时 Endowus 不受影响的说明针对该券商事件，不能排除此次经 Nightfall 发生的后续下载。应核实具体通知与账户，不要把此前的安全结论套用于另一事件。
