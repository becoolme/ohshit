---
title: Cisco 确认 ASA 和 FTD 的 VPN 漏洞遭利用，同批另修复四项漏洞
tags:
- Cisco
- VPN
- 防火墙
summary: Cisco 确认受影响的 ASA 或 FTD VPN 监听服务遭利用，编号 CVE-2026-131524。12 月批次另修复四项独立的 SSL VPN 漏洞。请核对平台及已装版本，安装覆盖整批的修复，并排查既往失陷。
splash: 受影响的 ASA 或 FTD 必须可访问 SSL VPN，或启用了客户端服务的 IKEv2 远程访问 VPN。
wipe: 为设备安装适用的 Cisco 12 月批次修复并排查既往失陷。Cisco 未提供变通方案。
inTheWildNote: Cisco 和 CISA 确认本批次的 CVE-2026-131524 已遭利用。
cves:
- name: VPN 网页服务远程代码执行
  description: 可访问受影响 VPN 监听服务的远程未认证攻击者可能使设备崩溃，或以 root 权限执行代码。
- name: SSL VPN 身份验证绕过
  description: 受影响的远程访问 VPN 可能在未完成有效身份验证时建立连接。
- name: SSL VPN 登录取消
  description: 未认证远程攻击者可能中断另一用户尚未完成的登录。
- name: SSL VPN 登录劫持
  description: 攻击者可能接管另一用户正在进行的 VPN 登录。
- name: SSL VPN 用户名匹配缺陷
  description: 受影响的登录流程可能使攻击者接管另一用户待完成的 VPN 会话。
fixed:
- product: ASA 9.18 及更早版本
  status: 迁移到兼容的已修复版本
- product: ASA 9.20
  status: 12 月公告修复版本
- product: ASA 9.22
  status: 12 月公告修复版本
- product: ASA 9.23
  status: 迁移到兼容的已修复版本
- product: ASA 9.24
  status: 12 月公告修复版本
- product: FTD 7.2 及更早版本
  status: 迁移到兼容的已修复版本
- product: FTD 7.4
  status: 当前使用热修复。计划 2027 年 1 月发布 7.4.13
- product: FTD 7.6
  status: 当前使用热修复。计划 2027 年 1 月发布 7.6.11
- product: FTD 7.7
  status: 迁移到兼容的已修复版本
- product: FTD 10.0
  status: 迁移到兼容的已修复版本
- product: FTD 10.1（Secure Firewall 200 系列）
  status: 对应平台的热修复
- product: FTD 10.1（其他平台）
  status: 对应平台的热修复
timeline:
- date: 2026年11月
  title: Cisco 获悉漏洞已遭利用
  body: Cisco PSIRT 称在 11 月获悉 CVE-2026-131524 遭利用，未给出最早攻击日期。
- date: 2026年12月16日 16:00 UTC
  title: Cisco 发布 12 月 VPN 公告
  body: 一份公告涉及已遭利用的 VPN 监听服务漏洞，另一份覆盖四项独立的 SSL VPN 身份验证和登录漏洞。
- date: 2026年12月16日
  title: CISA 将 CVE-2026-131524 纳入 KEV
  body: 美国联邦机构整改期限为 12 月 19 日，目录要求对该漏洞开展取证分诊。
checklist:
- title: 识别可能暴露的 VPN 监听服务
  hint: 查看 show version 和 show running-config，核实远程访问 SSL VPN，或启用了客户端服务的 IKEv2。在 FMC 查看 Devices > VPN > Remote Access，在
    FDM 查看 Device > Remote Access VPN。在 Cisco Software Checker 中匹配设备型号和版本，并核实哪些监听服务可以访问。
- title: 安装与平台兼容且覆盖整批漏洞的修复
  hint: 根据 12 月 SSL VPN 公告的修复版本表，核实 FTD 设备对应的热修复，遵循 Cisco 升级指南。变更后核对已装版本和 VPN 运行情况。Cisco 未提供变通方案。设备无法运行已修复版本时，应迁移到受支持的设备或移除暴露。
- title: 排查修补前暴露的设备
  hint: 保全可取得的 VPN 认证、系统及配置日志，检查异常 VPN 会话、配置变化、服务崩溃或重载，并向 Cisco TAC 或事件响应团队报告异常。适用时遵循 CISA 取证分诊指引。软件更新本身无法处置既往失陷。
sources:
- name: Cisco VPN 网页服务安全公告
  says: 确认受影响的 VPN 功能及在野利用，链接较早的加固修复与 12 月升级建议。
- name: Cisco SSL VPN 同批公告
  says: 列出另外四个 CVE、身份验证前提、12 月升级目标和 Secure Access 处置。
- name: Cisco 12 月 16 日批次索引
  says: 归并两份公告并说明 12 月披露日期。
- name: Cisco 9 月加固公告
  says: 列出后来编号为 CVE-2026-131524 的漏洞此前的首批修复版本。
- name: CISA 已知遭利用漏洞目录
  says: 12 月 16 日收录 CVE-2026-131524，要求取证分诊，联邦机构截止日期为 12 月 19 日。
---

Cisco 于 12 月 16 日发布两份公告。**CVE-2026-131524** 影响启用了远程访问 SSL VPN，或启用了客户端服务的 IKEv2 远程访问 VPN 的受影响 ASA、FTD 软件。能访问相关监听服务的攻击者无需 VPN 账户即可触发设备崩溃，或以 root 权限执行代码。Cisco Secure FMC 不受该漏洞影响。Cisco 称在 11 月获悉漏洞已遭利用，公告未给出受害者数量。

同批另一份公告覆盖四项独立漏洞，影响使用 LDAP、RADIUS、本地认证等交互式认证隧道组的远程访问 SSL VPN。若 ASA、FTD 的所有隧道组（包括默认组）均采用证书认证，且已禁用 SCEP 注册，Cisco 将其排除在这四项漏洞的受影响范围外。Cisco 称已修复云端 Secure Access 的这四项问题，客户无需操作，且尚未发现这四项漏洞遭恶意利用。

表中依据 **12 月同批公告** 给出覆盖整批漏洞的修复。Cisco 称 9 月加固公告所列的首批修复版本已经修复 CVE-2026-131524，但尚未包含另外四项修复。Cisco 列出 ASA 9.19 和 FTD 7.3 的受影响构建，但 12 月修复表未列这两个分支。请通过 Cisco Software Checker 或 Cisco TAC 核实兼容的修复目标。10 月的 [ASA／FTD 重载事件](/zh/incidents/cisco-ssl-vpn-reload/) 涉及另一个漏洞。
