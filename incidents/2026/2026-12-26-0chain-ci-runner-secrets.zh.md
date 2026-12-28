---
title: 0chain CI 将机密交给新自托管 runner，是否遭入侵尚未确认
summary: StepSecurity 发现 0chain 的 13 个仓库中有 17 个成功任务加载了 73 个不同名称的机密，并写入 runner 本地文件。账户接管、机器归属及第三方读取尚未证实；之后两次 SSH 持久化尝试没有运行。维护者应轮换机密，审计 runner 和账户。
splash: 所列 13 个仓库中可经内部工作流推送及自托管 runner 获取的 CI 机密；下游失陷未确认。
wipe: 轮换受影响 CI 机密，保护涉事账户，移除未知 runner，并重建自己拥有的受影响机器。
inTheWildNote: 机密落盘任务已运行；账户接管及未授权读取输出尚未确认。
timeline:
  - date: 2026年12月21日
    title: 13 个仓库运行机密落盘任务
    body: StepSecurity 识别到 08:42 至 15:47 UTC 的 17 个成功任务，加载 73 个不同名称的机密，并写入新自托管 runner 的 /root/zz_*.b64。
  - date: 2026年12月22日
    title: 后续首次 SSH 密钥尝试未运行即关闭
    body: system_test PR 1172 于 15:52:29 UTC 创建，15:52:43 UTC 关闭。StepSecurity 称任务未获批准，从未启动。
  - date: 2026年12月26日
    title: 公开安全警告后，第二次待审批尝试关闭
    body: s3-migration PR 157 于 12:16:47 UTC 创建；StepSecurity 在 15:12:58 UTC 发布 issue 158，要求不要批准。PR 于 20:39:11 UTC 关闭；研究者称没有任务启动。
  - date: 2026年12月28日
    title: 研究者公布完整分析和暴露范围
    body: StepSecurity 描述成功的本地机密写入、被阻止的后续尝试及未决归因；尚未确认机密轮换或新 runner 移除。
checklist:
  - title: 盘点并轮换受影响仓库的机密
    hint: 维护者应检查 system_test、zs3server、zboxcli、0dns、gosdk、HelloWorld-iOS、0chain、zwalletcli、rclone_zus、dex_subgraph、s3-migration、HelloWorld-Android 和 blobber。把已交付的值按暴露处理，通过签发方更换／撤销云凭据、GIT_TOKEN、签名密钥、SSH 密钥、服务器密码、仓库／API 令牌及钱包／配置资料。更新合法使用方，核实旧凭据失效。73 统计不同名称，并非独立凭据值。gosdk、zboxcli、zwalletcli 和 rclone_zus 的任务还曾有仓库内容写入权限的 GITHUB_TOKEN；临时令牌在任务结束时过期，但须检查有效期间的仓库修改。没有已确认的受污染版本或客户钱包损失。
  - title: 审计账户和新 runner 注册
    hint: 检查组织／仓库审计记录中的 runner 注册、权限及 guruhubb、service-0chain、aslamovyura 活动。研究者认为接管可能性较高，但未证实，第三个账户的关联最弱。撤销可疑会话、令牌和 SSH 密钥，重置受影响密码，并要求管理员使用强 MFA。查明 zz runner 的注册人，以及 blobber6、blobber7、blobber10 的实际控制者；标签或主机名不能证明机器归属。
  - title: 将完整公布标记与授权活动关联
    hint: '报告公布账户、工作流、runner、文件、日志、SSH 及提交标记，没有给出外部外传目的地。检查 .github/workflows/zz_*_exfil.yml、zz_w104_066.yml、w168-015.yml；/root/zz_*.b64；runner 名 zz-w70-* 至 zz-w80-*；标签 zz*（含 zzw75a、zzw80a）；机器 blobber6、blobber7、blobber10；日志 W104_066_JOB_START、W168_015_KEY_INSTALLED、W168_015_MARKER_20261226；SSH 注释 zz-bulk-2026-12-19、w168-015-20261226。指纹为 SHA256:6ipFcVySPPEZjzMev55DRNp1WhoLXLIiBXuDhiAHI9I（1172）和 SHA256:BNQnEwXko/1aDyXLyWtbUsORACtbCHuqd1V5hXp3wos（157）。提交标记为 gosdk eb44b2e3f17d、0chain 9b6de8684ec2、system_test 630325953b5e、s3-migration a505b29cb85c。完整证据表见原始报告。结合时间戳、账户授权及服务器记录判断；单个标记命中不能证明失陷。不要为调查下载公开的含机密日志或产物。'
  - title: 移除未知 runner 并调查自己拥有的机器
    hint: 停用不认识的 runner 注册，保全有权访问的审计证据。执行过未知代码的 runner 应按失陷处理，并从可信基线重建自己拥有的机器。检查 /root/.ssh/authorized_keys、runner 程序文件、.credentials、.credentials_rsaparams、Runner.Worker.orig 及 *w99* 痕迹。两项所报告的 SSH 密钥工作流没有运行；密钥注释或待审批任务不能证明持久化已安装。排查其他入口及后续凭据使用。任务绿灯且没有外传上传步骤，并不意味着本地机密写入安全。
  - title: 限制后续工作流及 runner 访问
    hint: 收紧管理员权限，将 runner 组限制到获准的仓库／工作流。部署和签名机密放入有分支规则及必需审核人的 environment。所有外部贡献者均需批准，批准前阅读工作流修改。可行时移除公开仓库的自托管 runner。默认 GITHUB_TOKEN 权限设为只读，对新增自托管 runner 注册告警。外部 PR 审批阻止了后两次尝试，但未保护仓库内部推送工作流所请求的机密。
