---
title: easyDNS 的 AWS 账户入侵涉及客户 AWS 密钥及未加盐的 easyMail 密码哈希
tags: [easyDNS, AWS, 凭据暴露, 数据泄露]
summary: easyDNS 报告其 AWS 账户遭入侵，存放于 easyRoute53 集成中的部分客户 AWS 密钥被冒用。后续披露还涉及联系方式、部分周期扣款资料及未加盐的 easyMail SHA-256 密码哈希。应轮换相关 AWS 密钥、修改 easyMail 密码，并在下次登录时完成控制面板密码重置。
splash: 在 easyRoute53 存放 AWS 密钥的客户、easyMail 用户，以及联系方式或部分账单记录遭暴露的客户
wipe: 停用并替换暴露的 AWS 密钥，调查使用记录，修改 easyMail 密码，并完成下次登录时的控制面板密码重置。
inTheWildNote: easyDNS 确认 AWS 账户遭入侵，并报告部分所存客户 AWS 密钥被冒用。
timeline:
  - date: 2026年11月26日
    title: easyDNS 公开要求轮换所存 AWS 密钥
    body: 厂商报告 AWS 密钥遭冒用，邮件通知在平台存放自有 Route53 集成密钥的用户，并停用集成。后续披露称，当日上午发现自身 AWS 账户遭未授权登录，当天完成遏制，但未公开技术入口。
  - date: 2026年11月27日
    title: 披露更广的数据范围及密码操作
    body: easyDNS 列出联系方式、有限的周期扣款资料及 easyMail 哈希暴露。虽然称控制面板密码未泄露，仍要求下次登录时重置，并要求 easyMail 用户修改邮箱密码，承诺进一步复盘。此通报中集成仍停用，周末恢复只是估计。
checklist:
  - title: 停用并替换存放于 easyDNS 的客户 AWS 密钥
    hint: 11 月 26 日告警指的是为 easyRoute53 保存的自有 AWS 密钥，不是 easyDNS REST API 密钥。对于 IAM 用户，在 AWS IAM > Users > 对应用户 > Security credentials > Access keys，通过 Actions > Deactivate 停用暴露的密钥。创建替代密钥，安全更新合法客户端并验证后，再删除旧密钥。已有冒用报告，不应按普通轮换流程留下旧密钥继续有效的宽限期。若为 root 用户密钥，应联系 AWS Support 并按 AWS 处置指南中的 root 凭据步骤操作。在 easyDNS 确认集成可安全使用前，不向已停用的集成重新提交新密钥。
  - title: 调查密钥使用并清理未授权访问
    hint: 保留 AWS CloudTrail 事件，在 Event history 核查对应访问密钥 ID、异常 IAM 用户、密钥、角色、策略、临时凭据及资源或 DNS 变更。检查所有区域、资源使用量和账单。按 AWS 账户入侵处置指南保留必要证据后清除未授权访问或资源、恢复受影响资源，并核对账户联系方式和 MFA。涉及滥用时联系 AWS Support；异常事件本身不能证明入侵。
  - title: 同时处置临时会话和长期密钥
    hint: 若暴露密钥已被用于取得 STS 凭据，仅轮换密钥还不够。按 AWS 针对不同凭据类型的指南设置显式拒绝，包括资源策略授权；仅移除允许策略可能仍留下访问。对于普通 IAM 角色，进入 IAM > Roles > 角色名 > Revoke sessions > Revoke active sessions，勾选知悉警告并确认。这会拒绝较早会话，也会中断合法用户；仍须阻止未授权的新会话。IAM Identity Center 权限集会话须改在 Identity Center 中吊销；服务关联角色会话不能使用这一 IAM 吊销流程。IAM 策略变更不能吊销由 root 派生的临时凭据，此类情况应联系 AWS Support。
  - title: 修改 easyMail 邮箱密码
    hint: easyMail 用户可自行打开惯用网页邮箱，进入 SETTINGS > PASSWORD，输入密码信息后 SAVE。管理员也可通过域名的 EMAIL > EASYMAIL > USERS > 邮箱 > CHANGE ACCOUNT PASSWORD，输入并确认新密码后 SAVE PASSWORD。随后更新使用旧密码的邮件客户端，并更换在其他服务复用的相同密码。厂商警告，未加盐的 SHA-256 哈希使较弱密码可能被破解；邮箱操作与控制面板重置分别进行。
  - title: 通过真实登录页完成控制面板重置
    hint: 自行打开 cp.easydns.com，按下次登录时的要求重置密码。easyDNS 称控制面板密码及哈希未泄露，此次重置仍作为预防措施执行。厂商另称 REST API 密钥及 Argon2id 哈希、动态 DNS 令牌及加盐哈希、安全问题和恢复码未泄露；不要与客户 AWS 密钥或 easyMail 邮箱哈希混淆。
  - title: 核实消息并跟进专门的事件更新
    hint: 联系方式和部分周期扣款资料可能使钓鱼更具迷惑性。通过 support@easydns.com 或官网核实可疑消息，不发送密钥。11 月 27 日通报称核心 DNS、域名、邮件、证书、转发及网站托管继续运行，easyRoute53 则停用。查看后续事件更新确认实际恢复及承诺的复盘；普通运行状态标记不能证明取证结束或集成已恢复。
