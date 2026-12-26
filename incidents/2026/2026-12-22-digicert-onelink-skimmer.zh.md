---
title: Sansec 发现 DigiCert 购物车经 OneLink 配置加载盗卡脚本
tags:
- DigiCert
- OneLink
- skimmer
- 供应链
summary: Sansec 在 DigiCert 的 OneLink 翻译配置中发现通过 WebRTC 加载的窃卡代码，付款点击时收集卡片及联系资料。Ohey 报告其检查的 DigiCert 页面在 12 月 23 日前已干净。购物者损失、暴露时间窗及覆盖全部租户的完整修复仍未确认。
splash: 在被篡改的 OneLink 代码运行期间，向 DigiCert 购物车／结账页输入卡资料并点击付款的购物者。
wipe: 移除注入配置，保护供应商账户访问并验证结账行为。购物者应与发卡机构核查卡片活动。
inTheWildNote: Sansec 观察到被篡改的购物车投递路径，并取得盗卡代码。
timeline:
- date: 2026年12月22日
  title: Sansec 披露 DigiCert 的 OneLink 投递路径
  body: 研究人员发现翻译配置被篡改，并取得结账载荷，未提供受害者总数、开始日期或清理完成情况。
- date: 2026年12月23日
  title: Ohey 报告所检查的 DigiCert 页面已干净
  body: 其 12 月 24 日发布、25 日更新的报告记录，所检查的 DigiCert 页面在 23 日前已干净。这是范围有限的研究者观察，并非厂商确认所有语言、缓存副本或租户均已修复。
checklist:
- title: 保全并移除被篡改的供应商配置
  hint: 将 OneLink 自定义 JavaScript 的全部语言版本与可信副本对照，清理前保留配置历史及日志。审查供应商账户访问，重置已暴露密码／API 密钥并启用 MFA。用测试资料检查实际购物车；干净的主页或其他网站获得空 loader 响应，不能排除结账风险。 Ohey 的干净页面结论仅限其检查范围。记录已测试的购物车、结账及语言变体，检查配置历史与缓存副本；后续页面干净不能确定所有购物者的暴露起止时刻。
- title: 保留范围区分，排查公布的指标清单
  hint: 优先核查购物车／结账页上的 wxqzav[.]com 和 digicert[.]selusogrowh[.]com。Sansec 表格列出 74 个网络名称、四个路径和一个密钥指纹。更广泛清单 — QuickFetch 服务器： gop4y[.]xyz, gfhiko[.]xyz, amoneg[.]com, anthorpic[.]workers[.]dev, sentry-34c[.]workers[.]dev, northbridgeads[.]com, bigbullmarketing[.]com, selusogrowh[.]com; 加载域名： cuxjib[.]com, debubo[.]com, detuwi[.]com, dovuwu[.]com, fogeri[.]com, fupitu[.]com, fuporo[.]com, gehedo[.]com, gilisu[.]com, gufitu[.]com, hekogu[.]com, hiwifu[.]com, jakeve[.]com, jehowo[.]com, jifupe[.]com, jqzwex[.]com, megudu[.]com, piwimi[.]com, puhomu[.]com, qjvuxi[.]com, qvzxen[.]com, qwxjol[.]com, qzmxui[.]com, rafuhu[.]com, rojuso[.]com, silubo[.]com, sisipe[.]com, sugage[.]com, sutevu[.]com, taruke[.]com, tasebe[.]com, topadi[.]com, tupegu[.]com, viwefu[.]com, vonuti[.]com, vuvemo[.]com, vuzqak[.]com, vzqxim[.]com, wivevi[.]com, wusefa[.]com, wvxqaz[.]com, wxqzav[.]com, xjzqev[.]com, xzwqen[.]com, zjxqav[.]com, zvxqur[.]com, arrosna-static[.]s3[.]amazonaws[.]com, fwrd-static[.]s3[.]amazonaws[.]com, penns-static[.]s3[.]amazonaws[.]com, userway-static[.]s3[.]amazonaws[.]com; 相关 CcrtcClient 工具包： donorprefect[.]net, rn6lfa[.]pages[.]dev, pl7kqp[.]pages[.]dev, gagacapp[.]workers[.]dev, dangelokirlin800931-e84[.]workers[.]dev, peluunari[.]workers[.]dev, gougoujiatu-404[.]workers[.]dev, meroovano[.]workers[.]dev, bubuneeko[.]workers[.]dev, riribeeaar[.]workers[.]dev, riripuufff[.]workers[.]dev, nonoviraa[.]workers[.]dev, naroofexo[.]workers[.]dev, yoyonarii[.]workers[.]dev, shannon-swift[.]workers[.]dev; 另一 SeatEngine 盗卡脚本： heliumcomedy[.]site。另列的子域：digicert[.]selusogrowh[.]com, uworld[.]anthorpic[.]workers[.]dev, fwrd[.]northbridgeads[.]com, livingspaces[.]bigbullmarketing[.]com, cdn[.]donorprefect[.]net, heliumcomedy[.]heliumcomedy[.]site。路径：/pay/gateway/oob、/pay/gateway/api、/_cf/ice、/_cf/rel。所公布密钥的 SHA-256：789dbf42834d7ec7a8a103be4e59830778ec925cebafdb5e911ee067634466b3。结合浏览器、DNS、脚本变更证据及原文的目标上下文分析；相关工具包及另一 skimmer 的指标不代表 DigiCert 受到这些路径影响。命中本身不能证明失陷或卡资料被盗。只看 HTTP 日志或仅依靠 connect-src 可能漏掉 WebRTC。
