---
title: "恶意技能占据 skills.sh 排行榜前列，传播 Windows 凭据窃取程序"
tags: [skills.sh, Vercel, 供应链, Windows, 凭据窃取]
summary: "JFrog 发现 skills.sh 上数千个技能与传播 Windows 凭据窃取程序的活动有关。Vercel 已停止索引受影响的 Surge 来源。目录显示的安装量无法确定有多少人运行了恶意程序。"
splash: "在 Windows 或挂载了 Windows 驱动器的 Linux（包括 WSL）上运行受影响技能的编码助手用户。"
wipe: "移除相关技能，隔离可能受影响的主机。在干净设备上吊销会话、轮换密钥，并重建受影响的 Windows 系统。"
inTheWildNote: "JFrog 在公开列表中确认存在恶意技能。Vercel 确认采取了下架措施。"
timeline:
  - date: 2026年12月21日
    title: "JFrog 披露活动，Vercel 发布客户公告"
    body: "研究人员发现，攻击者通过 Surge 和 GitHub 分发恶意技能，多个副本出现在 skills.sh 排行榜上。"
  - date: 2026年12月22日
    title: "JFrog 报告部分列表和 GitHub 仓库已移除"
    body: "Vercel 停止索引受影响的 Surge 来源。JFrog 表示相关 GitHub 仓库和所有者账户已被移除，部分列表和 Surge 站点仍然可见。"
checklist:
  - title: "盘点并移除受影响的技能"
    hint: "检查编码助手的项目及用户技能目录，从安装命令或 Shell 历史记录核实来源。将完整主机名或 GitHub 所有者及仓库与 [JFrog 来源清单](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/#iocs)对照。仅凭技能名称或仓库后缀无法识别恶意副本。"
  - title: "遏制可能受影响的 Windows 系统"
    hint: "若在 Windows 或已挂载 Windows 驱动器的 Linux 上运行了匹配的技能，或无法排除其运行，断开主机的网络连接并保留证据。按 JFrog 的处置指引，使用可信介质重建受影响的 Windows 系统。JFrog 发现，所分析的 Windows 载荷在 macOS 和未挂载 Windows 驱动器的 Linux 上未运行。"
  - title: "在干净设备上吊销会话并保护账户"
    hint: "修改可能暴露的浏览器密码，吊销浏览器和游戏的活跃会话，并轮换设备可访问的 API 密钥及令牌。如果钱包扩展可能暴露，在干净设备上创建新钱包及助记词，然后转移剩余资金。"
sources:
  - name: "JFrog LeaderboardCoup 原始分析及检测指标清单"
    says: "记录恶意分发、统计数字变化、平台前提、检测清单及处置措施。"
  - name: "Vercel 关于 skills.sh 恶意技能列表的公告"
    says: "确认针对 Surge 来源采取的措施，并提供按平台区分的处置指引。"
---

JFrog 将此次活动命名为 LeaderboardCoup。恶意列表仿冒热门编码助手技能，并提示助手运行随附代码。如果在 Windows 或挂载 Windows 驱动器的 Linux（包括 WSL）上运行，样本可投递 Windows 信息窃取程序，目标包括浏览器凭据和会话 Cookie、钱包扩展数据及游戏会话。看到列表或安装技能本身不足以确认代码已执行。

JFrog 在 33 个 Surge 站点统计到 3,778 个条目，在 488 个 GitHub 仓库统计到 6,247 个技能。研究人员在其中 349 个仓库、共 4,628 个技能中验证了加载程序。另有 139 个仓库符合相同模式，但在研究人员验证前已被删除或转为私有。JFrog 认为目录报告的安装量不可信。实际执行恶意程序的设备数量仍未知。

Vercel 将受影响的 Surge 来源从 skills.sh 搜索和排行榜移除，并阻止其再被索引。JFrog 在 12 月 22 日报告，相关 GitHub 仓库已经被移除，Surge 站点仍在线。目录下架后，本地已安装的副本仍然存在。
