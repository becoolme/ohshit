---
title: CartJacked 研究证实电商页面存在窃卡脚本和恶意软件诱饵
summary: Guardio 在失陷电商网站观察到实际运行的注入脚本、伪造支付表单和 ClickFix 诱饵。研究估算 10 月爬取样本约有 12,200 家商店遭劫持。隔离测试中，63 家 10 月样本商店的代码抓取了测试卡。研究未统计实际被盗客户卡。
splash: 遭入侵的电商页面，包括加载窃卡脚本的结账页和展示伪造验证提示的店铺页面。
wipe: 以访客身份检查店铺和结账页，遏制可疑脚本，并在重新开放前核验恢复后的支付流程。
inTheWildNote: Guardio 观察到实际运行的恶意代码，并用测试资料复现卡信息被抓取。
timeline:
- date: 2026年11月9日
  title: Guardio 发布 CartJacked 调查
  body: 报告分别给出爬取样本估算、实际访问观察及隔离结账测试。
- date: 2026年11月12日
  title: Ohey 统计到 26 个站点提供 RTCGnaw 脚本
  body: 11 月 12 日的统计记录了自 9 月 4 日起观测到的 26 个受影响站点，其中两个相关主机也出现在 CartJacked 的附录中。
- date: 2026年11月14日
  title: Ohey 记录 RTCGnaw 合约跳转变化
  body: Ohey 将 BNB Smart Chain 测试网合约指向 Sepolia 载荷合约的路由记录标注为 11 月 14 日。
- date: 2026年11月15日
  title: Ohey 更新 RTCGnaw 观测范围
  body: 累计仍观测到 26 个站点，其中 17 个在过去 30 天内匹配。研究人员每天读取 16 个相关合约。
- date: 2026年11月16日
  title: Ohey 更新 RTCGnaw 检测数量
  body: 研究人员累计匹配到 27 个站点，其中 18 个在过去 30 天内匹配到。
- date: 2026年12月22日
  title: Ohey 记录当前 Polygon 目标变更
  body: 12 月 26 日的跟踪页列出六个当前 RTCGnaw 合约，Polygon 行最后变更于 12 月 22 日。这与十一月 16 个合约的历史快照不同，不能据此认为旧目标安全。
- date: 2026年12月24日
  title: 五个 Electrolux 澳洲商店被发现内联 RTCGnaw 加载器
  body: Ohey 报告五个品牌商店及另外四个商店包含 clarityws.org 加载器，使用 WebSocket 及伪装成分析脚本的 HTTP 回退。
- date: 2026年12月25日
  title: Electrolux 商店清理后，其他站点仍有 RTCGnaw 加载器
  body: Ohey 报告五个商店于 06:29 UTC 进入维护，13:16 UTC 前全部恢复且已清理。扩展快照统计七个控制端关联的 23 个站点仍携带该家族代码，包括控制端不可用但标签仍在的情况；不等于 23 次已验证盗卡会话。
- date: 2026年12月26日
  title: Electrolux 表示已修复，调查仍未结束
  body: ABC 与 AAP 引述公司声明，五个站点受影响时段为 9 月 1 日至 12 月 25 日，结账与支付服务已恢复。公司称未发现核心系统或数据库失陷的证据；受影响客户数、实际盗卡和通知范围仍未确认。
checklist:
- title: 检查并遏制支付页面改动
  hint: 将生产主题、插件、内联脚本和第三方资源与已知干净版本比对。以访客身份在隔离浏览器中用测试资料核验支付。若发现窃卡脚本，保留页面、网络及部署证据，暂停受影响的结账并与支付服务商协调。
