---
title: Gala 跨链桥调查发现以太坊及 Solana 上的 GALA 异常增发
summary: Gala 确认攻击者通过跨链桥转移代币，并在 Solana 铸造 GALA。Gala 继续暂停以太坊 GALA 转账，并提醒用户暂勿使用 Solana 上的 GALA。Anceta 追踪到两条链的增发及跨链桥资产转出。客户损失及入侵途径仍未确认。
splash: 在 Gala 以太坊或 Solana 跨链桥中存有资产的用户，以及使用受影响通道转移 GALA 的客户。
wipe: 暂停使用受影响的跨链通道，通过官方渠道核实网络及代币合约，并保留转账证据。
inTheWildNote: Gala 确认跨链桥遭未经授权使用，并确认有人在 Solana 铸造 GALA。
timeline:
- date: 2026年12月18日 18:59 UTC
  title: 两条链均出现异常增发和资产转出
  body: Anceta 追踪到以太坊新铸造 35 亿枚 GALA、Solana 新铸造约 1,844 亿枚，以及跨链桥原有资产被转出。
- date: 2026年12月18日 19:06–20:14 UTC
  title: 以太坊跨链桥暂停，Solana 跨链桥程序关闭
  body: Anceta 记录到以太坊跨链桥于 19:06 UTC 暂停，以太坊 GALA 代币于 19:20 UTC 暂停转账，Solana 跨链桥程序于 20:14 UTC 关闭。
- date: 2026年12月18日 21:38 UTC
  title: Kraken 公布以太坊 GALA 充提故障
  body: Kraken 称以太坊 GALA 充值和提现可能延迟或暂不可用，并表示其他充提方式正常运行。
- date: 2026年12月20日 21:55 UTC
  title: Gala 确认跨链桥遭攻击及 Solana 上的铸造活动
  body: Gala 称 GalaChain、其跨链桥及以太坊 GALA 转账仍暂停，并提醒用户勿在 Solana 买卖或转移 GALA。
- date: 2026年12月21日 21:19 UTC
  title: Kraken 等待以太坊 GALA 转账恢复
  body: Kraken 称其交易及其他充提方式仍不受影响，以太坊 GALA 充提尚未重新开放。
- date: 2026年12月21日 21:46 UTC
  title: Gala 继续重建服务和调查
  body: Gala 称服务仍离线，并重申以太坊暂停及 Solana 使用警示。
checklist:
- title: 转账前逐条核实通道
  hint: 暂停通过受影响的跨链桥充提，等待 Gala 确认可用通道及代币合约。按 Gala 的提醒，暂勿在 Solana 买卖或转移 GALA。发送以太坊 GALA 前，另行查看所用交易所的状态。
- title: 保存待处理转账的证据
  hint: 记录网络、代币合约、交易哈希、时间、金额及跨链桥或交易所编号。通过官方支持渠道提交工单，重试前先核对原转账状态。
- title: 防范假冒资产追回
  hint: 通过 Gala 和交易所官方渠道查看恢复进展。保管好助记词和私钥，拒绝陌生人提出的交易签名或付费追回要求。
- title: 恢复服务前核对跨链桥活动
  hint: 集成方应保存跨链桥及签名日志，逐链核对增发量、托管余额和获准转账，并在重新开放转账前独立复核跨链桥权限及通道状态。
sources:
- name: Anceta 以太坊和 Solana 原始调查
  says: 记录两条链的增发、跨链桥资产转出和处置措施，并说明归因、根因和损失核算的未决事项。
- name: Kraken GALA 充提故障公告
  says: 说明 Kraken 以太坊 GALA 通道的充提影响。
- name: Gala Games 12 月 20 日安全公告
  says: 确认跨链桥事件、Solana 铸造、暂停措施及与执法部门的协作。
- name: Gala Games 12 月 21 日后续公告
  says: 报告持续停服及重建工作，并重申对 Solana 的警示。
---

Anceta 追踪到两座跨链桥的相关资金在以太坊汇合，据此将 12 月 18 日的两组活动关联。调查同时记录了跨链桥原有资产转出及代币增发。铸造数量反映代币供应变化。Anceta 另估算，在其观察期间，两条链的资产兑换所得合计约 450 万美元。客户应获补偿金额及追回情况须另行核算。

调查未能确定取得权限的人员、取得权限的途径、所有收款钱包的控制者，以及通向其他链的跨链桥是否受影响。Gala 于 12 月 20 日确认跨链桥遭攻击及 Solana 上的铸造活动，并表示正在与执法部门合作，计划协助受影响用户。其 12 月 21 日的后续公告未公布恢复日期或客户损失总额。也可查阅两份官方原帖的公开副本，即 [12 月 20 日公告](https://fxtwitter.com/GoGalaGames/status/2134769661380042826)及 [12 月 21 日公告](https://fxtwitter.com/GoGalaGames/status/2135129781398311037)。Kraken 状态仅适用于其充提通道。转移资金前请向 Gala 和接收方核实。
