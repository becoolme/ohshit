---
title: PHP 12 月安全更新修复 Apache 模块和 shell 转义漏洞
summary: PHP 12 月更新修复 Apache 模块的两项内存安全漏洞，以及旧式多字节字符集下可导致命令注入的 shell 转义漏洞。五个分支均已发布补丁。
splash: 优先检查 mod_php 部署，以及使用旧式多字节编码并将请求数据传给 shell 的应用。
wipe: 按分支升级至 PHP 8.2.37、8.3.38、8.4.29、8.5.14 或 8.6.1，重启相关服务并核实实际处理请求的版本。
inTheWildNote: PHP 公告未报告生产环境中的实际利用。
cves:
- name: Apache 模块释放后使用漏洞
  description: 影响通过 Apache 模块运行 PHP 并进行内部重定向的环境。
- name: Apache 模块内存损坏漏洞
  description: 影响通过 Apache 模块运行 PHP 且被包含脚本执行中止的场景。
- name: 旧式多字节字符集下的 shell 转义绕过
  description: 当请求可控数据进入受影响的 shell 调用，且 PHP 或 shell 使用特定旧式多字节编码时，可能以 PHP 进程权限执行命令。
fixed:
- product: PHP 8.2
- product: PHP 8.3
- product: PHP 8.4
- product: PHP 8.5
- product: PHP 8.6
timeline:
- date: '2026-12-17'
  title: PHP 发布 12 月安全更新并更正 8.6.1 日期
  body: PHP 在五个分支发布补丁，并将 8.6.1 的变更日志日期从 12 月 3 日更正为 12 月 17 日。
checklist:
- title: 确认处理生产请求的 PHP 运行时
  hint: 检查每个 Apache 实例加载的模块及处理器配置，并盘点已部署的容器镜像或发行版软件包。命令行 PHP 版本可能与 Web 运行时不同。
- title: 安装修复版本并重新加载 Apache
  hint: 按 PHP 分支安装修复版本，或安装发行商明确纳入适用修复的软件包。适用时重新部署构建后的镜像，重新加载或重启 Apache，并核实 Web 运行时版本及应用状态。
- title: 完成修补前降低暴露风险
  hint: 使用静态或 Apache 内置错误页，并检查继承的配置。条件允许时避免在同一进程中嵌套包含 PHP。迁移至 PHP-FPM 可避开受影响的模块。配置调整仅覆盖部分路径，仍应完成升级。
- title: 审计从请求到 shell 的调用链
  hint: 检查 mail() 的附加参数和其他命令调用。将 PHP 与 shell 的区域设置统一为 C 或 UTF-8，避免把请求数据传给 shell，优先使用直接接收参数数组且不启动 shell 的 API。使用双字节 ANSI 代码页的 Windows 主机还应拒绝将无效 UTF-8 请求数据用于命令。可将 mail.force_extra_parameters 设为管理员控制的固定值，以消除相应的输入路径。
sources:
- name: PHP 8 变更日志
  says: 列出包含修复的各分支版本及发布日期。
- name: PHP CVE-2026-151113 公告
  says: 说明受影响的 Apache 模块及版本范围。
- name: PHP CVE-2026-150630 公告
  says: 说明另一项内存安全漏洞及修复版本。
- name: PHP 8.6.1 发布日期更正
  says: 维护者将 8.6.1 的变更日志日期更正为 12 月 17 日。
- name: PHP CVE-2026-128988 公告
  says: 说明字符集和输入前提、五个修复版本及缓解措施。
---

PHP 12 月 17 日的更新修复其 Apache 模块的两项漏洞。CVE-2026-151113 是内部重定向期间的释放后使用漏洞，CVE-2026-150630 会在被包含脚本执行中止后造成内存损坏。PHP 团队将两项漏洞均评为严重，CVSS 4.0 评分均为 9.2。两项内存安全漏洞适用于 Apache 模块，PHP-FPM 不加载该模块。

CVE-2026-128988 还可能影响其他部署方式。该漏洞需要请求可控数据进入受影响的 shell 调用，且 PHP 或 shell 使用受影响的旧式多字节编码。PHP 公告称，升级后部分 PHP 与 shell 字符集不一致的环境仍需审查。五个修复版本均于 12 月 17 日发布，维护者已更正 8.6.1 此前显示的 12 月 3 日日期。PHP 公开公告未报告实际利用。

确认各 Apache 实例实际处理请求的 PHP 运行时。安装修复版本或明确纳入适用修复的发行版更新。重新构建受影响的容器镜像并替换现有实例。按软件包要求重新加载或重启 Apache，核实实际服务请求的运行时版本和应用运行状态。