sources:
  - name: StepSecurity 12 月 28 日原始分析
    says: 报告 runner 本地机密写入、完整 13 个仓库、73 个不同名称、指标、被阻止的后续尝试及防御步骤，明确保留账户接管、归属及盗取未证实的限制。
  - name: StepSecurity 在 issue 158 中的公开安全警告
    says: 12 月 26 日 15:12:58 UTC 创建公开安全警告，要求不要批准 PR 157，并称细节已私下发信。支持首次公开披露日期，不能证明盗取成功。
  - name: s3-migration PR 157 公开元数据
    says: 确认外部 fork PR 于 12 月 26 日创建及关闭且未合并。执行结果来自研究者分析，不能仅凭关闭推断。
  - name: system_test PR 1172 公开元数据
    says: 确认 12 月 22 日创建／关闭时间及 fork 来源，不能独立证明任务是否执行。
---

StepSecurity 在 12 月 28 日的分析中发现，12 月 21 日 **0chain 的 13 个仓库中有 17 个成功 CI 任务**加载了 **73 个不同名称的机密值**，这些数量来自研究者观察，尚未获独立核实。工作流将 base64 编码的值写入新引入的自托管 runner 本地文件。报告没有描述这一阶段的上传步骤或公开机密转储。控制 runner 磁盘的人可以读取这些文件，因此仅靠出站网络规则无法遏制这种暴露。

研究者怀疑账户遭接管并注册了攻击者控制的新 runner，但明确表示两者均未证实。12 月 21 日的操作也可能得到仓库所有者授权，尽管研究者认为这种解释下的操作仍不安全。主机名不能确定机器是否属于 0chain。尚未确认第三方读取文件、发布版本被污染、客户钱包被盗或下游损失。本文以 L3 记录有文档证据的重要 CI 机密暴露，恶意归因仍有争议。

之后两项 fork PR 尝试安装 SSH 持久化或查看 runner 机密；报告称任务均未启动，因此属于尝试，不是已确认持久化。**12 月 26 日的公开安全警告**支持本文的披露日期，完整技术报告于 12 月 28 日发布。向维护者披露不代表轮换、账户恢复或 runner 清理已经完成；已观察到的第一阶段使用仓库内部的分支，因此不受外部贡献者审批约束；工作流未指定 environment 也能请求机密。注册 runner 需要仓库或组织管理员权限，但实际注册这些机器的人仍未知。base64 不会加密写入的值。运维人员须同时调查权限和接收 CI 机密的机器。
