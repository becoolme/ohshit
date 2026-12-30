---
title: PaperCut 发布 NG/MF 修复版，处置已遭利用的攻击链及七个漏洞
tags:
- PaperCut
- 打印管理
- 在野利用
summary: PaperCut 在 NG/MF 定向攻击后发布 26.0.8 和 25.0.15，处理七个 CVE。Linux／macOS 应使用 26.0.8 或更新版，以涵盖此前 Print Provider 修复。升级及验证前继续封锁公网访问，检查所有服务器的入侵迹象，并安排 Release Station 与自定义脚本的兼容性调整。
splash: Windows、Linux 或 macOS 上的 NG/MF；优先公网服务器。各漏洞另有账户、功能或文件访问前提。
wipe: 安装 26.0.8 或 25.0.15；Linux／macOS 使用 26.0.8+。验证前继续封锁公网，并调查既有入侵。
inTheWildNote: PaperCut 确认定向攻击链，但未确认所列每个 CVE 均遭利用。
cves:
- name: MF 设备集成反序列化
  description: 未认证攻击者须具备网络访问能力，并能将特制文件写入敏感位置；代码以 Application Server 账户权限运行。
- name: NG/MF 用户名规范化提权
  description: 攻击者如能注册规范化后与管理员同名的用户，可获得该管理员的访问权限。
- name: MF 旧版卡号转换脚本限制不足
  description: 从 22.1.1 之前升级的部署可能保留通配许可。能在允许位置提供并启用脚本的攻击者可执行代码；本次更新清除旧通配配置。
- name: NG/MF 外部 API 授权不足
  description: 已认证的非特权攻击者在网络可达 API 时，可修改受限配置及集成设置，包括安全控制。
- name: MF 敏感配置暴露
  description: 已认证攻击者从允许地址访问 API 时，可因拒绝列表不完整且先于名称规范化应用而读取敏感配置。
- name: NG/MF Release Station 授权问题
  description: 未认证远程攻击者在网络可达 Release Station 初始化接口时可取得令牌。有效令牌可被用于绕过站点授权，查看、重定向或取消待释放任务；未授权注册内部用户还要求启用内部用户管理。
- name: MF 扫描目标验证不足
  description: 配置了扫描到文件夹动作时，具备特权访问且网络可达 API 的攻击者，可向 Application Server 账户可写的文件夹写入受控内容。
fixed:
- product: PaperCut NG/MF 26.x
  status: 已发布；Linux／macOS 建议采用，以同时涵盖此前 Print Provider 修复
- product: PaperCut NG/MF 25.x
  status: 涵盖本次公告；不含 12 月 10 日 Linux／macOS Print Provider 修复
- product: PaperCut NG/MF 24 及更早版本
  status: 不回移修复；核实升级前提后迁移至 26.0.8
timeline:
- date: 2026年12月24日 05:00 UTC
  title: PaperCut 预警定向利用
  body: 厂商于 16:00 AEDT 发布预告，要求客户阻断公网访问，CVE 编号及技术细节留待修复发布时公开。
- date: 2026年12月28日 23:00 UTC
  title: NG/MF 修复版及完整安全公告发布
  body: 对应 12 月 29 日 10:00 AEDT：26.0.8 和 25.0.15 已可用。公告列出七个 CVE、新增排查指标及功能变化，但未确认每个 CVE 均遭利用。
- date: 12月30日 06:10 UTC
  title: PaperCut 新增早期设备指标及恢复指引
  body: 17:10 AEDT 修订要求所有客户重查陌生设备，包括已排查或已升级的部署。截至此次复核，未公布后续发布或确认新一波攻击。
- date: 2026年12月30日
  title: CISA 收录三项 12 月 29 日漏洞及较早 Release Station 漏洞
  body: 160619 及较早的 94182 对 FCEB 的期限为 1 月 2 日且须取证；160616、160618 期限为 1 月 13 日、无该标记，不代表七项新 CVE 全部遭利用。
checklist:
- title: 阻断来自公网的所有路径
  hint: 请网络团队检查防火墙规则、端口转发、反向代理、负载均衡器及公开服务。在升级、确认版本并检查入侵迹象之前阻断服务器全部公网入站连接，包括代理路径。仅有反向代理、隐藏地址或改端口均不足以防护。必要的远程管理改用 VPN；支付网关依赖也不能取消隔离建议。
