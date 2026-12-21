---
title: "DexFi 确认金库资金损失并更换疑似失陷的签名账户"
tags: [DexFi, DeFi, 流动性金库]
summary: "DexFi 确认金库资金损失，并追踪到 Base、Arbitrum 和 Robinhood Chain 上的转账。Blockaid 初步估算已提走价值约 120 万美元或更多的流动性头寸。DexFi 在五条链上更换两个疑似失陷的签名账户，并要求暂停新存款和金库授权。"
splash: "在 Base、Arbitrum 或 Robinhood Chain 受影响 DexFi 金库中持有头寸的用户，以及依赖 DexFi Bonds 的集成方。"
wipe: "暂停新存款及金库授权。保存交易和头寸记录，并遵循具体金库及网络的官方指引。"
inTheWildNote: "DexFi 确认金库合约遭利用并造成资金损失。"
timeline:
  - date: 12月20日 21:12 UTC
    title: "Blockaid 报告三条链上的金库受影响"
    body: "Blockaid 估算已提走约 120 万美元或更多的用户流动性头寸，发布警报时仍观察到相关活动。"
  - date: 12月20日 23:30 UTC
    title: "DexFi 确认损失并更新 Bond Fund 状态"
    body: "DexFi 称其 Bond Fund 在 Aave 的头寸仍完整，计划与有关部门合作追回资金并发布复盘。"
  - date: 12月21日 01:46 UTC
    title: "DexFi 更换签名账户并要求暂停新授权"
    body: "团队称已在五个网络更换签名账户，并尽可能预防性暂停依赖 DexFi Bonds 的其他协议。"
checklist:
  - title: "暂停新存款和金库授权"
    hint: "暂停向 DexFi 金库存款或授权的自动化任务。若应用集成 DexFi Bonds，恢复前先通过官方渠道确认具体产品和网络状态。"
  - title: "保留记录，按网络核对头寸"
    hint: "保存钱包与金库地址、头寸余额、时间戳及交易 ID。报告差异前核对金库记录和链上历史。Blockaid 的后续通报列出 Base 地址 0xfa959BbbF772fD5cbe56d840e68ab64820ea1d9F、0x9Bd3fd4Ec268854a4Bbc15845c804e7dCACd7A01、0x4C14FE74CF97dce6d5E3b0A3508588C60D1A98BC，受影响的 Base 合约 0x991872559f227337e300382077f0045ae9e50da2、受影响的 Arbitrum 合约 0x34cc57c7f1ce05e4be4b3e3f24b6c128f007089a 及 Base 交易 0x471688e5fd9eba8fce53f3d012dc05d6213e5a7af0403ff6bb0a0fdc83d84487。单项匹配无法确认个人影响、地址归属或损失。"
  - title: "独立核实追回资金的消息"
    hint: "自行打开 DexFi 官方账户或网站。拒绝支付追回费用、提供助记词或签名验证索赔的请求。运营方尚未发布追回时间表或申领指引。"
sources:
  - name: "Blockaid 原始警报及后续通报（公开副本）"
    says: "报告三条链上的金库活动，并给出已提走的流动性头寸初步估算。后续通报列出供调查的标识。"
  - name: "DexFi 原始确认（公开副本）"
    says: "确认合约遭利用并造成损失，说明未受影响的具体 Aave 头寸，并承诺发布复盘。"
  - name: "DexFi 原始社区更新（公开副本）"
    says: "区分追踪到转账的三条链和更换签名账户的五条链，并给出存款、授权及防诈骗指引。"
---

DexFi 确认，12 月 20 日金库合约遭利用并造成资金损失。Blockaid 报告 **Base、Arbitrum 和 Robinhood Chain** 上的金库所用代码被未经授权地更改，并观察到用户在 Uniswap V3 和 Aerodrome 的流动性提供者头寸被提走。首次警报估算已提走的头寸价值 **约 120 万美元或更多**。协议尚未公布核算后的损失总额、受害者人数或追回金额。多链金库已确认遭利用并出现损失，因此评为 L4。

DexFi 称追踪到这三条链上的转账流向同一地址，并将两个签名账户按失陷处理。团队已在 **Ethereum、Avalanche、Base、Arbitrum 和 Robinhood Chain** 更换这两个账户。五条链上的处置无法证明 Ethereum 或 Avalanche 的金库也有损失。团队仍在调查签名账户如何被访问，并审查合约变更。

团队称已尽可能暂停依赖 DexFi Bonds 的其他协议。DexFi 关于 Aave 的说明针对 Bond Fund 在 Aave 的头寸。要确认暂停的服务是否恢复，请查看与自己金库及网络对应的公告。

X 原帖包括 Blockaid 的[警报](https://x.com/blockaid_/status/2134758938729906301)及[标识通报](https://x.com/blockaid_/status/2134758995306938637)，以及 DexFi 的[首次确认](https://x.com/DexFinance/status/2134793586218832048)及[初步更新](https://x.com/DexFinance/status/2134827697931170016)。来源列表附有本次阅读的公开副本。
