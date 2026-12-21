---
title: "TAC 确认安全事件并暂停 TON 跨链桥"
summary: "TAC 已暂停 TON 跨链桥及跨链路由。GoPlus Security 观察到未经授权的资产释放，估算名义损失约 497 万美元。TAC 尚未公布核对后的损失金额或恢复计划。"
splash: "在 TON 与 TAC 之间转移资产的用户，以及依赖相关跨链路由的集成方。"
wipe: "停止双向跨链交易。通过 TAC 官方渠道核实恢复服务或资金追回公告。"
inTheWildNote: "TAC 已确认跨链桥事件。GoPlus Security 报告了未经授权的资产释放。"
timeline:
  - date: 12月21日 04:06 UTC
    title: "GoPlus Security 报告未经授权的资产释放"
    body: "该机构估算名义损失约 497 万美元，并表示审批失效的原因仍在调查。"
  - date: 12月21日 05:17 UTC
    title: "TAC 确认事件并宣布暂停跨链桥"
    body: "TAC 要求用户停止向 TAC 转入或从 TAC 转出跨链资产，等待进一步通知，并提醒警惕虚假的退款或申领消息。"
checklist:
  - title: "停止双向跨链"
    hint: "暂停自动转账，避免重试尚未完成的交易。恢复操作前，先查看 TAC 官方公告频道并确认所用路由的状态。"
  - title: "保存转账和余额记录"
    hint: "记录钱包、来源和目标网络、资产、金额、时间和交易编号。核对待处理交易时同时查看两个网络。链上记录匹配本身无法证明地址由谁控制，或你损失了多少。"
  - title: "拒绝退款和申领消息"
    hint: "直接打开 TAC 官方 X 账号或公告频道。TAC 表示不会私信用户，且未发布退款或申领链接。拒绝签名、透露助记词或支付费用的要求。"
sources:
  - name: "TAC 官方公告频道"
    says: "确认事件和暂停措施，说明正式发布更新的渠道。"
  - name: "GoPlus Security 原始分析（公开副本）"
    says: "报告未经授权的资产释放和名义损失估算，根因尚未确认。"
---

TAC 确认 **TON–TAC 跨链桥**发生严重安全事件，并暂停跨链桥和跨链路由。GoPlus Security 称，该桥只有一个投票者，部分资产释放获批时，TON 上没有对应的源事件。审批获准的原因尚未确认。事件涉及 TAC 指明的跨链桥和路由，现有公告无法证明 TON 网络本身遭入侵。

GoPlus Security 所称的 **约 497 万美元**为名义估算。本次查阅的公告中，TAC 尚未给出最终损失、追回金额或恢复时间。跨链路由实际发生未经授权的资产释放，因此定为 L4。

原始 X 公告见 [TAC](https://x.com/TacBuild/status/2134880986945208354) 和 [GoPlus Security](https://x.com/GoPlusSecurity/status/2134863053934166172)。
