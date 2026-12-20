---
title: Report URI 发现 UserWay 组件被用于投放支付盗刷脚本
summary: Report URI 发现 UserWay 无障碍脚本被篡改，并观测到 12 月 17 日三段盗刷活动。后续加载脚本列出 16 个目标。研究人员验证了干净副本，UserWay 通报所有网站上的组件暂时离线。Reflectiz 最迟在 UTC 16:36 仍看到加载引用。
splash: 涉及曾提供被篡改 UserWay 组件的网站，以及在观测活动时段内付款的购物者。
wipe: 在核验受影响组件已恢复干净前保持停用。提供无障碍替代方案，并调查先前的浏览器活动。
inTheWildNote: 研究人员取得正在使用的盗刷脚本，受影响购物者人数尚未确定。
timeline:
- date: 2026-12-17 03:46 UTC
  title: 研究人员观测到脚本变化
  body: 研究人员在 03:46 UTC 观测到被篡改组件。文件元数据表明约在 03:37 UTC 发生变更。
- date: 2026-12-17 09:28 UTC
  title: 首两段需要调查的时窗
  body: Report URI 根据观测估算时窗为 09:28–10:33 和 11:15–11:33 UTC。
- date: 2026-12-17 14:15 UTC
  title: 研究人员观测到加载脚本第三次活动
  body: 第三次活动在 14:04 UTC 后开始。14:17:20 UTC，加载脚本列出 14 个目标。
- date: 2026-12-17 14:34 UTC
  title: 干净副本恢复，缓存仍可能残留
  body: 干净文件于 14:34:21 UTC 恢复。
- date: 2026-12-17 14:43 UTC
  title: 后续加载脚本列出 16 个目标
  body: Report URI 于 14:43:20 UTC 观测到该版本。14:54 UTC 时部分 CDN URL 仍提供组件旧副本。
- date: 2026-12-17 15:32 UTC
  title: 研究人员发现恶意存储桶已消失，组件无法访问
  body: Source Defense 于 UTC 15:32 发现，加载脚本使用的存储桶已不存在，主组件返回 HTTP 403。
- date: 2026-12-17 17:37 UTC
  title: UserWay 通报组件服务中断
  body: UserWay 表示所有网站上的组件暂时离线，正在恢复服务。
- date: 2026 年 12 月 20 日
  title: Reflectiz 修订观测时窗
  body: 对 12 月 17 日的监测显示，攻击载荷间歇出现至 UTC 约 14:45，至少一个网站在 UTC 16:36 仍含加载引用。
checklist:
- title: 控制组件风险并保留无障碍访问
  hint: 确认结账页面何处加载 UserWay。停用受影响组件，测试无障碍替代方案。将浏览器监控和内容安全策略用作补充控制，并检查结账及支付页面的异常 WebRTC 连接。Source Defense 提醒，connect-src 指令可能无法覆盖 WebRTC 流量。恢复组件前核验干净资源与缓存响应。
- title: 保全浏览器证据并排查公开指标
  hint: 复查首两段时窗以及 14:04 UTC 之后的浏览器遥测。排查缓存或残留的加载引用，至少覆盖 Reflectiz 单独观测到的 UTC 16:36。保全受影响的 CDN 响应。如支付资料可能暴露，请联系收单机构。排查以下公开的恶意网络指标：userway-static[.]s3[.]amazonaws[.]com、bigbullmarketing[.]com、topadi[.]com、libgyjka[.]top、hgnklghtu[.]top、204.194.50[.]215、204.194.51[.]216 和 104.234.172[.]128。将 UserWay 资源与已知干净文件比对。Source Defense 报告的其他活动指标包括路径 /_cf/ice、/_cf/rel，以及主机 qzmxui[.]com、puhomu[.]com、penns-static.s3.amazonaws[.]com、dovuwu[.]com、jqzwex[.]com、rojuso[.]com、jakeve[.]com、gufitu[.]com、zjxqav[.]com、northbridgeads[.]com、shoeshowmega.bigbullmarketing[.]com、liveghotbfg[.]top、134.122.208[.]174、134.122.208[.]181 和 104.234.172[.]198。其完整表格还列出 URL 路径、9 个文件哈希及脚本标记。其他哈希、URL 及脚本标记见 Report URI 的完整表格。ujs[.]cx 和 turn.cloudflare[.]com 是公共服务。单项命中不能证明支付资料被盗。
- title: 通过发卡机构核实可疑扣款
  hint: 如商户通知你的结账过程可能暴露，请遵循经核实的指引并检查卡片账单。遇到陌生扣款时，用卡片背面的号码联系发卡机构。
sources:
- name: Report URI 研究及恢复更新
  says: 记录被篡改的组件、调查时窗、恢复情况和事件指标。
- name: UserWay 服务状态通报
  says: 确认组件服务中断，并报告正在恢复。
- name: Source Defense 独立活动调查
  says: 报告存储桶和组件下线，并区分浏览器连接与已确认的支付数据被盗。
- name: Reflectiz 研究及 12 月 20 日更正
  says: 延长载荷观测窗口，并记录后续仍见加载引用。使用率及监测数量无法衡量数据被盗范围。
---

Report URI 发现，UserWay 无障碍组件的脚本在 12 月 17 日遭到篡改。研究人员在初步调查中取得针对十家商户的盗刷脚本，并将 09:28–10:33 和 11:15–11:33 UTC 作为保守的调查时窗。研究人员确认其中四家商户的页面加载了被篡改组件，并连接到恶意主机。其余六家有专门针对其结账页面设计的盗刷脚本。扩展后的时间线记录加载脚本在 14:04 UTC 后重新激活，14:15 UTC 被观测到。14:17:20 UTC 的版本列出 14 个目标，14:43:20 UTC 的另一个版本列出 16 个。目标清单反映的是攻击对象。实际传出结账资料的商户数和受影响顾客数仍未确定。加载过被篡改组件的网站在最初两段结账时窗之外也可能暴露。

原始干净脚本于 14:34:21 UTC 恢复。研究人员在 14:54 UTC 仍看到部分 CDN URL 提供旧副本，并估计浏览器最迟到约 15:55 UTC 仍可能使用缓存副本。Reflectiz 在 12 月 20 日的更正中报告，其观测到的载荷间歇提供至 UTC 约 14:45，且至少一个受监测网站在 UTC 16:36 仍含加载该载荷的引用。这次较晚的观测仅能确认引用仍存在，无法确认当时仍提供载荷或已有支付数据被盗。Reflectiz 报告，其监测样本中有 654 个网站使用 UserWay，这一数字只衡量样本内使用情况。最初入侵方式和完整影响范围仍不明确。

Source Defense 的独立分析显示，截至 UTC 15:32，被篡改组件使用的第三方存储桶已不存在，组件本身返回 HTTP 403。截至 UTC 15:34，研究人员从公开扫描记录中统计出 59 个网站连接过与恶意加载脚本相关的主机。这些连接不能证明任何网站传出了结账数据，统计对象也与加载脚本中的目标列表不同。

17:37 UTC，UserWay 与 Level Access 通报所有网站上的组件暂时离线。通报列出组件和 API 两项服务，未说明原因或预计恢复时间。组件离线期间，应保留无障碍替代方案。恢复使用前，应确认组件可用，并核验实际提供的脚本，包括缓存响应。

Report URI 将该活动与独立的 [Lowe’s 结账事件](/zh/incidents/lowes-checkout-skimmer/)中观测到的相关基础设施联系起来。本次披露涉及另一个被篡改的组件以及其他目标网站。
