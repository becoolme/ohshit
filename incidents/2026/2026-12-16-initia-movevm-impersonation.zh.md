---
title: Initia 遭 MoveVM 漏洞攻击后暂停 L1，报告约 350 万 USDC 被盗
summary: Initia 称，攻击者利用漏洞冒充链上地址后，L1 和数个汇总链暂停。约 350 万 USDC 被盗，随后在以太坊上兑换为 DAI。
splash: 项目方初步调查指向其 MoveVM 和受影响的 USDC 跨链通道。Bithumb 因网络停止出块另行暂停 INIT 提现。
wipe: 等待经核实的恢复公告后再使用受影响的通道。保留交易记录，通过官方支持渠道处理待完成的转账。
inTheWildNote: Initia 确认资产遭窃，初步公告将其归因于 MoveVM 漏洞遭利用。
timeline:
- date: 2026 年 12 月 16 日 12:56:45 UTC
  title: Initia L1 停止出块
  body: Initia 称，随后暂停了数个汇总链。
- date: 2026 年 12 月 16 日 13:40 UTC
  title: Coinone 暂停 INIT 提现
  body: Coinone 称，提现限制由网络故障引起。
- date: 2026 年 12 月 16 日
  title: Initia 披露资产被盗，Bithumb 发布提现公告
  body: Initia 报告约 350 万 USDC 被盗。Bithumb 宣布暂时停止 INIT 提现，并表示交易仍可进行。
checklist:
- title: 暂停使用受影响通道转账
  hint: 重试前核对 Initia 官方公告，以及对应汇总链、跨链桥和交易所的状态。若转账仍待处理，请保存链名、交易哈希、币种、金额和时间，并通过服务官方渠道提交工单。Bithumb 表示，停提前尚未完成的提现将在核查后依序处理。
- title: 通过可信渠道核对资产活动
  hint: 通过区块浏览器及官方支持核对活动。Initia 在事件快照中给出的以太坊地址为 0xf206d92e23036fd89a7afbf2e5534f98d2aa941a。仅凭地址匹配无法确定损失。忽略非官方追回链接和索要助记词或签名的请求。
sources:
- name: Initia 初步披露
  says: 公布暂停时间、USDC 被盗估算、初步归因及响应协调情况。
- name: Bithumb INIT 提现公告
  says: 确认该平台的提现限制及待处理提现的处理办法。
- name: Coinone INIT 提现公告
  says: 公布提现限制，并称恢复安排取决于网络和系统稳定性检查。
---

Initia 报告称，攻击者利用了项目 MoveVM 中的漏洞，未获授权即可冒充其他链上地址。项目方将损失归因于自身一条 USDC 跨链通道的链上控制被滥用，估计约有 **350 万 USDC** 被盗，并称资金已转移至以太坊再兑换为 DAI。公告未给出受影响用户人数、追回结果或修复版本。

项目方正在与验证者、安全团队、交易所和执法部门合作。Bithumb 因网络停止出块暂停 INIT 提现，并表示将在网络稳定后公告恢复。Coinone 也宣布暂时停止 INIT 提现。两家交易所的公告均说明网络故障引起的业务限制。资产被盗和网络暂停均已确认，支持评为 L4。

此前的 [Initia 汇总链托管事件](/zh/incidents/initia-rollup-escrow/) 涉及跨链基础设施相关凭据泄露。本次初步调查指向独立的 MoveVM 漏洞。
