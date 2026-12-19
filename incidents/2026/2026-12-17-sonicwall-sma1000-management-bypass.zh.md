---
title: SonicWall 修复 SMA 1000 管理接口的严重认证绕过漏洞
tags: [SonicWall, VPN, 边缘设备, 认证]
summary: SonicWall 修复了 SMA 1000 管理 API 中可导致配置泄露和未授权变更的漏洞。如果 SSH 也可访问，底层操作系统也可能受到影响。SonicWall 报告称发现疑似利用尝试。
splash: 涉及运行受影响 12.4.x 固件且管理接口可访问的 SMA 1000 6210、7210 和 8200v 型号。
wipe: 安装 12.4.3-04052 平台热修复或更新版本。在上游限制管理和 SSH 访问，并检查日志与配置变更。
inTheWildNote: SonicWall 报告了疑似利用尝试，尚未确认有客户设备被成功入侵。
cves:
  - name: SMA 1000 管理 API 认证绕过
    description: 能访问管理接口的一方无需认证即可读取配置和修改安全设置。如果 SSH 也可访问，底层操作系统可能被接管。
fixed:
  - status: 平台热修复
timeline:
  - date: 2026 年 12 月 17 日
    title: SonicWall 披露漏洞并提供热修复
    body: 厂商发布 SNWLID-2026-0024 和 CVE 记录。
  - date: 2026 年 12 月 18 日
    title: NHS England 警告存在疑似利用
    body: NHS 通报转述 SonicWall 所报告的疑似尝试，并敦促安装补丁。
checklist:
  - title: 为每台受影响的设备打补丁
    hint: 记录当前固件并备份配置。从 MySonicWall 安装 12.4.3-04052 或更新的受支持版本，重启后核对设备显示的固件版本和服务状态。
  - title: 在上游设备限制管理和 SSH 访问
    hint: 仅允许可信管理网络访问 TCP 8443。不需要 SSH 时阻断 TCP 22，否则只允许已批准的管理员地址。打补丁期间保留这些限制。
  - title: 检查管理活动和配置
    hint: 检查没有对应登录记录的成功管理 API 请求、异常的配置导出、无法解释的 SSH 设置或允许主机清单变更、未知授权密钥、异常的 SSH 或 root 登录，以及新增账户、计划任务或启动脚本。对管理接口曾可从不可信网络访问的设备，检查集中保存的日志以及设备本地记录。与已批准的操作比对，单独命中不能证明已被入侵。
  - title: 调查无法解释的变更
    hint: 清理前保留日志和设备状态。按事件响应流程轮换可能暴露的凭据和密钥，并检查相连的认证和日志系统。
sources:
  - name: SonicWall PSIRT SNWLID-2026-0024
    says: 列出平台热修复、缓解措施和疑似利用情况。
  - name: SonicWall CNA CVE 记录
    says: 说明利用前提、受影响版本，以及对配置和操作系统的潜在影响。
  - name: NHS England CC-4927
    says: 转述 SonicWall 的疑似利用声明并列出受影响的型号。
  - name: Ostorlab 防御分析
    says: 核对修复版本、访问限制和可疑入侵的排查步骤。
---

所列型号受影响的固件包括 12.4.3-03670 平台热修复及更早的 12.4.x 版本。SonicWall 称 12.5.x 分支不受影响。认证绕过的前提是管理接口可访问，接管操作系统还取决于 SSH 是否可访问。SonicWall 披露了疑似利用尝试，尚未确认客户设备被成功入侵。即使管理接口已受限，也应更新受影响设备。
