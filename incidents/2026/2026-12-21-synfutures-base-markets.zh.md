---
title: "SynFutures 确认 Base 两个市场遭操纵、暂停合约并承诺赔付"
summary: "SynFutures 称 Base 上两个市场遭操纵，损失低于 65 万美元。协议方已暂停合约并承诺全额承担损失，尚未公布恢复时间或赔付流程。"
splash: "使用 Base 上 SynFutures V3 的 BTC 和 ETH 永续合约市场的交易者、流动性提供者和集成方。"
wipe: "在 SynFutures 确认恢复前停止新增敞口。保留记录，通过官方渠道核实赔付指引。"
inTheWildNote: "SynFutures 确认 Base 两个市场遭操纵。"
timeline:
  - date: 12月21日 17:07 UTC
    title: "Blockaid 发布预警"
    body: "Blockaid 观察到两笔交易流出约 61 万 USDC，称发布预警时攻击仍在进行。"
  - date: 12月21日 17:27 UTC
    title: "OnchainBeat 更新分析"
    body: "分析计入第三笔交易，估算合计市场损失约 655,152 USDC。"
  - date: 2026年12月22日 01:59 UTC
    title: SynFutures 确认损失并暂停协议合约
    body: 协议方报损低于 65 万美元，承诺全额承担损失，正增加风险控制措施。恢复时间及赔付方案尚未公布。
checklist:
  - title: "暂停增加受影响市场的敞口"
    hint: "暂停向 Base 上受影响的 V3 市场存款、开立新头寸和自动下单。恢复前，通过 SynFutures 官方应用或公告渠道逐一核实市场状态。"
  - title: "记录头寸，转移资金前先核实指引"
    hint: "保存钱包地址、市场、抵押品、未平仓头寸和交易编号。通过官方支持渠道确认现有头寸或提款的处理方式。通过官方公告核实赔付资格、步骤及时间。拒绝资金追回链接、付款要求和意外出现的签名提示。"
sources:
  - name: "Blockaid 原始预警（公开副本）"
    says: "确认事件涉及 Base 上的 SynFutures V3，描述观测到的价格操纵并给出初步流出估算。"
  - name: "OnchainBeat 交易分析"
    says: "区分三笔交易造成的市场损失估算与到达受监测地址的金额。"
  - name: SynFutures 运营方原始事件公告（公开副本）
    says: 确认市场操纵、损失估算、合约暂停、赔付承诺和调查范围。
---

Blockaid 报告 **Base 上的 SynFutures V3** 遭市场操纵。OnchainBeat 的后续分析指出，事件涉及 BTC 和 ETH 永续合约市场。具体成因和其他攻击前提仍待确认。已确认的市场操纵支持 L4。

Blockaid 最初估算的 **约 61 万 USDC** 涉及两笔交易。OnchainBeat 后续估算的 **约 655,152 USDC** 涉及三笔交易造成的市场损失。两项估算覆盖不同的观察窗口。OnchainBeat 另统计约 632,892 USDC 到达两个地址，并观察到两个市场在 12 月 21 日 17:18 UTC 仍在处理交易。这些观察无法确认最终用户损失，也无法证明收款地址由谁控制。

[Blockaid 原始预警](https://x.com/blockaid_/status/2135059557495832702)亦可通过公开副本阅读。

SynFutures 于 **12 月 22 日 01:59 UTC** 确认 Base 上两个市场遭操纵。协议方称使用的闪电贷规模约 **6.78 亿美元**，报损 **低于 65 万美元**。前者是攻击所用的借款规模。运营方未说明其报损口径与 OnchainBeat 市场损失估算的差异。SynFutures 表示 F 代币及受影响市场之外的用户资金未受影响，并称尚未发现智能合约漏洞利用、预言机操纵、私钥失陷或未经授权调用合约功能的证据。协议方暂停合约、增加风险控制并承诺全额承担损失，尚未公布恢复日期、赔付流程或已完成的赔付。[运营方原帖](https://x.com/SynFuturesDefi/status/2135193372180742179)亦可通过公开副本阅读。
