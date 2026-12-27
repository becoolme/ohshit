---
title: MySqlConnector 3.1.0 修复三项服务器认证漏洞
summary: MySqlConnector 3.1.0 修复延后 TLS 验证、SslCa 接受无效证书及非预期 Windows 认证问题。影响取决于连接配置及恶意服务器或中间人条件。应升级并检查默认行为变化；显式启用延后验证仍有认证中继风险。尚未确认实际利用。
splash: 使用受影响 MySqlConnector 版本及 TLS 配置的 .NET 应用；连接未验证服务器的 Windows 客户端还可能暴露认证响应。
wipe: 升级 MySqlConnector 至 3.1.0，保持延后证书验证关闭，并检查 TLS、SslCa 及 Windows 认证配置。
inTheWildNote: 维护者确认三项漏洞；所引公告未确认实际利用。
cves:
- name: 延后证书验证允许认证中继
  description: GHSA-7mx5-fvfm-f6jj 影响 2.4.0 至 3.0.0 中使用 VerifyCA 或 VerifyFull 及指定密码认证方式的连接。具备网络中间人位置的攻击者可获得数据库会话；该中继本身不泄露密码。
- name: SslCa 验证接受无效服务器证书
  description: 2.3.6 至 3.0.0 使用 VerifyCA 或 VerifyFull 及 SslCa，且该 CA 不受操作系统信任时，可能接受伪造、过期或其他无效证书。
- name: 未验证服务器可要求 Windows 认证
  description: 0.47.0 至 3.0.0 可能向未验证的对端发送进程用户的 Windows 认证响应，即使连接指定了数据库用户名和密码。影响允许出站 NTLM，且无 TLS 或使用 Preferred/Required 的 Windows 环境。
fixed:
- product: MySqlConnector NuGet 软件包
  status: 修复全部三项公告；须检查认证默认行为变化
timeline:
- date: 2026年12月25日
  title: 维护者发布三项公告及 MySqlConnector 3.1.0
  body: 版本修复三项认证问题，并调整延后验证、证书吊销及 GSSAPI 默认行为。各公告的受影响版本及配置范围不同。
- date: 2026年12月26日
  title: CNA 为延后验证问题发布 CVE-2026-160212
  body: VulnCheck 将该 CVE 对应到 GHSA-7mx5-fvfm-f6jj，并将公开披露日期记录为 12 月 25 日。其 CVSS 4.0 评分为 9.1；维护者的 CVSS 3.1 评分为 7.4。
checklist:
- title: 盘点直接及间接依赖，再升级
  hint: 在各应用运行 dotnet list package --include-transitive，并检查锁文件、发布产物及已部署服务中的 MySqlConnector。更新至 3.1.0，重新构建并部署所有受影响应用，再测试数据库连接及事务处理。一个项目更新依赖，不会自动更新其他已部署副本。
- title: 在发送认证信息前完成服务器验证
  hint: 检查连接字符串中的 SslMode、SslCa 和 DeferCertificateValidation。使用可验证的服务器证书，并保持 DeferCertificateValidation 关闭。维护者说明设为 true 仍有中继风险，且不能与 SslCa 同用。Preferred 和 Required 不验证服务器，不能替代 VerifyCA 或 VerifyFull。Unix socket 连接不受延后验证问题影响。
- title: 升级后检查证书信任及吊销行为
  hint: 3.1.0 将服务器自身证书验证至 SslCa 信任链。VerifyFull 会拒绝已吊销证书，除非启用 SkipCertificateRevocationCheck；不要只为恢复连接而禁用该检查。将 CA 安装到操作系统信任库，是维护者针对 SslCa 问题给出的临时措施，不会修复独立的延后验证漏洞。
- title: 检查 Windows 集成认证暴露
  hint: "在 Windows 盘点无 TLS 或使用 Preferred/Required 的连接，并检查是否允许出站 NTLM。维护者建议升级至 3.1.0，或使用 Network security: Restrict NTLM: Outgoing NTLM traffic to remote servers 策略。受影响版本仅设置 ServerSPN 并非临时修复。3.1.0 仅在设置 ServerSPN 或未指定密码时使用 GSSAPI；应测试需要集成认证的部署。"
