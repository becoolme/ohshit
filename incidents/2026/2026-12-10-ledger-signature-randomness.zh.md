---
title: Ledger 修复八类应用的签名随机数偏差；已暴露 Taproot 账户仍需迁移
tags:
- Ledger
- 硬件钱包
- 私钥
- Taproot
summary: Ledger 确认签名随机数偏差在签名足够多时可能暴露私钥。Bitcoin 应用 2.6.0 修正 Taproot 路径，但此前暴露的账户仍需迁移；另有七款设备应用须更新 OS 和应用。恢复短语生成未受影响；所报告转出尚不能确认为漏洞盗损。
splash: 使用低于 2.6.0 的 Bitcoin 应用转出过资金的 Taproot 账户，以及另七款应用中同一密钥反复签名者；恢复短语未受影响。
wipe: 仅通过 Ledger Wallet 更新 OS／应用，再迁移暴露账户；原版 Nano S 的 Taproot 用户须转至 bc1q，并在设备屏幕核对地址。
inTheWildNote: 研究者报告资金被转出；相关链上归集不能确立漏洞盗损。
cves: []
fixed:
- product: Ledger Bitcoin 应用（Nano S Plus、Nano X、Nano Gen5、Flex、Stax）
  status: 修正后的应用；更新后仍须迁移此前暴露的账户
- product: Ledger Stax OS
  status: 更新后重新安装最新受影响设备应用
- product: Ledger Flex OS
  status: 更新后重新安装最新受影响设备应用
- product: Ledger Nano Gen5 OS
  status: 更新后重新安装最新受影响设备应用
- product: Ledger Nano X OS
  status: 更新后重新安装最新受影响设备应用
- product: Ledger Nano S Plus OS
  status: 更新后重新安装最新受影响设备应用
- product: Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi、Solar 设备应用
  status: 厂商称修复已可用；通知未给出各应用的具体版本号
timeline:
- date: 2026年11月12日
  title: Bitcoin 应用 2.6.0 早于公开安全披露
  body: 厂商变更日志明确采用日—月—年格式，将 2.6.0 列为当天发布。Ledger 后续将其确定为修正后的 Bitcoin 应用，但变更日志未点明 Taproot 漏洞。
- date: 2026年12月10日
  title: 研究者报告潜在 Taproot 密钥暴露
  body: Robert Clarke 称协助的用户 Taproot 地址被转空，而同一恢复短语下其他地址未动，已私下向 Ledger 提交技术资料；本次警告没有附公开技术报告。
- date: 2026年12月11日
  title: Ledger 确认 Bitcoin 应用范围及迁移顺序
  body: 使用低于 2.6.0 的 Bitcoin 应用转出过资金的 Taproot 账户应整体视为可能暴露。支持型号需先更新设备／应用再迁移，同一 Taproot 账户内换地址不足以解决；原版 Nano S 另有 bc1q 迁移指引。
- date: 2026年12月11日
  title: SDK 调查将同一问题扩展至七款应用
  body: Ledger 列出 Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi 和 Solar，给出五种 OS 更新版本并要求重装应用。一次性秘密值偏差来自 SDK 范围转换，并非安全芯片硬件 RNG 或恢复短语生成；完整技术报告待发布。
- date: 2026年12月11日
  title: Galaxy 修订相关归集统计，但未证明漏洞盗损
  body: 后续统计为 25 次归集、5.67 BTC，替代此前 22 次和 1.1 BTC；增加最初漏掉的 12 月 5 日事件、持有人报告的 11 月 24 日事件及警告后的一次转出。这是未经独立核实的关联，并非已确认 Ledger 受害者或盗损总额。
checklist:
- title: 确定应用、账户类型与历史签名
  hint: Bitcoin 用户应检查是否为 Taproot（bc1p）账户，以及是否曾通过低于 2.6.0 的 Ledger Bitcoin 应用转出 BTC。Ledger 称只收款的 Taproot、Native SegWit（bc1q）、nested SegWit 和 legacy 不受本次 Bitcoin 问题影响。阈值是 Bitcoin 应用版本，不是通用 Ledger OS 版本。Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi 或 Solar 用户应核对同一地址／密钥的反复签名。厂商未给出通用安全签名次数，不要用 Galaxy 约 55 个输入的研究筛选条件排除账户风险。
- title: 迁移 Bitcoin 前先更新支持型号和应用
  hint: Nano S Plus、Nano X、Nano Gen5、Flex 和 Stax 用户打开 Ledger Wallet > My Ledger；如安装 Bitcoin 应用 2.6.0 需要，先更新 Ledger OS，再安装该应用更新。另七款应用需使用表中对应型号 OS 版本，在设备屏幕确认更新真实，再从 My Ledger 重装受影响应用并核实已更新。仅安装 OS 不代表各应用均已更新。厂商称修复可用，但未列出这七款应用的数字版本。
- title: 更新后迁移此前暴露的账户
  hint: Ledger 建议将受影响 Taproot 资金迁移至更新后设备生成的新恢复短语，最低限度也应转到不同账户或 Native SegWit bc1q 地址；同一 Taproot 账户中的下一个地址不够。应在硬件屏幕核对收款地址，迁移确认前保留原账户／备份访问能力，不要在资金仍留存时清除唯一访问途径。另七款应用中同一地址反复签名的用户，应在更新后迁移至新账户。应用更新可防止以后继续产生有问题的签名，但不能让已被恢复的私钥重新保密。
- title: 原版 Nano S 按独立路径处置
  hint: 原版 Nano S 的 Bitcoin Taproot 用户，Ledger 要求尽快转至 Native SegWit bc1q，采用足以较快确认的费用，在设备上核对地址，并停止使用旧账户的 Taproot。不要套用五种较新型号的 Bitcoin 应用 2.6.0 步骤。Nano S 的另七款应用在 Ledger OS 2.1.0 上提供更新；如需先更新 OS，再更新应用，并迁移反复使用的签名账户。此 OS 基线不能替代独立的 Bitcoin 迁移。
