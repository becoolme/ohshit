---
title: Citrix 修复十二月 NetScaler 设备、SVM 及 Console 共 14 个漏洞
tags:
- Citrix
- NetScaler
- VPN
- 身份验证
summary: Citrix 两份公告修复 14 个 NetScaler 漏洞，其中 6 个严重。SVM 登录绕过及 Gateway／AAA、LB／CS、Console 潜在代码执行各有前提；核心报文处理漏洞影响默认 ADC／Gateway。应按产品安装对应修复构建，尚未确立在野利用。
splash: 客户自管的 NetScaler ADC、Gateway、SVM 及 Console／Agent；SPA Hybrid 使用的 NetScaler 实例也需升级设备。
wipe: 按发布线更新 ADC／Gateway 及 SVM 的十二月构建，单独将 Console 升级至 14.1-74.36 或更高版本，并逐节点验证。
inTheWildNote: CERT-EU 于 12 月 10 日称未见公开利用报告；本文未核实到真实攻击。
cves:
- name: SVM 身份验证绕过
  description: 未认证访问 SVM 受限资源，需要能访问 SVM 管理 IP；厂商 CVSS4 向量标为相邻网络攻击。
- name: Gateway 及 AAA 内存溢出
  description: 可能导致 RCE／拒绝服务，需要 Gateway（SSL VPN、ICA Proxy、CVPN 或 RDP Proxy）或 AAA 虚拟服务器。
- name: LB／CS 等流量溢出
  description: 可能导致 RCE／拒绝服务，需要 LB／CS、权威 ADNS 服务，或启用 SIP／RTSP ALG 的 LSN。
- name: 特定功能数据路径内存安全
  description: LSN、有状态 NAT64、IPIP／GRE／VXLAN／Geneve 隧道、DHCP 客户端（默认关闭）、LLDP、SASP／WLM、HA 或集群非默认流量域中的 IPv6 源 netprofile 可能引出 RCE、信息泄露或拒绝服务。
- name: 动态路由内存安全
  description: 拒绝服务需要配置动态路由邻居：OSPFv3、明文认证 IS-IS 或 MD5 认证 RIP。
- name: TLS／DTLS 处理溢出
  description: 影响已配置 SSL／DTLS 处理的拒绝服务；厂商还列出 SSL 拦截、加密密钥表达式及 ICA 请求策略。
- name: GSLB 内存破坏
  description: 需要全局服务器负载均衡及已配置的 GSLB site。
- name: HTTP 流量内存破坏及走私
  description: 请求不同步及拒绝服务涉及相应 HTTP／SSL／TCP／HTTP_QUIC 的 LB、CS 或 VPN 虚拟服务器；应核对厂商完整服务类型列表。
- name: 高级策略及 WASM 内存破坏
  description: 拒绝服务需要表达式高级策略或 WASM 模块绑定到全局或承载流量的虚拟服务器。
- name: 应用防火墙／API 检查内存破坏
  description: 拒绝服务需要绑定 AppFW／API-Security 配置，启用受影响 XML、multipart、内容类型推断、正文签名、无会话 URL 闭合、gRPC 或 OpenAPI 防护。
- name: 核心报文处理越界读取
  description: 默认 ADC／Gateway 的 IPv6／ICMP／L3 处理可能泄露信息或导致拒绝服务；不需额外功能，管理及数据路径均受影响。
- name: 设备管理权限提升
  description: 低权限攻击者需要访问 NSIP／CLIP／SNIP 管理接口。
- name: Console／Agent 内存溢出
  description: 可能导致 RCE 或拒绝服务，需要访问 NetScaler Console IP；厂商向量标为无需权限、相邻网络攻击。
- name: Console／Agent 提权至 root
  description: 可访问 Console IP 的低权限用户可能利用注入漏洞提权至 root。
fixed:
- product: NetScaler ADC / Gateway 14.1
- product: NetScaler ADC / Gateway 13.1
- product: NetScaler ADC 14.1-FIPS
- product: NetScaler ADC 13.1-FIPS / 13.1-NDcPP
- product: NetScaler SVM 14.1
- product: NetScaler SVM 13.1
- product: NetScaler Console 14.1
timeline:
- date: 2026年12月10日
  title: Citrix 发布两份十二月 NetScaler 公告
  body: CTX697390 涉及 12 个 ADC／Gateway／SVM CVE，CTX697402 另列两个 Console／Agent CVE；两份变更记录均将此日列为首次发布。
- date: 2026年12月10日
  title: CERT-EU 要求尽快升级设备
  body: 其公告覆盖 CTX697390 的 12 个漏洞，其中 4 个严重；称当时未见公开利用或尝试报告，建议优先升级互联网暴露设备，并避免管理接口暴露在互联网上。
