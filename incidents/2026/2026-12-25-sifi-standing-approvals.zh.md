---
title: Sifi 兑换漏洞盗取旧有无限授权钱包中的代币
summary: 攻击者利用 Sifi Diamond 提走留有旧无限授权的钱包代币。Blockaid 最初观察到三笔交易约 23.5 万美元；Revoke.cash 更大范围估计四链约 32 万美元，并提醒合约尚未修复。应逐链撤销 Sifi 授权；仅断开网站连接不够。
splash: 仍向 Sifi Diamond 保留代币授权的钱包，包括已停止使用 Sifi 或通过其他应用授予权限的用户。
wipe: 在所有授权过的网络撤销 Sifi Diamond 代币额度，核对被授权合约并确认每笔撤销已上链。
inTheWildNote: Blockaid 确认攻击者通过 Sifi Diamond 持续提走已授权钱包的代币。
timeline:
- date: 2026年12月25日 14:35 UTC
  title: Blockaid 警告持续进行的授权盗币
  body: 初始快照：Polygon、Optimism、Ethereum 三笔交易约 23.5 万美元。旧无限授权使合约能够从钱包提走代币。
- date: 2026年12月25日
  title: Revoke.cash 扩大受影响网络提醒
  body: 事件页估计 Polygon、Optimism、Ethereum、Arbitrum 共约 32 万美元，另提醒 BNB Chain、Base、Avalanche 也有漏洞部署。未给发布时间；该日期快照不是最终审计总额。
checklist:
- title: 逐链查找旧 Sifi 授权
  hint: 通过已知的 https://revoke.cash/exploits/sifi 页面检查公开钱包地址。核对 Ethereum、Polygon、Optimism、Arbitrum、BNB Chain、Base、Avalanche 以及其他曾授权网络上，给予 Sifi Diamond 0x65c49e9996a877d062085b71e1460ffbe3c4c5aa 的代币额度。确认被授权合约与网络，包括通过聚合器授予的权限。旧无限额度继续存在并不需要最近访问 Sifi 或新增签名。
- title: 撤销代币额度并确认结果
  hint: 使用可信授权管理器或代币合约的授权控制，将每个相关网络、每种受影响代币对 Sifi 合约的额度归零。签名前核对交易，保留支付手续费所需原生代币，等待确认后再次检查额度。一条链撤销不会撤销其他链；断开网站、隐藏代币或删除书签不会取消链上授权。不要向所谓救援合约重新授予无限额度。
- title: 排查已公布指标并保全证据
  hint: ExVul 列出 Sifi Diamond 0x65c49e9996a877d062085b71e1460ffbe3c4c5aa、WarpLink facet 0x7b7b90698be96283c31ed1484c549cbbcdeff6e0、攻击合约 0x000000000000e4735758ae082fcdcf4f84317e7c，以及观察到的受害钱包 0xcdd37ada79f589c15bd4f8fd2083dc88e34a2af2、0xa1e6f3313535205ea1f983b973d27c7bd4327229、0x497a67a20a09f00a25fd1e7073a71ee328b5db61。公开交易线索：Polygon 0x973462b989a998432f7d6e79c3f90d5641a051bde099e3db0359641d2f8d587b；Ethereum 0x7c7757d5c82090b6df83bcca2142e8a7fb778b5dd79c57839bddf7a2771aedce。同时关联 WarpLink.processWarpStatelessMulti、warpLinkEngage 和 moveTokensTo。保留授权历史、代币转账凭证、网络及 UTC 时间。地址匹配或使用同一合约不足以证明个人钱包被盗；所列钱包也不是完整受害者清单。
- title: 分别核实损失、修复及追回声明
  hint: 约 23.5 万美元和约 32 万美元是不同时间／范围的公开快照，不能相加。ExVul 的约 85,785 USDC 仅指一笔 Ethereum 交易，不是全案总额。通过原始警报跟踪合约替换或赔付；所查来源未确认修复完成、追回总额或补偿计划。撤销可阻止该额度下进一步支出，但不能返还已被盗资产。拒绝预付追回费用或索取助记词的请求。
sources:
- name: Blockaid 原始持续攻击警报公开副本
  says: 原帖 https://x.com/blockaid_/status/2136470859678179475 时间为 12 月 25 日 14:35:21 UTC，确认公共兑换入口滥用旧无限授权，Polygon、Optimism、Ethereum 三笔约 23.5 万美元；公开副本全文已读取。
- name: Revoke.cash 原始 Sifi 事件及撤销指引
  says: 日期为 12 月 25 日，更大范围估计四链约 32 万美元，提醒 BNB Chain／Base／Avalanche 另有漏洞部署、合约未修复，并提供逐链撤销建议。直接 HTTPS 返回 403；公开网页阅读器可读。所链接交易页无法打开，仅保留原始公开链接作为线索。
- name: ExVul 原始技术观察公开副本
  says: 原帖 https://x.com/exvulsec/status/2136511082453996005 报告未校验的兑换内存输入改变付款方、一笔约 85,785 USDC Ethereum 交易、后续仿效攻击、仍在线 facet 及所列合约／钱包指标；这是特定观察，不是最终总额。
---

Blockaid 于 12 月 25 日报告 **Sifi 授权盗币正在进行**。攻击通过此前给予 Sifi Diamond 的权限，盗取用户钱包中持有的代币，并不证明每位 Sifi 用户的钱包软件或恢复短语遭攻破。相关额度可在兑换结束、用户停止访问后继续存在。已确认实际利用支持评为 L4。

ExVul 原始分析称，`WarpLink.processWarpStatelessMulti` 未校验调用方可控输入，导致路由器内存中的付款方被改变，攻击者得以利用既有授权非法提取代币。其分别列出 Diamond 与 facet；撤销时应核对实际被授权的 spender，不能默认 facet 地址就是授权对象。ExVul 所检查的 Ethereum 交易不需要受害者当时操作或闪电贷。

Blockaid 初始警报统计**三笔约 23.5 万美元**，Revoke.cash 事件页估计**四链约 32 万美元**，并警告其他网络部署仍有风险。两者范围不同，不是最终审计总额或独立受害人数，不能相加。ExVul 另述约 85,785 USDC 只是一笔 Ethereum 交易。Revoke.cash 称合约尚未修复；所查报告未确认安全替代合约或赔付完成。应先阻止授权导致的进一步支出，保全证据并跟踪经核实的更新。
