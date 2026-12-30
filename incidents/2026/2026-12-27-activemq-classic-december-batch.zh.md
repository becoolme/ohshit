---
title: ActiveMQ Classic 修复 17 个漏洞；可达 WebSocket 可在认证前触发 RCE
tags:
- ActiveMQ
- WebSocket
- JMS
- LDAP
summary: Apache 以 5.19.13 和 6.4.1 修复 17 个 ActiveMQ Classic 漏洞。启用且可达的 WS／WSS 可触发认证前 RCE，旧 activemq.xml 可能保留暴露监听器。升级后仍需复核通配订阅插件及事务限制；仍标为 active 的 6.3.x 未列出本批修复版，实际利用尚未确认。
splash: RCE 针对 WS／WSS 可达的 Classic broker；其他问题另有 LDAP、TLS、ACL、持久订阅、客户端或事务前提。
wipe: 升级至 5.19.13 或 6.4.1，先限制 WS／WSS；复核保留配置、通配控制、事务限制及受影响客户端库。
inTheWildNote: 所查厂商及 CISA 材料尚未确认实际利用。
cves:
- name: 认证前 WebSocket 远程执行
  description: 可达且启用的 WS／WSS connector 可在认证前加载攻击者控制的 broker 配置。该 RCE 影响 5.14.0–5.19.12 及 6.0.0–6.4.0。
- name: 缺少筛选条件时绕过 LDAP 登录
  description: LDAPLoginModule 或 EncryptableLDAPLoginModule 的 userSearchMatching 缺失或为空时，可不验证凭据便接受用户名；该问题本身不会授予 LDAP 组，也不会绕过基于组的目标 ACL。
- name: 通配持久订阅读权限绕过
  description: 已认证订阅者在通配持久订阅挂接或重新激活时可能收到未授权主题。重新激活场景除升级外，还需启用并配置 WildcardAuthorizationPlugin。
- name: 通配目标写权限绕过
  description: 写权限有限的已认证客户端，可因较宽通配模式被接受部分重叠授权而向许可范围外发布消息。
- name: 复合目标写权限绕过
  description: 使用普通 DestinationMap 支持的 SimpleAuthorizationMap 时，已认证发布者可能绕过各组成目标的写权限检查；本问题不影响 DefaultAuthorizationMap。
- name: 撤销权限后仍能写入
  description: 自定义 OpenWire 已认证客户端在连接保持且仍可写其他目标时，可能继续写入此前获准的目标。标准 JMS 客户端不发送这类消息，读权限不受此问题影响。
- name: 握手失败后绕过 TLS 客户端证书
  description: 阻塞 SSL transport 在初次握手因 Java Error 失败后可能继续处理命令，绕过要求的客户端证书；其他 broker 认证及授权控制仍适用。
- name: 阻塞 transport 未强制要求客户端证书
  description: ssl://、mqtt+ssl:// 等阻塞 TLS transport 可能接受未提供所需证书的客户端；公告点名 5.19.12 和 6.4.0。其 NIO 排除项仅针对本问题，不代表整个批次均不受影响。
- name: 管理 connector 后 TLS 上下文变化
  description: 6.4.0 通过 JMX／Jolokia 停止再启动 connector 时可能丢失较严格 TLS 要求；前提是发生该管理操作，并非所有部署均可绕过认证。
- name: 客户端反序列化许可列表绕过
  description: 应用反序列化恶意 ObjectMessage 或 ObjectStreamWireFormat 数据时，可能接受原本不允许的代理接口；影响取决于接收应用的类路径及初始化代码。
- name: KahaDB 持久订阅身份冲突
  description: 具备创建持久订阅权限的已认证客户端，可借身份冲突删除其他订阅，即使无权访问其主题。接收其他订阅的待处理消息则需该主题的读权限，但不需获准使用对方 client ID。
- name: KahaDB 多字节标识符拒绝服务
  description: 具备创建持久主题订阅权限的客户端，可用多字节标识符超出持久化字节限制；默认 I/O 错误处理可能关闭整个 broker。
- name: 认证前 OpenWire 递归问题
  description: 可达 OpenWire 的对端可通过嵌套异常原因在认证前触发 StackOverflowError；公告描述的是关闭该连接，并未确认整个 broker 终止。
- name: 本地事务所有权绕过
  description: 已认证客户端取得其他连接的临时本地事务标识符后，可访问该连接的事务。
- name: 已准备 XA 事务所有权绕过
  description: 已认证客户端取得进行中事务标识符后，可访问其他用户已准备的 XA 事务。
- name: 无限开放事务耗尽内存
  description: 已认证应用可通过开启事务耗尽堆内存。更新增加可配置的 broker 总体及每连接限制，仍须实际配置。
- name: 连接标识符接管
  description: 知道活动连接标识符的客户端，可在连接尝试期间伪造标识符，在认证完成前关闭其他客户端连接。
fixed:
- product: ActiveMQ Classic 5.19.x 及受影响客户端组件
  status: 已发布；复核保留配置及 opt-in 控制
- product: ActiveMQ Classic 6.4.x 及受影响客户端组件
  status: 已发布；复核保留配置及 opt-in 控制
