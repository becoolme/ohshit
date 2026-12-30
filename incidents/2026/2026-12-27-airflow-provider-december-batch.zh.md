---
title: Apache Airflow 修复九个 provider 包中的十一项漏洞
summary: 十一项 provider 漏洞可能泄露凭据、扩大 Keycloak 权限、注入 SQL 或 SSH 命令，或让 Celery 工作节点触及调度器代码执行。需单独升级九个包，并重新生成现有 Keycloak 权限。
splash: 使用受影响 provider、连接设置、任务输入或 Keycloak 权限初始化方式的 Airflow 部署。
wipe: 升级九个 provider；Keycloak 使用 0.15.0 并重跑 create-permissions。保持 Celery 主机名校验，单独审查故障转移列表。
inTheWildNote: Apache 公告未报告已确认的在野利用或受影响组织。
cves:
  - name: Kafka 连接可能泄露 Google 令牌
    description: 可编辑 Kafka 连接的用户，在使用 SASL_SSL/OAUTHBEARER 且 broker 名称同时包含 managedkafka 和 cloud.goog 时，可让连接将 Google OAuth 令牌发送给受控 broker；令牌到期前可按服务账号权限访问。
  - name: RabbitMQ TLS 未校验 broker 主机名
    description: AMQP broker 开启 ssl_active 时，处于网络路径上的攻击者持有受信 CA 证书即可冒充 broker，获得调度器和工作节点的 broker 凭据；ssl_cacert 为空时，任何公开受信的证书即可。修复版默认启用主机名校验，但不覆盖分号分隔的故障转移列表。
  - name: 工作节点可控的结果可能导致调度器执行代码
    description: 能覆盖自身结果记录的 Celery 任务作者可能越过调度器边界：数据库结果会被反序列化，Redis／文件结果可能触发模块导入，某些部署还会执行 DAG 代码，进而暴露调度器独有的签名密钥和数据库凭据。
  - name: 界面保存的 null 会关闭 ClickHouse TLS 校验
    description: 启用 TLS 的连接通过界面保存、且未操作证书校验开关时，verify 可能存为 null 并被视为 false。无需 Airflow 账号的主动网络攻击者可冒充 ClickHouse 并获取登录凭据。
  - name: 刷新 Cookie 未绑定当前登录身份
    description: 已登录的 Airflow 用户若已持有另一用户的 Keycloak 刷新令牌，可在访问令牌过期后接管该会话。此前 CVE-2026-76186 的修复未覆盖此 Cookie。
  - name: 单团队默认角色授予过多敏感读取权限
    description: 使用单团队 Keycloak 认证、由 create-all／create-permissions 创建权限且采用 AFFIRMATIVE 决策时，Viewer 可读取审计日志、Variable 值与 Connection 详情。需升级并重新执行 create-permissions；此前 CVE-2026-92228 仅修复团队权限，未覆盖此模式。
  - name: 源对象名称可越出 Azure 目标前缀
    description: 可写入源 GCS／S3 存储桶的人，可向 GCSToAzureBlobStorageOperator 或 S3ToAzureBlobStorageOperator 提供含父目录段的对象名。执行时可越出目标 blob 前缀，甚至写入 Azure 连接有权访问的其他容器。
  - name: 反斜杠可绕过此前的 Samba 路径穿越修复
    description: 可写入源 GCS 存储桶的人，可在对象名中使用反斜杠分隔的父目录路径，使 GCSToSambaOperator 写出 SMB 共享的 destination_path。针对 CVE-2026-49818 发布的 4.12.6 未修复此变体。
  - name: 含反斜杠的文件名可能导致 SQL 注入
    description: 能控制 CopyFromExternalStageToSnowflakeOperator 文件名输入的人，包括通过模板化运行配置控制输入时，可按 Snowflake 连接权限注入 SQL。此前 CVE-2025-50213 的修复未处理反斜杠。
  - name: 模板化 tdload 参数可能导致远程命令注入
    description: 用户若能触发 DAG，并控制渲染到 tdload_options 或作业名的运行配置，可按 SSH 连接用户权限执行命令。前提是 TdLoadOperator 在远程 SSH 主机上执行。
  - name: YDB 登录可能通过明文传输密码
    description: 即使连接使用文档中的 grpcs:// 主机格式，Hook 也未向驱动登录配置传递 TLS 设置。处于工作节点到集群网络路径上的攻击者无需 Airflow 账号即可读取传输的密码。
fixed:
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
  - status: 覆盖本次 12 月 27 日公告批次的最低版本
timeline:
  - date: 2026年12月27日
    title: Apache 发布十一项 provider 安全公告
    body: 九个独立版本的包需要更新。两项 Keycloak 问题的最低修复版本不同；0.15.0 覆盖两者，但现有 realm 仍需重新生成权限。
