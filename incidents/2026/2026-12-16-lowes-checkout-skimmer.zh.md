---
title: 研究人员在 Lowe’s 在线结账页观察到银行卡窃取脚本
tags: [Lowe's, 银行卡, 浏览器脚本, Magecart]
summary: Report URI 在 Lowe’s 自有 CDN 发现脚本被篡改，并在测试结账中观察到窃取脚本发送资料。UTC 12 月 16 日初部分 CDN 节点仍提供被篡改版本。研究人员未确定受影响客户数或文件遭篡改的途径。
splash: UTC 12 月 15 日或 16 日初在 Lowe’s 美国线上结账输入银行卡资料的用户可能受影响。
wipe: 若在受影响时段输入过银行卡资料，联系发卡机构询问换卡，并留意陌生交易。
inTheWildNote: Report URI 观察到线上窃取脚本发送测试结账资料。
timeline:
- date: 2026年12月15日 17:55 UTC
  title: 研究人员在 Lowe’s 观察到被篡改的脚本
  body: Report URI 记录到购物车页面从 Lowe’s 自有 CDN 上的篡改文件加载恶意代码。
- date: 2026年12月15日 18:46 UTC
  title: Report URI 通知 Lowe’s 和 Akamai
  body: 19:14 UTC 的测试结账证实线上窃取脚本发送了测试资料。
- date: 2026年12月15日 19:29 UTC
  title: CDN 原始文件恢复
  body: 研究人员发现文件与 12 月 7 日的干净副本逐字节相同。部分 CDN 边缘节点仍提供被篡改版本。
- date: 2026年12月16日 01:48 UTC
  title: 抽查的 CDN 请求开始只返回干净文件
  body: 01:25 UTC，部分抽查节点仍返回恶意文件。Report URI 称截至 10:29 UTC，攻击者基础设施已停止提供针对 Lowe’s 的脚本。
- date: 2026年12月16日
  title: Report URI 公布发现
  body: 报告使用测试资料证实了线上脚本行为，未确认受影响购物者数量或财务损失。
checklist:
- title: 联系银行卡发卡机构
  hint: 若在 UTC 12 月 15 日或 16 日初在 lowes.com 输入过银行卡资料，请拨打卡面电话或打开银行官方应用，询问是否更换卡片，开启提醒并查看交易。发现陌生交易及时报告。
- title: 独立核实订单或配送消息
  hint: 窃取脚本同时针对联系方式、地址和付款字段。通过既有零售商或银行账户核实意外收到的配送、退款或欺诈通知。不要向主动联系的陌生人提供验证码或银行卡资料。
- title: 排查结账页面完整性和缓存文件
  hint: 保全浏览器及 CDN 证据。搜索 topadi[.]com、bigbullmarketing[.]com（含 lowes 子域名）、liveghotbfg[.]top 和 libgyjka[.]top。核对 www.lowescdn[.]com 所提供的 React 文件、可信副本及恶意文件 SHA-256 71f3f0c3e7648675194fefa1f02818e4568cbdca6d7542138a7c8174b1a0bbbf。其他加载器、文件和浏览器指标见 Report URI 的完整指标表。单个匹配无法证明付款资料被盗。报告将 turn.cloudflare[.]com 识别为合法共享服务。经核验的站点运维方应清除受影响 CDN 边缘节点的缓存，并让结账页使用经核验的新文件 URL，以便浏览器重新获取。
sources:
- name: Report URI 原始调查
  says: 记录第一方 CDN 内容遭篡改、线上结账测试、通知 Lowe’s 和 Akamai、文件恢复与缓存观察以及防御指标。
---

Report URI 称，Lowe’s 自有 CDN 上一个 JavaScript 文件于 12 月 15 日被篡改，加载了银行卡窃取脚本。研究人员的结账测试显示脚本可以发送测试卡资料。脚本针对卡号、有效期和安全码，以及姓名、地址、电话号码和电子邮件。研究人员尚未确定第一方文件如何被篡改，也不清楚攻击者可访问的其他系统范围。线上零售结账页存在经验证的恶意脚本，支持评为 L4。

报告中的文件修改时间戳为 12 月 15 日 09:53:27 UTC，Report URI 在 19:29:34 UTC 再次观察到干净副本。这是近似观察时段。部分 CDN 边缘节点进入 12 月 16 日后仍返回被篡改文件，浏览器缓存的副本可能保留更久。12 月 16 日截至 10:29 UTC，研究人员不再收到攻击者基础设施提供的 Lowe’s 专用脚本。这些观察未确定受害人数或财务损失。
