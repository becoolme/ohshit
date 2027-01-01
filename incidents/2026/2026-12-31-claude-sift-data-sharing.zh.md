---
title: Claude 将私密标题及部分移动端位置数据误传给 Sift
summary: Anthropic 确认向反欺诈供应商误传数据，其中标题可能包含提示词。请刷新网页标签、重启 Desktop，并将移动端更新到 1.260709 或更高版本；供应商侧删除与调查仍在进行。
splash: 涉及所有套餐的 Claude 网页／Desktop、部分 Code／Duet、Console 地址及已授予位置权限的移动端数据。
wipe: 刷新网页、重启 Claude Desktop，将 iOS／Android 更新到 1.260709+，并检查敏感标题或含提示词的地址。
inTheWildNote: 已确认误向供应商共享数据，尚无恶意利用证据。
timeline:
  - date: 2026 年 12 月 31 日 02:12 UTC
    title: 研究人员公开报告缓存请求中的明文标题
    body: David Bellamy 描述在一台 Mac 的请求中发现账户标识、硬件信息、聊天地址及敏感对话标题。这不能证明受影响总人数。
  - date: 2027 年 1 月 1 日 02:24 UTC
    title: Anthropic 承认隐私失误及沟通延迟
    body: 工程负责人 Rahul Patil 承诺审查供应商与数据收集、公布运营原则并增加投入。这些是承诺，并非已完成整改。
checklist:
  - title: 按 Sift 事件要求刷新客户端
    hint: 刷新所有已打开的 Claude 或 Claude Duet 网页标签并重启 Claude Desktop。检查 iOS 和 Android 的已安装版本，通过官方商店更新至 1.260709 或更高版本。请非受管设备用户同样操作。这些步骤用于让厂商修复生效，不能证明历史数据已删除。
  - title: 评估标题和地址中可能包含的敏感信息
    hint: 检查相关聊天、项目、artifact 名称及含预填提示词的链接。Console 地址可能包含搜索文本、用量筛选条件或共享 Playground 提示词开头。向隐私／安全团队记录可能的敏感暴露；若评估发现某项机密已泄露，通过其签发服务重置。当前没有全部凭据遭泄露的结论。
  - title: 区分另一项设备测试的清理要求
    hint: 另一项反欺诈测试在 12 月 15–27 日覆盖不足 10% 的个人套餐 Desktop 账户，不含 Team／Enterprise。通过官方更新渠道安装 stable 20.3155.2、latest 20.9373.0+ 或 staggered 19.39161.8+，可移除停用代码。Linux apt 安装需运行 sudo apt update && sudo apt upgrade；受管安装需由 IT 部署更新。这些是设备测试的版本，不是 Sift 专用 Desktop 修复版本。仅有 Umber Finch 文件不能证明测试运行过。
  - title: 通过官方支持跟踪删除及范围更新
    hint: 就受影响产品和敏感记录联系 Claude 支持或 Anthropic 客户团队。持续查看 Sift 帮助中心公告的更正及删除进展；刷新客户端、审计承诺或供应商关于模型训练的保证，都不代表事件最终关闭。
sources:
  - name: Anthropic 原始 Sift 数据共享公告
    says: 说明受影响产品与时段、排除项、移动端前提、刷新／版本要求及仍在进行的调查和删除。通过网页检索可读，直接 HTTP 返回 403。
  - name: David Bellamy 12 月 31 日原始研究帖
    says: 来自一台 Mac 的一手观察，不是大规模受害者统计。通过 api.fxtwitter.com 阅读公开原帖副本，元数据显示 12 月 31 日 02:12:53 UTC。
  - name: Anthropic 工程负责人 1 月 1 日原始声明
    says: 承认两起隐私事件、沟通失误及计划中的审计和投入；通过 api.fxtwitter.com 阅读公开副本，元数据显示 1 月 1 日 02:24:48 UTC。
  - name: Anthropic 另一项反欺诈测试移除公告
    says: 设备测试范围及各发布渠道清理版本不能与 Sift 共享混为一谈；后者也涉及 Team 和 Enterprise。
---

Anthropic 表示，**标题**被发送给其反欺诈供应商 Sift。标题通常是简短摘要，但也可能原样包含提示词。完整对话及 API 请求／响应未被共享。网页地址也可能暴露提示词。移动位置收集需要此前已授予位置权限，涉及 **2025 年 9 月至 2026 年 7 月**发布的应用。

标题共享时段分别是：所有套餐的 Claude 网页／Desktop 为 **2024 年 6 月至 2026 年 12 月**，Code 网页为 **2026 年 1–5 月**，Code Desktop 为 **2026 年 1–12 月**，Duet 网页／Desktop 为 **2026 年 9–12 月**。排除 API、Bedrock、Vertex AI、Foundry、终端 Code、第三方模式 Desktop 及 Claude for Government。

主流服务暴露了可能敏感的元数据，因此列为 L3；尚无受影响总人数可证明大规模泄露。公开日期依据 Bellamy **12 月 31 日**的观察披露。Anthropic **1 月 1 日**的承认晚于该披露，并非收集开始日期。目前没有已确认的 CVE、攻击者、账户接管或经济损失总额。

Sift 关于标题数据不用于模型训练的保证不能撤回已发生的披露。删除与调查仍在进行。另一项已停用的设备指纹测试没有读取聊天／文档，且排除了 Team／Enterprise；这些排除条件**不适用于** Sift 标题共享。

实际阅读的公开副本分别为[研究人员原帖](https://api.fxtwitter.com/DavidRBellamy/status/2138458339247833340)与 [Anthropic 声明](https://api.fxtwitter.com/AnthropicAI/status/2138823724597948788)；原始帖子地址见上方来源。