checklist:
- title: 清点每台设备、SVM 及 Console 组件
  hint: 记录型号、运行构建、发布线、FIPS／NDcPP 状态、全部 HA／集群节点、SVM 管理及 Console／Agent 部署，使用修复构建表中的七项产品记录。升级 ADC／Gateway 不能证明 SVM 或 Console 已修复。CTX697402 涉及 Agent，但只给出 Console 修复构建；应通过 Citrix 支持取得适用 Agent 更新步骤，不要杜撰单独版本。
- title: 安装对应修复构建并核实实际运行版本
  hint: 使用官方产品升级流程及自身维护／回退计划。ADC／Gateway 为 14.1-73.64 或 13.1-64.43，ADC 14.1-FIPS 为 14.1-73.64 FIPS，ADC 13.1-FIPS／NDcPP 为 13.1-37.296；SVM 为 14.1-73.64 或 13.1-64.43；Console 为 14.1-74.36。对应所列发布线的后续构建也可使用。重启后逐一核对受影响节点／组件，并测试 Gateway／AAA、负载均衡流量及 Console 管理。不要在 FIPS／NDcPP 部署安装普通镜像。
- title: 核对功能前提，但不要排除默认部署
  hint: 检查 ns.conf 中的 add vpn vserver、add authentication vserver、LB／CS、ADNS、LSN／SIP／RTSP ALG、隧道／NAT64、DHCP／LLDP、SASP／WLM、HA、集群 IPv6 netprofile、SSL／DTLS、GSLB、高级表达式／WASM 及 AppFW／API 配置。使用 CTX697390 逐 CVE 的配置示例；动态路由还需检查 /nsconfig/ZebOS.conf。CVE-2026-141120 不需额外配置，缺少可选功能不代表设备不受影响。
- title: 限制管理访问，保留异常证据
  hint: 将 SVM 管理 IP、NSIP／CLIP／SNIP 管理访问及 Console IP 限制于可信管理网络；CERT-EU 要求不要把管理接口暴露在互联网上。这可限制部分路径，不能修复流量平面漏洞。保留崩溃、重启及访问记录，通过 Citrix 支持升级处理无法解释的活动。所引公告没有活动专用 IoC 或已确认受害者；异常崩溃本身不能证明利用。
sources:
- name: Citrix 十二月设备／SVM 公告 CTX697390
  says: 完整 12 CVE 厂商矩阵、CVSS4 分数、功能检查，以及包含独立 FIPS 和 SVM 构建的六条受影响／修复产品行；说明客户自管及 SPA Hybrid 范围，12 月 10 日首次发布。
- name: Citrix 十二月 Console 公告 CTX697402
  says: 两个 Console／Agent CVE、相邻网络及权限要求、Console 14.1-74.36 修复构建；没有另列 Agent 数字版本，12 月 10 日首次发布。
- name: CERT-EU 十二月 NetScaler 公告 2026-027
  says: 只覆盖设备／SVM 公告的 12 个 CVE，其中 4 个严重；12 月 10 日称未见公开攻击报告，要求尽快更新并隔离管理接口。逐 CVE 前提以厂商原文为准。
---

Citrix 12 月 10 日发布批次的两份公告共列 **14 个 CVE**：ADC／Gateway／SVM 12 个，Console／Agent 另有 2 个；其中 6 个 CVSS4 分数达到严重级别。这是独立于[十一月 NetScaler 修复](/zh/incidents/netscaler-november-security/)的新批次，涉及主流互联网基础设施及管理平面，评为 L3。来源没有确立在野利用或受害者数量。

多数漏洞需要特定功能配置或管理接口可达，逐 CVE 已列明。Gateway／AAA 及 LB／CS 内存漏洞可能导致远程代码执行，Console 两项问题则区分未认证内存破坏与低权限提权至 root。**CVE-2026-141120 影响默认 ADC／Gateway 报文处理路径，不需可选功能**，但厂商对该 CVE 描述的是信息泄露及拒绝服务，而非代码执行；不能套用其他行的前提或后果。

公告覆盖客户自管部署，包括 Secure Private Access Hybrid 中的 NetScaler 实例。Citrix 称其负责更新自身管理的云服务及 Adaptive Authentication，这不能替代客户设备升级。SVM 与 Console 需各自对应构建。漏洞说明点名 Console Agent，但没有给出独立 Agent 修复版本门槛；应与支持核实这部分部署。厂商要求升级，没有给出完整替代缓解方案。
