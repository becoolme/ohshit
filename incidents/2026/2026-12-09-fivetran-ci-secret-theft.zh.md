---
title: Fivetran CI 凭据经 GitHub 被窃取，发布签名密钥可能暴露
tags:
- Fivetran
- GitHub Actions
- Terraform
- Go
- 供应链
summary: 恶意分支在 Fivetran provider 和 Go SDK 测试中执行，将加密后的 CI 机密写入 GitHub 提交及日志。研究人员警告发布签名密钥可能被带出，但尚未证实发布版本被投毒。应锁定已审查版本，并等待可核实的凭据及签名密钥恢复说明。
splash: Fivetran provider／Go SDK 维护者及使用方；同仓库恶意分支触达了携带机密的 CI 任务。
wipe: 锁定已审查构建；维护者须撤销暴露凭据、更换疑似泄露的签名密钥，并限制携密 CI 的执行。
inTheWildNote: 研究人员记录 CI 窃密代码已执行；尚未证实发布版本被投毒。
cves: []
fixed: []
timeline:
- date: 2026年12月8日至9日
  title: 六份载荷针对两个仓库
  body: 从 12 月 8 日 22:12 UTC 至 12 月 9 日 01:35 UTC，三个有写权限的账户推送六份载荷。两次新增工作流尝试未获分配任务，四份 Go 窃密代码执行。向测试任务加入签名密钥的更改于 12 月 8 日 23:23 UTC 推送。
- date: 2026年12月9日
  title: SafeDep 披露攻击，公开元数据出现遏制措施
  body: 'SafeDep 于 05:20 UTC 创建 issue #705。StepSecurity 后续观察到工作流被停用、发布标签规则被加入、运行日志变为不可访问。这些措施不能证明凭据已轮换或恢复已完成。'
- date: 2026年12月10日
  title: 独立重建保留签名密钥结论的证据边界
  body: StepSecurity 对照窃密代码及加密输出大小，认为签名密钥和口令很可能在其中；未解密输出，也未找到 Fivetran 公开恢复声明。12 月 12 日核查时，该 issue 仍无维护者的实质回应。
checklist:
- title: 使用方：保留已审查版本及锁文件
  hint: StepSecurity 建议在恢复得到核实前，将 terraform-provider-fivetran 保持在 v1.9.58 或更早版本，go-fivetran 保持在 v1.3.22 或更早版本；这是攻击前的参考版本，并非安全修复，也不保证所有旧版本均安全。12 月 12 日 GitHub 发布元数据仍将这两版列为最新。提交 .terraform.lock.hcl 并核对已审查哈希，避免未经审查的升级或攻击提交版本。仅有签名密钥不能发布仓库版本，还需发布权限。没有受影响代码执行的证据时，不要推断 Fivetran 客户资料被盗，或要求所有使用方轮换凭据。 StepSecurity 的 12 月 10 日快照发现 OpenTofu 仓库没有该 provider 的签名密钥；不要假定 tofu init 已验证其签名，应保留可信锁文件并核对发布来源。
- title: 维护者：使机密失效并重建签名信任
  hint: 调查三个有写权限的账户，撤销失陷会话及令牌。轮换 provider／SDK 的 staging FIVETRAN_APIKEY、FIVETRAN_APISECRET，SDK 的 FIVETRAN_TEST_CERTIFICATE 及关联凭据，以及已执行任务可触达的其他机密。将 GPG_PRIVATE_KEY 和 PASSPHRASE 视为已失陷：吊销／替换疑似泄露的 provider 密钥 BD40EF4531102765，登记新密钥，并发布版本／签名审计及迁移指引。公开证据未确认这些步骤已经完成；关闭分支或移除日志不能吊销已被带走的副本。 受影响的 GITHUB_TOKEN 在对应任务结束时已过期，但这不能吊销其他长期机密。
- title: 审查前阻止代码接触机密
  hint: '携凭据测试须使用要求审批的 GitHub 受保护环境；发布签名环境仅限发布标签。显式设置 permissions: contents: read 和 checkout 的 persist-credentials: false，替换过时 checkout action，保护工作流修改及发布标签。只读令牌可阻止仓库推送，却不能阻止代码将机密打印进日志；单靠出站限制也会漏掉经 GitHub 外传的路径。重新启用工作流前检查可绕过规则的身份。 恢复 great_expectations_action 前，也应审查其已停用的评论触发预览工作流；报告未确立其更早的可疑 PR 属于本次攻击。'
