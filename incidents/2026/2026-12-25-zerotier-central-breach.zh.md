---
title: ZeroTier Central 遭入侵，要求迁移托管网络及重设 MFA；控制器密钥是否被读取未确认
summary: ZeroTier 确认内部系统、数据库及有限账单资料遭未授权访问；托管控制器密钥可能可被访问，但未确认遭读取。官方要求重建托管网络、迁移设备并重设 MFA。最新 FAQ 排除自托管控制器、根服务器及 ZeroTier One 分发产物。
splash: ZeroTier Central 账户及使用 ZeroTier 托管控制器的网络；厂商明确排除自托管控制器网络。
wipe: 重建托管网络，让每台设备退出旧网络并重设 ZeroTier MFA；审计设备、管理员及网络设置。
inTheWildNote: ZeroTier 确认系统遭未授权访问；托管控制器密钥是否被读取仍未确认。
fixed: []
timeline:
  - date: 2026年12月18日至22日
    title: 初步确认的未授权访问窗口
    body: ZeroTier 后称内部网络、数据库及有限账单资料遭访问，代码仓库也可能受影响；这不是已确认控制器密钥被盗的时间窗。
  - date: 2026年12月21日
    title: ZeroTier 发现未授权访问
    body: 公司称立即启动调查及环境加固；其所述访问窗口延续到 12 月 22 日，不能将发现时间等同于访问已终止。
  - date: 2026年12月25日 01:00 UTC
    title: 公开通知要求重建网络及重设 MFA
    body: 状态页初报为 12 月 24 日 20:00 EST，换算后是 12 月 25 日 UTC。公司报告轮换凭据／密钥、修补、新服务器及监控；托管控制器密钥访问仅属可能，未确认。
  - date: 2026年12月27日 03:00 UTC
    title: FAQ 明确排除范围及初步原因
    body: 12 月 26 日 22:00 EST 更新称，自托管控制器、根服务器、ZeroTier One 源码／二进制／协议及 Quantum 不受影响。初步分析指向已修补的 Legacy Central 零日；调查继续，无证据表明托管控制器密钥遭读取。
checklist:
  - title: 盘点受影响托管网络并保存现有配置
    hint: 阅读 https://status.zerotier.com/posts/details/PEAUZTB 及 https://docs.zerotier.com/recreate-network/。保存已知设备 ID、名称／IP、私有／公开访问、托管路由、DNS、IPv4／IPv6、桥接、SSO、流规则／标签／能力，以及仅获该网络访问权的管理员／服务账户。复制前检查陌生设备及变更。FAQ 排除独立自托管控制器，不要无差别套用托管密钥处置。
  - title: 创建私有替代网络并规划地址变化
    hint: 按官方重建指南选择 New Central 或 Legacy Central，先核实套餐容量及功能。网络 ID 会变，节点 ID 保持，不需重装客户端；MAC 及 RFC4193／6PLANE IPv6 地址变化，须更新脚本、路由、流／防火墙规则及 DHCP 引用。同网段时可预先添加、授权已知设备以保留 IPv4；不同网段需更新相关 IP 配置。New Central Personal 支持两个网络，但两个 Central 的套餐及功能相互独立。
  - title: 逐台迁移并明确退出旧网络
    hint: 遵循 https://docs.zerotier.com/recreate-network/#move：加入新网络、授权设备，确认 zerotier-cli listnetworks 显示 OK 及预期 IP，重新设置所需 Allow DNS／Default／Global，然后在该设备使用旧网络 ID 执行 zerotier-cli leave。仅在 Central 删除旧网络不会清除本地成员关系、地址或路由。先比较设备清单、处理离线设备，再删除旧网络；删除不可撤销。
  - title: 避免远程设备迁移后失联
    hint: 尽量先安排备用访问方式。同网段时先让所有设备（含操作电脑）加入新网络并确认 OK，再让远程设备先退出旧网，然后操作电脑退出并重新连接；留在旧网段的设备无法连接已退出者。不同网段时，先让远端加入并授权，确认可通过新 IP 访问后再退出旧网络。离线设备仍依赖旧网时不要先删除网络。
  - title: 通过官方账户设置重设 MFA
    hint: 遵循 https://docs.zerotier.com/mfa/#reset：先移除旧恢复码，再移除认证器方式，删除认证器应用中的 ZeroTier 条目，重新登记并安全保存新恢复码。New Central 路径为 Account > Authentication > Manage ZeroTier Account；Legacy 为 Account > Authentication > Manage Account，之后进入 Account security > Signing in。同一账户覆盖两者。组织 SSO 用户若无 Authentication 卡片，MFA 由身份提供商管理，应与其管理员协调。
  - title: 审计账户活动并追踪已确认调查结果
    hint: 在 Central 核对已知设备、管理员及网络设置；处置前保存异常 ID、变更、时间戳及支持通知，通过官方支持核实个人资料影响。所查通知未给受影响人数、具体账单字段、公开 CVE、客户端修复版本或攻击 IoC。可疑配置本身不证明控制器密钥被盗。独立取证参与及向有关机构报告仍为计划，未确认完成。不能由托管系统入侵推断流量已被解密或客户端二进制被篡改。