- title: 检查厂商公布的全部异常迹象
  hint: '检查所有部署，包括仅内网可达及已升级的服务器。保存证据，检查陌生或仿冒管理员名称的账户；先创建后删除或异常管理员权限变化；未批准的扫描动作、Site Servers 或设置；[install dir]/server/lib-ext/ 中异常 *.jar／插件文件；丢失、截短或遭编辑的 server.log；无故重启；以及终端、WAF、SIEM、IDS/IPS 告警。检查 Application Server 向陌生地址的出站流量，包括 89.124.117.240。搜索日志中的 created a new scan action: "Scan to Archive"、server "pcsite" (pcsite.local) 和 New internal user account created via card self-registration。重查非本团队添加的设备，例如随机名称 device\devxtfuzd、显示为“Development/Beta Generic Device”，或出现意外的超出设备数量限制消息。PaperCut 将其标为仍在核实的早期指标。保持监控更新且有人值守。命中本身不证明失陷，未命中也不能证明安全。'
- title: 为整套部署安装对应修复版
  hint: 阅读所链接升级指南并保存当前备份。获取厂商安装文件，或使用 About > Version info > Check for updates。同步升级 Application Server 和全部 Site Servers，更新次级打印服务器，保持同一发布分支，并核对各 About 页面。即使已安装 26.0.7／25.0.14，仍需安装 26.0.8／25.0.15。Linux／macOS 使用 26.0.8 或更新版：25.0.15 不含 12 月 10 日 Print Provider 修复。24 及更早版本不回移修复，应核实升级要求并迁移至 26.0.8。验证前继续阻断公网。
- title: 疑似入侵时重建
  hint: 启动事件响应并妥善保存当前备份及调查证据。PaperCut 建议清空并重建 Application Server，再恢复可疑活动发生前的干净备份。通过事件响应调查更广环境及暴露凭据；安装更新不能证明清理完成。用入侵前干净备份恢复 Application Server 和数据库后再升级。如只需恢复较新的余额，可在离线暂存机器上加载最新数据库，将 User list 报表导出为 CSV，再按厂商批量导入指南把余额导入已恢复系统；这不会恢复报表数据或全部后续变更。
- title: 同时核实内网暴露
  hint: 与网络团队确认确实不对公网开放，限制可以访问 NG/MF 的内部系统，并优先处理与学生、访客或不受管设备共网的部署。未使用某项功能不构成保护。厂商明确表示 Hive、Pocket、Mobility Print 和 Print Deploy 不受此次公告影响。 如暂不能升级，检查 Options > Advanced > Security 及 Options > General > Hold/Release Queues > Allowed release station IP addresses，将内网访问限制为可信用户／设备并保持监控值守。
- title: 为 Release Station 配置强制共享秘密认证
  hint: PC／终端机 Release Station 按所链接加固指南操作；复印机释放及 Mobile Print Release 不受影响。尚未加固的站点升级后将无法连接。26.0.7／25.0.14 可先配置再升级，其他版本应在升级后立即配置。将 [app path]/server/data/release-station-secret.dat 安全复制到各站点，仅允许运行账户访问，并让 config.properties 中的 shared-secret-file 指向本地文件。共享分发模式要求每台 PC 使用相同本地目录；删除临时分发副本。如 [app path]/server/security.properties 的 security.release-station.legacy-authentication-enabled 为 Y，应改为 N 并重启 Application Server，保持旧模式关闭。在 Allowed release station IP addresses 中允许实际站点地址；升级会将通配地址改为本机地址，但保留既有自定义列表。重启各站点，逐个测试登录、释放及取消。
- title: 检查 Config Editor 权限及自定义卡号转换脚本
  hint: '升级后，其他管理员可查看 Config Editor 设置，但只有在 security.properties 中专门授权后才能保存；内置 admin 保留编辑权。委派前阅读所链接清单及 Config Editor 指南。卡号转换方面，升级清除旧通配许可。仅批准本团队认识的脚本：在 server/security.properties 的 security.card-no-converter-script.path-allow-list 中填写精确路径，省略日志警告中的 javascript: 前缀，重启 Application Server 并测试刷卡。Logs > Application Log 警告会列出被阻止脚本。使用 class: 的转换器不再运行，也不能加入许可列表；升级前联系合作伙伴或 PaperCut Support，不要恢复通配许可。'
