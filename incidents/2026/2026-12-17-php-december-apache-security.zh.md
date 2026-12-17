---
title: PHP 发布 Apache 模块 12 月安全更新
summary: PHP 12 月版本将两项 Apache 模块严重内存安全漏洞的修复回移到较早分支。PHP 8.6.1 已包含修复。请检查 Apache 实际加载的运行时版本。
splash: 优先检查通过 mod_php 嵌入 PHP 的 Apache 部署。
wipe: 按分支升级至 PHP 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1 或更高版本。重新加载 Apache 并核实模块版本。
inTheWildNote: PHP 公告未报告生产环境中的实际利用。
cves:
- name: Apache 模块释放后使用漏洞
  description: 影响通过 Apache 模块运行 PHP 并进行内部重定向的环境。
- name: Apache 模块内存损坏漏洞
  description: 影响通过 Apache 模块运行 PHP 且被包含脚本执行中止的场景。
fixed:
- product: PHP 8.2
- product: PHP 8.3
- product: PHP 8.4
- product: PHP 8.5
- product: PHP 8.6
timeline:
- date: '2026-12-03'
  title: PHP 8.6.1 包含修复
  body: PHP 变更日志显示，8.6 分支在此版本纳入修复。
- date: '2026-12-17'
  title: PHP 回移修复并发布安全公告
  body: PHP 在变更日志中列出 8.2 至 8.5 分支的修复版本。
checklist:
- title: 确认处理生产请求的 PHP 运行时
  hint: 检查每个 Apache 实例加载的模块及处理器配置，并盘点已部署的容器镜像或发行版软件包。命令行 PHP 版本可能与 Web 运行时不同。
- title: 安装修复版本并重新加载 Apache
  hint: 按 PHP 分支安装修复版本，或安装发行商明确回移了两项 CVE 修复的软件包。适用时重新部署构建后的镜像，重新加载或重启 Apache，并核实 Web 运行时版本及应用状态。
- title: 完成修补前降低暴露风险
  hint: 使用静态或 Apache 内置错误页，并检查继承的配置。条件允许时避免在同一进程中嵌套包含 PHP。迁移至 PHP-FPM 可避开受影响的模块。配置调整仅覆盖部分路径，仍应完成升级。
sources:
- name: PHP 8 变更日志
  says: 列出包含修复的各分支版本及发布日期。
- name: PHP CVE-2026-151113 公告
  says: 说明受影响的 Apache 模块及版本范围。
- name: PHP CVE-2026-150630 公告
  says: 说明另一项内存安全漏洞及修复版本。
---

PHP 12 月 17 日的更新为其 Apache 模块回移两项修复。CVE-2026-151113 是内部重定向期间的释放后使用漏洞，CVE-2026-150630 会在被包含脚本执行中止后造成内存损坏。PHP 团队将两项漏洞均评为严重，CVSS 4.0 评分均为 9.2。两项公告适用于 Apache 模块。PHP-FPM 不加载该模块，12 月版本还包含其他组件的独立修复。

修复版本为 8.2.37、8.3.38、8.4.29 和 8.5.14。PHP 变更日志显示，8.6.1 已于 12 月 3 日纳入两项修复。PHP 团队的公开公告未报告生产环境中的实际利用。

确认各 Apache 实例实际处理请求的 PHP 运行时。安装修复版本或明确纳入两项修复的发行版更新。重新构建受影响的容器镜像并替换现有实例。按软件包要求重新加载或重启 Apache，核实实际服务请求的运行时版本和应用运行状态。
