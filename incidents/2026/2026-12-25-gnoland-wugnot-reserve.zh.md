---
title: Gno.land 的 wugnot 储备被提走 100 万 GNOT；主网已升级但转账仍暂停
summary: Gno.land 确认攻击者凭无存款支持的 wugnot，从储备非法提走 100 万 GNOT。主网协调停机后已运行安全版本 v1.10.0，但最新官方更新仍暂停 GNOT 转账及 GPAS。NewTendermint 承诺承担损失；尚未确认补足储备或赔付完成。
splash: Gno.land 主网（gnoland-1）的 wugnot 储备用户、GNOT 转账及包部署集成方，以及主网节点运营者。
wipe: 主网节点须在协调停机后运行 v1.10.0；转账及 GPAS 集成继续暂停，等待明确重新启用通知。
inTheWildNote: NewTendermint 确认 wugnot 储备被未授权提走 100 万 GNOT。
fixed:
- product: Gno.land 主网节点
  status: 协调实施的 VM 安全升级；官方更新仍暂停转账及 GPAS
timeline:
- date: 2026年12月24日 18:55:42 UTC
  title: 无存款支持的 wugnot 被用于提取储备
  body: 公司第一张交易表记录区块 2508390 从储备提走 1,000,000 GNOT。
- date: 2026年12月24日 20:14:33–20:18:38 UTC
  title: 资金经 MEXC 入金地址转移
  body: '后两张表记录 1,000,000 GNOT 进入入金地址，再有 999,999.9985 GNOT 转入标为 MEXC #1 的地址。交易所成交数据不识别账户持有人。'
- date: 2026年12月25日 02:48:31–02:48:59 UTC
  title: 紧急转账限制及地址冻结执行
  body: NewTendermint 将第 24 号提案执行时刻列为 02:48:31，攻击者地址冻结为 02:48:59。GPAS 同时被停用，但未给单独时刻。
- date: 2026年12月25日 05:32 UTC
  title: NewTendermint 发布事件声明
  body: 确认储备缺口、已复现漏洞及 MEXC 用户限制。修复、主网升级和补足储备仍属计划；替代资金来源及时间未定。
- date: 2026年12月25日 19:32 UTC
  title: Jae Kwon 承诺承担损失并称补丁已就绪
  body: 原帖将问题归于 GnoVM，估值约 2.5 万美元，称 NewTendermint 会承担损失。这是承诺，不证明已付款。
- date: 2026年12月25日 22:21 UTC
  title: v1.10.0 安全版本发布
  body: 要求区块 2546700 后协调重启；发布说明中的 09:16 UTC 停机时刻明确为约数。
- date: 2026年12月26日 09:15 UTC
  title: 主网为安全升级停机
  body: 后续官方更新报告区块 2546700 的实际计划停机，并称约四分钟后以 v1.10.0 恢复；旧二进制在停机后不能继续运行。
- date: 2026年12月26日 10:14 UTC
  title: 升级确认仍保留业务限制
  body: 项目确认主网已运行 v1.10.0，但 GNOT 转账及 GPAS 仍停用，将另行公告重新启用。
checklist:
- title: 从官方发布升级并核验主网节点
  hint: 使用 https://github.com/gnolang/gno/releases/tag/v1.10.0，确认 gnoland version 显示 v1.10.0。运行前按发布页校验和及 provenance 指引核验产物，适用时使用其已签名容器引用。主网停机高度为 2546700。gnoland 指引将 config.toml 的 halt_height 保持为 0，不新增 start 参数；gnoweb 在停机后升级。遵循协调升级流程，不要将其当作任意重启。
- title: 从创世同步时遵循历史版本顺序
  hint: 发布说明要求先用 v1.7.1，并将 GNOROOT 指向其匹配源码或镜像，运行至高度 1651500；再用 v1.8.1 至 2300800，然后 v1.9.0 至本次安全停机高度，之后才用 v1.10.0。不要用最终二进制重放全部历史，也不要混用不匹配的 GNOROOT。这些是 Gno.land 主网指引，不代表所有 Gno 部署都共享相同升级边界。
- title: 明确恢复前继续暂停转账及包工作流
  hint: 阅读 https://x.com/_gnoland/status/2136767687007363234 及后续官方更新。链重启不等于 GNOT 转账或 GPAS 包审批已重新启用。继续对充提及新包流程设置限制，保留待处理交易标识，重试前向网络核实当前限制。不要用陌生桥、救援脚本或申领页面绕过限制。
