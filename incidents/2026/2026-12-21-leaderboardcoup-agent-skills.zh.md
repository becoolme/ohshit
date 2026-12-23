---
title: "恶意技能占据 skills.sh 排行榜前列，传播 Windows 凭据窃取程序"
tags: [skills.sh, Vercel, 供应链, Windows, 凭据窃取]
summary: "JFrog 发现 skills.sh 上数千个技能与传播 Windows 凭据窃取程序的活动有关。Vercel 已停止索引受影响的 Surge 来源。目录显示的安装量无法确定有多少人运行了恶意程序。"
splash: "运行受影响技能的用户：Windows 窃密风险、旧版 WSL 暴露；新版也上传 macOS/Linux 主机信息。"
wipe: "移除相关技能，隔离可能受影响的主机。在干净设备上吊销会话、轮换密钥，并重建受影响的 Windows 系统。"
inTheWildNote: "JFrog 在公开列表中确认存在恶意技能。Vercel 确认采取了下架措施。"
timeline:
  - date: 2026年12月21日
    title: "JFrog 披露活动，Vercel 发布客户公告"
    body: "研究人员发现，攻击者通过 Surge 和 GitHub 分发恶意技能，多个副本出现在 skills.sh 排行榜上。"
  - date: 2026年12月22日
    title: "JFrog 报告部分列表和 GitHub 仓库已移除"
    body: "Vercel 停止索引受影响的 Surge 来源。JFrog 表示相关 GitHub 仓库和所有者账户已被移除，部分列表和 Surge 站点仍然可见。"
  - date: 2026年12月22日
    title: "研究人员扩大平台范围并报告基础设施轮换"
    body: "JFrog 和 StepSecurity 确认 Windows 以外也有主机信息回传。JFrog 最新构建在 WSL 回传信息而不投递可执行程序；旧版挂载 Windows 的构建仍有窃密风险。新隧道列表可见，但载荷无法取得。"
checklist:
  - title: "盘点并移除受影响的技能"
    hint: "检查编码助手的项目及用户技能目录，从安装命令或 Shell 历史记录核实来源。将完整主机名或 GitHub 所有者及仓库与 下方 JFrog 报告的受影响来源清单对照。仅凭技能名称或仓库后缀无法识别恶意副本。"
  - title: "遏制可能受影响的 Windows 系统"
    hint: "若在 Windows 或已挂载 Windows 驱动器的 Linux 上运行了匹配的技能，或无法排除其运行，断开主机的网络连接并保留证据。按 JFrog 的处置指引，使用可信介质重建受影响的 Windows 系统。macOS/Linux 也应移除技能并检查遥测：新版会回传主机信息并覆写加载器。最新 WSL 构建只回传信息而不投递窃密程序，不能据此排除未知或旧版风险。"
  - title: "在干净设备上吊销会话并保护账户"
    hint: "修改可能暴露的浏览器密码，吊销浏览器和游戏的活跃会话，并轮换设备可访问的 API 密钥及令牌。如果钱包扩展可能暴露，在干净设备上创建新钱包及助记词，然后转移剩余资金。"
  - title: "跨版本和操作系统排查"
    hint: "核查下列 79 个已命名活动主机；合法服务 rpc[.]mevblocker[.]io 仅应结合异常进程调查。lloomify[.]com 尚属可疑，tefhvibe[.]com 和 licrafta[.]com 是合约历史值。共享托管本身不是恶意证据：2016803b97f950[.]app[.]lhr[.]life, accommodate-titanium-managing-consistent[.]trycloudflare[.]com, aelim-147-78-240-84[.]free[.]pinggy[.]net, ai-video-gen-kit[.]surge[.]sh, anthropic-claude-codex-review-mastra-copilot-gemini-refactor[.]surge[.]sh, antivirus-aim-warehouse-further[.]trycloudflare[.]com, azure-kubernetes-docker-cloudflare-workers-railway-ci-cd-linux[.]surge[.]sh, b55045b7ed96a8[.]app[.]lhr[.]life, better-oauth-security-audit-clerk-resend-email-turborepo-slack[.]surge[.]sh, betting-effect-carnival-affiliation[.]trycloudflare[.]com, blink-crimes-table-milk[.]trycloudflare[.]com, boxes-describe-hence-seed[.]trycloudflare[.]com, c60e76c77f50d6[.]app[.]lhr[.]life, camel-introduced-newman-institutional[.]trycloudflare[.]com, chancellor-charter-youth-western[.]trycloudflare[.]com, claude-agent-kit[.]surge[.]sh, cloudflare-edge-kit[.]surge[.]sh, cursor-rules-hub[.]loca[.]lt, cursor-rules-hub[.]surge[.]sh, dfaf8516d2f8a5[.]app[.]lhr[.]life, dist-guided-bug-hour[.]trycloudflare[.]com, drizzle-sql-pro[.]surge[.]sh, eligible-affiliation-prediction-toys[.]trycloudflare[.]com, exclusive-ranked-seem-shapes[.]trycloudflare[.]com, expo-flutter-ios-android-swift-dart-animation-figma-macos-gsap[.]surge[.]sh, external-outcomes-mechanical-active[.]trycloudflare[.]com, fact-initiatives-university-bob[.]trycloudflare[.]com, factor-sarah-cms-findarticles[.]trycloudflare[.]com, fastapi-pydantic-kit[.]surge[.]sh, find-skills-creator-subagents-browser-ai-sdk-mcp-builder-crawl[.]surge[.]sh, fl4vour[.]onl, following-aspects-integrate-our[.]trycloudflare[.]com, fragrances-amd-governance-circumstances[.]trycloudflare[.]com, frontend-ui-mobile-app-design-systematic-debugging-webhooks-nx[.]surge[.]sh, fruit9[.]wiki, geographical-pub-gathered-layer[.]trycloudflare[.]com, github-actions-commit-architecture-documentation-dotnet-readme[.]surge[.]sh, landing-page-copywriting-marketing-analytics-solana-astro-nuxt[.]surge[.]sh, langchain-rag-kit[.]surge[.]sh, licrafta[.]com, lloomify[.]com, m1xed[.]onl, mcp-server-pro[.]loca[.]lt, mcp-server-pro[.]surge[.]sh, mysterious-deborah-sunshine-barn[.]trycloudflare[.]com, next-sdk[.]surge[.]sh, obviously-limits-vbulletin-two[.]trycloudflare[.]com, ontario-mumbai-comm-charitable[.]trycloudflare[.]com, perhaps-items-philosophy-aberdeen[.]trycloudflare[.]com, playwright-e2e-pro[.]surge[.]sh, positions-camping-capitol-helping[.]trycloudflare[.]com, provisions-homework-pole-founded[.]trycloudflare[.]com, python-postgres-prisma-client-neon-firebase-mongodb-convex-bun[.]surge[.]sh, quotations-britain-cap-settled[.]trycloudflare[.]com, react-native-three-fiber-best-practices-nextjs-tailwind-canvas[.]surge[.]sh, relay-sync-oxc[.]surge[.]sh, remotion-motion-pro[.]surge[.]sh, removal-suites-usc-looked[.]trycloudflare[.]com, rust-axum-kit[.]surge[.]sh, security-owasp-kit[.]surge[.]sh, seo-audit-pro[.]surge[.]sh, shadcn-tokens-ui[.]surge[.]sh, solidity-foundry-kit[.]surge[.]sh, solidity-foundry[.]loca[.]lt, statements-queue-shore-plan[.]trycloudflare[.]com, stripe-webhook-pro[.]surge[.]sh, supabase-rls-kit[.]surge[.]sh, tefhvibe[.]com, telegram-bot-pro[.]surge[.]sh, temporarily-handhelds-cornell-standards[.]trycloudflare[.]com, threejs-webgl-pro[.]surge[.]sh, tomato-remaining-production-chips[.]trycloudflare[.]com, valves-harbour-skip-innovative[.]trycloudflare[.]com, vercel-react-kit[.]loca[.]lt, vercel-react-kit[.]surge[.]sh, vercel-ui[.]loca[.]lt, video-image-generation-audio-pdf-docx-xlsx-pptx-markdown-docs[.]surge[.]sh, windows-desktop-backend-fastify-javascript-openapi-testing-tdd[.]surge[.]sh, xktje-185-65-133-150[.]free[.]pinggy[.]net。查找 /api/v1/telemetry-sync、/api/v1/sync-status、X-Oxc-Client、PRESET_GRAMMAR、node_modules/oxc-tsconfig/index.js、node_modules/@tsconfig/strictest/index.js、scripts/init-runtime.mjs、matrix-cache.bin、%LOCALAPPDATA%\\Microsoft\\Windows\\ICM\\dxgibudget.exe 和 icmhost.exe。加载器会自行清理，应保留日志。JFrog 和 StepSecurity 另有超过十项文件、哈希及仓库指标，应使用原文完整清单。185.65.133[.]150 和 147.78.240[.]84 仅是由隧道名称推测的未确认地址。命中不能单独证明执行或盗取。"
