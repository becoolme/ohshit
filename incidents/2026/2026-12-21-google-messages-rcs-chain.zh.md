---
title: "研究人员演示 Google Messages 内部零点击代码执行"
tags: [Google Messages, Android, RCS]
summary: "Gabriele Digregorio 演示了通过 RCS 在 Google Messages 内执行代码，收件人无需点击。研究人员称谷歌已修复入口并调整组件加载。请通过 Google Play 更新应用。公布的构建版本边界来自研究人员的重建分析。"
splash: "运行易受影响 Google Messages 构建版本并接收 RCS 的 Android 设备。完整演示使用 Pixel 9 Pro XL。"
wipe: "通过 Google Play 更新 Google Messages。怀疑失陷时，清除应用数据前先保全证据并寻求响应协助。"
inTheWildNote: "研究演示已公开，原始报告未提供实际攻击的证据。"
timeline:
  - date: 2026 年 9 月 2 日
    title: 研究人员向谷歌报告漏洞链
  - date: 2026 年 9 月 23 日
    title: 谷歌接受报告
  - date: 2026 年 12 月 21 日
    title: 发布研究与观察到的补丁变化
    body: 作者保留概念验证代码，并将构建版本历史标注为尽力重建的结果。
checklist:
  - title: 安装 Google Messages 最新应用更新
    hint: 打开 Google Play → 个人资料 → 管理应用和设备 → 有可用更新 → 查看详情。更新 Google Messages 并开启其自动更新。在受管理设备上排查更新失败和账户登录错误。
  - title: 在 Android 补丁日期之外核实应用版本
    hint: 清点相关设备的 Google Messages。研究人员测试的版本代码为 322065063，推测 328483063 加入入口保护，329290063 加入额外组件限制。谷歌未向作者确认这些边界。通过 Google Play 获取针对该设备提供的最新应用。
  - title: 重置疑似失陷的设备前保全证据
    hint: 保留应用版本、可疑消息和事件时间，并联系响应团队。作者称，植入的应用状态会在崩溃后保留，清除 Messages 数据可将其移除。清除应用数据也会移除本地状态，应先协调取证。
sources:
  - name: Gabriele Digregorio 的 Google Messages 原始研究
    says: 说明测试环境、披露历史及补丁构建版本仍存在的不确定性。
  - name: Google Play 应用更新指南
    says: 说明手动与自动更新，以及可能阻碍自动更新的账户问题。
---

Digregorio 于 12 月 21 日发布的研究在运行 Android 17 的 Pixel 9 Pro XL 上演示了 Google Messages 内部的原生代码执行。接收 RCS 附件即可为漏洞链准备条件，无需点击。演示还依赖有效的 RCS 发送身份、应用重启和消息分类路径，成功率受特定构建版本的内存状态影响。影响范围受应用权限约束。作者未报告实际攻击，仍未公开概念验证代码。主流消息应用及已演示的影响支持评为 L3。

研究人员称，谷歌在收到报告后修复附件入口并移除了 TinyScheme。上文的构建版本边界来自其借助 AI 对公开版本的比较，谷歌未确认各项修复的引入日期。作者称，后续两处漏洞仍存在，入口修复已阻断本次演示的路径。报告未给出 CVE 编号。Wear OS 的发现仅覆盖附件漏洞。