- title: 排查已公布的网络指标
  hint: Guardio 的 Selected indicators 附录分七组列出 90 项。网络指标包括 kjhg[.]lol · ath.pleh[.]org · gentle-dew-e922.avsecurity.workers[.]dev (newusdt.png, /download/Pro*.dll) · fastly.jsdelivr[.]net/gh/Katy7684/ · fastly.jsdelivr[.]net/gh/sdedyk172/ · cdn.jsdelivr[.]net/gh/zor-876/futures-import@04e2419/llm · dc84406c-gei55kj16cf-d1fa3d9fc.fablegrid[.]cc/install.ps1 · swingerwives[.]com · escapeai[.]live/loader_v2.sh · t-trustrest[.]com/govnologi/ · cosmical2049[.]com · copiose[.]org · interseq[.]at · latoem[.]biz · ncheck-brows[.]beer · hagosuro[.]lc · gfisoda[.]biz · forecast-chaos[.]com · stand-medal[.]com · notion-brown[.]com · railroad-boot[.]com · great-basic[.]com · highlight-pyramid[.]com · basic-junior[.]com · cold-pyramid[.]com (September) · rehearsal-b[.]com · correspondabb[.]com · chordapple[.]com (October; some already in September) · hostpdf[.]co · zendlock[.]shop · ledon[.]pics · iresume[.]shop · jetmaster[.]wiki · globalstat[.]shop · gload[.]pics · hightraff[.]shop · homed[.]pics (g.php, r.php) · ymsi[.]my · phobosp[.]info · armedsurf[.]wiki · xincha[.]vip · habcd[.]cc · hiends[.]top · bidirect[.]shop · vsign[.]biz · dccome[.]app · resultip[.]cc · geotagcloud[.]shop · ministat[.]shop · hyperstat[.]shop · statmaster[.]shop (/cdn/) · streetmeriks[.]top · worldpixelwide[.]top · searchpixelstuff[.]top · variuspixel[.]top · fabulo[.]xyz (/api/accept-car) · google-api.hhos[.]net · lomivos[.]com · onlinestatus[.]site · gstatls[.]cc · pixelhaimer[.]top · jinoapi[.]com · bugsolve[.]net · speed-rankeer-east[.]com · visscoregate[.]com · securities-cdn[.]com · socket-connect[.]com · medianinfer[.]com · iostatic[.]net · llvechatinc[.]com · api.securesflare[.]com · cloud.protectionflare[.]com · api.cloudservicecon[.]com (TURN on 443)。哈希、合约及路径见附录。共享服务只匹配列出的具体路径或子域名，单独命中不能证明失陷。
- title: 恢复可信结账并处置用户暴露
  hint: 用可信代码重建，移除注入资源，调查入口及异常账户，轮换相关管理及部署凭据，核验外发请求后再开放。遵循支付服务商的事件指引。若在确认受影响的结账页输入过银行卡资料，请通过可信渠道联系发卡行。
- title: 排查支付流量中的 RTCGnaw
  hint: 查阅 Ohey 当前 RTCGnaw 页面及完整的带日期合约历史；16 个合约指十一月历史快照，并非当前固定总数。网络指标包括 systmshield[.]com · threatblck[.]com · defendsstm[.]com · guardsstm[.]com · contentprotectiongate[.]com · cdn[.]api-middle-connect[.]com/metrics · tawoauth[.]com/chat · scomper[.]store/sslsocket · mouseflow[.]nexus/connection · woocompay[.]com/assets · wpguarding[.]com/system · api[.]cloudservicecon[.]com · cloud[.]protectionflare[.]com · 185[.]141[.]27[.]56:3479 · 103[.]141[.]13[.]26:3479 · app[.]dinkfoundry[.]com · authwic[.]com（历史） · blanautch[.]com（历史）。检查已部署 JavaScript 中的 0xe2179b8e、0xd62aa7b8、__S_INITED 和 __OWE_EARLY，并检查结账流量中的 WebRTC 数据通道及带 p 和 t 的图片请求，再结合报告列出的脚本特征和支付日志核对。信标载荷按敏感数据处理，确认失陷前需有其他证据印证。在已部署脚本中检查由 Blob 启动的 Worker 是否接收 nodes、contractAddress 和 functionSelector。检查 /api/bundle/ WebSocket 请求及发往 /api/events 的信标。 当前合约目标见下方新增排查项。 同时检查 ak_bmsc_login、__ow、revslider6620n/rbtools.min.js、/media/cache/2026-10-29/pixel.gif、bdGo、bdGo2 和每月生成的 trn.<generated>.xyz 中继；检查 /gtag/js 参数 cd、_p、id，以及 GTM 自定义 HTML 标签中的 setup:passive 或 webrtc-datachannel。ss5(...) 包装及完整模式清单见家族页面。仅出现合法 Akamai Cookie 或共享 RPC 服务不能证明入侵。
