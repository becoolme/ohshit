---
title: "Mitel 确认 MiCollab 与 MiVB SVI 遭在野利用，修复仍在开发"
tags: [Mitel, MiCollab, MiVB SVI, 在野利用]
summary: "Mitel 确认 MiCollab 和 MiVoice Business Solution Virtual Instance 遭到利用。应限制暴露面并应用厂商加固；安全更新仍在开发，缓解措施会影响服务功能。"
splash: "MiCollab 10.3.0.18 及更早版本、MiVB SVI R2.1.0.9-2 及更早版本，尤其是可从不可信网络访问的部署。"
wipe: "限制访问，按 KB000129466 升级至缓解基线并加固，继续跟踪待发布的安全更新。"
inTheWildNote: "Mitel 在 12 月 2 日公告中确认正在发生利用。"
cves: []
fixed:
  - status: "安全更新待发布；厂商加固用于降低暴露风险。"
timeline:
  - date: 2026年12月2日
    title: Mitel 发布严重风险与在野利用警告
    body: "MISA-2026-0015 为两款产品提供临时加固措施，安全更新仍在开发。"
  - date: 2026年12月3日
    title: CERT-FR 扩展预警
    body: "此次更新将 MISA-2026-0015 加入 12 月 2 日关于较早 MiCollab AWV 入侵的预警。"
checklist:
  - title: 限制访问并取得厂商操作流程
    hint: "联系 Mitel 授权合作伙伴获取 KB000129466，限制不可信网络对受影响服务的访问，并评估加固对服务的影响。"
  - title: 升级至缓解基线并执行加固
    hint: "Mitel 要求 MiCollab 升至 10.3（10.3.0.18）并应用加固脚本，MiVB SVI 升至 R2.1.0.9-2 并应用加固措施。这些是缓解基线，不是修复版本；按知识库执行适用于当前部署的流程。"
  - title: 排查较早 MiCollab 入侵的指标
    hint: "CERT-FR 列出 15 条指标项，网络指标包括 204[.]76[.]203[.]204、204-76-203-204[.]sslip[.]io、hxxps://204[.]76[.]203[.]204/ 和 hxxps://204-76-203-204[.]sslip[.]io/。完整 Linux、Windows 产物、别名和 SHA-256 清单见 CERTFR-2026-ALE-018。单项匹配不能证明入侵；发现指标应保留证据并联系 CERT-FR。"
  - title: 跟踪安全更新
    hint: "与合作伙伴持续检查 MISA-2026-0015 和 KB000129466。加固是临时缓解措施，Mitel 发布安全更新后应及时应用。"
sources:
  - name: Mitel MISA-2026-0015
  - name: CERT-FR 在野利用预警
  - name: Mitel 较早的 AWV 公告
---

Mitel 的 12 月 2 日警告覆盖受支持的 MiCollab 和 MiVB SVI 部署。厂商将风险评为严重并确认在野利用，因此评为 L4。公开公告没有说明新漏洞的具体认证前提，也没有分配 CVE 编号。可从不可信网络访问的部署尤其需要关注。停止支持的产品不在厂商此次评估范围内。

核对处置措施时应区分两份公告。MISA-2026-0012 涉及较早的五个 MiCollab Audio, Web and Video Conferencing 漏洞，可为 10.3.0.18 应用补丁或升级到更高版本。该补丁不能证明 MISA-2026-0015 已修复。CERT-FR 的入侵产物伴随较早的 AWV 调查发布，不能据此确定新漏洞的机制或 MiVB 专属入侵链。如无法访问详细的 KB000129466 流程，应向授权合作伙伴获取；仅安装基线版本并不足够。