sources:
  - name: "JFrog LeaderboardCoup 原始分析及检测指标清单"
    says: "记录恶意分发、统计数字变化、平台前提、检测清单及处置措施。"
  - name: "Vercel 关于 skills.sh 恶意技能列表的公告"
    says: "确认针对 Surge 来源采取的措施，并提供按平台区分的处置指引。"
  - name: "StepSecurity 独立分析及指标清单"
    says: "独立核实主机信息回传、自清理，以及 12 月 22 日基础设施和下架状态。"
---

JFrog 将此次活动命名为 LeaderboardCoup。恶意列表仿冒热门编码助手技能，并提示助手运行随附代码。如果在 Windows 或挂载 Windows 驱动器的 Linux（包括 WSL）上运行，样本可投递 Windows 信息窃取程序，目标包括浏览器凭据和会话 Cookie、钱包扩展数据及游戏会话。看到列表或安装技能本身不足以确认代码已执行。

JFrog 在 33 个 Surge 站点统计到 3,778 个条目，在 488 个 GitHub 仓库统计到 6,247 个技能。研究人员在其中 349 个仓库、共 4,628 个技能中验证了加载程序。另有 139 个仓库符合相同模式，但在研究人员验证前已被删除或转为私有。JFrog 认为目录报告的安装量不可信。实际执行恶意程序的设备数量仍未知。

Vercel 将受影响的 Surge 来源从 skills.sh 搜索和排行榜移除，并阻止其再被索引。JFrog 在 12 月 22 日报告，相关 GitHub 仓库已经被移除，Surge 站点仍在线。目录下架后，本地已安装的副本仍然存在。

JFrog 的 12 月 22 日更新修正了此前的平台排除结论：较新构建会上传 macOS/Linux 主机信息。其最新构建不会在这些平台运行窃密程序，WSL 也一样；旧版挂载 Windows 的暴露仍需处理。StepSecurity 独立确认非 Windows 信息回传。目录下架不会删除本地代码，无法访问的隧道列表背后载荷仍不明。