- title: 排查七个混合加载器控制端及回退路径
  hint: Ohey 的 12 月 25 日表列出七个控制端主机和十余项指标。将下列精确主机／路径与部署脚本及结账流量关联：clarityws[.]org (/meta?source=<path>, /meta/c<8>, /meta/tag/5a7313cdbf); rum-metrics[.]com (/shared, /shared/c<8>, /shared/cvzibwpa5); tawoauth[.]com (/chat/c<8>, /chat/tag/c6aa1d46fe, /chat/gtag/js); pogchatauth[.]com (/join, /join/tr); ssl.guardhub[.]info (/storage/c...); imgindexer[.]com; wiciauth[.]com (/i18n/pixel/events.js?sdkid=). 检查 window.__hybridWs、_clar_ng、_gtag_ng、_fbq_ng、_ttq_ng；关注指向非原厂主机的 GA4 /gtag/js?id=、Meta /tr?id=、Clarity /tag/ 请求，以及方括号属性访问、倒序字符码数组、缓存的 Beaver Builder 795570-layout.js。Electrolux HTML 与解码后加载器的 SHA-256 分别为 9c759ec23c44c05346f86870a1827ea86400fc76b3b1cd3870d8bbcf15da4555; 528cc98b21eaa91485f361ff7156891bfd6c02fe07ed001771f502989af88a16。完整内容见圣诞报告的 RTCGnaw 表和哈希章节；不要把其他家族指标或 Google／Meta／Microsoft／TikTok 的合法主机视为恶意。单一命中不能证明入侵。控制端不可达或首页响应为空不能排除已安装加载器；在隔离测试环境以退出登录的访客身份和合成资料检查结账流程。
- title: 将当前合约目标纳入历史排查
  hint: '12 月 26 日 RTCGnaw 跟踪页列出六个合约：BNB Smart Chain testnet: 0x34e71278b8d0a778e392544a5314de6fd276d772, 0x6ea51cb4db1a0271fcb6781658d7b8c6972a938c, 0x72507cd2ec62f89d97cbf639e807a63783e5eed6, 0x86b1ee2bc1af4e454c3e4541a85341e10741906d; Ethereum Sepolia: 0xE3451168d30c7e7353178E1dAD1C95Ba66533E3D; Polygon: 0x83f3cb2f941773e97069cb0bbaa9028a843f5be1. 当前网络目标包括 relay[.]backupper[.]pro、backupper[.]pro、103[.]141[.]13[.]26:3479、31[.]77[.]57[.]57:3479、wploggers[.]help、wpsimples[.]sbs、wpusers[.]tech、wpvideos[.]online。保留上方旧指标；完整带日期跳转见原始跟踪页。合约今天指向别处不能证明主机过去干净，单一合约或域名命中也不能证明入侵。信任重建后的结账流程前，调查已部署的内联脚本、插件、GTM 变更、管理员／部署访问和初始入口。'
- title: 核查 Electrolux 购物记录并保留支付证据
  hint: 若在公司报告的 9 月 1 日至 12 月 25 日期间于 shop.electrolux.com.au、shop.westinghouse.com.au、shop.aegaustralia.com.au、shop.beefeaterbbq.com.au 或 shop.uniluxaccessories.com.au 输入卡信息，请检查账单，发现可疑交易时通过可信渠道联系发卡行。商户应将假拒付及重试订单与支付处理方记录比对，限制敏感请求日志的访问，并与支付处理方协调通知和恢复。12 月 26 日恢复服务的声明不是最终调查报告，也不能证明没有卡信息被盗。
sources:
- name: Guardio Labs CartJacked 报告
  says: 提供爬取样本估算、实际访问检查、受控测试卡抓取及指标。
- says: 记录了观测到的站点、虚假结账行为、重叠的基础设施及指标。
- name: Ohey EtherHiding 合约跟踪页
  says: 列出按链区分的 RTCGnaw 合约路由及目的地历史。
- name: Ohey 圣诞窃卡调查，12 月 25 日更新
  says: 原始在线检查及存档观察：五个 Electrolux 澳洲站点、带时间的清理记录、七个混合控制端和 23 个带加载器的站点，并列出两项 RTCGnaw SHA-256。控制端暂停／错误不同于实际外传，五个家族的总数不能归于 RTCGnaw。
- name: ABC 12 月 26 日引述 Electrolux 更新的报道
  says: 二手转述公司关于 9 月 1 日至 12 月 25 日受影响时段、恢复结账及支付、调查继续，以及未发现核心系统／数据库失陷证据的说法。未确立被盗卡或受影响客户总数。
- name: AAP 12 月 26 日引述 Electrolux 的报道
  says: 报道同一份公司声明及继续调查，不是独立技术调查，也不能证明在浏览器输入的卡资料安全。
---

这是多起实际观察到的攻击活动。约 12,200 家是根据 Common Crawl 10 月约 238 万家商店样本校正后的估算。63 家来自用 10 月样本代码运行的隔离测试，衡量测试资料被抓取，不能用来计算客户损失。Guardio 记录了伪造输入框替换正规支付框架、通过外部主机或浏览器存储收集资料，以及将命令复制到剪贴板的伪造验证提示。部分工具包会对已登录管理员隐藏伪造表单，应以访客身份测试。

