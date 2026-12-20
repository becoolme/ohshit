---
title: Fork PR 攻击导致 Gemini CLI 的 CI 凭据及 Genesis 私有仓库数据暴露
summary: 研究人员将 11 个仓库的 20 个拉取请求关联至同一行动。两个 GitHub Actions 任务发布了含敏感数据的加密构建产物，七个预览环境传出了加密数据。Node.js 确认其网站预览未泄露机密。
splash: CI 使用凭据运行了受影响 fork 代码的仓库维护者，以及受影响的预览构建运营方。
wipe: 撤销暴露凭据，删除公开产物及不可信缓存，并将 fork 构建与机密隔离。
inTheWildNote: 研究人员确认代码在两个 CI 任务及七个预览环境运行。
timeline:
- date: 2026年12月18日 19:31 UTC
  title: Gemini CLI 的 CI 发布加密构建产物
  body: SafeDep 报告称产物包含 Gemini API 密钥，建议按密钥失陷处置。
- date: 2026年12月19日 13:25 UTC
  title: Genesis 的 CI 发布加密构建产物
  body: SafeDep 报告收集到私有仓库内容和凭据的名称及长度，其分析未发现凭据值被收集。
- date: 2026年12月19日 15:07–17:51 UTC
  title: 七个预览环境传出加密数据
  body: SafeDep 观察到 Supabase、Excalidraw、tRPC、MUI、Chakra UI、nodejs.org 和 Strapi 的预览环境传出数据，未能确认传出的数据包含机密。
- date: 2026年12月19日
  title: SafeDep 发布调查
  body: 研究人员确认代码在九个项目运行，另有两个项目的工作流未启动。
- date: 2026年12月20日
  title: Node.js 网站团队确认未有机密暴露
  body: 团队称预览环境仅含公开数据和构建配置。SafeDep 据此更新了报告。
checklist:
- title: 撤销暴露凭据并核查使用记录
  hint: Gemini CLI 应撤销并替换 GEMINI_API_KEY，核查 12 月 18 日 17:52 UTC 起的使用活动，并预防性轮换 GEMINI_CLI_ROBOT_GITHUB_PAT。Genesis 应轮换 GENESIS_REPO_CONTENTS_READ_ONLY_ACCESS_TOKEN和该任务可访问的其他凭据，并审计私有仓库活动。
- title: 处置构建产物及缓存
  hint: 在内部保存日志副本及相关元数据。删除公开构建产物 17259817580 和 17312125460，并在保存证据后移除受影响的 Gemini CLI 运行日志。核查相关运行和缓存，在发布或重新执行可信构建前隔离不可信条目。
- title: 核查受影响预览构建的权限
  hint: 识别受影响任务可用的项目、平台和云凭据，撤销和轮换有风险的凭据，审查访问及部署日志。在审计记录中查找 massimotest2028 账户，并与研究人员公布的指标关联核查。单个命中不能证明存在数据暴露。
- title: 隔离 fork 自动化与特权任务
  hint: 在隔离、只读且无机密的运行环境中执行不可信 fork 代码。将预览凭据和缓存与生产环境分开。可以访问敏感资源的 fork 构建须先审核，并验证可信任务不会执行未经批准的 fork 代码。
sources:
- name: SafeDep 原始调查
  says: 记录受影响的 CI 任务、公开构建产物、预览数据传输、未成功的尝试及防护措施。
- name: Node.js 网站团队调查回应
  says: 确认网站预览仅含公开数据，未暴露机密。SafeDep 确认已更正。
- name: Corgea 跨仓库原始分析
  says: 记录涉及 11 个仓库的 20 个拉取请求，并比较 CI 和预览构建的暴露范围。
---

两个受影响的 GitHub Actions 任务在可访问仓库凭据或私有内容的环境中运行了 fork 代码。SafeDep 报告称 Gemini CLI 任务公开了加密的 API 密钥，Genesis 任务公开了加密的私有仓库内容及凭据元数据。另一起针对 Gemini CLI 可信构建缓存的写入尝试是否成功，尚未核实。

SafeDep 记录到六个 Vercel 预览及一个 Netlify 预览传出加密数据，未能核实其内容。Node.js 网站团队确认其预览未暴露机密。其他项目的预览凭据是否暴露、是否存在整个平台层面的影响，以及凭据撤销和产物移除情况仍未确认。另有两个项目的工作流未启动。现有证据涉及仓库自动化及预览构建。Gemini CLI 的 CVE-2026-85259 工单分流公告涉及另一入口。