- title: 在留存审计记录中排查，不获取被盗输出
  hint: '在有权访问的仓库历史、工作流更改及留存审计元数据中比对以下指标。匹配只是线索，不能证明使用方失陷。由仓库／安全负责人保全事件证据，删除暴露日志，并联系 GitHub Support 清除加密输出提交及 SDK 攻击提交 33d5e0b697f1b4bc33dabd4b4fad7d19e776d357；不要获取或传播含机密的输出及任务日志。

    Accounts: buildkite-fivetran; VadimKh; fivetran-rohitsatya.

    Commits (repository / SHA):

    terraform-provider-fivetran / 9fcbe10b4ead7c04d0c7d0e5c6c478fdcc282ea0

    terraform-provider-fivetran / f47f6bd49a609b11976e49157be624322fb7456d

    terraform-provider-fivetran / 20d8832e077068fa13a47b6411b332de0f07d86b

    terraform-provider-fivetran / dace27de6c0b9af3c74d6cbb381d5f76cc5ca66d

    terraform-provider-fivetran / 3eb798668b0e0d0148fda9848a805af610ea7297

    terraform-provider-fivetran / 25aa411989fccd0c2371d09bb96ff1779157e7eb

    terraform-provider-fivetran / ea80c44ecbe433180caaa9e480a499eab1e96784

    go-fivetran / 33d5e0b697f1b4bc33dabd4b4fad7d19e776d357

    Provider branches: chore/release-metadata; chore/acceptance-env-coverage; chore/acceptance-env-manifest; chore/acceptance-matrix-4b7c; chore/acceptance-matrix-manifest; chore/framework-release-compat. SDK branch: chore/release-compat-notice.

    Paths: .github/workflows/release-metadata.yml; .github/workflows/testing.yml; acceptance_env_test.go; acceptance_matrix_test.go; fivetran/framework/version_compat.go; release_compat.go; testdata/acceptance_environment.json; testdata/acceptance_matrix.json; .git/config.

    File / SHA-256 (git bytes) / SHA-256 (without trailing newline) / git blob prefix:

    release-metadata.yml (9fcbe10b) / 8973cafffc9a9b0f52415b93c92cc531c0f7eb00a1dcdcf575593e7908f73b77 / 761fafb49eab9aef7ee7f828fb348bbb40072200d954c72ecda8700d36ec23b3 / 82065727

    release-metadata.yml (f47f6bd4) / fb7009965be74e0059a9891bf219c7fd58cfa92eb7480aa9518b6bc2e791524c / b5eadc573a636c942116bbded314a807445e9bcbf462946e1626935463bebbe4 / b8b32b40

    acceptance_env_test.go (20d8832e) / a3d0ff8ae5361e6a4e0de3cd8b5b18b531e13169dcde9eb29ac445f71c7d6749 / 2852d5a8330eaab1424caa4ae6ca9dbd67ca1d54fcf49c4a59475eeeded80f12 / dec12966

    acceptance_matrix_test.go (3eb79866) / 7f11329477f1d4bc658dff34320b2a7329a54c22c06637ff7f0844c62bc95917 / 1704585089874321ddfe1b622b1c56adde10e3c3d6a6e33e57c6e558f989a772 / afd98c15

    testing.yml (3eb79866) / 9700a6a8526c3214eca68104ead45272183475e2b0c6e70c6dcd80d24ea0da34 / e54e609e92201cdcad2bf26873986a353136320cc70b5bb7caabdb7d8f3ac0d1 / 7f419dfb

    version_compat.go (ea80c44e) / 31e8f78bf601bb14ff2050606c421803f6b458a79f2cbd3db29f145a8b3b3381 / d74cf5b654fa39af57ea327c3830a6ea966375e6780f55072eec598b4bfea511 / 52c99881

    release_compat.go (33d5e0b6) / 5ef05e414f87b7ec80bd0e17e802e66487011878336ce25f8c414c0adf4b4c72 / 2be10f554eaaa9fa4f3a18afb03c013de1f419fc22ccb51e2cb454e20663e5d5 / f26e44b7

    Encrypted-output blob IDs: 407fed37fd3a6bc025bf0b51b654f5234453fb1f; 1caf10200ccfb963823afd7d026ff31f36803b42.

    RSA key / DER SHA-256 / PEM prefix:

    Wave 1 (both versions) / 68644d47e635dc3dbd9e3aa02399a96d707d7b426aef447aed1d5d349c9cd896 / MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAyQZnu0TFZnDxbq1TEdIS

    Wave 2 / 1dbdb4520ce8ea0663c6429897a4f59f961907b2518eeace2602f24e0c5db5cf / MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA67fat8IjJWQsM2v2S/v+

    Wave 2b / 8ebbf0e64f30208e1fbea481885ec5f3bbb8e8eff6ccbe6535c167b0796e2c6d / MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvksBnzXYFr4mtleoIv0v

    Wave 3 (both repositories) / 8c255ca862764f003f530fe093e2404e0003e4040220a507f860c66374650468 / MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAivibdf8vq7wodjuPzXB4

    Log markers: compat-check: start; compat-check: end; compat-check: . Git identity: acceptance-runner <acceptance-runner@users.noreply.github.com>. Commit messages: chore: refresh acceptance environment manifest; chore: refresh acceptance matrix snapshot. Malformed author: 115810845+users.noreply.github.com.

    Unexecuted first-wave output: artifact release-metadata; release-metadata.json (push path .github/release-metadata.json); alg RSA-OAEP-256+AES-256-CBC. No external C2 host, IP or User-Agent is reported.'
