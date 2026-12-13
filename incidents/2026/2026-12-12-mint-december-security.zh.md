---
title: Mint 修复六个 TLS 校验及 HTTP 客户端拒绝服务漏洞
tags:
- Mint
- Elixir
- TLS
- HTTP/2
summary: Mint 1.12.0 修复六个漏洞：自定义终端证书信任库下的主机名校验绕过，以及恶意服务端触发的 HTTP/1、HTTP/2 CPU、内存耗尽和阻塞。默认操作系统信任库不受 TLS 漏洞影响。已有公开演示，尚未确立在野利用。
splash: Mint 及 Finch、Req、Tesla 等封装客户端；TLS 冒充需自定义终端证书信任库，拒绝服务影响取决于协议。
wipe: 将所有部署依赖图中的 Mint 升级至 1.12.0，重建并重启客户端；检查自定义 TLS 信任及 HTTP 连接池选项。
inTheWildNote: 维护者公告包含演示，但未报告真实环境中的利用。
cves:
- name: TLS 主机名校验绕过
  description: 自定义信任库中只含终端实体证书而不含其签发者时，可能将该证书用于其他主机名；默认操作系统信任库不受影响。
- name: HTTP/2 PING 确认挂起
  description: 恶意服务端停止读取后，PING 确认可能超出接收超时而持续阻塞；配置 send_timeout 可避免此问题。
- name: HTTP/2 content-length 耗尽 CPU
  description: Mint 1.11.0 至低于 1.12.0 的版本在格式化超大且与正文不符的 content-length 时产生平方级 CPU 开销；服务器推送可反复触发。
- name: HTTP/1 重复头耗尽 CPU
  description: 重复 connection 或 transfer-encoding 行导致平方级工作量，可通过信息性响应重复触发。
- name: HTTP/2 CONTINUATION 耗尽内存
  description: 保存的片段保留整个套接字读取缓冲，头列表限制不能约束实际保留内存；启用 HTTP/2 的连接池受影响。
- name: HTTP/1 响应行耗尽 CPU
  description: 缓慢分片的状态行、头、尾部或分块扩展行会反复解析已缓存数据，耗尽 CPU。
fixed:
- product: Mint
timeline:
- date: 2026年12月12日
  title: Mint 1.12.0 及六份安全公告发布
  body: 此版本修复全部六项问题，改变 TLS 信任锚处理及默认 TCP／TLS 发送超时；维护者在同一 UTC 日期发布六份附演示的详细公告。
checklist:
- title: 升级实际解析到的 Mint 依赖并重新部署客户端
  hint: 检查 mix.lock 及 mix deps.tree，找出直接或间接引入的 Mint，包括 Finch、Req 和 Tesla 用户。在兼容约束下解析到 Mint 1.12.0 或更高版本，重建并重启所有已部署工作进程／连接池，核对部署锁文件。六份公告均列 1.12.0 为修复版本；content-length 漏洞始于 1.11.0，其余五项列出 0.1.0 至低于 1.12.0 的版本。
- title: 检查自定义 TLS 信任，保持主机名验证
  hint: 检查 :cacertfile、:cacerts 及自定义 :partial_chain 处理器。公告中的 TLS 情形需要信任库含终端实体证书而不含签发者，并使用 Mint 默认处理器；默认操作系统信任不在该漏洞范围内。检查终端证书固定配置并升级，不要关闭证书或主机名校验。调查被重定向到异常服务器的请求及发送的凭据；公告不能支持统一重置所有凭据。 升级后应测试合法的证书固定连接：仅包含非自签名终端证书的信任库现在会报 unknown_ca。应遵循应用预期的 CA／自签名信任设计，而非关闭验证。
