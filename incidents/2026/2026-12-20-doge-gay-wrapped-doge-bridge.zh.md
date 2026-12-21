---
title: "doge.gay 跨链桥出现无储备支持的包装 DOGE 增发"
level: 4
date: 2026-12-20
tags: [Dogecoin, Ethereum, BNB Chain, bridge]
summary: >-
  链上研究人员报告，doge.gay 跨链桥在以太坊和 BNB Chain 上出现无储备支持的包装 DOGE 增发。The Block 追踪到约 290 万美元的代币出售所得，并另外识别出疑似来自储备的 4000 万枚原生 DOGE 转出。调查未提供运营方确认的总损失。
splash: "事件涉及 doge.gay 跨链桥、其在以太坊和 BNB Chain 上发行的包装代币，以及疑似从跨链桥储备转出的资金。"
wipe: "暂停使用涉事跨链桥和包装代币。保存待处理转账记录，并在采取行动前核实公告。"
inTheWild: 'yes'
inTheWildNote: "独立链上调查记录了无储备支持的增发和代币出售。"
timeline:
  - date: 2026 年 12 月 20 日 14:50 UTC
    title: 两条链出现大规模无储备支持的包装 DOGE 增发
    body: 链上分析发现，以太坊和 BNB Chain 在相隔数秒内分别增发了约 10^24 枚包装代币。
  - date: 2026 年 12 月 20 日
    title: 调查人员追踪代币出售与疑似储备转出
    body: The Block 追踪到约 1353 枚 ETH 和 1847 枚 BNB 的出售所得，并将 Dogecoin 链上总计 4000 万枚原生 DOGE 的两笔转账与疑似跨链桥赎回关联。
checklist:
  - title: 核实资产和跨链路由
    hint: 根据交易记录与可信的跨链桥文档，核对代币合约和网络。储备支持和路由状态明朗前，暂停涉及该跨链桥或其包装 DOGE 的新转账、兑换和存入操作。
  - title: 保留记录并核实客服渠道
    hint: 保存交易哈希、钱包地址、网络、金额和时间。未确认原转账状态前不要重试。忽略主动发来的申领或追回链接，切勿泄露助记词。
  - title: 隔离使用受影响包装代币的集成
    hint: 停用集成中的相关路由或代币。核查未完成的转账、流动性头寸和储备假设。确认储备支持并核实恢复公告后，再启用路由。
sources:
  - name: DeFi Due Diligence 原始链上调查
    url: https://defi-due-diligence.com/news/wrapped-doge-ethereum-bridge-exploit-unauthorized-mint/
    primary: true
  - name: The Block 原始跨链交易分析
    url: https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245
    primary: true
---

受影响的资产是第三方跨链桥发行的包装 DOGE。调查未指出 Dogecoin 网络本身遭入侵。增发数量远超卖出的代币数量，无法用于衡量损失。

DeFi Due Diligence 引用的约 208 万美元估算仅涵盖以太坊上的出售所得。The Block 估计，以太坊和 BNB Chain 上的出售总所得约为 290 万美元。该媒体估算的约 490 万美元还计入疑似从储备转出的原生 DOGE，按当时价格约值 200 万美元。转出款项与疑似赎回之间的关联来自调查人员的判断。原始调查未提供运营方对原因、储备或用户损失、追回款项或恢复时间的确认。