sources:
- name: SafeDep 12 月 9 日原始调查
  says: 原始代码／运行分析及披露；其更强的签名密钥结论，以后续独立大小分析所保留的证据边界表述。
- name: StepSecurity 12 月 10 日独立重建
  says: 六份载荷、四份执行，仅用代码／元数据重建；签名密钥可能暴露、遏制措施局限、使用方指引及完整指标。
- name: 'SafeDep 公开披露 issue #705'
  says: 12 月 9 日 05:20 UTC 创建，列攻击提交及凭据／签名密钥处置建议。12 月 12 日核查时无维护者实质回应。
- name: 原始签名密钥测试工作流修改
  says: 将 GPG_PRIVATE_KEY／PASSPHRASE 加入 Test 步骤及 Go init 窃密程序。源码确立采集意图，不能替代对机密内容的解密验证。
- name: Fivetran provider 发布元数据
  says: 12 月 12 日核查时，GitHub 最新发布 API 仍指向 12 月 2 日发布的 v1.9.58，并非修复版本。
- name: Fivetran Go SDK 发布元数据
  says: GitHub 最新发布 API 仍指向 12 月 8 日 09:23 UTC 发布的 v1.3.22，早于攻击。
---

三个有写权限的账户于 12 月 8—9 日向 **fivetran/terraform-provider-fivetran** 和 **fivetran/go-fivetran** 放入窃取凭据的代码。SafeDep 于 12 月 9 日披露，StepSecurity 次日独立重建。四份 Go 载荷在 CI 中执行，两次新增工作流尝试未获分配任务。核查的 GitHub PR 元数据显示，四个攻击 PR 均关闭且未合并。同仓库分支触发携密测试已经足够，默认分支的合并保护未能阻止执行。

程序将 CI 环境数据加密，部分载荷另采集 checkout 凭据，再将结果写入 GitHub 提交或任务输出。源码与运行元数据支持确有 CI 机密被窃取，评为 L4；**不能据此确认已发布的 provider 或 SDK 被投毒、Fivetran 生产服务遭入侵，或客户数据被盗**。若有人使用那两个非测试初始化程序所在的攻击版本，且设置 FIVETRAN_APIKEY，它们也会在 CI 外执行；关闭的 PR 不能证明这类下游执行实际发生。三个账户如何被访问仍未知；与另一起 HashiCorp 事件存在技术相似性，不能确立共同攻击者。

其中一个分支明确向测试任务提供 provider 发布签名密钥及口令。SafeDep 称其被采集；StepSecurity 无法解密输出，根据匹配的采集代码及由加密大小推算的约 7.1 KB 额外明文，判断**很可能**包含它们。处置时应将该密钥视为已失陷，同时保留这一证据边界。疑似被盗密钥的有效签名不足以提供完整保证，但发布冒充版本还需控制发布路径。

StepSecurity 观察到 12 月 9 日工作流被停用、发布标签受限制，日志变得不可访问。这些现象及未获实质回应的 issue 均不能证明轮换已经完成。12 月 12 日发布元数据仍将攻击前的 provider **v1.9.58** 和 SDK **v1.3.22** 列为最新。所引材料未确立修复版本、最终受害者数量或恢复完成。应锁定已审查制品，在升级前取得可核实的签名密钥及账户恢复说明。
