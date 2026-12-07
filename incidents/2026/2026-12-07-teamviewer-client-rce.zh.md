---
title: TeamViewer 修复覆盖多类客户端的严重远程代码执行漏洞链
tags: [TeamViewer, 远程访问, RCE]
summary: TeamViewer 披露影响 Remote、Tensor 和 ONE 的客户端漏洞链，CVSS 为 10.0。修复覆盖桌面、移动及旧版客户端。服务端限制新连接可降低风险，但不能替代更新。厂商称尚无被利用迹象，暂未公开技术细节。
splash: 受影响的 TeamViewer Remote、Tensor 和 ONE 客户端；厂商评分表明可经网络攻击，无需认证或用户交互。
wipe: 按客户端和平台安装对应修复版本；若无法立即更新，应停止相关应用和服务。
inTheWildNote: TeamViewer 称公告发布时尚无被利用迹象，技术细节暂未公开。
oneLiner: 客户端漏洞链可能允许攻击者经网络在设备上执行代码；厂商尚未公开具体技术机制。
cves:
- name: 严重客户端漏洞链
  description: TeamViewer 给出的 CVSS 3.1 向量为 AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H。漏洞链可能导致远程代码执行；公告暂未公开技术细节或完整的受影响版本范围。
fixed:
- product: Full Client、Host 和 Quick Support — Windows、Linux、macOS
- product: Portable — Windows
- product: Windows ARM Client
- product: Quick Support — Android
- product: Quick Support — iOS
- product: Host — Android
- product: Assist AR (Pilot) — Android
- product: Assist AR (Pilot) — iOS
- product: Assist AR Smartglasses — Android
- product: Android TeamViewerSDK
- product: 旧版 v15.64 Full Client、Host、Quick Support 和 Portable — Windows 7 和 8
- product: 旧版 v14.7 Full Client、Host 和 Quick Support — Windows、Linux、macOS
- product: 旧版 v13.2 Full Client、Host 和 Quick Support — Windows
- product: 旧版 v13.2 Full Client、Host 和 Quick Support — Linux
- product: 旧版 v13.2 Full Client、Host 和 Quick Support — macOS
timeline:
- date: 2026年12月7日
  title: 厂商披露漏洞链并公布修复版本
  body: 公告 TV-2026-1017 涉及 Remote、Tensor 和 ONE 客户端，提供桌面、移动、SDK 及所列旧版客户端的修复。厂商称尚无被利用迹象，计划在用户获得更新机会后公开技术细节。
- date: 2026年12月7日
  title: 服务端保护限制受影响设备接受新的连接伙伴
  body: TeamViewer 称受影响设备目前仅接受此前已成功连接过的伙伴；新的伙伴连接需要先更新设备。这是额外防护，不能替代客户端更新；公告未单独给出启用时间。
checklist:
- title: 清点并更新每一种已安装客户端
  hint: 从 TeamViewer Trust Center 打开 TV-2026-1017，按客户端名称、操作系统及版本线核对修复表。除了桌面主程序，还要覆盖 Host、Quick Support、Portable、ARM、Assist AR 和 SDK。厂商建议使用最新可用版本；部署后逐台核实实际安装版本。
- title: 使用对应的移动、SDK 及旧版更新渠道
  hint: Android 和 iOS 移动更新应使用公告指定的应用商店；Assist AR Smartglasses 提供下载，Android TeamViewerSDK 通过 Maven 源更新。旧版 v14.7 和 v13.2 的 Full Client 仅支持产品内更新，对应 Host 和 Quick Support 提供下载；Windows 7/8 的 v15.64 客户端也提供下载。使用公告链接，不要相信意外发来的更新消息。
- title: 无法立即更新时停止受影响应用和服务
  hint: TeamViewer 明确建议在完成更新前停止受影响设备上的相关应用和服务。通过既有终端管理工具确认已停止，重新启用前核实修复版本。服务端仅允许先前连接伙伴的限制不能替代这一措施，也不能证明终端安全。
- title: 核实部署并跟踪后续技术披露
  hint: 检查公告修订，并按厂商建议启用客户端自动更新。通过既有事件响应流程调查意外会话，但不要仅凭公告认定失陷。公告未给出攻击指标、利用细节或完整的受影响版本范围；尚无已报告利用不能保证今后不会遭攻击。
sources:
- name: TeamViewer 公告 TV-2026-1017
  says: 12 月 7 日原始公告列出 CVE-2026-125690、CVSS 10.0、全部客户端及平台修复版本、服务端伙伴限制、停止服务的临时措施、不受影响产品及尚无被利用迹象的判断。技术细节暂未公开。
---

TeamViewer 于 2026 年 12 月 7 日披露 **CVE-2026-125690**。其漏洞悬赏计划发现一条漏洞链，可能在 **TeamViewer Remote、Tensor 和 ONE** 使用的客户端中导致远程代码执行。厂商的 CVSS 3.1 向量表明攻击可经网络进行，无需权限或用户交互。公告尚未给出机制、完整的受影响版本范围或其他前提，不能据此认定每一种网络配置均同样可达。

厂商称尚无被利用迹象，据其所知，漏洞链在公告前未被公开。技术细节将等用户获得更新机会后再公布。漏洞严重程度及远程访问客户端的广泛部署支持优先修补，但所引材料没有在野攻击或受害者人数的证据。

上方修复表保留厂商针对不同平台和旧版客户端的独立版本。当前桌面 **15.84.7** 覆盖 Windows、Linux 和 macOS 的 Full Client、Host 和 Quick Support，以及 Windows 的 Portable 和 Windows ARM Client。移动客户端和 Android SDK 需要各自列出的版本。旧版 v13.2 的修复号因操作系统而异，不能把 Windows 版本号套用于 Linux 或 macOS。TeamViewer DEX、Frontline 和 Engage 明确不受影响。

TeamViewer 还启用了服务端预防措施：受影响设备仅接受此前已成功连接过的伙伴，新伙伴连接需要先更新设备。这可能解释新的连接为何被阻止，但不能修复客户端底层漏洞链，也不证明此前连接过的伙伴安全。应更新客户端；若必须等待，厂商建议停止受影响应用及服务，直到完成修补。
