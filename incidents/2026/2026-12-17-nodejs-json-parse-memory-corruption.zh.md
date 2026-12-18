---
title: Node.js 26.15.1 修复 JSON.parse 中的严重内存破坏漏洞
tags: [Node.js, V8, JSON]
summary: Node.js 26.15.1 修复了 V8 JSON 解析器中的 CVE-2026-143945。解析不可信 JSON 的应用可能崩溃，Node.js 项目已在测试中复现代码执行。升级 Node.js 26 后，应重新部署或重启全部受影响进程。
splash: Node.js 26.15.1 之前的 26.x，以及截至 27.0.0-alpha.0.3.0 的 Node.js 27 alpha。优先处理解析不可信 JSON 的服务。
wipe: 升级到 Node.js 26.15.1 或后续已修复版本。Node.js 27 alpha 应升级到 27.0.0-alpha.0.4.0 或更新版本。重建镜像并重启受影响服务。
inTheWildNote: Node.js 已在测试中复现代码执行。本次核对的来源未确认在野攻击。
cves:
  - name: V8 JSON 解析器释放后使用漏洞
    description: 解析格式错误的 JSON 可能破坏进程内存，导致崩溃，或在某些条件下导致代码执行。
fixed:
  - status: 已修复的 LTS 版本
  - status: 已修复的预发行版本
timeline:
  - date: 2026年12月17日
    title: Node.js 发布包含 V8 修复的 26.15.1
    body: 该常规版本包含从 V8 回移的修复。
  - date: 2026年12月17日 18:44 UTC
    title: OpenJS 发布 CVE-2026-143945
    body: Node.js 项目在版本发布后另行发布安全公告。CVE 记录评分为 9.8。
checklist:
  - title: 盘点生产环境和构建镜像中的运行时
    hint: 在各个已部署服务和容器内运行 node --version。除当前终端外，也检查后台进程和基础镜像。优先处理由应用代码或框架解析器处理不可信 JSON 的服务。
  - title: 升级并重建镜像，重启受影响进程
    hint: Node.js 26 升级到 26.15.1 或后续已修复版本。Node.js 27 alpha 升级到 27.0.0-alpha.0.4.0 或更新版本。更新基础镜像和固定版本，重建并发布镜像。重启所有进程后运行 node --version 复核。
  - title: 检查服务可用性并排查异常崩溃
    hint: 发布后检查服务健康状态。查看暴露期间应用、反向代理和进程管理器的日志，排查处理 JSON 的接口是否伴随异常退出。崩溃本身不能证明发生了代码执行或入侵。按事件响应流程处理可疑发现。
sources:
  - name: Node.js 项目安全公告
    says: 确认受影响分支、两个修复版本、代码执行复现情况、部署影响及升级建议。
  - name: Node.js 26.15.1 发布说明
    says: 记录 12 月 17 日发布的 LTS 版本，其中包含从 V8 回移的修复。
  - name: OpenJS CVE 记录
    says: 公布漏洞编号、Node.js 26 的受影响版本范围及 9.8 分的 CVSS 3.0 评分。
---

Node.js 项目确认，Node.js 26 内置的 V8 JSON 解析器存在释放后使用漏洞。如果攻击者可以提交由受影响进程解析的 JSON，服务就存在远程暴露风险。通过框架解析 JSON 请求正文的服务也在此范围内。捕获语法错误无法阻止内存破坏。项目团队在测试应用中复现了远程代码执行，结果取决于构建版本及部署方式，而崩溃风险不限于测试环境。厂商表示升级是唯一修复方式。不要依赖异常处理或反向代理。

Node.js 26.15.1 已纳入 V8 修复。除 CVE 记录所列的 26.x 版本范围外，Node.js 公告还列出修复后的预发行版本 `27.0.0-alpha.0.4.0`。Node.js 24 和 22 不受此漏洞影响。
