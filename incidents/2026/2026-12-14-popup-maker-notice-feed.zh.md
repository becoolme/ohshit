---
title: Popup Maker 通知源遭投毒，借 WordPress 管理员会话安装后门
tags:
  - WordPress
  - Popup Maker
  - 供应链
  - JavaScript
summary: Wordfence 确认 Popup Maker 通知源遭投毒，在 Core 1.17.1–1.24.0 的管理员浏览器执行 JavaScript，并可安装后门。应从 wp-admin 外更新至 Core 1.25.0、清除通知缓存并检查持久化；仅更新不能清除已失陷站点。
splash: 使用 Popup Maker Core 1.17.1–1.24.0，且有 manage_options 权限者打开 wp-admin 的站点；Pro 不能保护受影响 Core。
wipe: 关闭 wp-admin，从外部更新或停用 Core，清除通知缓存，再检查隐藏账户、插件及持久化。
inTheWildNote: Wordfence 报告受影响站点及通过认证会话上传的后门插件。
cves: []
fixed:
  - product: Popup Maker Core
    status: 移除远程社区通知请求；要求 WordPress 6.7、PHP 7.4
timeline:
  - date: 12月13日 23:02 UTC
    title: 首次报告恶意插件上传
    body: 这是首次报告的上传时间，并非已经确定的通知源失陷起点。
  - date: 12月14日 03:58 UTC
    title: 官方通知源仍提供恶意通知
    body: Wordfence 观察到全局通知 491648；响应命中 Cloudflare 缓存，max-age 为 31 天。
  - date: 2026年12月14日
    title: Wordfence 披露活动及响应指引
    body: 公开 RSS 给出发布时间 04:38:25 UTC。已通知厂商及 WordPress.org 插件团队；完整攻击起点与受害者总数仍未知。
checklist:
  - title: 不要打开受影响后台来更新
    hint: 关闭已有 wp-admin 标签页。使用托管控制台，或运行 wp --skip-plugins --skip-themes plugin update popup-maker --version=1.25.0。Core 1.25.0 要求 WordPress 6.7 和 PHP 7.4；无法满足时，从 wp-admin 外停用 Popup Maker。即使安装了 Pro 也须检查 Core；Pro 1.2.2 不能缓解受影响 Core。Core 1.17.0 会过滤本次具体脚本，但仍保留过时通知路径，也应更新。
  - title: 更新后清除缓存通知
    hint: 运行 wp --skip-plugins --skip-themes transient delete pum_plugin_notices。核实持久对象缓存中也已删除，必要时清除此缓存；外部缓存可能将它存放在 wp_options 之外。
  - title: 通过外部渠道检查管理员及插件
    hint: 使用托管工具，或运行 wp --skip-plugins --skip-themes user list --role=administrator；不确定时检查数据库或请响应人员协助。所报告后门会在普通 wp-admin 中隐藏管理员和插件。运行完整 Wordfence High Sensitivity 扫描，并检查管理员活动、安装记录及服务器日志；扫描干净也不能完全排除。
  - title: 检查全部已公开指标
    hint: 网络：wpopupmakerr[.]com/c-assets/loader.js、wpopupmakerr[.]com/07ca0686dde1/wp-cron-health.php；报告的失败登录 IP：161.97.157.182、120.24.47.192。通知／脚本标记：491648、FZ_N10、pum-cache-repair-js。检查 transient pum_plugin_notices（无外部缓存时为 wp_options 中的 _transient_pum_plugin_notices）；键名本身正常。路径／文件：wp-content/plugins/wp-uploads-manager、xjox-*.php、wp-content/uploads/fz[0-9a-z]{6}.php。Cron：xjox_hb；选项模式：xjox_[0-9a-f]{6}_cfg。加载器 SHA-256：b587b7d74b3d09e07f50fa413abdd6d16a73b3724bfac60cebc3cb80bc8f5589。以上为 Wordfence 报告的全部指标；匹配本身不证明失陷。缓存通知只能证明送达，不能证明执行或安装成功。攻击者可选择其他载荷，未发现这些痕迹也不能排除。
  - title: 怀疑失陷时清理持久化并使访问失效
    hint: 发现恶意持久化或无法解释的管理员／插件上传时升级响应。保全证据，移除恶意账户及文件，轮换 WordPress 和托管凭据，撤销活跃会话，并重新生成 WordPress 认证密钥及 salts。更新或停用只能阻断该投递路径，不能移除已有后门。
sources:
  - name: Wordfence 原始 Popup Maker 报告
    says: 文章端点返回空 HTTP202；已从发布者公开 RSS 的 content:encoded 字段读取完整原文。报告客户站点、前提、版本边界、全部指标及外部处置步骤。
  - name: 含完整原文的 Wordfence 公开 RSS
    says: 与文章属于同一发布者及证据来源，不算独立佐证。已读完整嵌入文章，发布时间为 12 月 14 日 04:38:25 UTC。
  - name: WordPress.org 发布者插件记录
    says: 当前 Core 版本为 1.25.0，要求 WordPress 6.7／PHP 7.4。此版本早于十二月活动，不将其当作十二月发布的新补丁。
---

遭入侵的**厂商通知源**向旧版 Popup Maker 提供全局通知 **491648**。自定义 wp_kses 允许列表让本次脚本在 **Core 1.17.1–1.24.0** 中保留。须有 **manage_options** 权限的已登录用户打开显示该通知的 wp-admin 页面；后续插件安装还取决于插件管理权限及更新配置。插件的 **60 万以上安装量不是已确认受害者数量**。

Wordfence 感谢 **Blue Fox Marketing 的 Arne De Meulenaere**报告受影响客户站点。在一个 Core 1.20.5 站点，管理员打开页面三至八秒后出现六次已认证插件上传，没有手动上传。假 WP Uploads Manager 据报会创建隐藏管理员，提供免密登录、文件管理、PHP 执行、自修复及凭据回传。所报告 1.20.5／1.21.5 站点的 Core 文件匹配官方校验和；文件完整不能排除通知源投递导致的失陷。实际站点证据支持 L4。

对回收加载器的静态分析显示，它可获取管理员会话令牌，上传／替换并激活攻击者选择的 ZIP，回传凭据与登录链接，并按条件写入 PHP 探针。调查未保留发送给所报告站点的确切控制端响应，不能把加载器每项能力都当成完整观察到的动作。

**Core 1.25.0 移除了远程通知请求**，并不会清除已有失陷。Core 1.17.0 会过滤本次具体脚本，但已过时。Pro 1.2.2 没有所审查的通知代码，却可与有漏洞的 Core 并存，不能提供保护。应从外部更新、清除 transient，并在重新信任站点前检查持久化。尚未确立 CVE、成功感染总数、通知源最初失陷时间，或将其与 ExtendThemes 关联的归因。