- title: 调查异常连接，勿直接推定密码泄露
  hint: 保留应用连接错误、数据库审计记录及相关 Windows 认证日志，与响应团队检查异常会话及账户活动。延后验证中继可能在客户端报 SSL 认证错误后仍保留攻击者会话，这本身不泄露密码。SslCa 问题则可能导致流量被读取或修改。公告未公布事件专属指标或已确认受害者人数。
sources:
- name: 维护者延后验证公告
  says: 12 月 25 日发布；影响 2.4.0–3.0.0，3.1.0 修复，列明认证方式前提、Unix socket 排除项及显式延后验证的残余风险。页面仍称无已知 CVE。
- name: 维护者 SslCa 证书验证公告
  says: 12 月 25 日发布；影响指定 TLS／CA 配置下的 2.3.6–3.0.0，3.1.0 修复，给出操作系统信任库临时措施及吊销行为变化。
- name: 维护者 Windows 认证公告
  says: 12 月 25 日发布；影响 Windows／NTLM／未验证对端条件下的 0.47.0–3.0.0，3.1.0 修复，列明出站 NTLM 策略及仅设置 ServerSPN 无法缓解的提醒。
- name: MySqlConnector 3.1.0 原始发布 API
  says: 12 月 25 日 21:35:53 UTC 发布，列出三项安全修复及可能不兼容的延后验证、吊销、GSSAPI 和事务变化。
- name: VulnCheck 原始 CVE 记录
  says: 12 月 26 日发布，链接延后验证 GHSA 及修复版本，将公开日期设为 12 月 25 日，并记录 CVSS 4.0 9.1 和 CVSS 3.1 7.4。它是三项问题之一的别名，并非第四项漏洞。
---

MySqlConnector 维护者于 12 月 25 日披露三项服务器认证问题，并在 **3.1.0** 修复。这是 .NET 的 NuGet 数据库客户端，不是 MySQL 服务器更新。各问题的配置及版本范围不同，不能用一种连接配置判定全部三项暴露。主流客户端中已确认的认证失效支持评为 L3；所引来源未确立实际利用、受害者或损失。

**延后验证问题**亦获编号 **CVE-2026-160212**，影响使用 `SslMode=VerifyCA` 或 `VerifyFull` 的 2.4.0 至 3.0.0。能够拦截连接的攻击者可能以应用账户建立数据库会话，而客户端随后才报告认证错误。维护者列出的认证方式为 `mysql_native_password`、已缓存密码的 `caching_sha2_password`、`client_ed25519` 和 `parsec`。这种中继本身不泄露密码。Unix socket 及早于 2.4.0 的版本不受此项问题影响。3.1.0 默认在认证前拒绝不受信任证书；显式启用 `DeferCertificateValidation` 仍保留中继风险。

**SslCa 问题**影响 2.3.6 至 3.0.0 中使用 `VerifyCA` 或 `VerifyFull`，且所配置 CA 不受操作系统信任的连接。客户端可能接受无效服务器证书，让具备网络中间人位置的攻击者冒充数据库服务器并读取或修改流量。修复会验证服务器自身证书，`VerifyFull` 同时调整已吊销证书处理。将 CA 安装到操作系统信任库仅能缓解本项问题，不能修复独立的延后验证漏洞。

**Windows 问题**影响 0.47.0 至 3.0.0 中允许出站 NTLM，且未验证对端的连接：无 TLS，或使用 `Preferred`／`Required`。恶意服务器或网络中间人可以促使客户端以进程的 Windows 用户认证，即使连接配置了数据库用户名／密码。修复版仅在设置 `ServerSPN` 或未提供密码时使用 GSSAPI。限制出站 NTLM 是已公布临时措施；仅在受影响版本设置 `ServerSPN` 不足以解决。

默认行为变化可能使此前可用的连接失败，并影响事务处理。升级后应验证部署，不要通过削弱证书检查恢复旧行为。CNA 于 12 月 26 日为第一项问题分配 CVE；维护者的 GHSA 仍称无已知 CVE。维护者的 7.4 采用 CVSS 3.1，CNA 的 9.1 采用 CVSS 4.0，二者是同一问题的不同评分版本。
