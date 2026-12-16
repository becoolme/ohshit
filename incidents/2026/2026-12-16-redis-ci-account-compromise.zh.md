---
title: Redis 确认 CI 凭据泄露、部分云备份被取走并轮换软件包签名密钥
tags: [Redis, GitHub Actions, 供应链, 云服务]
summary: Redis 确认内部 CI 任务泄露凭据，攻击者从通过第三方服务购买的 26 个入门级 Redis Cloud 数据库取走 8.4 MB 备份。Redis 已替换 APT 和 RPM 签名密钥，在已检查记录中未确认软件包或镜像被篡改。
splash: Redis 软件包、镜像、模块和 Terraform 用户应核验近期产物。Redis 已通知受影响的数据库所有者。
wipe: 按 Redis 指引替换软件包签名密钥，核验近期产物，并通过 Redis 支持核查备份可能暴露的情况。
inTheWildNote: Redis 确认 CI 凭据泄露，且部分 Redis Cloud 备份被取走。
timeline:
  - date: 2026年12月13日
    title: 攻击者访问 Redis 开发服务
    body: Redis 称攻击者进入测试结果管理服务，随后用失陷的访问密钥读取已存储凭据。
  - date: 2026年12月14日
    title: 失陷令牌被用于仓库活动
    body: 研究人员在九个公开仓库观察到恶意工作流修改，并在 Redis Cloud Terraform 提供程序仓库观察到临时分支。Redis 确认工作流在内部仓库运行，并称当天已吊销失陷的 GitHub 令牌。
  - date: 2026年12月15日
    title: Redis 确认已在事件清单所列仓库停用 CI
    body: Redis 称已在 208 个仓库停用 GitHub Actions。这一数字反映遏制范围。
  - date: 2026年12月16日
    title: 研究人员披露 CI 事件
    body: Aikido 称已通知 Redis。StepSecurity 找到一条仍保留的工作流运行记录，未发现已检查的发布产物被篡改。
  - date: 2026年12月16日 16:14 UTC
    title: Redis 确认内部凭据和客户备份暴露
    body: Redis 确认攻击者从通过第三方服务购买的 26 个入门级 Redis Cloud 数据库取走 8.4 MB 备份数据，并称已通知受影响的数据库所有者。
  - date: 2026年12月16日 18:00 UTC
    title: Redis 确认替换软件包签名密钥
    body: Redis 生成了独立的 APT 和 RPM 密钥，为当前提供的 APT 元数据和 RPM 软件包重新签名。官方客户端库未受影响。
checklist:
  - title: 替换已停用的 Redis 软件包签名密钥
    hint: 从 packages.redis.io 再次安装或更新前，按 Redis 事件公告链接的 Debian／Ubuntu APT 或 Rocky Linux／AlmaLinux RPM 指引操作。从有效信任配置中移除旧 Redis 密钥，按包格式配置新密钥，并测试仓库或软件包验签是否成功。更新仍信任旧密钥的 CI 构建环境及镜像站。按格式核对新密钥指纹：APT 为 7D18B3118601AE8E7164060C1DAFBC586C45B649，RPM 为 5DAA5A7FCE7450B903D32E3729433865E9392AB4。旧版共享公钥指纹为 54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C。保留其他软件源的密钥，保持软件包验签开启。
  - title: 盘点近期 Redis 部署并核验来源
    hint: 记录已安装版本、安装日期、镜像摘要、软件包校验和及 Terraform 提供程序锁文件的哈希，标记自 12 月 14 日起安装或重新构建的产物。对照事件前可信的哈希、发布标签及已验证的源码修订，保全可疑产物及日志。按摘要或校验和锁定获准产物，暂停未经核验的自动升级，包括仍待厂商核验的 Terraform 提供程序 v2.21.0。向 Redis 支持咨询计划中的升级时，提供当前版本、目标版本及产物类型。通过常规变更流程评估其他安全修复。
  - title: 核查 Redis Cloud 备份是否受影响
    hint: 通过既有 Redis 账户核实通知，或向 Redis 支持提供订阅及数据库 ID。若受影响，应评估被取走备份的内容，吊销并替换其中保存的机密，并按事件响应及通知流程处理暴露的数据。
  - title: 维护者审计 CI 和发布凭据
    hint: 保全仓库及 CI 运行历史。核查 StepSecurity 列出的受影响仓库，审计云、软件仓库及发布访问。吊销并替换已确认或有理由怀疑暴露的凭据。恢复发布前核验产物和标签。
sources:
  - name: Aikido 原始调查
    says: 记录未经授权的仓库活动、潜在暴露及发布比对，并链接厂商回应。
  - name: StepSecurity 独立 CI 与发布核查
    says: 找到一条仍保留的 Redis 工作流运行记录，并核查分发渠道及发布产物。
  - name: Redis 事件公告及软件包签名更新
    says: 确认内部 CI 凭据暴露、备份被取走、遏制措施、发布核查及两把替换密钥，并链接官方 APT 和 RPM 迁移指引。
  - name: Redis APT 软件包签名指引
    says: 列出新旧指纹及 Debian／Ubuntu 密钥迁移指引。
  - name: Redis RPM 软件包签名指引
    says: 列出新旧指纹及 Rocky Linux／AlmaLinux 密钥迁移指引。
---
Redis 将事件追溯到 12 月 13 日测试结果管理服务遭访问，以及攻击者使用失陷访问密钥读取已存储凭据。次日，攻击者使用失陷的 GitHub 令牌修改公开和内部仓库。Redis 确认内部仓库的恶意工作流在任务输出或文件中暴露了凭据。StepSecurity 找到一条仍保留的公开 RediSearch 工作流运行记录，但该记录无法确定哪些公开仓库凭据被取走。Redis 核查了被删除运行的记录，并轮换有风险的凭据。公司称已替换 Redis JSON、Redis Time Series 和 Redis Bloom 的发布 GitHub App 密钥，并在核查其他云服务、AI 服务及 crates.io 凭据。

Redis 称攻击者从**通过第三方服务购买的 26 个入门级 Redis Cloud 数据库**取走 **8.4 MB** 备份。公司禁用了存储访问密钥，并通知了数据库所有者。公告称未涉及其他 Redis Cloud 层级，也未公开备份包含哪些客户数据字段。

Redis 在所查的 12 月 14 日软件分发审计记录中发现读取活动，未发现攻击者写入或删除。在截至 12 月 15 日 04:55 UTC 的 Docker Hub 核查中，Redis 未确认攻击者活动。Aikido 和 StepSecurity 未在所查产物中发现恶意改动。Redis 已核实恶意工作流未推送到 Redis Cloud Terraform 提供程序仓库，但仍在比对 **v2.21.0** 的源码和构建记录。本事件没有通用的修复版本。

12 月 16 日 18:00 UTC，Redis 表示已将原有签名密钥替换为独立的 APT 和 RPM 密钥，并为现有仓库元数据和 RPM 软件包重新签名。公司也说明了将签名生成迁移到 AWS KMS 的做法，使私钥远离 GitHub Actions。使用 packages.redis.io 的用户应在再次安装或更新前遵循厂商的替换指引。已确认的 CI 凭据暴露及客户备份被取走支持评为 L4。