sources:
- name: PaperCut 原始预告及 FAQ
  says: 12 月 24 日预告及 FAQ 保留隔离、VPN 和重建建议；12 月 28 日更新确认 23:00 UTC 发布并链接完整公告。
- name: PaperCut 12 月 29 日完整安全公告
  says: 七个 CVE 及厂商 CVSS4.0 评分、各自前提、已发布版本、平台限制、全部新增指标、整套部署升级及升级后排查建议；未确认所有漏洞均遭利用。
- name: PaperCut 26.0.8／25.0.15 升级清单
  says: 'Release Station 强制加固、Config Editor 编辑限制、清除转换器通配许可、精确脚本许可及不再支持 class: 转换器。'
- name: PaperCut Release Station 加固指南
  says: 共享秘密文件分发／配置、关闭旧模式、允许地址及自定义列表保留、测试、文件保护及秘密更换；排除复印机／移动释放。
- name: CISA 已知遭利用漏洞目录
  says: 12 月 30 日 PaperCut 新增项；160619／94182 期限为 1 月 2 日且须取证，160616／160618 期限为 1 月 13 日、无该标记。
- name: PaperCut 12 月 10 日公告
  says: 较早的 94182 要求服务器可访问且使用默认 Release Station 允许地址；26.0.7／25.0.14 及认证调整修复该问题。针对该 CVE，KEV 已取代早期未发现利用的声明。
---

PaperCut 已于 **12 月 28 日 23:00 UTC** 发布 **26.0.8 和 25.0.15**，对应 12 月 29 日 10:00 AEDT。Windows、Linux 及 macOS 上的 NG/MF 26.x 至 26.0.7、25.x 至 25.0.14，以及 24.x 或更早版本均需相应更新，包括仅内网部署。Hive、Pocket、Mobility Print 和 Print Deploy 不在范围内。24 及更早版本不回移修复。

厂商确认，针对少量公网服务器的攻击将最多四个漏洞与多个步骤串联，实现远程代码执行。公告列出七个问题及 **CVSS 4.0** 评分，涉及 MF 设备反序列化与扫描动作、NG/MF 用户名规范化、外部 API 设置、Release Station 授权及旧卡号转换配置。各漏洞前提见上文；公告**没有确认七个漏洞全部遭利用**。攻击者身份及受害者总数仍未公布，厂商确认的定向利用支持维持 L4。

12 月 10 日发布版不能代替本次更新；反过来，**25.0.15 虽修复本次公告问题，却不含 12 月 10 日 Linux／macOS Print Provider 修复**，PaperCut 建议这些平台采用 26.0.8 或更新版。升级全部关联服务器，并准备公告要求的 Release Station、Config Editor 及卡号转换器调整。版本核实及指标检查完成前持续封锁公网，优先处理当前或曾经公开的服务器。安装更新不能清除既有入侵；应保全证据、启动事件响应，疑似失陷时重建并恢复入侵前的干净备份。8 月攻击仍属独立背景，不能推定攻击者或受害者相同。

**12 月 30 日复查。** PaperCut 于 **06:10 UTC**（17:10 AEDT）新增上述早期陌生设备指标，明确要求此前已排查或已安装补丁的客户也重新检查。截至此次复核，厂商尚未确认后续攻击浪潮，也没有安排新的发布；这是有日期的观测，不代表攻击已结束。应优先让 Application Server 离开公网。确需访问时，只有完成升级、核对版本并排查指标后才重新连接；网外打印使用 Mobility Print 远程打印，远程管理使用 VPN。

CISA 的 12 月 30 日 KEV 新增项确认 **CVE-2026-160616、CVE-2026-160618 和 CVE-2026-160619** 已遭利用，另包括**较早的 CVE-2026-94182**，后者不是 12 月 29 日公告的第八项新 CVE。较早 Release Station XML-RPC 问题要求 Application Server 可通过网络访问，且 `auth.release-station.allowed-addresses` 保持默认 `*`，即使没有使用 Release Station 也可能受影响。12 月 10 日修复为 26.0.7／25.0.14 配合 Release Station 调整；后续问题仍需上文当前 26.0.8／25.0.15 及加固。该旧公告未发现利用的声明，在 94182 纳入 KEV 后已不再适用。不能推断每次攻击均串联四者。FCEB 期限不同：160619／94182 为 **2027 年 1 月 2 日**且须取证，160616／160618 为 **1 月 13 日**、没有取证标记。厂商的调查和失陷响应指引继续适用。
