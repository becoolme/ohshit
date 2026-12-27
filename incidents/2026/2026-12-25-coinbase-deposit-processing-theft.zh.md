---
title: Coinbase 确认充值处理漏洞导致公司资金被盗，称客户资金未受影响
tags:
  - Coinbase
  - 交易所
  - 充值处理
summary: Coinbase 称存款处理漏洞导致公司现金被盗，已修补且不影响客户资金。Salus 报告已协调冻结流入六个 Bybit 入金地址的约 604,095 USDC。这是研究方报告的冻结，并非资金已返还；Coinbase 尚未确认损失总额。
splash: Coinbase 公司资金的充值处理；公司称客户资金和运营未受影响。
wipe: 跟进官方追回进展，通过官方应用检查账户活动，警惕借事件要求转移资金的消息。
inTheWildNote: Coinbase Support 和安全负责人确认公司资金漏洞遭利用。
cves: []
fixed:
  - product: Coinbase 充值处理
    status: 公司称已修复；技术细节及确切补丁时间未公开
timeline:
  - date: 2026年12月25日 12:10 UTC
    title: Coinbase Support 确认公司资金被盗
    body: 声明称漏洞已修补，正在追索资金，Coinbase 系统或账户未遭访问，客户资金亦未受影响。
  - date: 2026年12月25日 13:06 UTC
    title: 安全负责人说明是充值处理漏洞
    body: Jeff Lunglhofer 称当天早些时候发现问题，重申修补及客户资金未受影响，但未给出损失或已追回金额。
  - date: 2026年12月26日 05:54 UTC
    title: Salus 报告已协调 Bybit 冻结资金
    body: Darcy Niu 报告约 604,095 USDC 经 17 笔交易流入六个 Bybit 入金地址，并称 Salus 已协调冻结。更早准备活动仍为调查假设；尚未确立已返还金额或 Coinbase 确认的损失总额。
checklist:
  - title: 区分公司确认与转账估算
    hint: 以所链接公司声明核实范围，确切损失、被盗资产清单、攻击者身份及已追回总额均未确认。不能将报道中的链上提款直接当作公司损失、客户资产被盗或系统入侵的证明。
  - title: 通过既有渠道核实消息
    hint: 通过平时使用的官方应用或书签直接进入 Coinbase，检查账户活动，异常通过既有支持渠道报告。两份声明均未要求客户转移资产，也未提供追回钱包。不要因陌生事件消息交出密码、恢复短语或验证码。
  - title: 跟进修复和追回证据
    hint: 查看 Coinbase Support 及安全负责人后续技术发现、核算后的公司损失和追回金额。修补是公司声明，未经独立验证；开展追回不代表资金已返还。不要与 AU10TIX 身份记录泄露混为一谈。 Salus 报告的是 Bybit 冻结，不是追回或赔付完成。应通过交易所分别确认解除冻结及返还情况；读者不应向入金地址转账以协助追回。
  - title: 关联核查全部六个已公布交易所入金线索
    hint: Salus 列出 Ethereum：0xe4117bafbe6493cb383be73aff821e0c7ba304aa（401,992.28 USDC）；Base：0x9607c9b1c59f92be974e2f2ffad8205bd3ead285（150,985 USDC）、0xfc342fc90728eaadfdc38865a7d35787d24d70e5（3,031.69 USDC）；Arbitrum：0x30a3445ec138eecba5e823d27ef54984f67206ef（42,956.70 USDC）；Ethereum 及 Optimism：0xcc55ab3ee09365c9030138e15278b2575359a777（两链合计 2,619.69 USDC）、0xae72debe8568daa202fccae31824ffe7d28edf7e（两链合计 2,509.52 USDC）。保存链名、交易 ID、金额及 UTC 时间。这些是研究方标注的 Bybit 入金地址，不全是攻击者自有钱包；命中本身不足以证明失陷或因果归属。原帖 https://x.com/DarcyAri/status/2136702285522895154 另附三张含缩写节点标签的资金图，应用于上下文核对，不可凭缩写补全地址。
sources:
  - name: Coinbase Support 原始声明的可读公开副本
    says: 副本将公司资金被盗、已修补、系统／账户未遭访问及客户／运营未受影响的说明归于 Coinbase Support。
  - name: Coinbase 安全负责人原始声明的可读公开副本
    says: 副本将充值处理原因及当天早些时候发现的说明归于 Jeff Lunglhofer。两份声明来自同一公司，不是独立交叉印证。
  - name: Salus 调查人员原始冻结报告可读公开副本
    says: 原帖 https://x.com/DarcyAri/status/2136702285522895154 于 12 月 26 日 05:54:57 UTC 发布。已读取全文并查看三张资金图的公开拼图副本：六个完整入金地址、约 604,095 USDC／17 笔交易、协调冻结说法及更早准备假设。这是调查方报告，并非 Bybit 或 Coinbase 另行确认。
---

原帖分别为 [Coinbase Support](https://x.com/CoinbaseSupport/status/2136434487609184487) 和 [Jeff Lunglhofer](https://x.com/JLunglhofer/status/2136448524996812950)；原始 X 页面不可访问时，已读取其公开副本。Coinbase 描述平台业务流程遭利用，同时否认系统或账户遭访问。这些是归于公司的声明，不是更广平台入侵的证据。公司未给出技术前提或确认损失金额。此事件与 [AU10TIX 身份记录泄露](/zh/incidents/coinbase-au10tix-identity-records/)不同。

Salus 调查人员 Darcy Niu 后续报告，其调查关联的地址经 **17 笔交易向六个 Bybit 入金地址转入约 604,095 USDC**，并称 Salus 已协调 Bybit 冻结相关资金。六项明细合计 604,094.88 USDC，原帖采用约数。关于两个月前便开始准备的推测仍未证实，不能写成公司确认的攻击起点，也不证明每笔早期转账均利用同一漏洞。三张资金图另有缩写标签，并将部分事前入金关联标为推断；交易所入金、归集、热钱包及桥节点不能全视为攻击者控制。

本次新增的是**研究方报告的冻结**，不证明资产已返还、受害者已获赔付或 Coinbase 已核定总损失。所查来源未确立交易所另行确认冻结或完成返还。此前修补及客户未受影响说法仍归于 Coinbase。
