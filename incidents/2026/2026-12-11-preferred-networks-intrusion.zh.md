---
title: Preferred Networks 确认信息外泄，两项 AI 服务暂停
tags: [Preferred Networks, AI, 云服务, 数据泄露]
summary: Preferred Networks 确认系统遭未授权访问及部分信息外泄，AI 本地化平台及 Preferred Computing Platform 因紧急维护暂停。原因与范围仍在调查；Matlantis 称尚未发现其自身服务环境遭未授权访问。
splash: 正在逐一核实影响的 PFN 客户及合作伙伴，以及使用其暂停的本地化与 AI 计算服务的用户。
wipe: 向 PFN 核实个别通知，确认服务可用性及具体涉及的数据或凭据，再按实际影响采取措施。
inTheWildNote: PFN 确认未授权访问及部分信息外泄，未公开被利用的漏洞。
cves: []
fixed: []
timeline:
- date: 2026年12月11日
  title: PFN 确认入侵、外泄及服务暂停
  body: PFN 称当天确认事件，隔离相关系统并开始逐一说明。原因及范围仍在调查；遏制动作没有单独时刻。
- date: 2026年12月11日
  title: Matlantis 公布限于自身环境的判断
  body: 子公司称现阶段未发现其服务环境遭未授权访问。
checklist:
- title: 通过 PFN 核实通知及服务状态
  hint: 独立打开 PFN 公告，或联系 security-inquiry@preferred.jp，询问组织涉及哪些记录和服务，并保留答复。公告列出 プリロカ 和 Preferred Computing Platform 暂停，未给恢复日期或通用替代办法。
- title: 根据个别影响确定凭据处置
  hint: 公开通知未列泄露字段、凭据或客户重置流程。应向 PFN 确认具体数据和所需操作，不要据此认定所有账户均失陷。Matlantis 用户可通过 incident-question-202612@preferred.jp 核实该服务的判断；其当前未发现访问的结论不能排除其他 PFN 系统的影响。
sources:
- name: PFN 12 月 11 日事件第一报
  says: 确认未授权访问及部分外泄、隔离、两项服务暂停、调查继续、个别联系及 PFN 事件联系渠道。
- name: Matlantis 12 月 11 日一手公告
  says: 引用母公司事件，称现阶段未发现 Matlantis 服务环境遭访问，并提供事件咨询邮箱。
---

PFN 12 月 11 日披露确认 AI／云服务提供商遭入侵及信息外泄，支持评为 L3；未量化受害者，也未确立大规模个人资料泄露。入口、影响前提、具体信息及被利用的软件均未公开；没有 CVE、补丁版本或技术指标。

PFN 称 AI 本地化平台 **プリロカ** 及深度学习／AI 云服务 **Preferred Computing Platform** 因紧急维护暂停。隔离和持续联系客户不代表最终修复、通知全部完成或服务恢复；公司未公布恢复期限或赔付。

Matlantis 当天的判断仅适用于其自身服务环境，属于当前调查结论，不是对全部 PFN 产品的最终无影响保证。