checklist:
  - title: 清点每个运行镜像中的 provider 包
    hint: 在调度器、API 服务、工作节点及相关任务镜像中执行 python -m pip list --format=freeze。逐个对照下列九项 apache-airflow-providers-* 版本；仅升级 Airflow 核心不能证明 provider 已修复。重建兼容的固定依赖镜像、部署并核对实际运行版本。
  - title: 升级后重新生成 Keycloak 权限
    hint: 两项问题统一使用 keycloak 0.15.0 或更高版本，并对现有 realm 重新执行 airflow keycloak-auth-manager create-permissions。检查单团队模式及 AFFIRMATIVE 决策下 Viewer／User／Op 的访问，验证审计日志、Variable 和 Connection 详情的限制。刷新 Cookie 攻击还要求已登录用户已持有另一人的刷新令牌；若怀疑令牌失窃，应吊销受影响会话并调查来源。
  - title: 恢复调度器与 broker 的信任边界
    hint: 将 celery 升至 4.1.0 或更高版本。限制工作节点对结果后端的写入，检查调度器异常模块导入、DAG 执行及调度器独有凭据的访问。RabbitMQ TLS 应保持 ssl_check_hostname 开启；修复不覆盖分号分隔的 broker 故障转移列表，需单独审查并限制网络访问，不能仅凭升级就视为安全。
  - title: 排查 Kafka、ClickHouse 与 YDB 凭据暴露
    hint: 限制 Kafka 连接编辑权限，并检查配置 SASL_SSL/OAUTHBEARER 的 bootstrap.servers：有漏洞的 Hook 仅因名称同时包含 managedkafka 和 cloud.goog 就接受主机，未确认其属于 Google。即使无权读取 google_cloud_default，编辑 Kafka 连接也可能泄露该连接的令牌。核查 Google Cloud 审计日志中的服务账号异常活动。检查界面保存的 ClickHouse verify:null，强制证书校验，升级后确认 YDB 登录使用 TLS。若怀疑被截获或泄露，应轮换对应 broker、数据库或 Google 凭据并审查访问；这些检查用于判断暴露，不能直接证明凭据已被盗。
  - title: 限制传输源与目标权限
    hint: 在 provider 修复或阻止不可信对象创建前，暂停受影响的 GCS／S3 到 Azure、GCS 到 Samba 传输。检查对象名及传输日志中的父目录段，SMB 还需检查反斜杠，并核查异常目标写入。缩小 Azure 容器／共享权限。Samba 4.12.6 不足，需使用 4.15.0 或更高版本。仅出现可疑对象名不能证明写入成功。
  - title: 移除不可信的 SQL 与 SSH 命令输入
    hint: 检查 CopyFromExternalStageToSnowflakeOperator 的 files，以及 TdLoadOperator 的 tdload_options／作业名是否引用运行配置模板。修复前限制可触发这些 DAG 和设置相关值的用户。以连接账号权限为影响边界，检查 Snowflake 查询历史、远程主机 SSH 与进程日志。怀疑被滥用时保留证据并轮换暴露凭据；此前已修复 Snowflake 问题的部署仍需此次更新。
sources:
  - {}
  - {}
  - {}
  - {}
  - {}
  - {}
  - {}
  - {}
  - {}
  - {}
  - {}
---

Apache 于 12 月 27 日针对九个独立发布的 Airflow provider 包公布十一项安全公告。这是一批漏洞披露，不代表十一场已确认攻击。评为 L3，是因为主流编排平台的凭据与执行信任边界面临风险；Apache 对各项问题的评级为 Low 或 Moderate，未报告已确认利用、受害者数量或损失金额。

影响取决于 provider 和工作流。Kafka 需要连接编辑权限及所述 Google OAuth 设置；Keycloak 会话接管需要事先获得刷新令牌。单团队权限问题要求由 CLI 初始化权限，并采用 AFFIRMATIVE 策略。Celery 调度器问题要求工作节点可控的结果数据。ClickHouse、RabbitMQ 和 YDB 问题涉及网络截获条件。传输及 SQL／SSH 问题需要控制特定源对象或模板化任务输入；不能概括为所有 Airflow 部署都可被未认证接管。

下表包名统一添加前缀 `apache-airflow-providers-`。版本范围按 Apache 公告列出。Keycloak 0.14.0 仅修复刷新 Cookie 问题；覆盖两项需使用 0.15.0 并重新生成权限。各个 provider 拥有独立版本与部署前提。

| Provider 后缀 | 受影响版本 | 该 CVE 修复版本 | CVE |
| --- | --- | --- | --- |
| apache-kafka | 1.8.0–<3.2.0 | 3.2.0 | CVE-2026-146890 |
| celery | 3.3.0–<4.1.0 | 4.1.0 | CVE-2026-146871 |
| celery | 3.3.0–<4.1.0 | 4.1.0 | CVE-2026-146869 |
| clickhousedb | 1.0.0–<2.0.0 | 2.0.0 | CVE-2026-146883 |
| keycloak | 0.10.0–<0.14.0 | 0.14.0 | CVE-2026-137658 |
| keycloak | 0.7.2–<0.15.0 | 0.15.0 | CVE-2026-137445 |
| microsoft-azure | <15.6.0 | 15.6.0 | CVE-2026-149385 |
| samba | <4.15.0 | 4.15.0 | CVE-2026-149384 |
| snowflake | <6.22.1 | 6.22.1 | CVE-2026-149386 |
| teradata | 3.4.0–<3.7.3 | 3.7.3 | CVE-2026-149383 |
| ydb | 1.0.0–<2.6.2 | 2.6.2 | CVE-2026-146884 |

多项公告修复了此前补丁遗漏的变体：Keycloak CVE-2026-76186／CVE-2026-92228、Samba CVE-2026-49818 和 Snowflake CVE-2025-50213。已安装早期修复并不能排除此轮问题。公告未公布攻击基础设施指标；应在自身环境中排查相关凭据使用、查询、写入及调度器／SSH 执行。单条异常日志不能证明已被入侵。

请阅读十一份 Apache 公告中与自身部署相符的条件。检查清单中的遏制、日志排查及有条件的凭据轮换，是根据这些暴露路径提出的防御建议，不表示 Apache 要求所有用户统一重置凭据。
