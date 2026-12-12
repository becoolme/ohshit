---
title: PAN-OS SAML 验证漏洞进入 KEV，启用认证配置的防火墙及 Panorama 受影响
summary: CVE-2026-0342 可通过正在使用的 SAML 认证配置导致重启／维护模式，或向内部服务发送请求。CISA 将其列为已利用，厂商报告利用尝试。应安装匹配热修复，或替换所有启用的 SAML 引用。签名缓解无法覆盖 Captive Portal，部分回移修复仍待发布。
splash: PAN-OS 防火墙／Panorama 及受影响 Prisma Access 版本，且正在使用 SAML 配置；不含 Cloud NGFW。
wipe: 安装当前可用的匹配热修复，或替换所有启用的 SAML 引用；核实签名覆盖并保全可疑活动记录。
inTheWildNote: CISA 于 12 月 10 日收录；厂商报告利用尝试。
cves:
  - name: SAML 签名验证缺陷
    description: 未认证攻击者的特制 SAML 响应可导致拒绝服务，或让防火墙向内部服务发出未授权请求。厂商 CVSS 4.0 为 8.3。
fixed:
  - status: 当前可用修复目标；按厂商升级路径安装
  - status: 当前可用修复目标；其他维护版热修复见下表
  - status: 当前可用修复目标；部分较早回移版仍待发布
  - status: 当前可用修复目标；部分较早回移版仍待发布
  - status: 当前可用修复目标；部分较早回移版仍待发布
  - status: 如仍需升级，联系支持／客户团队安排按需窗口
  - status: 如仍需升级，联系支持／客户团队安排按需窗口
  - status: 如仍需升级，联系支持／客户团队安排按需窗口
timeline:
  - date: 2026年12月9日
    title: 厂商披露 SAML 漏洞及按服务区分的缓解
    body: 公告覆盖 PA-Series／VM-Series 防火墙、虚拟／M-Series Panorama 及所列 Prisma Access 版本，前提为 SAML 认证配置正被使用；Cloud NGFW 不受影响。
  - date: 2026年12月10日
    title: 加入 KEV，并澄清解密条件
    body: CISA 收录，联邦机构期限为 12 月 24 日。厂商说明各签名场景是否需要 SSL 解密，并删除已发布的 11.1.6-h43 的预计日期。
  - date: 2026年12月11日
    title: 更多维护版热修复可用
    body: 公告历史删除部分 12.1／11.1 修复以及 12.1.4／11.2.10 的预计日期；另七个维护版热修复仍标注 12 月 16 日预期。
  - date: 2026年12月16日（计划）
    title: 七个维护分支回移版仍是预计，未确认可用
    body: 12 月 11 日表中，11.2.4-h26、11.2.13-h7、11.1.4-h41、11.1.7-h15、10.2.7-h42、10.2.13-h30、10.2.16-h15 仍标此预计日期。期间应使用已可用替代版本或缓解措施。
