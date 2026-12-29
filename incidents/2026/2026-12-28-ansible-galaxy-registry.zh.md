---
title: Ansible Galaxy 确认安全事件，研究人员追踪注册表凭据窃取
tags:
- Ansible Galaxy
- 供应链
- 凭据
summary: Ansible Galaxy 确认安全事件后持续离线。研究人员将攻击上传追溯至 12 月 7 日，建议核验历史制品、撤销 GitHub OAuth 授权并轮换发布令牌。StepSecurity 在恢复的 1,026 个版本中未发现面向用户安装内容的恶意改动，但调查缺口不支持全面解除警报。
splash: Galaxy 用户、发布者及 12 月 7—26 日下载者，包括镜像／缓存；允许上传的私有注册表亦需检查。
wipe: 保全缓存制品，与可信外部副本比较，撤销 Galaxy 的 GitHub OAuth 授权，并轮换发布令牌。
inTheWildNote: 社区确认事件，研究人员报告 Galaxy 基础设施遭实际利用。
cves: []
fixed: []
timeline:
- date: 2026年12月7日
  title: 研究人员追踪到针对 Galaxy 基础设施的上传
  body: StepSecurity 后续恢复 14 个针对导入工作进程及凭据的攻击上传。Lava 也将攻击日期列为 12 月 7 日；Red Hat 尚未自行公布根因或起始日期。
- date: 2026年12月26日
  title: Lava 报告入侵，Galaxy 离线
  body: Lava 称当天发现并向 Red Hat 报告入侵；社区最初将离线描述为维护。
- date: 2026年12月27日
  title: 离线期间出现导入器配置变更
  body: StepSecurity 识别到公开 galaxy_ng 配置变更，关闭导入期间的 ansible-doc；不能据此认定所有部署已修复或 Automation Hub 遭攻击。
- date: 2026年12月28日 14:20 UTC
  title: 社区确认安全事件及遏制措施
  body: 官方更新称已轮换凭据、使全部 Galaxy 会话失效；服务继续离线，调查、修复及验证仍在进行。
- date: 2026年12月28日
  title: 研究人员公布范围核查及剩余缺口
  body: Lava 提醒核验下载完整性。StepSecurity 检查 318 个 collection 的 1,026 个恢复版本，未发现面向用户安装内容的恶意改动，但仍有替换制品缺失、角色元数据、窗口末期及针对特定客户端等缺口。
- date: 2026年12月29日
  title: Lava 公布凭据暴露及精确上传时间
  body: Lava 将六个 collection、14 个版本定位于 12 月 7 日 09:02—09:18 UTC；StepSecurity 的镜像重建则给出 09:11—09:22 UTC。日志暴露 31 个 Galaxy API 令牌，其中包括 12 名管理员的令牌，以及 62 个 GitHub 用户令牌；数据库群体数量不代表确认受害者。
checklist:
- title: 保全任务实际下载过的制品
  hint: 盘点自 12 月 7 日起下载的 collection 和 role，包括旧固定版本的重新下载、临时 CI 任务、镜像／代理、私有 Automation Hub 及 Artifactory／Nexus 缓存。保留任务日志、原始归档及安装文件，不清空或重新同步缓存。StepSecurity 建议保留现有副本，在 Red Hat 说明哪些版本受影响之前避免重新从 Galaxy 下载；现有副本仍需核验，并非自动可信。
- title: 在 Galaxy 之外核验归档、依赖及角色来源
  hint: 用 ansible-galaxy collection list --format json 列出安装内容，检查 .info/GALAXY.yml 中的来源及版本。将原始归档与此前批准的 SHA-256 比较，或将文件与可信维护者发布标签／制品、获批准构建比较。同时审查 MANIFEST.json 依赖及 requirements.txt 变化。核对 role 应来自的 GitHub 仓库：即使仓库内容未变，Galaxy 指针仍可能不同。重新下载或版本标签相同不足以证明完整性。StepSecurity 称所检查社区制品未签名，collection verify --offline 仅对照归档自身清单。无法解释的差异需调查，但重新打包也会改变归档校验值。
