---
title: "BNB Chain 上的 MYTH 交易金库转出 777,349 枚稳定币"
summary: >-
  Blockaid 报告 BNB Chain 上的一座 MYTH 交易金库遭攻击。The Defiant 根据链上数据测得金库稳定币减少 777,349 枚，初步调查标记的地址净增约 75,679 枚。
splash: "调查所述范围为 BNB Chain 上识别出的 MYTH 金库和关联流动性池。"
wipe: "暂停使用受影响金库。与同名代币交互前，核实合约及所在网络。"
inTheWildNote: "Blockaid 报告事件正在发生，链上数据记录了金库资金转出。"
timeline:
  - date: 2026 年 12 月 20 日 18:21 UTC
    title: 稳定币从涉事金库转出
    body: 链上余额分析显示，金库减少了 777,349 枚稳定币。
  - date: 2026 年 12 月 20 日 18:29 UTC
    title: Blockaid 发布预警
    body: Blockaid 识别出 BNB Chain 上的涉事金库，并表示发布预警时事件仍在进行。
checklist:
  - title: 核实受影响的集成
    hint: Blockaid 标记的 BNB Chain 金库地址为 0x6bBC93B627C1B66f62f175bd907F9222F6fe6335。根据交易记录和可信项目文档核实集成使用的网络、金库和代币。金库状态明朗前，暂停涉及涉事金库的新交易。
  - title: 留存影响凭证并核实后续公告
    hint: 保存交易哈希、头寸记录、网络与金额。重试转账或回应资金追回邀约前，查看项目官方公告。切勿分享私钥或签署主动发来的申领请求。
  - title: 隔离受影响路由
    hint: 如集成了金库或其流动性池，请在安全可行时停用相关路由。复核依赖服务的定价与风险敞口，核对头寸后再恢复。
sources:
  - name: Blockaid 在 X 上的原始预警
  - name: Blockaid 预警的公开副本
  - name: Blockaid 公布金库地址的公开副本
  - name: The Defiant 的链上余额分析
---

Blockaid 将资金转出归因于金库使用的交易价格遭操纵。分析认定转出的稳定币为 Binance-Peg BSC-USD。The Defiant 测得金库减少 777,349 枚稳定币，其中约 570,189 枚进入流动性池。初步调查标记的地址在这笔交易中余额净增约 75,679 枚。上述数字衡量不同余额，无法据此确定持币人总损失或追回金额。

所引调查确认涉及一座使用 MYTH 代币符号的金库，未证实其他使用相同符号的项目受影响。运营方的最终评估、赔付方案和恢复状态仍待核实。