- product: ActiveMQ Classic 6.3.x
  status: 虽列为 active，但未确立 6.3 修复版；迁移至 6.4.1
- product: 已停止维护的较旧 5.x／6.x 分支
  status: 检查 Java／JMS 兼容性后迁移至修复版
timeline:
- date: 2026年12月25日
  title: 修复版发布
  body: Apache 下载页将 5.19.13 和 6.4.1 列为当天发布；版本可用时间早于本批 CVE 公开。
- date: 2026年12月27日
  title: Apache 公开本批 17 个 CVE
  body: Apache CNA 记录公开 WebSocket RCE、LDAP／TLS／授权、客户端及拒绝服务问题。更早的 CVE-2026-144427 范围修正不计为本批新披露。
checklist:
- title: 检查实际配置，停止不需要的 WS／WSS 访问
  hint: 确定每个 broker 实际加载的配置，包括 conf/activemq.xml、导入文件及容器挂载副本。检查所有 ws://／wss:// transportConnector、绑定地址、防火墙、反向代理与负载均衡路径。禁用不需要的 connector，重启或按支持方式应用变更，并以 ss -ltnp 或 lsof -nP -iTCP -sTCP:LISTEN 核实监听已关闭。61614 只是旧版附带示例，并非唯一端口。Broker 登录及目标 ACL 挡不住此认证前路径。升级期间将必要 connector 限制为可信客户端；此举不能缓解其他十六项问题。
- title: 升级 broker 及受影响应用库，核对 Java／JMS
  hint: 使用 Apache 官方下载，并验证 ASC 签名或 SHA512 校验值。按恢复流程备份持久数据及配置，先验证升级再用于生产。所有 broker 实例升级至 5.19.13 或 6.4.1；同时盘点内嵌 org.apache.activemq 依赖并升级受影响客户端库，尤其是 ObjectMessage／反序列化消费应用。Apache 为 5.19.13 列出 Java 11／17／21，为 6.4.1 列出 17／21／25；5.19 broker 支持 Javax JMS 1.1，客户端另有 Javax JMS 1.1／Jakarta JMS 2 变体；6.4 broker 列为 Jakarta JMS 2／3.1（部分支持），客户端为 Jakarta JMS 2／3.1，迁移前须测试实际客户端与 broker 的 API 组合。仍为 active 的 6.3.3 位于受影响 6.x 范围内，尚未列出 6.3 修复版。核实运行中版本，而非只看下载包。
- title: 启用额外的通配订阅控制
  hint: CVE-2026-149146 的升级会检查新主题挂接，但重新激活还需 WildcardAuthorizationPlugin。在 broker 插件配置中启用 wildcardAuthorizationPlugin，并提供必需的 map，与既有 AuthorizationPlugin 一起使用；升级不会自动安装该插件。不需要通配订阅时应拒绝，需要时只允许该角色可读取全部匹配主题、包括未来主题的模式。在预发布环境用代表性低权限测试账户核验拒绝主题访问及持久订阅重连；不要用新插件替代目标 ACL。
- title: 配置开放事务限制，不要保持禁用
  hint: 修复版 BrokerService 提供 maxOpenTransactions 和 maxOpenLocalTransactionsPerConnection，两者默认均为 -1，即禁用检查。在实际 broker 配置中按业务负载设置合适的正数，并验证生效。前者为 broker 总体限制，计入本地／XA 事务；后者限制各连接的本地事务，不限制 XA 分支。推广前测试正常负载及事务恢复；仅安装新二进制不会配置这些资源限制。
- title: 升级后重新测试 LDAP、TLS 及授权
  hint: 检查 LDAPLoginModule／EncryptableLDAPLoginModule，要求有效且非空的 userSearchMatching。确认错误登录被拒绝，基于组的目标 ACL 仍生效。测试要求客户端证书的 connector 会拒绝无证书客户端，包括经 JMX／Jolokia 停止再启动之后；阻塞 transport 的 NIO 排除项只针对相应单项。复核 SimpleAuthorizationMap 与 DefaultAuthorizationMap、复合／通配授权及写权限撤销，并在预发布环境复测代表性发布／订阅及 XA／本地事务所有权场景。
- title: 调查历史暴露，不把打补丁当作清除入侵
  hint: 保全 broker 配置的日志、服务日志、实际配置及代理／TLS 记录，检查 broker Java 进程的异常子进程或出站连接，以及未授权配置／消息访问变更。有可信入侵迹象时启动事件响应，恢复可信系统，并在签发服务中轮换该进程可接触的暴露凭据。这些是防御检查，并非已观察到的攻击指标。厂商来源未给攻击 IP／域名／哈希清单或受害者总数；单个可疑事件不证明失陷，无告警也不能排除早先暴露。
sources:
- name: Apache WebSocket RCE 公告
  says: 影响范围、WS／WSS 可达及认证前处理前提，修复目标为 5.19.13／6.4.1。
- name: Apache Classic 安全索引
  says: 链接本批完整十七项公告；各项前提及组件不同，更早的 144427 修正另计。
