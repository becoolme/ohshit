---
title: Apache Tomcat 披露 17 项漏洞，涉及三个受支持分支
tags: [Apache Tomcat, Java, 安全更新]
summary: Apache 于 12 月 15 日披露 17 项 Tomcat 漏洞，涉及集群消息认证、请求隔离及资源耗尽。Tomcat 9.0.125、10.1.63 和 11.0.30 修复本批漏洞，同时修复 11 月已披露的 TLS-PSK 对端验证严重漏洞。
splash: 影响 Tomcat 9.0、10.1 和 11.0，具体取决于版本及是否使用集群、AJP、HTTP/2、WebDAV 等受影响功能。
wipe: 升级到所在受支持分支的 9.0.125、10.1.63、11.0.30 或更新版本，重启全部实例并核对实际运行版本。
inTheWildNote: Apache 公告及当前 CISA KEV 未证实在野利用。
cves:
  - name: 集群消息认证
    description: 配置了 TLS 加密及组播成员发现的集群可能处理未经认证的通道消息。
  - name: WebDAV 授权限制
    description: 某些 WebDAV 写入方法可能绕过精确路径及扩展名访问规则。
  - name: HTTP/2 流内存滞留
    description: HTTP/2 流在等待处理时被重置，Tomcat 可能未释放内存。
  - name: 异步转发导致 CPU 耗尽
    description: 异步转发中的路径规范化可能消耗过多 CPU，导致拒绝服务。
  - name: 异步转发连接泄漏
    description: 异步转发期间对请求 URL 的处理有误，可能导致资源未释放。
  - name: HTTP/2 请求和响应错配
    description: 异步处理期间关闭流，可能使请求或响应数据被关联到错误的流。
  - name: WebSocket 压缩状态失步
    description: 应用未为收到的压缩消息配置处理程序时，压缩状态可能失去同步。
  - name: HTTP 请求解析不一致
    description: 对请求边界的理解不一致，可能导致请求走私。
  - name: WebDAV 受保护资源处理
    description: WebDAV 复制或移动操作检查不完整，可能暴露文件或目录。
  - name: 请求过滤 Valve 认证
    description: 请求过滤 Valve 配置 invalidAuthenticationWhenDeny 时，认证可能被绕过。
  - name: AJP 请求解析不一致
    description: AJP 连接器对请求边界的理解不一致，可能导致请求走私。
  - name: AJP 响应隔离
    description: 某些非阻塞写入可能将响应数据泄露给同一连接上的后续请求。
  - name: 明文 HTTP/2 资源耗尽
    description: h2c 处理缺少连接超时，可能导致拒绝服务。
  - name: HTTP/2 处理器泄漏
    description: 异步处理中的 HTTP/2 流错误可能使处理器未释放，导致拒绝服务。
  - name: HTTP/2 sendfile 连接耗尽
    description: HTTP/2 sendfile 写入超时后，连接可能一直打开并耗尽连接容量。
  - name: LockOutRealm 认证节流
    description: 账户标识处理不一致，可能绕过 Realm 的锁定保护。
  - name: 严格 SNI 验证
    description: 先前修复不完整，配置严格 SNI 时可能绕过名称验证。
  - name: TLS 1.3 PSK 集群对端验证
    description: 该漏洞于 11 月披露。使用 TLS 1.3 和预共享密钥的集群可能允许未认证对端加入。
fixed:
  - {}
  - {}
  - {}
timeline:
  - date: 2026年11月19日
    title: Apache 披露 TLS 1.3 PSK 对端验证漏洞
    body: Apache 建议受影响集群在修复版本发布前暂用 TLS 1.2。
  - date: 2026年12月8日
    title: Tomcat 9.0.125 和 11.0.30 发布
  - date: 2026年12月9日
    title: Tomcat 10.1.63 发布
  - date: 2026年12月15日
    title: Apache 披露同一修复批次的其余 17 项漏洞
  - date: 2026年12月16日
    title: JPCERT/CC 与 IPA 发布公告索引
    body: JVNVU#92029921 链接 17 项公告及其修复版本。
checklist:
  - title: 更新全部 Tomcat 实例并核对实际运行版本
    hint: 盘点独立服务器、容器和内置 Tomcat 的应用。按所在分支至少升级到 9.0.125、10.1.63 或 11.0.30。内嵌服务器请检查运行时依赖或镜像，重建后重新部署。重启全部受影响实例，在每个节点核对运行版本。不受支持的分支应迁移到受支持版本。
  - title: 限制集群和 AJP 接口的访问范围
    hint: 在 server.xml 检查集群成员及复制设置和 AJP 连接器。通过防火墙或网络策略将接口访问限制在预期对端。升级受 CVE-2026-133325 影响的集群前，Apache 建议将 TLS-PSK 连接切换到 TLS 1.2。本批其他问题仍须安装更新。
  - title: 核对启用的协议并排查影响
    hint: 将运行版本与 Apache 对应分支公告的逐个 CVE 版本范围对照，核对启用的 HTTP/2、WebDAV、WebSocket 和 AJP 功能。检查代理和 Tomcat 日志与指标中的异常认证、WebDAV 活动、响应错配、内存或 CPU 升高和连接池耗尽。结合多个信号后再判断是否与某个漏洞有关。
sources:
  - name: Apache Tomcat 9 安全公告
    says: 列出 CVE、受影响范围和 9.0.125 修复项。
  - name: Apache Tomcat 10 安全公告
    says: 列出 CVE、受影响范围和 10.1.63 修复项。
  - name: Apache Tomcat 11 安全公告
    says: 列出 CVE、受影响范围和 11.0.30 修复项。
  - name: Apache 发布目录
    says: 记录版本发布日期，可与漏洞披露日期区分。
  - name: JPCERT/CC 和 IPA 公告索引 JVNVU#92029921
    says: 链接 12 月 15 日披露的 17 项公告及三个厂商安全页面。
---

Apache 12 月 15 日披露的问题涉及 Tomcat 集群通信、连接器、认证控制及资源处理。同一批三个版本还修复了 Apache 于 11 月 19 日首次披露的 CVE-2026-133325。本批合计修复 18 项，其中 17 项为 12 月披露，另有 11 月已公布的一项严重漏洞。

两项集群漏洞均有配置前提。CVE-2026-140028 涉及同时启用 TLS 加密和组播成员发现的集群。CVE-2026-133325 涉及使用 TLS 1.3 和预共享密钥、且集群接口可达的部署。Apache 列出的两项漏洞受影响版本均为 9.0.124、10.1.62 和 11.0.28 至 11.0.29。部分其他漏洞影响范围更广。WebDAV 问题涉及启用该 Servlet 的部署，AJP 问题要求连接器启用，HTTP/2 问题取决于相关协议或功能是否启用。各 CVE 的精确受影响版本以对应分支安全公告为准。

9.0 和 11.0 的修复版于 12 月 8 日发布，10.1 的修复版于 12 月 9 日发布。Apache 于 12 月 15 日公开 17 项新公告。Tomcat 是主流服务器，多个功能受影响，因此评为 L3。Apache 已公开资料及 12 月 15 日 KEV 快照未证实在野利用。
