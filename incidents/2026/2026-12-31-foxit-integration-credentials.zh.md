---
title: Foxit Admin Console 泄露集成凭据，攻击者已用于 Entra 登录
summary: Foxit 确认攻击者访问了 Admin Console 集成凭据，Huntress 确认 Entra 恶意登录。应撤销目录同步密钥、保持受影响应用禁用，并在恢复连接前调查应用权限。
splash: Foxit Admin Console 集成，包括 SAML SSO 凭据及 Entra 目录同步客户端密钥。
wipe: 删除所有 Foxit 目录同步密钥、暂停集成、保存日志，并等待 Foxit 的恢复连接指引。
inTheWildNote: Huntress 确认恶意服务主体登录，Foxit 确认凭据遭访问。
timeline:
  - date: 2026年11月24日
    title: 后续调查关联到更早的侦察事件
    body: Foxit 表示，调查将 12 月活动与这次独立的侦察事件联系起来。
  - date: 12月29日 22:52 UTC
    title: Foxit 发现 Admin Console 异常活动
    body: 厂商将访问归因于跨租户授权漏洞。
  - date: 12月31日 00:00 UTC
    title: Foxit 部署紧急修复
    body: 厂商于太平洋时间 12 月 30 日 16:00 修复漏洞，但该修复不会撤销已有凭据。
  - date: 2026年12月31日
    title: 公开披露确认凭据暴露及恶意登录
    body: Huntress 确认约 07:00–07:34 UTC 的活动。首轮检查发现针对 100 个租户的尝试，其中 75 个出现成功登录；后续又发现更多受影响租户，尚无最终总数。
checklist:
  - title: 撤销目录同步密钥，保持受影响应用禁用
    hint: 在 Entra 的 App registrations 中选择 Foxit 集成，再打开 Certificates & secrets。即使没有告警，也删除当前、旧版及替换后的目录同步密钥。暂停同步，并实际确认企业应用已禁用，不要假定 Huntress 的批量操作已成功。Foxit 确认安全前，不创建新密钥或恢复连接。同时检查其他密钥、证书及联合身份凭据。
  - title: 检查全部留存登录日志并保存证据
    hint: 打开 Sign-in logs > Service principal sign-ins，在全部应用及留存日期中搜索 149.88.98.71 和 User-Agent python-requests/2.34.2，涵盖 12 月 31 日约 07:00–07:34 UTC。同时检查其他异常活动；应用名称可能不同。Huntress 观察到的常见 Foxit 来源地址为 52.6.134.71、35.183.242.200、52.65.244.216、3.64.29.211，这些不是攻击指标。指标命中本身不能证明失陷，须区分成功与失败尝试。在留存期结束前导出日志。
  - title: 调查应用的可访问范围与实际活动
    hint: 检查 API 权限及管理员同意、Entra 角色、Azure 角色和 Key Vault 访问策略，删除不必要授权。优先调查具备邮件、写入或 Azure 权限的应用。检查 Entra 审计日志中的凭据及权限变更、已有 Microsoft Graph 活动日志中的访问记录，以及具备 Azure 角色时的 Azure Activity Log 变更记录。Azure Activity Log 不记录读取；现在开启 Graph 日志无法补回历史活动。
  - title: 分别检查 SAML 及每个客户的其他集成
    hint: 删除目录同步密钥不会禁用 SAML 登录。与身份提供商管理员确认暴露的 SAML 凭据，等待 Foxit 的专门指引。其他凭据疑似暴露时，在所连接服务中撤销并暂停集成，联系 Foxit Support 后再恢复。MSP 即使未收到通知，也应检查每个客户。禁用应用会中断依赖该应用的 Foxit 登录及同步。向 security-ml@foxit.com 报告时间和来源 IP，不要发送密码、令牌或密钥值。
sources:
  - name: Foxit 的 Business Wire 原始事件公告
    says: 原始公告地址；直接访问不可用，因此通过下列 FinancialContent 公开转载阅读全文。
  - name: Foxit Business Wire 公告的公开转载
    says: 重现 Foxit 对授权漏洞、集成凭据、紧急修复、响应及客户操作的声明，与 Business Wire 属于同一证据来源。
  - name: Huntress 事件调查与响应 FAQ
    says: 直接观察成功登录、初步租户数量、指标、禁用操作限制及调查步骤；尚未确认签发令牌被用于访问哪些数据。
---

Foxit 表示，攻击者利用跨租户授权缺陷获取了部分集成设置及凭据，包括 SAML SSO 凭据和部分 Microsoft Entra 目录同步客户端密钥。声明称，迄今未发现攻击者直接登录受影响客户 Admin Console 的证据。这一范围较窄的结论不能否定凭据暴露或已确认的 Entra 登录。

受影响群体及后续数据访问仍在调查。目录权限可能暴露用户、组和成员关系；Group.Read.All 还可能允许访问部分 Microsoft 365 组内容。Huntress 观察到针对 Microsoft Graph、Azure Resource Manager、Key Vault、Storage、Cognitive Services、Machine Learning 及 Exchange Online 的令牌请求。请求本身不能证明相关服务的数据已被访问。租户数量是 Huntress 最初观察样本的数据，并非 Foxit 全部客户的影响总数。

Foxit 表示已限制部分内部系统、重置部分 Foxit 账户密码并替换部分服务凭据。服务器端修复不会移除客户侧密钥。这些披露尚未提供 CVE、可下载修复版本范围、完成的调查报告或恢复连接许可。由于集成凭据已遭恶意使用，事件为 L4；这并不证明 Microsoft 平台或每个 Foxit 桌面安装均遭入侵。