- title: 保护支付及客户资料
  hint: 使用独立源的托管支付字段，并监控伪造替代表单及意外 WebRTC。如用过受影响结账页，检查账单，通过卡片或账单上的号码向发卡机构核实可疑活动。独立核实意外的事件通知。下方 Visa 指引是一般持卡人建议，不是本事件证据。
sources:
- name: Sansec 原始 QuickFetch 调查
  says: DigiCert／OneLink 原始观察、条件投递、代码行为及更广泛的完整指标清单。未确认购物者损失总数或 CA 失陷。
- name: Source Defense 相关活动原始研究及防御建议
  says: 支持配置审查、访问凭据轮换、保全证据及托管支付字段指引，不独立证明 DigiCert 个案。
- name: Visa 官方持卡人联系及防诈骗指引
  says: 一般建议是通过账单／卡片上的联系号码联系发卡机构，并拒绝索取个人卡片信息的请求。
- name: Ohey 圣诞窃卡报告，12 月 25 日更新
  says: 报告所检查的 DigiCert 页面在 12 月 23 日前已干净，属于多家族调查中的有限后续观察，不是 DigiCert 复盘、所有 OneLink 租户均安全的证明、被盗卡总数或 CA 失陷结论。
---

Sansec 称 DigiCert 客户专属的 OneLink JavaScript 全部语言版本被篡改。loader 来自 `wxqzav[.]com`，连接 `digicert.selusogrowh[.]com`。代码针对付款点击，收集卡号、有效期、CVV、姓名、地址、电话及邮箱。当时检查的另外 77 家 OneLink 客户文件干净，不能推广为所有租户均无影响。

这条单独披露的 OneLink 路径与 [UserWay](/zh/incidents/userway-widget-skimmer/) 和 [ArrowPOS](/zh/incidents/arrowpos-ordering-skimmer/) 中更广泛的 QuickFetch 活动有关。报告涉及浏览器结账代码，未确立证书签发或签名密钥失陷。发现恶意代码实际部署，支持评为 L4，但不声称已确认购物者卡资料被盗。配置如何被修改及暴露时间窗仍未知。下文补充后续有限范围的清理观察，完整修复仍未确认。

**12 月 23 日后续观察，于 24 日发布、25 日更新：** Ohey 报告其检查的 DigiCert 页面在 12 月 23 日前已干净。该结论比厂商确认所有购物车路径、语言变体及缓存均已恢复的范围更窄。Sansec 较早检查时发现恶意代码的结论仍成立；新结果不能确立每位购物者暴露结束的确切时刻、初始入口或卡信息是否实际被盗，也不能据此认为其他 OneLink 租户或更广泛的 QuickFetch 活动已无风险。继续核查提供商访问和已部署配置，验证真实结账流程后再确认恢复完成。
