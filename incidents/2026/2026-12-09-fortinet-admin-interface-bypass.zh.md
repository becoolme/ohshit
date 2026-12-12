---
title: FortiManager 认证绕过已遭利用，FortiAnalyzer 及云版本也须更新
summary: Fortinet 确认 FortiManager 的 CVE-2026-147577 已遭利用。FortiManager／FortiAnalyzer 及其 Cloud 版本的 8.0.1–8.0.2、7.6.8 受影响，修复为 8.0.3、7.6.9。应限制管理 HTTP(S)、调查指标、重建失陷管理器，并更换受管设备凭据。
splash: FortiManager／FortiAnalyzer 及其 Cloud 版本，运行 8.0.1–8.0.2 或 7.6.8，且管理 HTTP(S) 可被访问。
wipe: 限制管理访问、保全证据，升级至 8.0.3／7.6.9，重建失陷 FortiManager，并更换受管设备秘密。
inTheWildNote: Fortinet 确认 FortiManager 利用；CISA 于 12 月 10 日收录。
cves:
  - name: 管理界面认证绕过
    description: 未认证攻击者可通过特制 HTTP 或 HTTPS 请求执行未授权代码或命令。
fixed:
  - product: FortiManager／FortiAnalyzer 8.0，含 Cloud 版本
    status: 影响 8.0.1–8.0.2；需升级并评估是否失陷
  - product: FortiManager／FortiAnalyzer 7.6，含 Cloud 版本
    status: 影响 7.6.8；需升级并评估是否失陷
timeline:
  - date: 2026年12月9日
    title: Fortinet 披露实际利用、修复及恢复指引
    body: FG-IR-26-290 确认 FortiManager 利用，列出四个 IP 及一个临时文件，覆盖 FortiManager／FortiAnalyzer 及其 Cloud 版本，并给出遏制、重建和凭据更换要求。
  - date: 2026年12月10日
    title: CISA 将漏洞加入已利用目录
    body: KEV 将适用联邦机构的处置期限列为 12 月 13 日，并要求取证分诊；未给受害者人数或已确认勒索软件使用情况。
checklist:
  - title: 立即阻断不可信的管理 HTTP(S) 访问
    hint: FortiManager 可通过 local-in 策略仅允许指定管理 IP，或为每个管理员配置 trusted hosts。只要有一个账户未受限，管理访问仍可能暴露；也可禁用 HTTP／HTTPS 界面。这些只是临时暴露控制，不能证明已失陷管理器干净。
  - title: 保全证据并检查全部五项公开指标
    hint: 在可用网络及事件记录中检索 166.88.100[.]226、13.193.195[.]208、96.126.191[.]254、107.149.105[.]246；用只读命令 diagnose system filesystem list tmp 检查 /tmp/a_auth_keys.bak。结合管理活动核实，单独命中不能证明失陷，未命中也不能排除。重建前保全日志、配置修订及隔离副本；从最早识别的指标日期起检查受管 FortiGate 事件日志，核对未授权访问或配置修改。
  - title: 安装对应修复版本
    hint: 盘点 FortiManager、FortiAnalyzer 及两者 Cloud 版本。8.0.1–8.0.2 应安装 8.0.3 或后续受支持的 8.0 修复版，7.6.8 应安装 7.6.9 或后续受支持的 7.6 修复版。跨分支迁移须按厂商矩阵及受支持升级路径另行核实。Fortinet 将这些产品的 7.4、7.2 列为不受影响。升级可关闭漏洞，但不能清除现存攻击者修改或使暴露秘密失效。
  - title: 从可信基线重建失陷 FortiManager
    hint: Fortinet 首选全新 VM 或重新初始化硬件，再重新发现设备，或恢复识别入侵指标之前的备份；按需重建／同步 Device 与 Policy Package ADOM 数据。恢复当前配置或选定片段只是替代方案，须先人工核对准确性。配置备份不含 OS／系统文件，但仍可能含攻击者修改；信任受管设备配置前也须核实。用于比对的旧 VM 应无互联网且保持隔离，启用 offline_mode、禁用 fmupdate publicnetwork，并按所引同步流程处置。
  - title: 更换所有相关受管设备凭据
    hint: FortiManager 数据库可能已被复制，应紧急更换受管 FortiGate 及 FortiManager 的管理员／本地用户密码、证书私钥及密码、VPN PSK、TACACS／LDAP／AD／RADIUS／SNMP 秘密、OSPF／BGP 邻居密码、无线 SSID／Mesh 密钥、自动化 stitch 秘密、PPPoE／SMTP／HA 集群密码。所引凭据清单还区分 SNMP v2 community、v3 认证／隐私密码及 DDNS 密码。与依赖服务协调更换，只重置管理器登录密码不够。
sources:
  - name: Fortinet 原始 FG-IR-26-290 公告
    says: 12 月 9 日披露，CVSSv3 为 9.6；列出准确产品／版本、已确认 FortiManager 利用、全部指标、临时控制及完整恢复指引。受管设备失陷只是可能性，Fortinet 未观察或确认。
  - name: CISA KEV 目录
    says: 12 月 10 日收录 CVE-2026-147577，联邦机构期限为 12 月 13 日，要求取证分诊；勒索软件使用情况未知。
  - name: Fortinet 凭据维护清单
    says: 事件公告所链接的一般厂商流程，包含证书／VPN／基础设施秘密，另列 SNMP／DDNS 凭据；早于本次事件，不是新攻击证据。
  - name: Fortinet 配置及同步流程
    says: 所链接恢复流程索引覆盖事件日志审查、全新安装、设备／配置获取、ADOM 策略同步及证书更新；只是配套指引，并非另一事件披露。
---

Fortinet 的 12 月 9 日公告确认，**FortiManager 上的 CVE-2026-147577 已遭实际利用**。未认证攻击者可发送特制管理 HTTP(S) 请求执行代码或命令。集中式管理产品已遭利用，因此定为 L4。同一修复矩阵也覆盖 FortiAnalyzer 及两者 Cloud 版本，但实际利用声明明确指向 FortiManager，不能认为每种变体都已确认遭攻击。

受影响版本为 **8.0.1–8.0.2、7.6.8**，修复为 **8.0.3、7.6.9**；所列 7.4、7.2 分支不受影响。这与较早的 [FortiManager 十一月访问问题](/zh/incidents/fortimanager-november-access/)属于不同公告及漏洞。

修补和恢复服务不等于重新建立可信状态。Fortinet 提醒，配置备份虽不含 OS 层文件，配置数据本身仍可能遭篡改；首选全新安装／重新初始化，重新发现设备或恢复指标出现之前的备份，再核实配置并重新同步。快速恢复失陷配置的替代方式，需要人工验证。

Fortinet 尚未观察或接获受影响 FortiManager 所管理设备失陷的报告，但认为可能发生，建议紧急更换其凭据。数据库可能外传是采取此预防措施的原因，并非每项秘密被盗或每台下游设备失陷的证明。所引公告未公布受害者总数、攻击者、损失总额或客户处置全部完成的结论。
