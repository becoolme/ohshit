---
title: NFTStrategy 的 Seaport 策略金库遭利用；Chimpers 称已追回 343 枚 NFT
tags:
- NFTStrategy
- TokenWorks
- Seaport
- NFT
- DeFi
summary: TokenWorks 确认定制 Seaport 策略遭利用。Chimpers 称 362 枚 NFT 被取走、19 枚售出、343 枚追回至金库；CHMPSTR 仍冻结。Quit 的早期数字不同，尚无持有人赔付完成公告。
splash: 具有 OpenSea 授权的定制 NFTStrategy 金库；已报告问题位于策略合约，不能推广为所有 NFT 持有人钱包受影响。
wipe: 通过已核实渠道跟踪各策略公告；CHMPSTR 持有人无需操作。拒绝追回服务，保存持仓记录。
inTheWildNote: TokenWorks 和 Chimpers 确认遭利用；Quit 说明调用序列。
oneLiner: 具有市场授权的金库可被诱导为自身库存低价挂单，攻击者随后买走剩余资产。
cves: []
fixed: []
timeline:
- date: 2026年12月5日 06:27 UTC
  title: Chimpers 称 CHMPSTR 库存被取走
  body: 项目方报告 362 枚 Chimpers 被取走，06:29 UTC 发现利用，06:41 至 06:52 UTC 间售出 19 枚，06:58 UTC 阻止进一步转移。
- date: 2026年12月5日 08:12 UTC
  title: Quit 发布利用说明及初步遏制数字
  body: 研究人员报告 366 枚 Chimpers、37 枚 Quirkies 和 15 枚 Sweeps，称 22 枚 Chimpers 售出后冻结 344 枚，并保护 340 枚 FWOGS。早期数量与 Chimpers 后续报告不同；冻结不等于追回。
- date: 2026年12月5日 10:13 UTC
  title: Chimpers 报告 343 枚 NFT 返回项目金库
  body: 团队称临时添加追回函数约八分钟，随后恢复 NFT 合约并移除该函数。已售出的 19 枚由买家保留；CHMPSTR 仍冻结，持有人方案未定。
- date: 2026年12月5日 12:12 UTC
  title: TokenWorks 报告停用 Seaport 集成
  body: TokenWorks 承认定制实现存在漏洞，称已停用 GVC 和 Quirkies 集成以阻止进一步转移。这属于遏制，不能证明全部部署已修复或资产全部追回。
checklist:
- title: 确认持仓对应的策略
  hint: 通过已有记录及独立核实的项目渠道确认金库和市场授权。Quit 将此利用路径限定于已有 OpenSea 授权的策略；TokenWorks 指明定制 Seaport 集成。不要推断每个 NFTStrategy 金库、Seaport 用户或个人钱包均遭入侵。
- title: 拒绝新的追回交互，保存持仓记录
  hint: Chimpers 称持有人无需操作，CHMPSTR 不能买卖，而 NFT 系列仍正常交易。保存交易及持仓记录；不要连接钱包或签署意外的追回、退款请求。资产返回项目金库不等于向个人赔付。
- title: 调查时使用完整的已公布标识
  hint: Chimpers 给出攻击者钱包 0xe969ef90ed7b81382a7126abed9367d38c60b0b0 和追回交易 0xeedb1f0b419811eff02087635060994290aa3b956c3fb6c316ec6c3a681de1c8。对照以太坊上的相关活动及时间；命中本身不能证明个人持仓受影响。链上转移本身也不能确定原因、归属或总损失。
- title: 恢复交互前要求明确各部署的处置
  hint: 通过 TokenWorks 和 Chimpers 跟踪受影响合约清单、已关闭或修复的调用路径及持有人方案。TokenWorks 称已停用 GVC 和 Quirkies 的 Seaport 集成；Chimpers 称 CHMPSTR 冻结，未来方案评估可能需数周。所引来源没有给出通用修复版本、Quirkies／Sweeps 全部追回或赔付完成结论。
sources:
- name: Quit 的初始 NFTStrategy 分析
  says: 研究人员报告任意调用利用、OpenSea 授权前提、早期 NFT 数量及 ERC721C List 13 遏制；早期 Chimpers 数字与项目方后续报告不同。 原始披露的完整公开副本列在下一项。
- name: Quit 的初始 NFTStrategy 分析——完整公开副本
  says: 已完整阅读的同一原始披露公开副本，不是独立来源。
- name: Quit 的详细调用序列说明
  says: 说明部分成交的 Seaport 订单，以及攻击者提供 NFT 满足策略余额检查后，在下一区块购买剩余库存的过程。 原始披露的完整公开副本列在下一项。
- name: Quit 的详细调用序列说明——完整公开副本
  says: 已完整阅读的同一原始披露公开副本，不是独立来源。
- name: TokenWorks 事件响应
  says: 确认定制 Seaport 策略存在漏洞，并停用 GVC 和 Quirkies 集成；没有表示 GVC 库存被盗或赔付完成。 原始披露的完整公开副本列在下一项。
- name: TokenWorks 事件响应——完整公开副本
  says: 已完整阅读的同一原始披露公开副本，不是独立来源。
- name: Chimpers 完整 CHMPSTR 事件报告
  says: 项目方报告 362 枚 Chimpers 被取走、19 枚售出、343 枚追回至金库，给出 UTC 响应时刻、临时追回函数、CHMPSTR 冻结及持有人无需操作的说明。 原始披露的完整公开副本列在下一项。
- name: Chimpers 完整 CHMPSTR 事件报告——完整公开副本
  says: 已完整阅读的同一原始披露公开副本，不是独立来源。
---

TokenWorks 确认，为支持 Seaport 而定制的 NFTStrategy 实现遭利用。已确认的策略库存被盗支持评为 L4。影响前提很重要：Quit 分析的是已有 OpenSea 授权的金库，不能推广为每名持有人的钱包或 Seaport 本身遭入侵。

Quit 说明，`buyTargetNFT()` 接受调用者指定的外部调用。构造的 Seaport 订单让金库同时成为要约方，因此 Seaport 不要求它另外提供签名。攻击者提供 NFT 满足策略的余额增加检查，同时让库存订单处于部分成交状态，再于下一区块以每枚 1 wei 买走剩余部分。研究人员解释了机制，两个项目也承认遭利用，因此证据并非只有可疑转账。

数量应分别归属各来源。Quit 最初报告 **366 枚 Chimpers、37 枚 Quirkies 和 15 枚 Sweeps**，称售出 22 枚后冻结 344 枚 Chimpers；Quit 另称此措施保护了仍在 FWOGSTR 中的 340 枚 FWOGS。Chimpers 后续报告则给出 **362 枚被取走、19 枚售出、343 枚追回**。两组数字不同，所引一手声明没有解释差异；本文不据此确定美元损失。

Chimpers 称追回的 343 枚保存在项目金库，供未来奖励使用，售出的 19 枚由买家保留，CHMPSTR 仍不能买卖。追回使用了临时 NFT 合约函数，约八分钟后移除；团队称其他持有人的资产没有被移动，也没有面临风险。追回至项目金库应与向持有人退款区分。未来 CHMPSTR 方案尚未决定，可能需数周评估。

TokenWorks 指明为 Chimpers、Quirkies 和 GVC 完成的定制工作，称已停用 GVC 和 Quirkies 的 Seaport 集成。响应中提到 GVC 不能证明其库存被盗。这些披露没有给出通用补丁版本或赔付完成公告，Chimpers 的追回也不能证明 Quirkies 或 Sweeps 已返还。原始 X 披露无法通过网页阅读工具直接读取，因此来源同时列出已阅读的完整公开副本。
