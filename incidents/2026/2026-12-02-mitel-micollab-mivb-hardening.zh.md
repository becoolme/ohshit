---
title: "Mitel 修复 MiCollab 和 MiVB SVI 的 15 个漏洞，确认其中八个已遭利用"
tags: [Mitel, MiCollab, MiVB SVI, 在野利用]
summary: Mitel 发布修复并确认 15 个漏洞中有八个已遭利用。升级到 MiCollab 10.3 HF1（10.3.0.105）或 MiVB SVI R2.1.0.9-06，并按厂商指南加固。CISA 将这八个漏洞列入 KEV。
splash: MiCollab 10.3.0.18 及更早的受支持版本，以及 MiVB SVI R2.1.0.9-5 及更早版本，优先处理不可信网络可访问的系统。
wipe: 升级到 MiCollab 10.3.0.105 或 MiVB SVI R2.1.0.9-06，并按 KB000129466 加固。调查此前暴露的系统。
inTheWildNote: Mitel 确认八个漏洞已遭利用，CISA 将八个漏洞均列入 KEV。
cves:
  - name: 需认证的文件上传漏洞
    description: 影响 MiCollab 和 MiVB SVI。经认证的远程用户可能以 Web 服务器权限执行代码。
  - name: NuPoint 命令注入
    description: 无需认证即可造成远程命令执行。
  - name: NuPoint 命令注入
    description: 无需认证即可造成远程命令执行。
  - name: NuPoint 命令注入
    description: 无需认证即可造成远程命令执行。
  - name: NuPoint 本地提权
    description: 需要经认证的本地访问。
  - name: NuPoint 认证漏洞
    description: 未经认证访问语音信箱需要事先掌握特定系统信息。
  - name: NuPoint 不受限文件上传
    description: 可能允许未经认证的人员放置文件。
  - name: 会议组件命令注入
    description: 需要经认证的管理员权限。
  - name: 会议组件命令注入
    description: 远程攻击者无需登录，但需要知道正在进行的会议的标识。
  - name: 会议组件命令注入
    description: 需要经过认证。
  - name: 会议 Web 服务的不安全默认配置
    description: 未经认证的攻击者可能执行已预先放置在系统中的恶意内容。
  - name: 会议组件 SQL 注入
    description: 需要经认证的管理员权限。
  - name: 会议组件命令注入
    description: 需要经认证的管理员权限。
  - name: 会议组件命令注入
    description: 需要经认证的管理员和本地访问。
  - name: 会议组件硬编码凭据
    description: 未经认证的人员可能访问会议功能及元数据。
fixed:
  - status: 已修复，仍需按厂商指南加固
  - status: 已修复，仍需按厂商指南加固
timeline:
  - date: 2026年12月2日
    title: Mitel 发布严重风险与在野利用警告
    body: "MISA-2026-0015 为两款产品提供临时加固措施，安全更新仍在开发。"
  - date: 2026年12月3日
    title: CERT-FR 扩展预警
    body: "此次更新将 MISA-2026-0015 加入 12 月 2 日关于较早 MiCollab AWV 入侵的预警。"
  - date: 2026年12月10日
    title: Mitel 扩大加固脚本的兼容范围
    body: 公告第 2.0 版更新了加固措施的适用范围。
  - date: 2026年12月17日
    title: Mitel 发布修复并披露 15 个漏洞编号
    body: 公告第 3.0 版公布修复版本并确认八个漏洞已遭利用。
  - date: 2026年12月18日
    title: CISA 将八个漏洞列入 KEV
    body: 美国联邦文职机构的处置期限是 12 月 21 日，其中七项要求取证分流。
checklist:
  - title: 限制暴露并获取厂商处置指南
    hint: 通过授权合作伙伴获取 KB000129466。限制不可信网络对相关服务的访问，并评估加固对会议、客户端或语音功能的影响。
  - title: 安装当前修复版本并应用加固
    hint: 升级到 MiCollab 10.3 HF1（10.3.0.105）或 MiVB SVI R2.1.0.9-06，按 KB000129466 应用额外加固并验证服务。若暂时无法升级，先采用适用于当前部署的厂商缓解措施。旧版加固基线不等同于修复。
  - title: 排查较早 MiCollab 入侵的指标
    hint: "CERT-FR 列出 15 条指标项，网络指标包括 204[.]76[.]203[.]204、204-76-203-204[.]sslip[.]io、hxxps://204[.]76[.]203[.]204/ 和 hxxps://204-76-203-204[.]sslip[.]io/。完整 Linux、Windows 产物、别名和 SHA-256 清单见 CERTFR-2026-ALE-018。单项匹配不能证明入侵；发现指标应保留证据并联系 CERT-FR。"
  - title: 调查此前的暴露并保存证据
    hint: 排查异常会议、账户活动、系统变更和意外网络连接。怀疑入侵时隔离系统、保存日志和相关证据，并联系事件响应团队。美国联邦文职机构应按照 CISA 指南为七项标记漏洞执行取证分流，并遵守 12 月 21 日处置期限。
sources:
  - name: Mitel MISA-2026-0015
  - name: CERT-FR 在野利用预警
  - name: Mitel 较早的 AWV 公告
  - name: CISA 已知遭利用漏洞目录
    says: 12 月 18 日加入八个漏洞，七项标记取证分流，处置期限为 12 月 21 日。
  - name: CISA BOD 26-04 取证分流指南
    says: 说明机构处理已标记漏洞时如何收集证据、遏制和升级响应。
---

Mitel 于 12 月 2 日首次报告 MiCollab 和 MiVB SVI 漏洞遭利用。12 月 10 日，Mitel 扩大了加固脚本的兼容范围。12 月 17 日，Mitel 公布 15 个漏洞的编号和补丁，确认其中八个已遭利用。MiVB SVI 在此次公告中受 CVE-2026-146868 影响，攻击需要经过认证。MiCollab 同时存在无需登录即可触发的漏洞，以及需要有效账号、管理员权限或本地访问的漏洞。停止支持的版本未纳入厂商评估。

12 月 18 日，CISA 将厂商确认已遭利用的八个漏洞列入 KEV，包括 CVE-2026-146857、CVE-2026-146859、CVE-2026-146868、CVE-2026-146879、CVE-2026-146888、CVE-2026-155111、CVE-2026-155112 和 CVE-2026-155117。CVE-2026-146879 是唯一未标记取证分流的漏洞。CISA 将这些漏洞是否用于勒索活动标为未知，未披露受害数量。

MiCollab 10.3 HF1（10.3.0.105）也包含早前 MISA-2026-0012 的修复。该早期公告的修复版本不能替代此次升级。CERT-FR 的指标来自早前的会议组件事件，不代表此次每个漏洞都留下相同迹象。升级后按 KB000129466 加固，也要调查升级前的暴露情况。