sources:
  - name: ZeroTier 原始事件通知及后续 FAQ
    says: 已读取 JavaScript 渲染的完整原文：初报 12 月 25 日 01:00 UTC，FAQ 12 月 27 日 03:00 UTC，均由明确 EST 时间换算。确认系统入侵、可能但未确认的托管密钥访问、处置、排除范围及已修补的初步 Legacy Central 原因。
  - name: ZeroTier 官方完整网络重建指南
    says: 12 月 26 日更新：盘点、私有替代、地址变化、逐台加入／授权／退出、远程访问顺序、离线设备及不可逆删除注意事项。
  - name: ZeroTier 官方 MFA 设置及重设指南
    says: 12 月 25 日更新：两种 Central 账户路径、共享 MFA、先删除恢复码再删认证器、重新登记及 SSO 例外。
---

ZeroTier 状态页确认托管系统遭入侵，初步访问窗口为 12 月 18—22 日，12 月 21 日发现。首条状态记录为 **12 月 25 日 01:00 UTC**，不能因页面显示 12 月 24 日 EST 晚间或事件名含 12 月 21 日而混淆披露日。广泛使用的网络管理服务发生已确认入侵，并要求预防性迁移，支持 L4；未公布客户或被盗记录总数。

内部网络、数据库及有限账单资料遭访问，代码仓库最初列为可能受影响。后续 FAQ 明确 **ZeroTier One 源码、二进制及协议不受影响**，不能写成已确认客户端供应链投毒；另排除独立运行的根服务器、自托管控制器网络及 ZeroTier Quantum。这些是持续调查中的厂商结论，并非独立最终审计。

托管控制器密钥可能可被访问，但 ZeroTier 称**不能确认遭读取，且没有发生此事的证据**。利用密钥添加陌生设备是条件性风险，并非已报告的大规模接管。厂商称现有网络流量仍端到端加密；初步原因指向已修补的 Legacy Central 未知漏洞，没有给公开 CVE 或客户端版本阈值。

公司已轮换自身凭据／密钥并部署新服务器，但用户仍须另行迁移网络及重设 MFA。应新建替代托管网络，**逐台迁移并在本地明确退出旧网络**。状态正常或仅在 Central 删除旧网，不能证明设备任务已完成。官方指南涵盖远程顺序、网络／MAC／IPv6 标识变化、IPv4 保留及离线设备。迁移时保留访问途径，不要在依赖旧网的设备尚未迁移时先删网。调查、个别通知及计划中的外部取证／机构报告，不代表通知、赔付或最终范围已完成。
