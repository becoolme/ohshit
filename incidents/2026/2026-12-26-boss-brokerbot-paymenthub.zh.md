---
title: BOSS Brokerbot 因 PaymentHub 重入释放 11,125 枚股份代币
summary: ExVul 和慢雾报告，Boss Info AG 的 Brokerbot 经 PaymentHub v12 遭攻击，50 笔购买以不足额付款取得 11,125 枚 BOSS。ExVul 报告扣除 gas 前收益为 23.4167 ETH。报告未确认厂商修复、赔付，也未证明所有 Brokerbot 或投资者钱包失陷。
splash: 报告中的 Boss Info AG Brokerbot，以及使用指定 PaymentHub v12 合约的集成；其他部署须另行核查。
wipe: 运营方应核查 PaymentHub 依赖，在可控范围暂停暴露路径，待厂商修复获核实后再恢复。
inTheWildNote: ExVul 和慢雾分别分析了 12 月 26 日合约攻击。
timeline:
- date: 2026年12月26日 06:27 UTC
  title: ExVul 报告 BOSS Brokerbot 遭攻击
  body: 研究者报告 50 笔购买取得 11,125 枚 BOSS，并转为扣除 gas 前 23.4167 ETH，列出攻击者、受影响合约、PaymentHub 及交易。
- date: 2026年12月26日 14:20 UTC
  title: 慢雾发布独立分析
  body: 慢雾确认 PaymentHub v12，解释不足额付款及以 BOSS 抵押取得 ZCHF 的路径，并报告实际取得 23.41 ETH。其嵌套调用计数表述与 ExVul 不同，但两者均报告 50 笔购买。
checklist:
- title: 识别并限制暴露的支付路径
  hint: 运营方应将已部署依赖与 PaymentHub v12 地址 0xa537D23a76EC454F0874AD4508794b17eD9BE610 及报告中的 Brokerbot 地址 0x3E73d3Fc22A8637b2c16790Aa2c0E2d552d44E69 对照。作为预防措施，在自己可控范围暂停受影响支付或交易路径，并与 Aktionariat 及发行方协调。没有经核实的厂商声明时，不应推定全部部署受影响，也不能认定换一个合约就已修复。
- title: 保留完整已公布交易指标
  hint: ExVul 和慢雾列出攻击者 0xB929C7215c0ec8EbAD5fBf73b1Da63bccfFf1896、受影响合约 0x3E73d3Fc22A8637b2c16790Aa2c0E2d552d44E69、PaymentHub 0xa537D23a76EC454F0874AD4508794b17eD9BE610 及交易 0x064f951c4c13d2d2d96753d9ad15eadabb4850d184b4ff257048651d48de1b3c。慢雾另给出函数选择器 0x5daf206a，以及代币／抵押仓位的缩略地址前缀 0x65E25Ba0 和 0xE0667E76；这些前缀不是完整地址。保留相关调用、事件、付款及股份记录。单个匹配不足以证明成因、资产归属或损失。
- title: 核实修复后再恢复交易
  hint: 通过独立核实的 Aktionariat 和 Boss Info 渠道，查询受影响合约范围、替换或补丁、验证及恢复状态。恢复前确认集成实际使用获认可部署。所引研究报告未给出已确认修复版本、完整恢复或赔付计划；这些运营处置属于预防性工程建议。
- title: 区分投资者钱包与公司资产声明
  hint: 核对自己的交易及发行方正式通知，不要为查验事件连接钱包到陌生恢复网站。报告涉及 Brokerbot 支付漏洞，未证明每位 BOSS 持有人的钱包或私钥失陷。不要透露恢复短语，也不要签署陌生账户发来的所谓赔付交易。保全证据，并向发行方查询个人影响。
sources:
- name: ExVul 原始警报的可读公开副本
  says: ExVul 于 12 月 26 日 06:27 UTC 发布的帖子副本，报告 11,125 枚 BOSS、50 笔购买、扣除 gas 前 23.4167 ETH、PaymentHub 重入及完整交易／合约指标，表述为 49 次重入。
- name: 慢雾原始警报的可读公开副本
  says: 慢雾于 12 月 26 日 14:20 UTC 发布的帖子副本，确认 PaymentHub v12，计为 48 次重入 payFrom 调用加初始调用及最深层 payAndNotify，共 50 笔交易，说明抵押变现及 23.41 ETH，并给出完整指标和两个缩略地址前缀。
---

ExVul 和慢雾报告，**Boss Info AG 的 BOSS Brokerbot** 于 12 月 26 日经 Aktionariat 的 **PaymentHub v12** 遭到已确认攻击。两者指向同一交易，以及 **50 笔购买取得 11,125 枚 BOSS**。报告描述实际合约利用，支持评为 L4，但没有证明所有 Aktionariat Brokerbot、Boss Info 公司系统或投资者钱包失陷。

报告中的支付检查依赖外部代币操作前后的 Brokerbot ZCHF 余额。重入让多笔待完成购买重复使用较早余额，使不足额付款被当作足额付款并释放股份。ExVul 表述为 **49 次重入**；慢雾计为 **48 次重入 payFromERC20AndNotify 调用**，另加初始 payFrom 调用及最深层 payAndNotify。两者均报告 50 笔购买；本文不将不同调用表述当作相同测量口径。

ExVul 报告**扣除 gas 前 23.4167 ETH**；慢雾报告 **23.41 ETH**，并给出发帖时美元估值。这些是报告中的实际变现收益，不能与 BOSS 数量或股份报价另行相加。慢雾说明攻击者将取得的 BOSS 抵押以铸造 ZCHF，再进行兑换，而非直接卖掉全部股份。其 **55,625 ZCHF** 铸造量包含**分给攻击者的 33,375 及分给储备的 22,250**，不能将全部铸造量视为攻击者收益。单笔交易本身不能独立证明攻击成因或资产归属，相关结论归于研究者分析。

由于原生页面无法访问，[ExVul 原帖](https://x.com/exvulsec/status/2136710495243501969)和[慢雾原帖](https://x.com/SlowMist_Team/status/2136829400729735275)通过上述公开副本阅读。转载这些警报的文章不作为额外独立来源。所引报告未确立厂商认可的修复、全部受影响部署、发行方最终损失、追回资金或赔付。运营方应保留证据，并在恢复暴露路径前向提供方核实修复。