- title: 撤销 Galaxy OAuth 授权并更换发布令牌
  hint: 如曾通过 GitHub 登录 Galaxy，打开 GitHub Settings > Applications > Authorized OAuth Apps，撤销 Ansible Galaxy。服务可用后通过官方渠道轮换发布者使用的 Galaxy API 令牌，包括 CI 发布动作使用的令牌；不要认为全局会话失效已撤销外部 GitHub 授权或所有被复制的令牌。Lava 12 月 29 日报告指出，配置请求读取邮箱及组织成员关系的权限；实际令牌权限与后续用途仍需调查。保留 GitHub／CI 访问证据，按事件响应流程调查未授权活动。
- title: 排查已公布的攻击上传指标
  hint: StepSecurity 列出 14 个归档哈希：exfilpoc 1.0.1 及 1.0.3—1.0.9；exfilprobe 1.0.1；exfilprobe2 1.0.1—1.0.2；以及 exfilprobe3、exfilprobe4、exfilprobe5 的 1.0.1。SHA-256 对照：exfilpoc 1.0.1 1b8b86bf4e53c3b1d1a9b904c3d6b6ef7b318d618984a47a420a26e735ff21bc; exfilpoc 1.0.3 4be42d355faf44b0677a53a38423d7e5be706bd168a3b937232b31b4268ad089; exfilpoc 1.0.4 60073b37caba938f446c86360e5508f7468398d176161d13bf9d0724b5b947d9; exfilpoc 1.0.5 b9494b3aa1db0febfb7497cac9b8510b0e7a37ac38097f005844dfb22040b2d9; exfilpoc 1.0.6 b26a9a52c397b8ab27f008b3cf392d5bf3515b91a09a3f30b4ce5dd18108bb08; exfilpoc 1.0.7 a8ca8eaab567d385d2be33e32cf7c550746c781ab5418d3593f14db3722ebdec; exfilpoc 1.0.8 db10ff9bd1461c69add7b1bfa7f16630b36dd91b7b79ce61d946cb009582fdd7; exfilpoc 1.0.9 3dab1e1c08024a634568f49cccaa8d5ab9926fea65ea8d4f71b48ffd1bb18913; exfilprobe 1.0.1 823640903810e9759a8ed13321673dc1e79e696b5727c46396d7576ecc1775a4; exfilprobe2 1.0.1 968d4a2a8fe1d97d58830554d55df6025d4900302d4aa528ecfad0cddaa69882; exfilprobe2 1.0.2 3c746a9c64448658e0f733227eb5bce78c9df12fc5a042e8f30292898fccaf1b; exfilprobe3 1.0.1 ea22f0d1d6ab804d7403dee715ad5ae9c268e52d08de3c3b8b1a802e6e5cd564; exfilprobe4 1.0.1 83c0cbe0f563cebd90466b0c6c27baf1787453ff616a1ceb335cb6de0fa6035b; exfilprobe5 1.0.1 b26894bb9d67baee7a13b95b5f5b93085a7032fa8e0be57b4a37458556db2a41。在导入日志中搜索 pwnfrag.py、模块 pwn 和 pwnfrag-db9-done。报告未给出 C2 IP／域名，所述输出通道是 Galaxy 自身导入错误界面。盘点暴露时，galaxy.ansible.com 与 ansible-galaxy-ng.s3.dualstack.us-east-1.amazonaws.com 是合法下载主机，不是恶意基础设施。名称／哈希／日志命中本身不能确定全部影响，未命中亦不能排除风险。
- title: 处理可疑执行并检查私有导入工作进程
  hint: 如无法解释差异，应将运行过该自动化的系统视为可能失陷，保全证据，并轮换其可访问的云、SSH、vault、网络设备及 CI 凭据。对于允许上传的自托管 galaxy_ng 或 Private Automation Hub，StepSecurity 建议在等待厂商修复期间，于 /etc/galaxy-importer/galaxy-importer.cfg 临时设置 run_ansible_doc = False，检查自 12 月 7 日起的导入并轮换工作进程凭据。这是研究者的预防建议，不代表每个私有实例或 Red Hat 托管 Automation Hub 均已遭利用。
