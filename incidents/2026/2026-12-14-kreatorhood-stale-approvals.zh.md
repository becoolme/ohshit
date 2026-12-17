---
title: Kreatorhood 旧版市场授权使以太坊 NFT 和 WETH 面临风险
summary: Revoke.cash 追踪到 12 月这轮攻击从 125 个钱包转走 827 枚 NFT，按各系列地板价估算约值 8 万美元。研究人员还发现此前有一笔规模较小的 WETH 盗窃。
splash: 在以太坊上仍对已停运的 Kreatorhood 市场合约保有 NFT 或 WETH 授权的钱包面临风险。
wipe: 撤销以太坊上对 Kreatorhood 旧合约仍有效的所有 NFT 和 WETH 授权，并确认授权已经失效。
inTheWildNote: Revoke.cash 追踪到利用市场历史授权窃取 NFT 和 WETH 的活动。
timeline:
- date: 2026 年 12 月 5 日
  title: 追踪发现较早的 WETH 盗窃
  body: Revoke.cash 后续追踪发现，七个钱包被盗走约 0.12 WETH。
- date: 2026 年 12 月 14 日 21:40 UTC
  title: 新一轮 NFT 盗窃开始
  body: Revoke.cash 追踪到约两小时内从 125 个钱包转走 827 枚 NFT。
- date: 2026 年 12 月 14 日
  title: 研究人员提醒旧用户撤销授权
  body: 研究人员 Quit 指出受影响的授权合约，并敦促持有人撤销仍有效的授权。
checklist:
- title: 撤销旧版 NFT 和 WETH 授权
  hint: 通过 Revoke.cash 事件检查工具或以太坊 Etherscan 的代币授权检查工具检查用过的每个钱包。在 ERC-721、ERC-1155 和 ERC-20 视图中显示全部授权，对照获授权地址 0x086c81a5bd098c8c54c91e5921473281e972f305。撤销匹配的授权，包括全系列 NFT 授权和 WETH 额度，即使已经不持有相关资产。交易确认后重新加载并核实每项授权已撤销。断开钱包连接后，链上授权仍然有效。
- title: 核查转账并保留记录
  hint: 检查 12 月 5 日和 14 日前后的 NFT 及 WETH 活动。若需寻求支持，请保存交易哈希、代币 ID 和钱包地址。获授权地址匹配意味着需要检查相关授权，单凭匹配无法确定损失。
sources:
- name: Revoke.cash 原始调查
  says: 记录两轮事件、受影响授权、估计风险范围及地板价估值。
- name: Quit 原始公开提醒
  says: 指出受影响的以太坊授权地址并敦促撤销。
---

Kreatorhood 于 2023 年 10 月至 2024 年 4 月在以太坊运营。Revoke.cash 发现，市场停运后，旧合约仍可使用用户此前授予的权限，而且不会正确核实资产所有者是否授权相关订单。历史授权使旧用户上架过的 NFT，以及曾授权用于出价的 WETH 面临风险。研究人员称该合约无法暂停或修复，检查时有 600 多个钱包仍保有有效授权。

Revoke.cash 追踪到 12 月 5 日有七个钱包被盗走约 **0.12 WETH**。规模较大的新一轮盗窃始于 12 月 14 日，研究人员当日公开示警。他们估计约两小时内有 **125 个钱包的 827 枚 NFT** 被转走，按各系列地板价估算约值 **8 万美元**。该数字描述这批 NFT 的估值，无法确定实际变现所得。仍有效的授权多次遭滥用，支持评为 **L4**。

[NiftyConnect 事件](/zh/incidents/niftyconnect-stale-approvals/) 涉及其他授权合约地址。请分别检查两家市场的授权，勿将两起事件的转账统计相加作为去重后的受害者人数。
