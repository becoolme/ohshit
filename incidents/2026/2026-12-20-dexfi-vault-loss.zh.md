---
title: "DexFi 确认金库资金损失并更换疑似失陷的签名账户"
tags: [DexFi, DeFi, 流动性金库]
summary: "DexFi 称两个管理签名账户遭未经授权使用，导致八个网络上的资产被提走。受影响基础设施原有约 162 万美元锁仓资产，其中大部分受到影响。最终损失仍在核算。请暂停新存款和金库授权。"
splash: "在受影响的 DexFi 金库或流动性池中持有头寸的用户，包括 Base、Arbitrum 和 Robinhood Chain 上的用户，以及依赖 DexFi Bonds 的集成方。"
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
  - date: 12月21日 19:28 UTC
    title: "DexFi 发布事后报告"
    body: "运营方报告八个网络上的资产被提走，公布最新资金追踪结果，并称计划在安全审查后恢复未受影响的 Bond Fund 头寸的访问。"
checklist:
  - title: "暂停新存款和金库授权"
    hint: "暂停向 DexFi 金库存款或授权的自动化任务。若应用集成 DexFi Bonds，恢复前先通过官方渠道确认具体产品和网络状态。"
  - title: "保留记录，按网络核对头寸"
    hint: "保存钱包与金库地址、头寸余额、时间戳及交易 ID。报告差异前核对金库记录和链上历史。Blockaid 的后续通报列出 Base 地址 0xfa959BbbF772fD5cbe56d840e68ab64820ea1d9F、0x9Bd3fd4Ec268854a4Bbc15845c804e7dCACd7A01、0x4C14FE74CF97dce6d5E3b0A3508588C60D1A98BC，受影响的 Base 合约 0x991872559f227337e300382077f0045ae9e50da2、受影响的 Arbitrum 合约 0x34cc57c7f1ce05e4be4b3e3f24b6c128f007089a 及 Base 交易 0x471688e5fd9eba8fce53f3d012dc05d6213e5a7af0403ff6bb0a0fdc83d84487。单项匹配无法确认个人影响、地址归属或损失。"
  - title: "独立核实追回资金的消息"
    hint: "自行打开 DexFi 官方账户或网站。拒绝支付追回费用、提供助记词或签名验证索赔的请求。运营方尚未发布追回时间表或申领指引。Bond Fund 持有人应等待官方通知后再尝试提款。"
sources:
  - name: "Blockaid 原始警报及后续通报（公开副本）"
    says: "报告三条链上的金库活动，并给出已提走的流动性头寸初步估算。后续通报列出供调查的标识。"
  - name: "DexFi 原始确认（公开副本）"
    says: "确认合约遭利用并造成损失，说明未受影响的具体 Aave 头寸，并承诺发布复盘。"
  - name: "DexFi 原始社区更新（公开副本）"
    says: "区分追踪到转账的三条链和更换签名账户的五条链，并给出存款、授权及防诈骗指引。"
  - name: "DexFi 原始事后报告（公开副本）"
    says: "说明八个网络的影响、仍在核算的损失、遏制与追回进展，以及 Base 上未受影响的 Aave 头寸。"
---

DexFi 确认，12 月 20 日金库合约遭利用并造成资金损失。Blockaid 报告 **Base、Arbitrum 和 Robinhood Chain** 上的金库所用代码被未经授权地更改，并观察到用户在 Uniswap V3 和 Aerodrome 的流动性提供者头寸被提走。首次警报估算已提走的头寸价值 **约 120 万美元或更多**。协议尚未公布核算后的损失总额、受害者人数或追回金额。多链金库已确认遭利用并出现损失，因此评为 L4。

DexFi 最初追踪到这三条链上的转账流向同一地址，并在 **Ethereum、Avalanche、Base、Arbitrum 和 Robinhood Chain** 更换两个疑似失陷的签名账户。12 月 21 日的事后报告确认两个管理签名账户遭未经授权使用，**八个网络**上的金库、流动性池和其他协议基础设施有资产被提走。报告未列全八个网络。仅凭更换签名账户无法确定 Ethereum 或 Avalanche 的金库是否遭受损失。账户如何被访问仍在调查。

DexFi 称，受影响基础设施在事件前锁定了**约 162 万美元**，其中大部分受到影响。这一数字衡量的是事发前存入及锁定的资产。DexFi 称已在**十个钱包中识别出合计约 856.97 ETH**，其他网络仍有额外资产。运营方仍在核算损失。

团队称已尽可能暂停依赖 DexFi Bonds 的其他协议。DexFi 提出，如果对方在链上消息发出后 72 小时内归还 90% 的被盗资产，可获得 10% 的赏金。事后报告未宣布追回资金，并称正准备向美国联邦调查局互联网犯罪投诉中心（IC3）及其他有关机构提交报告。

DexFi 称，Bond Fund 在 **Base 的独立 Aave 头寸**仍完整，发布报告时净值**约 91.6 万美元**。团队计划在安全审查后恢复访问并免除提款罚金，尚未公布恢复日期。恢复操作前，请查看与具体金库和网络对应的官方公告。

X 原帖包括 Blockaid 的[警报](https://x.com/blockaid_/status/2134758938729906301)及[标识通报](https://x.com/blockaid_/status/2134758995306938637)，以及 DexFi 的[首次确认](https://x.com/DexFinance/status/2134793586218832048)、[初步更新](https://x.com/DexFinance/status/2134827697931170016)及[事后报告](https://x.com/DexFinance/status/2135095059121074268)。来源列表附有本次阅读的公开副本。
