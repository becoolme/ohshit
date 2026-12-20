---
title: "ServiceNow 报告 AI Platform 漏洞 CVE-2026-138442 遭有限利用"
summary: >-
  ServiceNow 在 CVE 记录中称，AI Platform 的一处严重沙箱逃逸漏洞在修复前遭到有限利用。厂商称已更新托管实例。由合作伙伴管理和自行托管的客户应按厂商公告核对完整构建版本。
splash: "可通过网络访问且运行受影响 Yokohama、Zurich、Australia 或 Brazil 版本的 ServiceNow AI Platform。利用无需登录。"
wipe: "向 ServiceNow 核实每个实例是否已安装修复版本，并调查修复前的活动。"
inTheWildNote: "ServiceNow 报告有限利用，CISA 在 12 月 18 日的 SSVC 评估中标记为无利用。"
cves:
  - name: 无需认证的脚本沙箱逃逸
    description: 能通过网络访问受影响实例的攻击者，无需认证即可在该实例执行任意代码。
timeline:
  - date: 2026 年 12 月 17 日
    title: ServiceNow 于 UTC 19:46 发布 CVE
    body: 厂商记录称，修复前已发现有限利用，并已直接通知确认受影响的客户。
  - date: 2026 年 12 月 18 日
    title: CISA 添加 SSVC 评估
    body: CVE 记录附带的 CISA 评估将利用状态标为无利用，与 ServiceNow 的说法不同。
checklist:
  - title: 核对每个实例的完整构建版本
    hint: 覆盖厂商托管、合作伙伴管理及自行托管实例。请 ServiceNow 或运营方对照 KB3241765 确认构建版本和安装时间。
  - title: 尽快安装受支持的修复版本
    hint: 按 KB3241765 选择与实例发布系列和热修复分支匹配的构建版本。如需推迟补丁，请与 ServiceNow 或运营方协调限制访问和补偿控制。
  - title: 检查修复前的活动
    hint: 保全实例、访问和审计日志。检查异常管理变更、脚本活动和数据访问。如收到通知或发现异常，请提交支持工单或启动事件响应。
  - title: 遏制入侵并恢复受影响的实例
    hint: 与运营方协调隔离，撤销受影响的会话，轮换已暴露的凭据和集成密钥，并在恢复正常访问前验证实例。
sources:
  - name: ServiceNow CNA 记录及 CISA SSVC 评估
  - name: ServiceNow 修复公告 KB3241765
  - name: 云安全联盟对不同利用结论的分析
---

能通过网络访问受影响实例的攻击者无需认证即可在该实例执行代码。ServiceNow 的 CNA 记录给出的 CVSS 4.0 基础评分为 9.3。ServiceNow 称已向托管实例部署更新，并向合作伙伴及自行托管客户提供更新。记录未公布受影响客户的数量或名单。

CVE 记录使用自定义版本边界，列出 Yokohama Patch 13 Hot Fix 5a、Zurich Patch 10 Hot Fix 4b 及补丁 12、12a 和 13、Australia 补丁 5、5a、6、7 和 8，以及 Brazil 补丁 1 和 2。应对照 KB3241765 核实完整补丁及热修复分支，或向 ServiceNow 支持确认。单独的补丁编号不足以确定实例运行的构建版本。

云安全联盟还指出，媒体引用厂商批次公告称未发现恶意利用证据，但联盟未直接核实该措辞。目前可直接核验的是厂商针对此 CVE 的声明和 CISA 附加的评估。
