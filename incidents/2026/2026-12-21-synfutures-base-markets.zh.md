---
title: "Blockaid 报告 Base 上的 SynFutures V3 市场遭漏洞利用"
summary: "Blockaid 在 Base 上发现针对 SynFutures V3 的攻击，最初报告两笔交易流出约 61 万 USDC。OnchainBeat 后续估算三笔交易造成约 655,152 USDC 的市场损失。运营方的最终评估尚未公布。"
splash: "使用 Base 上 SynFutures V3 的 BTC 和 ETH 永续合约市场的交易者、流动性提供者和集成方。"
wipe: "在 SynFutures 核实受影响市场的状态前，避免向这些市场追加资金或开立新头寸。"
inTheWildNote: "Blockaid 发现 Base 上的 SynFutures V3 正遭受漏洞利用。"
timeline:
  - date: 12月21日 17:07 UTC
    title: "Blockaid 发布预警"
    body: "Blockaid 观察到两笔交易流出约 61 万 USDC，称发布预警时攻击仍在进行。"
  - date: 12月21日 17:27 UTC
    title: "OnchainBeat 更新分析"
    body: "分析计入第三笔交易，估算合计市场损失约 655,152 USDC。"
checklist:
  - title: "暂停增加受影响市场的敞口"
    hint: "暂停向 Base 上受影响的 V3 市场存款、开立新头寸和自动下单。恢复前，通过 SynFutures 官方应用或公告渠道逐一核实市场状态。"
  - title: "记录头寸，转移资金前先核实指引"
    hint: "保存钱包地址、市场、抵押品、未平仓头寸和交易编号。通过官方支持渠道确认现有头寸或提款的处理方式。拒绝资金追回链接、付款要求和意外出现的签名提示。"
sources:
  - name: "Blockaid 原始预警（公开副本）"
    says: "确认事件涉及 Base 上的 SynFutures V3，描述观测到的价格操纵并给出初步流出估算。"
  - name: "OnchainBeat 交易分析"
    says: "区分三笔交易造成的市场损失估算与到达受监测地址的金额。"
---

Blockaid 报告 **Base 上的 SynFutures V3** 遭漏洞利用，市场价格受到操纵。OnchainBeat 的后续分析指出，事件涉及 BTC 和 ETH 永续合约市场。具体漏洞和其他攻击前提仍待确认。Blockaid 报告了实际发生的漏洞利用，因此定为 L4。

Blockaid 最初估算的 **约 61 万 USDC** 涉及两笔交易。OnchainBeat 后续估算的 **约 655,152 USDC** 涉及三笔交易造成的市场损失。两项估算覆盖不同的观察窗口。OnchainBeat 另统计约 632,892 USDC 到达两个地址，并观察到两个市场在 12 月 21 日 17:18 UTC 仍在处理交易。这些观察无法确认最终用户损失，也无法证明收款地址由谁控制。本次查看的来源尚无运营方确认的损失、经核实的恢复开放消息或追回金额。

[Blockaid 原始预警](https://x.com/blockaid_/status/2135059557495832702)亦可通过公开副本阅读。