checklist:
  - title: 盘点正在使用的 SAML 引用，不只看 GlobalProtect
    hint: 在 Device > Authentication Profile 检查 Type SAML，并追踪 GlobalProtect 门户（含 Clientless VPN）、网关、防火墙管理认证、Captive Portal、Policies > Authentication 及 Panorama 管理的全部启用引用。仅存在但未使用的配置不是公告所述暴露条件。将管理／Captive Portal 限制为可信内部 IP 可降低风险，但不能修复所有暴露服务。
  - title: 为准确维护分支选择当前可用的修复目标
    hint: 按厂商 Product Status／Solution 表及受支持升级路径选择。上方目标是已可用选项，不是通用数字阈值；正文列出所有维护版热修复并标记待发布项。不受支持旧版应迁至受支持修复版。Prisma Access 默认漏洞配置提供缓解；仍需升级的客户应与支持／客户团队安排，不能假定托管版本已自动更换。
  - title: 无法立即修补时，替换每项启用服务的 SAML
    hint: 在 Device > Authentication Profile 创建并测试非 SAML 替代方案；替换 Network > GlobalProtect > Portals／Gateways > Authentication > Client Authentication、Device > Setup > Management > Authentication Settings、Panorama > Setup > Management、Device > User Identification > Captive Portal Settings，以及全部 Policies > Authentication 规则中的 SAML。保留可用管理路径，提交并核实预期配置；只改一个引用不能移除其他引用。
  - title: 将当前签名应用到实际受影响服务的入站流量
    hint: 使用 Threat Prevention 时，启用 Applications and Threats 9183-10399 或更高内容版本中的 510056、510059、510060。将相关签名动作设为阻断（配置指南建议 reset-server）。将漏洞保护配置附加到覆盖实际 GlobalProtect 门户／网关接口区域的安全规则，提交并核实威胁日志；只保护 VPN 内部流量的规则不够。使用本次 ID，不要照搬所引指南中的旧 CVE-2024-3400 示例 ID。检查发往管理界面的 SAML（含数据平面 management profile）需要 SSL 解密，GlobalProtect 门户／网关／Clientless VPN 不需要。这些签名不能保护 Captive Portal，须升级或替换其 SAML 配置。
  - title: 核实可选 Shield 覆盖，并调查可疑活动
    hint: 本次公告建议 12.2.4+ 使用 PAN-OS Shield；按启用指南提交并进行所需重启，确认实际 GlobalProtect 控制流量受覆盖。Shield 默认关闭，没有 GlobalProtect 流量时仅开启开关不会产生保护。ATP Plus Frontier Virtual Patching 客户于 12 月 5 日获提前覆盖，并应在 ATP 签名可用时安装。为厂商支持保全相关认证、威胁及重启／维护记录；单独签名命中或缺失都不能证明或排除失陷。公告没有最终受害者总数或技术 IoC 集。
sources:
  - name: Palo Alto Networks 原始 CVE-2026-0342 公告
    says: 12 月 9 日发布、11 日更新，说明范围、启用 SAML 前提、利用尝试、完整热修复／预计日期表、签名及解密／Captive Portal 例外；未声称远程代码执行或受害者总数。
  - name: CISA KEV 目录
    says: 12 月 10 日收录 CVE-2026-0342，联邦处置期限为 12 月 24 日，勒索软件使用未知。KEV 证据支持已利用状态，但不代表每次尝试均成功。
  - name: 厂商认证配置指南
    says: 说明认证配置及替代认证服务，只是配置指引，不是另一漏洞报告。
  - name: 厂商 GlobalProtect 漏洞保护配置指南
    says: 说明接口区域、内容更新、配置附加及提交；其中旧 CVE-2024-3400 示例不是本次签名或产品范围的证据。
  - name: 厂商 PAN-OS Shield 指南
    says: 说明一般功能要求、默认关闭、GlobalProtect 控制流量范围及提交／重启要求；本次特定 12.2.4+ 建议来自事件公告。
---

**CVE-2026-0342 影响正在使用的 SAML 认证**，包括 GlobalProtect、管理、Captive Portal 及认证策略场景。特制响应可使服务中断，包括反复重启进入维护模式，或向内部服务发送请求。CISA 于 12 月 10 日加入 KEV，厂商报告未修补、未缓解设备遭利用尝试；据此评为 L4，不代表已确认代码执行、数据被盗或受害者数量。

应按厂商准确维护分支表选择，已发布修复与预计版本不同：

| PAN-OS 分支 | 维护版热修复；* 表示仍预计 12 月 16 日发布 |
| --- | --- |
| 12.2 | 12.2.4-h5 |
| 12.1 | 12.1.4-h16, 12.1.7-h16, 12.1.10-h7, 12.1.11-h1 |
| 11.2 | 11.2.4-h26*, 11.2.7-h26, 11.2.10-h20, 11.2.13-h7*, 11.2.16-h4 |
| 11.1 | 11.1.4-h41*, 11.1.6-h43, 11.1.7-h15*, 11.1.10-h39, 11.1.13-h19, 11.1.16-h8 |
| 10.2 | 10.2.7-h42*, 10.2.10-h46, 10.2.13-h30*, 10.2.16-h15*, 10.2.18-h16 |

**Cloud NGFW 不受影响。** Prisma Access 有独立版本和默认配置缓解说明；只限制管理界面不能保护其他启用 SAML 的服务。应将缓解应用到发往实际服务的流量，核对相关规则／配置，待发布回移版须在正式发布后才视为可用。
