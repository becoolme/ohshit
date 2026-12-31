---
title: WebARENA 确认 SuiteX 客户内容遭访问，并暂停全部 SuiteX/SuiteS 服务器
tags: [NTTPC, WebARENA, 托管, 停服]
summary: NTTPC 确认 SuiteX 服务器 dc37.etius.jp 上部分客户内容遭未授权访问。公司于 12 月 30 日先停止该服务器，再停止全部 SuiteX/SuiteS 服务器，网页、邮件及管理功能均不可用。更广影响、外传及原因仍在调查，尚未确认密码泄露。
splash: 已确认内容访问涉及 dc37.etius.jp 上部分客户；预防性停服波及全部 SuiteX/SuiteS 客户。
wipe: 通过 NTTPC 核实个人影响及恢复情况，更换在其他服务复用的密码，并应对网页、邮件及管理功能不可用。
inTheWildNote: NTTPC 确认 dc37.etius.jp 上部分客户内容遭未授权访问。
cves: []
fixed: []
timeline:
  - date: 2026年12月30日
    title: 确认 SuiteX 入侵，随后暂停全部服务器
    body: NTTPC 称在 dc37.etius.jp 检测到未授权访问，先停止该服务器，之后停止全部 SuiteX/SuiteS 服务器开展调查。所列时刻未明确标注时区，本文不推定 UTC 时刻。
  - date: 2026年12月30日
    title: 公告区分入侵范围与停服范围
    body: dc37.etius.jp 上部分客户内容遭访问。遏制期间全部 SuiteX/SuiteS 客户的网页、邮件及管理功能不可用；更广入侵范围及信息泄露仍在调查。
checklist:
  - title: 询问内容是否位于受影响服务器
    hint: 在服务器资料及 NTTPC 个别通知中核对 dc37.etius.jp。使用原始公告链接的事件表单：https://help.arena.ne.jp/hc/ja/requests/new?ticket_form_id=46198809810967。所列受理时间排除周末、节假日及 1 月 1—3 日。该主机名标识受影响基础设施，不是攻击者域名；仅主机名匹配不能证明你的内容遭访问。
  - title: 更换其他服务中相同的密码
    hint: NTTPC 称尚未确认密码泄露，但建议更换在其他服务复用的 SuiteX/SuiteS 密码。通过那些服务的正常设置使用各不相同的新密码，不要把预防措施写成已确认密码失窃。
  - title: 应对三类功能均不可用
    hint: 为网站、邮件收发及管理工具不可用作安排。通过厂商官方链接查看 https://support.nttpc.co.jp/csm?id=services_status，并向事件专责团队询问所用服务的重开决定。不要因另一台服务器或公共首页正常，就认为托管服务已经恢复。
  - title: 保留个别证据并跟踪调查
    hint: 保留合同／服务器标识、通知及已有记录供支持处理，询问实际内容范围及后续凭据指引。NTTPC 称正保全日志，调查入口、更广影响和泄露；12 月 30 日公告未给最终原因、公共补丁或已确认重开日期。
sources:
  - name: NTTPC 12 月 30 日 SuiteX/SuiteS 入侵及停服公告
    says: 确认 dc37.etius.jp 部分内容遭访问、后续全服务器停服、更广范围／泄露调查未完成、预防性复用密码指引及专用联系渠道。
  - name: NTTPC 较早的 12 月 11 日合同管理日志暴露公告
    says: 描述 11 月 25 日发现合同管理日志可被外部查看，并非 12 月 30 日内容服务器入侵。用于区分披露历史，尚未确立共同原因。
---

12 月 30 日公告确认 **dc37.etius.jp** 上部分客户内容遭入侵访问。NTTPC 随后为安全及范围调查暂停全部 SuiteX/SuiteS 服务。托管厂商确认客户内容遭访问，支持评为 L4；全客户停服不能证明全客户数据遭入侵。

NTTPC 尚未确定更广入侵范围、信息是否外传或入口，也未确认密码泄露，更改复用密码属于预防措施。公告未给受影响客户数、最终调查结论或重开日期；运营更新应查看单独链接的状态页。

较早的 12 月 11 日公告涉及 11 月发现暴露的合同管理日志；[12 月 29 日 VPS Cloud 公告](/zh/incidents/webarena-vps-management-intrusion/)则涉及另一管理系统。这些公告未确立三者具有共同原因、攻击者或受害群体，不能合并其数字或排除项。