sources:
  - name: easyDNS 11 月 26 日紧急 AWS 密钥告警
    says: 首次公开提醒客户所存 AWS 密钥遭冒用，要求立即轮换，直接通知相关用户并停用 Route53 集成。
  - name: easyDNS 11 月 27 日数据泄露披露
    says: 报告 AWS 入侵、更广的数据类别、未加盐的 easyMail SHA-256 哈希、密码操作、未涉及的凭据、持续调查及核心服务与集成的不同状态。
  - name: easyDNS 邮箱密码修改指南
    says: 给出 easyMail 用户通过网页邮箱修改密码，以及管理员另行修改的步骤。
  - name: AWS IAM 访问密钥更新指南
    says: 说明密钥创建、客户端迁移、停用、验证和删除；常规并行轮换流程不是继续保留已暴露密钥有效的理由。
  - name: AWS 官方账户入侵处置指南
    says: 涵盖凭据审计、CloudTrail、未授权 IAM 或资源清理、证据保留、恢复、账户资料和 MFA；属于通用处置指引，不代表本次遭入侵的是 AWS。
  - name: AWS IAM 角色会话吊销指南
    says: 给出角色会话吊销流程、对该角色所有受影响用户的影响，以及阻止未授权新会话的要求。
  - name: AWS 临时凭据权限控制指南
    says: 说明通过权限遏制临时凭据、资源策略授权及 root 用户的限制。
---

首次公开提醒是 easyDNS **11 月 26 日的 AWS 密钥告警**，而非 11 月 27 日较完整的数据泄露公告。easyDNS 称发现自身 AWS 账户遭未授权登录，并接报部分存放于 easyRoute53 的客户 AWS 密钥被冒用。公司已通知相关集成用户并停用集成。L4 基于已确认的入侵及报告中的下游凭据冒用；未公布受影响客户总数或资金损失金额。

11 月 27 日披露扩展了可能涉及的数据类别，依客户不同而变化：姓名、邮箱、所存地址、电话和传真。启用 Stripe 周期扣款的客户还可能涉及卡号末四位、到期年月、邮编及账单姓名、地址或电话。easyDNS 称从未存储完整卡号，攻击者也未取得完整卡号；这不表示全部账单字段均未受影响。

easyMail 涉及邮箱地址及邮箱密码哈希。哈希采用**未加盐的 SHA-256**，不是明文；厂商警告较弱密码可能被破解，并要求 easyMail 用户修改邮箱密码。它与预防性控制面板重置不同：easyDNS 称控制面板密码和哈希、REST API 密钥及其 Argon2id 哈希、动态 DNS 令牌及其加盐 SHA-256 哈希、安全问题答案和恢复码未泄露。

厂商报告已遏制事件，但仍在调查，承诺提供更完整的复盘。未公开技术入口或修复版本，并明确称事件与近期 PHP2Shell 漏洞无关。核心服务继续运行的声明，不能确定客户 AWS 凭据究竟被用于哪些操作。上述 AWS 调查及会话遏制步骤属于官方通用处置指引，不代表被攻破的是 AWS 本身。通报未证明邮箱内容被盗、域名遭劫持或 easyRoute53 已完成恢复。