sources:
- name: Ansible Community 官方事件通知
  says: 原帖子最初描述 12 月 26 日维护；12 月 28 日 14:20 UTC 更新确认安全事件、持续离线、凭据轮换、全部 Galaxy 会话失效及持续调查，未确认根因或 collection 篡改。
- name: Lava 原始协调披露
  says: 12 月 28 日研究披露将发现／报告列为 12 月 26 日、攻击列为 12 月 7 日，提醒 collection 完整性及高权限自动化风险，并给出证据保全与条件性凭据轮换建议；最初暂缓公开技术细节，12 月 29 日技术后续报告另列。
- name: StepSecurity 原始重建及制品核查
  says: 重建 14 个针对工作进程的上传、OAuth／注册表凭据目标及导入器缓解措施；检查 318 个 collection 的 1,026 个版本，未发现面向用户安装内容的恶意改动。说明覆盖缺口、全部哈希／搜索词、OAuth／发布令牌处置及自托管预防建议。
- name: Lava 12 月 29 日完整技术后续报告
  says: 报告服务器端文档片段执行、生产秘密及管理员令牌暴露、精确上传时间、数据库群体数量，以及 OAuth／令牌／私有导入工作进程预防措施；不能证明下游投毒或令牌后续使用。
---

Ansible Community **12 月 28 日 14:20 UTC** 的通知确认，公共 Galaxy 注册表发生安全事件。社区称网站继续离线，已轮换凭据并使全部 Galaxy 会话失效；调查、修复及验证仍在进行。论坛帖子最初为 12 月 26 日维护通知，不能将创建时间当作后续安全确认的日期。

Lava 称于 12 月 26 日发现入侵并私下向 Red Hat 报告，将攻击活动追溯至 12 月 7 日。StepSecurity 独立重建 **14 个上传**，目标包括 Galaxy 导入工作进程的基础设施凭据及用户的 GitHub OAuth 令牌。其根因分析涉及服务器端文档导入，并非用户仅下载 collection 就会自动运行该攻击代码。这些属于研究者结论，社区公告尚未确定具体漏洞、被窃令牌总群体或后续用途。广泛使用的自动化注册表基础设施已确认失陷，支持 L4，但不能据此声称下游包投毒已被证实。

Lava **12 月 29 日**技术报告依据导入记录，将上传定位于 **12 月 7 日 09:02—09:18 UTC**；StepSecurity 的镜像重建则给出 **09:11—09:22 UTC**，时间差异尚未解决。StepSecurity 根据公开代码推测 GitHub 权限可能仅限公开资料，Lava 则报告配置请求读取邮箱及组织成员关系。两者均未确立每个令牌的有效权限或后续用途。Lava 的导入日志证据暴露 **31 个 Galaxy API 令牌**，其中包括 **12 名管理员**的令牌，以及 **62 个 GitHub 用户令牌**。报告还列出生产数据库密码、AWS 密钥对、OAuth 应用客户端秘密、Django 秘密、Redis 密码及四名管理员的密码哈希。数据库统计的 **38,215 个用户账户、6,686 个 API 令牌、20,432 个关联 GitHub 账户**是存储群体，并非每条均被窃取的证明。管理员发布权限带来整个注册表的风险，但不能证明 collection 已被恶意替换或令牌后来被使用。

StepSecurity 恢复了 12 月 7—26 日发布的 **318 个 collection、1,026 个版本**；其中 374 个对照维护者标签，652 个对照历史版本并审查变化，未发现面向用户安装内容的恶意改动。其另一次针对 150 个热门 collection 的镜像比较发现 487 个版本逐字节相同。这些是审查样本，不是感染包、组织或受害者数量。研究无法排除九个未恢复的替换归档、历史 role 指针、镜像在 12 月 26 日 12:49 UTC 停止更新后的下载，以及针对特定客户端投放。Red Hat 托管 Automation Hub 的影响及凭据后续使用仍未确认。

应保全构建实际使用的原始归档及缓存；固定版本或重新下载均不能证明当时字节安全。与独立获批准内容比较并检查依赖变化，按研究者建议撤销 Galaxy 的 GitHub OAuth 授权、轮换发布令牌。所引公告尚未确立 CVE 或已发布修复版本。注册表遏制不代表取证清理完成、服务已恢复，或所有历史下载均安全。