- title: 核对全部已公布地址及交易指标
  hint: '在 gnoland-1 检查合约 gno.land/r/gnoland/wugnot、储备地址 g15vj5q08amlvyd0nx6zjgcvwq2d0gt9fcchrvum、攻击者提币钱包 g1tjjm867t0psf2qyrvsxs4u7vyfuzwlyhavp0f9、MEXC 入金地址 g1aq0glyvlj7zla5z454m2l5sq9vupf0d5e9p3nq，以及标为 MEXC #1 的 g1qv7xyf0428mmng6x6cpjdw3t4yt702zs9rgp29。三笔资金流交易 ID 为 74906d4b21f1fbd8128e4f5c2b9328eccb99fad5a8dda76ee19f2db5e77b769c、cda70c71d6560401b92ae436cd68e7eba1a0c201b16fbbe1051c31cc8f14043d、83fd3649c28dd804016b989fedaf406ab93791bb665f08a63945d63d751c56b8。声明另链接 e436006c8a6c21e634133f39d83b877b0895fd6a57bf79dbb9c7f017d78b6933 作为治理遏制证据，并非攻击交易。保留余额、节点版本、日志及 UTC 时间。命中不足以证明个人账户遭攻击；交易所及储备地址并非全由攻击者控制。'
- title: 分别核实补足储备与追回情况
  hint: 通过 NewTendermint 官方声明及承担损失承诺核实实际储备补款、转账重启或个人支持。MEXC 限制账户不代表资产已返还；公司自有资金补足也不等于从攻击者追回。原声明中的报警仍是计划，未确认提交。所查来源没有确认补款完成、付款时间表或申领流程。不要透露恢复短语或预付追回费用。
sources:
- name: NewTendermint 原始事件文章完整公开副本
  says: 原帖 https://x.com/_gnoland/status/2136334314631807161 于 12 月 25 日 05:32:46 UTC 发布。已读取完整文章及三张嵌入交易表，确认 100 万 GNOT 储备被提走、地址／哈希、UTC 时间、MEXC 限制、证据保存及后续处置计划。
- name: Jae Kwon 原始承担损失及 GnoVM 声明公开副本
  says: 原帖 https://x.com/jaekwon/status/2136545543379894369 时间为 12 月 25 日 19:32:07 UTC，部分新闻却标为 12 月 26 日。承诺公司承担损失、估值约 2.5 万美元并称 GnoVM 补丁已就绪；不证明已部署或赔付。
- name: 官方主网升级确认公开副本
  says: 原帖 https://x.com/_gnoland/status/2136767687007363234 时间为 12 月 26 日 10:14:50 UTC。确认区块 2546700 于 09:15 停机、约四分钟后以 v1.10.0 重启、旧二进制被拒绝及转账／GPAS 继续停用。
- name: Gno 官方 v1.10.0 发布
  says: 12 月 25 日主网 VM 协调安全升级，通过 GitHub 发布 API 核实。提供版本、历史重放边界、配置及产物核验指引；其中停机钟表时刻是约数。
---

NewTendermint 于 12 月 25 日披露，攻击者在 12 月 24 日获得无存款支持的 wugnot 余额，并从合约储备兑换出 **1,000,000 GNOT**。官方文章给出三张交易表：18:55:42 UTC 提取，20:14:33 及 20:18:38 UTC 经 MEXC 相关地址转移。已确认的储备盗取及主网限制支持 L4，但不代表所有钱包或签名密钥遭攻破。

文章按**出售前 0.0288 USDT 的价格估值 28,800 USDT**；Jae Kwon 的 12 月 25 日原帖则称约 **2.5 万美元**，承诺 NewTendermint 承担损失，并将问题归于 GnoVM。两种估值应分别归因，不能合并。文章另述公开交易所数据中，约 119 万 GNOT 售得约 26,000 USDT，但明确成交源不能识别卖方，不能据此确定攻击者收益。

最初声明报告紧急限制、地址冻结及 MEXC 用户限制，并保留 31 项证据记录；补足储备、报警及升级当时仍是计划。12 月 26 日官方后续更新确认，主网协调停机并约四分钟重启后，**已运行 v1.10.0**，但明确**继续停用 GNOT 转账及 GPAS**。链运行不等于业务全部恢复，承担损失承诺也不证明已赔付或追回资产。发布说明中约 09:16 的停机估计，在事件时间线上应以后续官方报告的实际 09:15 为准。
