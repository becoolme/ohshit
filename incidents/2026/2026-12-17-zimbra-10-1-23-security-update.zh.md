---
title: "Zimbra 10.1.23 修复经典网页版脚本注入和邮箱委派授权绕过"
level: 3
date: 2026-12-17
tags: [zimbra, email, xss, authorization]
summary: >-
  Zimbra Collaboration 10.1.23 修复经典网页版的多项脚本注入漏洞，并移除了可能授予未授权访问权限的旧版邮箱委派处理程序。补丁也调整了现代网页版软件包的安装方式。
splash: "自行托管 Zimbra Collaboration 10.1 的管理员。"
wipe: "升级至 10.1.23，审计已有的 loginAs 授权，并按官方文档分阶段部署现代网页版和内容安全策略。"
inTheWild: unknown
inTheWildNote: "厂商和研究人员均未报告这两个 CVE 已被实际利用。"
cves:
  - id: CVE-2026-93648
    name: 经典日历存储型 XSS
    description: 收件人在已登录的经典网页版提出新的会议时间时，特制的组织者地址可触发脚本执行。
  - id: CVE-2026-137843
    name: 旧版邮箱委派授权绕过
    description: 具备目标邮箱操作权限的请求可向已有的本地账户授予持久的 loginAs 访问权限。
fixed:
  - { product: Zimbra Collaboration, branch: "10.1", version: "10.1.23" }
timeline:
  - date: 2026 年 12 月 17 日
    title: Zimbra 发布 10.1.23
    body: 此更新修复两个 CVE，并为现代界面 5.0.0 增加原生内容安全策略强制执行。
checklist:
  - title: 备份并为每个 Zimbra 节点打补丁
    hint: 采用受支持的 Red Hat 或 Ubuntu 安装流程。多节点部署从 LDAP 开始，随后按文档顺序更新 LDS、MTA、代理和邮箱节点。
  - title: 准备自定义现代网页版 Zimlet
    hint: 如需分阶段部署，先更新邮箱存储核心组件。重新构建自定义 Zimlet 或取得兼容版本后，再安装现代界面 5.0.0 和更新后的随附 Zimlet。
  - title: 恢复内容安全策略强制执行
    hint: 多节点安装按指南短暂关闭 CSP。迁移 Zimlet 后切换到仅报告模式，测试通过后启用强制执行。按指南重启代理，并检查配置了域级覆盖的域实际返回的响应头。
  - title: 审计并移除未授权邮箱委派
    hint: 将 LDAP 中已有的 loginAs 授权与已批准的委派记录比对，移除未授权条目。怀疑已被入侵时保留相关邮件和日志。仅修改密码或撤销会话无法移除这些授权。
  - title: 验证服务并跟踪待修复项
    hint: 检查节点版本、邮件收发、已部署的两种网页客户端和已迁移的 Zimlet。查阅 Zimbra 后续公告，跟踪研究中剩余问题的修复进度。
sources:
  - name: Zimbra 10.1.23 发布说明
    url: https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23#Security_Fixes
    says: 列出浏览器和委派相关修复，以及现代界面软件包的变更。
    primary: true
  - name: Zimbra 10.1.23 补丁安装指南
    url: https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation
    says: 说明各平台的补丁流程、多节点安装顺序、CSP 部署和自定义 Zimlet 处理。
    primary: true
  - name: Rapid7 日历和委派问题处置建议
    url: https://www.rapid7.com/blog/post/ve-calendar-forgery-and-stored-xss-in-zimbra-part-2/#remediation
    says: 确认两个 CVE 均在 10.1.23 修复，并解释为何需要单独审计已有的 loginAs 授权。
    primary: true
  - name: Rapid7 本地权限提升问题处置建议
    url: https://www.rapid7.com/blog/post/ve-zimbra-privilege-escalation-and-email-to-root-part-4/#remediation
    says: 说明仍需进一步修复的本地权限提升问题。
    primary: true
---

Zimbra 在 12 月 17 日发布的版本还修复了另一项严重存储型 XSS，涉及在经典网页版查看 HTML 邮件。厂商也列出了其他浏览器脚本注入、命令注入、管理员操作和随附依赖的修复。

Rapid7 表示，另外三项 iCalendar 问题仍无已确认的修复，补丁也未完全解决其另一份报告中的本地权限提升问题。这些本地问题需要事先拥有 Zimbra 服务账户级别的访问权限，应与本版本已修复的两个 CVE 分开跟踪。
