---
title: Stamped.io 评论组件遭篡改，将部分 Shopify 顾客重定向至仿冒店铺
tags: [Stamped.io, Shopify, 供应链, 浏览器]
summary: Reflectiz 在 Stamped.io 的 CDN 上发现被篡改的 JavaScript，并在 28 家被列为目标的 Shopify 店铺观察到重定向。仿冒店铺可以收款，受影响商家总数及顾客损失仍不清楚。
splash: 加载被篡改 Stamped.io 脚本的 Shopify 店铺，尤其是用手机访问目标店铺的顾客。
wipe: 停用受影响脚本，检查店铺及日志中是否有未经授权的重定向，确认脚本干净后再恢复。
inTheWildNote: Reflectiz 将实际店铺的重定向追溯到被篡改的 Stamped.io 脚本。
timeline:
- date: '2026年12月18日 03:47–06:35 UTC'
  title: 观察到最后一份正常副本和首份篡改副本
  body: Reflectiz 记录到 03:47 的正常组件，以及 06:35 含有一家目标店铺的篡改副本。
- date: '2026年12月21日 01:56 UTC'
  title: 目标名单增至 43 个自定义域名
  body: Reflectiz 记录到新版组件，此时在 10 家店铺观察到重定向。
- date: '2026年12月21日 09:21–09:27 UTC'
  title: 在 28 家店铺观察到重定向
  body: 新观测中，受影响路径上约 10%–15% 符合条件的移动访问被重定向。
- date: '2026年12月21日'
  title: Reflectiz 披露事件并通知 Stamped.io
  body: 截至 09:45 UTC 的报告观察时间，研究人员仍可获取被篡改文件。
checklist:
- title: 停止公开店铺加载受影响脚本
  hint: 在 Shopify 后台打开在线商店 → 模板 → 编辑代码，在当前主题的 theme.liquid 搜索 widget.min.js。备份主题后停用受影响脚本引用及其初始化代码，并检查应用管理的脚本、旧版 Shopify ScriptTags 等其他注入点。在浏览器网络日志中确认正式店铺已停止加载该脚本。仅移除评论区块仍会保留独立的脚本引用。
- title: 保全证据并排查未经授权的请求
  hint: >-
    保留主题历史、请求时间和网址、可用网络日志、浏览器遥测、内容安全策略（CSP）报告及顾客反馈。搜索
    cdn1.stamped.io/files/widget.min.js 和 cdn.stamped.io/files/widget.min.js，将存档副本与
    SHA-256 a64f53e949a129332f12a51a4eb8c99dd0c52c4d5fb1fc20bfaeb8f62f297914 对比。排查
    klaviyocdn[.]com、cdnajax[.]com、trackstampedhub[.]com、mystampedtracking[.]com、gostampedtrack[.]com、
    orderstampedtracking[.]com、livestampedtrack[.]com、smartstampedtracking[.]com、stampedtracking[.]io
    及 alemdonormal[.]com/c.png。Reflectiz 报告的完整指标清单包括 10 个文件哈希。单凭网络指标命中无法确认入侵或顾客损失。
- title: 验证恢复并处理可疑付款
  hint: 等待 Stamped.io 确认已提供干净脚本，在此之前保持停用。清除己方可控缓存，用全新浏览器配置和受控的手机会话独立验证脚本。一次未发生重定向的访问不足以确认恢复。篡改响应声明了七天缓存期。若在意外跳转后付款，保存收据及网址，尽快联系发卡行或支付机构，并通过已知的官方地址联系商家。
sources:
- name: Reflectiz 12 月 21 日原始调查
  says: 记录被篡改的 CDN 文件、目标及重定向数量、仿冒店铺、缓存期、其他脚本投放线索及指标。
- name: Stamped 帮助中心 Shopify 安装指引
  says: 指明 theme.liquid 中的 CDN 脚本，并说明在 Shopify 2.0 及 Vintage 主题中，该脚本独立于评论组件的放置。
---

Reflectiz 从 Stamped.io 的两个 CDN 主机名取得了相同的篡改组件。12 月 21 日样本包含 42 个 Shopify 店铺标识和 43 个自定义域名。研究人员在 28 家店铺观察到重定向，另发现名单之外有 14 家店铺加载了篡改文件。这些是店铺观测数据，受影响人数未知。Reflectiz 还引述一项报告称，至少一家店铺通过 Shopify ScriptTag 投放了相同的重定向代码。

观测到的重定向将部分手机访客带到可以收款的仿冒店铺。Reflectiz 发现脚本会报告遭重定向访问的页面网址、来源页面及浏览器和屏幕信息。Reflectiz 未在原商家页面发现窃取卡片或表单数据的代码。现有观测证实共享脚本被篡改，无法据此认定个别商家服务器或 Shopify 平台被入侵。Reflectiz 已通知 Stamped.io。截至本条目记录时，尚未找到厂商事件声明、经验证的干净版本或欺诈付款数量。