Ohey 截至 11 月 12 日观测到自 9 月 4 日起共有 26 个站点提供 RTCGnaw 脚本，其中 16 个出现在此前 30 天内。这批观测与 Guardio 的爬取估算和受控测试分别统计。两份报告列出了两个相同的主机。观测到的脚本从链上合约加载载荷，目标包括 WooCommerce 和 Magento 店铺。Ohey 在不同店铺记录到了仿 Stripe 和仿 Poynt 的表单。窃取脚本可收集银行卡和账单资料，显示伪造的付款失败提示，随后暂停 15 分钟。用户重试时可能通过正常流程付款。排查时将用户报告的失败与支付处理商的交易记录对照，并检查 WebRTC 数据通道，或部分变种所用的带 p 和 t 参数的图片信标。

**11 月 15 日更新。** Ohey 的滚动观测从 16 个增至 17 个站点，累计仍为 26 个。该数字表示研究人员发现了脚本，未统计被窃卡片或确认损失。研究人员还在一个 PrestaShop 站点发现了两阶段加载器。脚本启动一个 Blob Worker 读取 BNB Smart Chain 测试网合约，再从 Sepolia 获取下一阶段代码。Ohey 将该路由记录标注为 11 月 14 日。BNB Smart Chain 测试网合约 `0x3596a5d8fdd13763482de91a4ca74b7dbcbd98f9` 指向 Sepolia 合约 `0xf7baf5d244086fb305588f1de192e3ae7203e70c`，后者列出的目的地是 app[.]dinkfoundry[.]com。

Ohey 11 月 16 日统计累计匹配到 27 个站点，其中 18 个出现在过去 30 天。在该十一月快照中，Ohey 每日读取 16 份相关合约。匹配次数无法确定支付资料或损失数量。

**12 月 24–26 日 RTCGnaw 跟进。** Ohey 在 shop.electrolux.com.au、shop.westinghouse.com.au、shop.aegaustralia.com.au、shop.beefeaterbbq.com.au、shop.uniluxaccessories.com.au，以及 battlefoam.com、directpetsuppliesperth.com.au、westkiss.com、thelane.com 发现内联 WebSocket／HTTP 混合加载器。该家族也有合约加载版本，但此内联变体无需区块链请求。WebSocket 超时三秒后可回退到 HTTP，在页面中执行返回内容，因此只拦截 WebSocket 不能证明防护成功。类似分析脚本的路径和真实结账网址也不能证明卡输入框属于合法支付处理方。

Ohey 记录五个 Electrolux 商店于 **12 月 25 日 06:29 UTC** 进入维护，**13:16 UTC** 前全部恢复且已清理。其 12 月 25 日扩展快照统计 **七个控制端主机关联的 23 个站点携带 RTCGnaw 加载器**，不等于 23 次经验证的完整盗卡流程或全球总数。imgindexer[.]com 已被注册商暂停，wiciauth[.]com 返回 HTTP 521，但页面仍含相关标签。ssl.guardhub[.]info 的 18 个历史存档站点、先前九个商店的快照，不能与 23 相加；11 月 16 日快照的 27 个匹配站点和其他窃卡家族总数也不能相加。表中未逐一命名 ssl.guardhub 的新增八个站点。

**12 月 26 日媒体转述的公司更新：** ABC 与 AAP 引述 Electrolux 初步调查称，五个商店受影响时段为 **9 月 1 日至 12 月 25 日**，修复后结账和支付均恢复正常。公司报告未发现核心系统或数据库失陷的证据，不能排除在浏览器输入的卡字段被盗。这些报道未确认受影响客户数量、实际被盗卡总数或通知范围；调查继续。公开站点定向搜索未找到独立公司公告，因此公司说法仍明确归于引述它的媒体。Ohey 较早的存档日期是观察边界，并不否定公司报告的更广时段。初始入口和完整恢复仍待核实。

当前跟踪页突出列出六个 RTCGnaw 合约及 12 月 22 日的 Polygon 目标变更，与十一月 16 个合约是不同清单快照；保留旧指标，查阅带日期目标历史，不能假定旧基础设施已无害。Guardio 的历史爬取估算、隔离测试卡捕获及 RTCGnaw 站点匹配仍是不同数据集。本次因实际观察到活跃窃卡活动保留 L4，不新增已确认财务损失结论。
