---
title: Hegic 确认运营密钥失陷，研究方估计约 188 万美元被提取
tags:
- Hegic
- Arbitrum
- 私钥
summary: Hegic 确认 manager.hegic.eth 的运营私钥失陷。Decurity 的 Defimon Alerts 估计协议资金池约 188 万美元被提取。Hegic 称独立主金库安全并承诺赔付；尚未确认付款或恢复方案已完成。持有者应按自己的交易情况遵循 HEGIC 留存及联系指引。
splash: Arbitrum 上的 Hegic 协议资金池、受影响的 Stake’n’Cover 参与者和代币持有者；具权限的运营密钥失陷。
wipe: 按自身交易情况遵循 Hegic 的留存／联系指引，保存仓位记录并等待核实后的恢复方案；赔付仍是承诺。
inTheWildNote: Hegic 确认运营密钥失陷；Decurity 报告观察到协议池被强制付款。
cves: []
fixed: []
timeline:
- date: 2026年12月6日 16:18 UTC
  title: Decurity 报告特权资金提取
  body: Defimon Alerts 估计约 188 万美元，包含约 158 万 USDC.e 和 30 万 USDC。研究方描述长期管理员向攻击合约授予权限，随后 Arbitrum 上的协议资金池被强制付款。
- date: 2026年12月7日 09:26 UTC
  title: Hegic 确认运营密钥失陷
  body: 项目指出 manager.hegic.eth 失陷，称独立的 hegic.eth 主金库安全，承诺赔付并按 HEGIC 交易情况提供不同指引。
- date: ~ 本周，12月7日作出承诺
  title: 承诺发布复盘与恢复方案
  body: Hegic 称本周发布两者。这是未来承诺，不是恢复或赔付已完成的证据。
checklist:
- title: 按自己的交易情况遵循持有者指引
  hint: Hegic 要求自 2026 年 12 月 6 日起（含当日）未买入、卖出或转移 HEGIC 的人士，在恢复期间保持 HEGIC 不动。事件后买入、卖出或转移过的人士，应通过项目既有渠道在 Discord 联系 HegicOptions。保存交易与仓位记录，提供资料前独立核实渠道。
- title: 恢复运行前审计特权访问
  hint: 协议运营方应检查 DEFAULT_ADMIN_ROLE 授权及失陷的运营权限。Decurity 描述 OperationalTreasury 的 setBenchmark()、replenish()、withdraw() 和 CoverPool 的 grantRole()/payOut()。通过获授权的恢复流程撤销未授权角色并替换失陷凭据。这些是处置步骤，不代表 Hegic 已完成。
- title: 结合记录核对全部公开交易线索
  hint: Arbitrum 上：管理员 0xf15968a096fc8f47650001585d23bee819b5affb；攻击地址 0x41ffa7d9cd039c3e13e9d1286939d81c399a6275；OperationalTreasury 0xec096ea6eb9aa5ea689b0cf00882366e92377371；交易 0xe6e46bf88ed3f03d39a8848a2af4e976840ee35d778f7488eebb238cad48bd49。报告只提供 CoverPool 前缀 0xd47ef934…，不是完整地址。命中本身不能证明个人钱包失陷或确定自身损失。
- title: 区分损失估值、金库声明及赔付
  hint: 约 188 万美元是 Decurity 的估值，不是独立核对后的最终损失。Hegic 的安全声明指 hegic.eth，与受影响的 OperationalTreasury 合约不同。赔付承诺涵盖另一宗 11 月 17 日事件，但此处既未确认两者合计损失，也未确认已付款。等待官方资格及恢复细节，绝不向意外出现的追回资金联系人提供助记词。
sources:
- name: Decurity Defimon Alerts 原始分析
  says: 研究方报告 Arbitrum 权限提升、强制付款、约 188 万美元估值及交易线索；通过公开嵌入与完整公开副本阅读。
- name: Decurity 分析完整公开副本
  says: 保留完整原始研究及展开的交易链接。属同一证据来源，不是独立印证。
- name: Hegic 原始安全告警串
  says: 项目确认 manager.hegic.eth 私钥失陷，区分主金库，并提供赔付承诺、有条件的留存／联系指引及未来方案声明。
- name: Hegic 告警及回复完整公开副本
  says: 完整告警串保留三条项目回复；赔付及复盘／恢复方案仍是承诺，不是完成状态。
---

Hegic 确认用于日常运营的 **manager.hegic.eth 私钥失陷**。Decurity 的 Defimon Alerts 于 12 月 6 日披露 Arbitrum 资金提取，估计约 **188 万美元**，包含约 158 万 USDC.e 和 30 万 USDC。观察到的特权付款及项目确认支持 L4；该估值不是独立核对后的最终损失。

Decurity 描述一个自 2022 年起持有 `DEFAULT_ADMIN_ROLE` 的管理员地址，将该角色授予攻击者部署的合约。攻击者随后调用 OperationalTreasury 和 CoverPool 的特权函数，强制协议资金池付款。这是协议运营密钥事件；来源未证明每名持有者的钱包私钥被盗，也未确定最初密钥泄露方式或攻击者身份。

Hegic 称独立的 **hegic.eth 主金库安全**。这一项目声明不代表受影响的 OperationalTreasury 合约未遭触及。Hegic 承诺赔付 Stake’n’Cover 参与者及代币持有者，包括另一宗 11 月 17 日事件的受影响人士。该告警串未确认赔付已完成，也未确定两宗事件的合计损失。

持有者指引有条件：自 12 月 6 日起（含当日）未买入、卖出或转移 HEGIC 的人，应在恢复期间保持其不动；事件后交易过的人应在 Discord 联系 HegicOptions。项目承诺本周发布复盘及恢复方案，尚未提供经核实的修复完成状态、CVE、修复软件版本或付款流程。