- name: Apache 原始 CNA 记录
  says: 12 月 27 日公开；Apache 定性 critical，未给数字 CNA 评分。CISA ADP 于 12 月 29 日记为 exploitation none，不证明不存在攻击。
- name: Apache LDAP 公告
  says: 缺失／空 LDAP 筛选条件前提；不会自动授组或绕过组 ACL。
- name: Apache 通配持久订阅公告
  says: 重新激活场景须升级并启用 WildcardAuthorizationPlugin，角色应能读取所有匹配的现有／未来主题。
- name: Apache 开放事务公告
  says: 已认证场景堆耗尽及可配置 broker／连接限制。
- name: Apache 官方下载及支持矩阵
  says: 12 月 25 日发布修复版，列出 Java／JMS 兼容性；6.3.x 虽 active、最新 6.3.3，却不是修复目标。
- name: Apache 5.19.6 附带 connector 配置
  says: 5.19.6／6.2.5 示例启用 0.0.0.0:61614 的 WS；5.19.7／6.2.6 将其注释。部署保留的旧配置仍须检查。
- name: Apache 5.19.7 附带 connector 配置
  says: 5.19.6／6.2.5 示例启用 0.0.0.0:61614 的 WS；5.19.7／6.2.6 将其注释。部署保留的旧配置仍须检查。
- name: Apache 6.2.5 附带 connector 配置
  says: 5.19.6／6.2.5 示例启用 0.0.0.0:61614 的 WS；5.19.7／6.2.6 将其注释。部署保留的旧配置仍须检查。
- name: Apache 6.2.6 附带 connector 配置
  says: 5.19.6／6.2.5 示例启用 0.0.0.0:61614 的 WS；5.19.7／6.2.6 将其注释。部署保留的旧配置仍须检查。
- name: Apache 5.19.13 BrokerService 限制定义
  says: 核实开放事务属性名称、默认 -1 禁用，以及总体／各连接本地事务语义。
- name: Apache 6.4.1 BrokerService 限制定义
  says: 核实开放事务属性名称、默认 -1 禁用，以及总体／各连接本地事务语义。
- name: Apache 修复版通配插件定义
  says: 插件 XBean 名、必需 map 及与 AuthorizationPlugin 并用；另核对了 5.19.13 实现。
---

Apache 于 **12 月 27 日公开 17 个 ActiveMQ Classic CVE**，修复版 **5.19.13 和 6.4.1 已于 12 月 25 日发布**。其中最紧迫的是厂商定为 critical 的 WebSocket 问题：**启用且可达的 WS／WSS connector**，可在 broker 登录或目标授权之前处理攻击者选择的 transport 配置。该 RCE 影响 **5.14.0 至 5.19.12，以及 6.0.0 至 6.4.0**。本文将同批问题集中记录，并非认定十七项都可未认证执行代码或影响每个 broker。

Apache 称标准配置默认关闭 WebSocket，但不能据此排除既有部署：官方 **5.19.6 和 6.2.5** 示例文件在 **0.0.0.0:61614** 启用 WS，**5.19.7 和 6.2.6** 示例才将其注释。保留旧 activemq.xml 的部署可能仍保留监听器。应检查实际配置和网络路径，包括 WSS、代理及自定义端口；限制 WebSocket 不能解决同批独立的 LDAP、TLS、消息授权、事务或客户端反序列化问题。

其他问题各有前提，见上文，包括缺少搜索筛选条件的 LDAP 模块、阻塞 TLS transport 或 connector 管理操作、特定 ACL 下的已认证发布／订阅者、持久订阅、事务标识符，以及反序列化消息的应用。OpenWire 递归公告描述的是关闭该连接，不能扩大为已证实整个 broker 终止；客户端反序列化影响还取决于接收应用类路径。较早的 **CVE-2026-144427** 修正旧 TLS 拒绝服务范围，不计入本批十七项新披露。

**仅升级不能完成所有配置步骤。** 通配持久订阅重新激活场景，需要启用并配置附加的 **WildcardAuthorizationPlugin**，同时保留正常目标 ACL。开放事务耗尽问题需要配置 **maxOpenTransactions** 及 **maxOpenLocalTransactionsPerConnection**：在所查修复版中，两者默认均为 **-1，即禁用**。应按真实业务设置限制并测试事务恢复；升级后还需验证客户端证书要求、错误 LDAP 登录、权限撤销及订阅授权。

Apache 仍将 **6.3.x 标为 active**，但所列最新 6.3.3 处于受影响 6.x 范围内；所查材料没有确立 6.3 修复版，应采用推荐的 6.4.1，而非把受支持状态等同于已修复。更早停止维护的分支需迁移，并核对公布的 Java 兼容范围及 Javax／Jakarta JMS 差异；除了 broker，也要升级受影响的内嵌客户端库。

本事件按 L3 记录主流 broker 中经厂商确认、依赖暴露条件的认证前执行漏洞。所查厂商／CISA 材料**未确认实际利用或受害者人数**。CISA ADP 的 12 月 29 日“none”判断仅代表该时点，不能保证未发生攻击。来源未提供攻击基础设施或恶意软件指标清单；配置示例并非攻击指标。
