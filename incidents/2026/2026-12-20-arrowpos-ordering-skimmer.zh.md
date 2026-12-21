---
title: "ArrowPOS 共享订餐脚本清理后再次加载支付盗刷脚本"
tags: [ArrowPOS, 供应链, Magecart, 支付]
summary: "Reflectiz 发现约 290 家门店的订餐页面使用了被篡改的 ArrowPOS 脚本。12 月 11 日曾替换为干净版本，但注入代码于 12 月 16 日再次出现，12 月 20 日仍可见。尚未确认卡片资料被窃，也没有确定受影响顾客人数。"
splash: "在受影响 ArrowPOS 订餐页面输入卡片资料的顾客，以及加载其共享 JavaScript 文件的商户。"
wipe: "暂停受影响的支付流程，通知支付服务商，要求确认清理及发布权限轮换。顾客应检查卡片交易。"
inTheWildNote: "Reflectiz 发现正在使用的订餐页面仍可加载被注入的共享脚本。"
timeline:
  - date: 2026年12月7日
    title: "共享文件出现注入代码"
    body: "Reflectiz 将首轮注入追溯到 12 月 7 日，加载共享文件的页面都会运行该代码。"
  - date: 2026年12月11日
    title: "被篡改文件替换为干净版本"
    body: "据报告，ArrowPOS 更换共享文件后，首轮暴露结束。"
  - date: 12月16日 06:24 UTC
    title: "注入代码重新出现，仅在购物车生效"
    body: "Reflectiz 将再次注入的时间定为 06:24 GMT。被改动的文件在购物车页面加载盗刷脚本。"
  - date: 2026年12月20日
    title: "Reflectiz 公开调查结果"
    body: "研究人员在当日 UTC 上午仍看到被篡改的文件，估计约 290 家门店的订餐页面加载该共享文件。"
checklist:
  - title: "暂停受影响的卡片支付并保全证据"
    hint: "用干净的测试会话检查购物车，不输入真实支付资料。保留服务器分发的文件版本及时间戳，通知支付服务商和资质认证评估机构。排查 12 月 7 至 11 日的页面，以及 12 月 16 日起直到核实已清理的购物车页面。"
  - title: "排查已观察到的文件和连接"
    hint: "检查浏览器遥测、DNS 和出站日志。Reflectiz 列出 d1a1ru1oi5ki3f.cloudfront.net/js/app.js（篡改版 SHA-256 d7fc718c4a578552b70dbf7b11e356a8a53d9eced3e47e272ea61404ffc00f26）、hxxps://www[.]cuxjib[.]com/v1/infoca.js（SHA-256 cbf83a358bbeb72422dc1ea6ef99a32447228db6264cc4701f53d72be18e072d）、39.109.59.58、43.255.159.68、arrowpos[.]northbridgeads[.]com、/_cf/ice、/_cf/rel、KghRtc、quickfetch、scopeCovers 和 domain_not_allowed。按需阻断恶意基础设施。单项匹配无法证明失陷或资料被窃，共享文件的同一地址也可能分发干净版本。"
  - title: "恢复前让 ArrowPOS 确认清理"
    hint: "要求供应商删除注入代码、审查并轮换文件发布权限，以及说明文件为何再次遭篡改。在实际购物车核实文件内容，恢复前后持续监测异常出站主机及 WebRTC 流量。"
  - title: "曾使用受影响网站的顾客应核对卡片交易"
    hint: "核对自 12 月 7 日起在相关页面使用的卡片账单，通过平时使用的发卡行电话或应用报告不明交易。"
sources:
  - name: "Reflectiz 的 ArrowPOS 原始调查"
    says: "列出被篡改的共享文件、两轮暴露时间、约 290 个门店订餐页面、入侵指标及处置建议。研究人员尚未证实卡片资料被窃。"
---

Reflectiz 在约 **290 家门店订餐页面**使用的被篡改 JavaScript 文件中发现了盗刷脚本加载代码。示例包括 Rosati’s Pizza、Snappy Tomato、Guido’s、Cassano’s、Pizza Joe’s，以及 Sbarro 的两店试点。这是潜在覆盖范围的估算。研究人员还没有确定有多少顾客输入过卡片资料，或有多少张卡的资料被窃。注入代码已在实际订餐页面上观察到，因此评为 L4。

首轮代码于 12 月 7 日起在加载共享文件的页面上运行，直到 12 月 11 日换上干净版本。12 月 16 日再次注入后，仅在购物车页面生效，12 月 20 日 UTC 上午仍可见。Reflectiz 发现外部脚本通过 HTTPS 获取连接配置，再通过 WebRTC 接收后续代码。常规 HTTP 日志可用于排查建立连接时的请求。最终代码收集了什么，以及共享文件起初如何被篡改，仍未确定。

研究人员根据相似的代码及共用基础设施，将 ArrowPOS 与 [UserWay](/zh/incidents/userway-widget-skimmer/) 联系起来。ArrowPOS 的受影响文件与订餐网站属于独立部署，与 [jsDelivr 和 RenCommerce 的盗刷事件](/zh/incidents/jsdelivr-webrtc-skimmer/)涉及的文件和网站不同。12 月 11 日的干净版本未阻止再次注入。商户应要求供应商确认已清理文件并保护发布权限，同时核查自己的购物车页面。