- title: 保全交易证据，通过官方支持处理损失
  hint: 保留应用／OS 版本、型号、账户类型、公开地址、签名／交易历史和时间戳，供官方支持或事件响应使用。所引报告未确立最终受害者清单，未出现在研究样本中不能排除风险。单次归集匹配不能确定攻击者、设备失陷、本漏洞成因或已确认损失。Galaxy 的 52,000 地址／1,211 BTC 筛选总体涵盖所有签名器，并非仅 Ledger，也不是受害者人数。所引通知未确立已完成的赔偿或退款计划。
- title: 只用 Ledger Wallet 安装并保护恢复访问
  hint: 独立打开原有 Ledger Wallet 应用及 Ledger 官方渠道。公司称不会打电话、私信、发送更新链接或索取 24 个词。不要在网页输入恢复短语，也不要交给声称协助迁移或退款的人。修复后避免复用 Bitcoin 地址。本漏洞不影响已有恢复短语的生成；建议使用新短语作为迁移目标，不代表所有种子均已泄露。
sources:
- name: Ledger 原始 Bitcoin Taproot 安全通知
  says: 12 月 11 日应用版本范围、只收款／非 Taproot 排除项、有顺序的更新与账户迁移、五种支持型号及原版 Nano S 独立路径；恢复短语未受影响。
- name: Ledger 原始调查完成及七应用通知
  says: 12 月 11 日 SDK 随机数范围转换结论、五种 OS 版本、七款应用、先 OS 后应用重装／迁移，以及原版 Nano S 的 OS 2.1.0 基线。硬件 RNG 与恢复短语随机数未受影响；详细报告待发布。
- name: Robert Clarke 12 月 10 日原始披露
  says: 报告协助地址被转空的用户，并私下提交证明。早期 OS 2.6.0 表述在处置上应以后续 Ledger 的 Bitcoin 应用 2.6.0 定义为准；无公开利用报告或已确认损失总数。
- name: Galaxy 原始范围测量帖
  says: 最初 22 次归集／1.1 BTC 及近似签名次数筛选；52,000 地址／1,211 BTC 包含所有签名器，并非仅 Ledger。这些是研究关联，不是独立确认的漏洞盗损。
- name: Galaxy 原始修订归集统计
  says: 12 月 11 日修订为 25 次归集／5.67 BTC，增加漏掉的 12 月 5 日事件、持有人报告的 11 月 24 日事件及警告后的转出。未花费是发帖时观察，不是当前余额或成因证明。
- name: Ledger Bitcoin 应用 2.6.0 原始变更日志
  says: 明确日—月—年格式，2.6.0 日期为 2026 年 11 月 12 日；所列变更未点明 Taproot 安全漏洞。修正安全版本由后续厂商通知确定。
---

Ledger 确认，SDK 将硬件随机数转换为某些签名方案所需的一次性秘密值时存在软件问题。同一密钥的签名被收集到足够数量后，小幅偏差就可能使私钥被恢复。安全芯片中的硬件随机数发生器及恢复短语生成所用随机数并非成因。同一调查覆盖 **Bitcoin Taproot 及 Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi、Solar 七款设备应用**；详细技术报告仍待发布。

Bitcoin 范围是：**通过低于 2.6.0 的 Ledger Bitcoin 应用转出过 BTC 的 Taproot bc1p 账户**，应视为可能暴露。Ledger 排除只收款的 Taproot、Native SegWit、nested SegWit 和 legacy。Clarke 最初将界限称为“Ledger OS 2.6.0”，但后续厂商指引明确为 **Bitcoin 应用 2.6.0**，不同型号的 OS 版本各异。应用变更日志将 2.6.0 列为 **11 月 12 日**，早于 12 月 10 日公开警告，且未点明本次漏洞。

Nano S Plus、Nano X、Nano Gen5、Flex 和 Stax 用户，如有需要先更新 Ledger OS，**安装 Bitcoin 应用 2.6.0 后再迁移受影响资金**。厂商建议使用更新后设备生成的新短语，最低限度也应换到不同账户或 bc1q 地址；同一 Taproot 账户内换一个地址不够。原版 Nano S 则有立即迁移至 bc1q 的独立路径。升级无法吊销已从旧签名恢复的私钥；应在设备核对收款地址，并在迁移确认前保留恢复访问能力。

更广泛的 SDK 处置要求 **Stax OS 1.11.2、Flex 1.7.2、Nano Gen5 1.2.2、Nano X 2.8.2 或 Nano S Plus 1.7.2**，随后重新安装受影响设备应用。原版 Nano S 的七款应用更新在 OS 2.1.0 上提供。通知未列七款应用各自的数字版本。使用这些应用反复签名者应在更新后迁移至新账户。这些是不同型号／应用的前提，不能共用一个版本检查器。

Clarke 称协助过 Taproot 余额被转空的用户。Galaxy 最新**未经独立核实的关联统计**为 **25 次归集、5.67 BTC**，替代最初 **22 次和 1.1 BTC**，新集合包含持有人报告的 11 月 24 日事件及 12 月事件。其更大的 **52,000 地址／1,211 BTC** 估计排除交易所和跨链桥等服务，但涵盖任何签名器，并非仅 Ledger 暴露或受害者总量。单次归集或筛选结果均不能证明本次 SDK 漏洞导致盗损。本文以 L3 记录已确认的主流钱包密钥暴露漏洞，实际利用归属仍有争议；所引通知未确立最终损失或赔付结果。
