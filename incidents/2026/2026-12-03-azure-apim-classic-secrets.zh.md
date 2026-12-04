---
title: Azure API Management Classic 漏洞已遭利用，平台修复后仍须轮换密钥
summary: 微软确认 Azure API Management 的 CVE-2026-139934 已遭利用。Classic Developer、Basic、Standard 和 Premium 客户须按 Service Health 通知核实暴露情况，轮换受影响的 APIM 及引用的 Key Vault 密钥。11 月 19 日平台修复不会使已暴露凭据失效；v2 和 Consumption 不受影响。
splash: 满足 Service Health 通知 MZK9-GH0 暴露条件的 Azure API Management Classic Developer、Basic、Standard 和 Premium 实例；不包括 v2 和 Consumption。
wipe: 核对 MZK9-GH0，在签发方及 APIM 更新受影响凭据，测试后吊销旧值，并调查下游访问。
inTheWildNote: 微软标记已检测到利用，CISA 于 12 月 4 日收入 KEV。已读材料未公开受害者人数或受影响客户名单。
cves:
- name: APIM 授权错误
  description: 未认证网络攻击者可执行未经授权的管理操作，包括密钥管理。
fixed: []
timeline:
- date: 11月19日
  title: 微软修复平台问题
  body: 后续公开公告将平台修复定于当日。微软称，修复不会使此前暴露的凭据失效，客户处置无需下载安全更新包。
- date: 11月21日
  title: 发送首份 Service Health 通知
  body: 微软后续公告列出 Important security information about Azure API Management Classic tiers，跟踪编号 MZK9-GH0。这是客户通知，公开 CVE 公告在之后发布。
- date: 11月24日
  title: 发送更新后的暴露及处置通知
  body: 微软要求 Classic 客户阅读更新后的 MZK9-GH0 Service Health 通知，核实暴露条件及立即处置要求。在第一或第二份通知后已轮换的凭据无需按本公告再次轮换。
- date: 12月3日 16:00 UTC
  title: 微软发布公开 CVE 公告
  body: 公告发布时间为 UTC-08:00 的 08:00，标记已检测到利用，描述通过网络请求执行未经授权的管理操作，包括密钥管理。不包括 APIM v2 和 Consumption；受暴露客户须轮换密钥并调查下游活动。
- date: 12月4日
  title: CISA 收入 KEV
  body: CISA 确认已知利用，要求按适用指令实施厂商处置及取证初步检查，联邦截止日期为 12 月 7 日。是否用于勒索活动未知，不代表没有利用。
checklist:
- title: 核对 Classic 资源并阅读本人通知
  hint: 在 Azure 门户打开 Service Health > Security Advisories，查找 MZK9-GH0，逐一核对相关订阅／租户的 11 月 24 日更新及 Impacted Resources 页。请有权限的 Service Health Security reader、订阅管理员或安全管理员查看敏感详情。公开公告未重述客户特定暴露条件，单凭使用 Classic 不能证明凭据已被访问；v2 和 Consumption 不受影响。
- title: 盘点全部受影响凭据及使用方
  hint: 按微软轮换指南检查 APIM 订阅密钥、秘密命名值、后端请求头／查询凭据／客户端证书、OAuth2／OIDC 客户端密钥、Event Hubs 日志器等连接字符串、策略中硬编码凭据及旧式 Direct Management API 密钥。包括 APIM 引用的 Key Vault 密钥。跨订阅查找实例，将每项凭据对应到签发方及下游使用方；不要把秘密写入 shell 历史、日志或工单。
- title: 替换、测试，并在签发方吊销旧值
  hint: 支持新旧并存时，先在后端／身份提供方创建替代凭据，再更新 APIM，测试 API 及依赖使用方，最后在签发方吊销旧值；仅修改 APIM 值不会使其他位置的旧凭据失效。订阅或旧式管理密钥对先将使用方切到备用密钥，再重建主密钥，测试并切换后再重建备用密钥。把固定版本的 Key Vault 引用改为新版本并刷新命名值。更新 OAuth／OIDC 配置；开发者门户使用该配置时重新发布，并在删除旧密钥前取得新测试令牌。后端客户端证书应与后端负责人协调替换，验证新证书后再停用旧证书。
- title: 核实先前轮换并调查下游使用
  hint: 微软称第一或第二份 MZK9-GH0 通知后已轮换的凭据不必因本公告再次轮换；应核对完成记录及旧值吊销，不能只看配置中出现新值。保留相关 APIM／配置及目标服务认证／活动记录，调查意外订阅、用户、策略、后端或下游访问，按通知执行取证要求。平台已修复或当前配置正常，不能证明旧凭据从未被使用。CISA 的 12 月 7 日截止日期适用于其联邦指令，不是所有客户的合同期限。
sources:
- name: 微软 Security Update Guide 公开 API 中的原始 CVE 公告
  says: 浏览器页面仅返回 JavaScript 外壳后，经微软普通无需认证的公开 API 读到完整公告及 FAQ。给出已检测到利用、Classic 范围、排除层级、11 月 19 日修复、11 月 21／24 日 MZK9-GH0 通知、密钥轮换及下游调查，以及无需重复轮换例外。公开发布时间为 12 月 3 日 UTC-08:00 的 08:00。
- name: CISA 原始已知遭利用漏洞目录
  says: 12 月 4 日 CVE-2026-139934 条目确认已知利用、未认证管理／密钥操作、包含凭据轮换和下游调查的厂商后续要求、取证初查及 12 月 7 日联邦截止日期。勒索使用情况未知。
- name: 微软原始 APIM 凭据轮换指南
  says: 11 月 21 日发布、11 月 22 日更新，已读全文。涵盖凭据盘点及签发方替换／吊销、双密钥顺序、Key Vault 引用、OAuth／OIDC、日志器及策略密钥。这是操作指南，不是每个实例均遭入侵的证据。
- name: 微软 Service Health 受影响资源文档
  says: 公开文档解释 Service Health Security Advisories 的 Impacted Resources 及敏感详情的角色限制。本报告未访问客户特定通知或受影响资源名单。
---

**微软确认 Azure API Management 授权缺陷已遭实际利用**。未认证网络攻击者可执行未经授权的管理操作，包括密钥管理。范围为 **Classic Developer、Basic、Standard 和 Premium**，具体暴露条件须按各客户 **MZK9-GH0** Service Health 通知核对。APIM **v2 和 Consumption 不受影响**。尚未核实公开受害者人数、攻击者归因或各客户密钥访问总量。

微软于 **11 月 19 日**修复平台、**11 月 21 日**通知客户，并于 **11 月 24 日**发出更新通知；公开 CVE 公告在 **12 月 3 日**发布。保留早期通知日期，不能把后来的 KEV 收录日当作公开报告日期。这与 10 月 ConnectWise 云备份事件分别处理；后者文章提及的预防性 APIM 轮换通知，不能证明两者具有共同原因。

平台修复不会使已暴露凭据失效。受暴露客户须轮换 **APIM 中保存及其引用的 Azure Key Vault 密钥**，并调查这些密钥可访问的系统。本次服务端修复没有供客户下载的更新包。更改 APIM 配置值只是其中一步：还须测试使用方，并在签发方吊销旧凭据。按微软建议，在任一 MZK9-GH0 通知后已轮换的凭据无需再次轮换。

CISA 于 **12 月 4 日**收入 KEV，要求取证初查，**联邦截止日期为 12 月 7 日**。已读公告及目录条目未提供公开攻击指标。应使用有权限查看的客户通知及本人认证／配置证据；不能把无法查看敏感通知、不受影响层级或已完成轮换，理解为普遍的取证排除结论。