- title: 升级完成前限制恶意服务端影响
  hint: 在 :transport_opts 中设置有限 send_timeout 可处理 PING 确认挂起，单靠接收超时不够。如业务允许，可限制不可信目标及重定向，并临时让连接池只用 HTTP/1，避开 HTTP/2 专用路径。HTTP/1 仍受两项 CPU 漏洞影响，改协议和头大小限制均不能替代升级。应核实封装层／连接池是否实际传递选项，不能假定其使用 Mint 默认值。
- title: 检查客户端阻塞及资源耗尽
  hint: 将上游目标、CPU／内存突增、BEAM 进程停滞及异常 HTTP 响应与请求日志关联。保全证据，打补丁后恢复受影响工作进程。公告未公布活动专用域名、IP 或哈希，示例主机名属于测试数据。资源突增本身不能证明利用，公开演示也不是已确认受害事件。
sources:
- name: Mint GHSA-7hwx-r6jm-pwgw
  says: TLS 主机名校验绕过；>= 0.1.0, < 1.12.0；1.12.0 修复。维护者原始公告附带演示。
- name: Mint GHSA-vw3q-mhhx-gfrp
  says: HTTP/2 PING 确认挂起；>= 0.1.0, < 1.12.0；1.12.0 修复。维护者原始公告附带演示。
- name: Mint GHSA-c7px-qp85-wqm6
  says: HTTP/2 content-length 耗尽 CPU；>= 1.11.0, < 1.12.0；1.12.0 修复。维护者原始公告附带演示。
- name: Mint GHSA-qvvf-x7rf-h74h
  says: HTTP/1 重复头耗尽 CPU；>= 0.1.0, < 1.12.0；1.12.0 修复。维护者原始公告附带演示。
- name: Mint GHSA-3c5g-5rm7-34j5
  says: HTTP/2 CONTINUATION 耗尽内存；>= 0.1.0, < 1.12.0；1.12.0 修复。维护者原始公告附带演示。
- name: Mint GHSA-jcq9-7987-wwqq
  says: HTTP/1 响应行耗尽 CPU；>= 0.1.0, < 1.12.0；1.12.0 修复。维护者原始公告附带演示。
- name: Mint 1.12.0 原始发布说明
  says: 12 月 12 日 17:53:57 UTC 发布，修复六个 CVE；TCP／TLS 发送默认超时改为 30 秒并启用 send_timeout_close，改变信任锚处理。仅信任非自签名终端证书时现在会报 unknown_ca。
---

Mint 于 12 月 12 日同批披露六个漏洞。五份公告覆盖 0.1.0 至低于 1.12.0 的版本，CVE-2026-142018 则始于 1.11.0；每份均将 **1.12.0** 列为修复版本。客户端库及封装层面临有文档、可复现的攻击，因此评为 L3；公告没有确立真实受害者或在野利用。

TLS 漏洞有特定前提：自定义信任库包含终端证书而不含其签发者时，默认 partial-chain 处理器可能把终端证书当作信任锚，跳过预期的主机名校验。攻击者须掌握相关证书私钥并控制连接实际到达的服务端，或把连接重定向至该处。默认操作系统信任库不受这一 TLS 漏洞影响，但这不能排除另行存在的 HTTP 拒绝服务风险。

恶意 HTTP/2 对端可通过 CONTINUATION 片段保留过多内存、借超大且与正文不符的 content-length 格式化耗尽 CPU，或在发送 PING 的同时拒绝读取确认，使调用进程阻塞。HTTP/1 对端可通过重复头或分片响应行触发平方级 CPU 开销。Finch／Req 连接池启用 HTTP/2 时存在相关影响；用户提供的 URL、重定向及 Webhook 可使客户端接触恶意服务端。仅设置头大小及接收超时不能覆盖全部五条路径，应升级库，不要把针对单一路径的缓解当作完整修复。

发布版本也改变连接行为：TCP／TLS 默认发送超时为 30 秒，发送超时会关闭连接；仅包含非自签名终端证书的自定义信任库不再能认证该服务器。部署时应测试合法信任配置及超时处理，不要为消除 `unknown_ca` 而关闭验证。
