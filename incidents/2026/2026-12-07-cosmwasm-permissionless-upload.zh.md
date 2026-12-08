---
title: Cosmos Labs 因严重编译器报告，提醒各链限制 CosmWasm 合约上传
tags: [CosmWasm, Cosmos, Wasmer, 配置, 沙箱逃逸]
summary: Cosmos Labs 现建议将 CosmWasm 合约上传限制为治理或可信账户，以应对严重的 Singlepass 问题报告。上传限制不能修复编译器，也不能消除已存储恶意代码的风险。12 月 7 日指引说明了 11 月 30 日生效的弃用决定；引用的沙箱逃逸漏洞早在 9 月已披露。
splash: 允许任意账户上传合约的 CosmWasm 链，尤其仍使用受 CWA-2026-006 影响编译器版本的链。
wipe: 通过链治理限制上传，审计已存储合约，并协调升级到匹配的 wasmd／wasmvm 修复版本。
inTheWildNote: 引用的公告称未收到生产环境利用报告；这是预防性指引。
oneLiner: 当上传及实例化权限允许时，普通有资金账户便能将恶意合约交给暴露的编译器处理。
cves: []
fixed:
- product: wasmd 0.70 搭配 wasmvm 3.0.8
  status: 历史 CWA 门槛；当前维护配对为 wasmd 0.70.6／wasmvm 3.0.10。
- product: wasmd 0.61 搭配 wasmvm 3.0.8
  status: 历史 CWA 门槛；当前维护配对为 wasmd 0.61.17／wasmvm 3.0.10。
- product: wasmd 0.60 搭配 wasmvm 2.3.5
  status: 历史 CWA 门槛；当前维护配对为 wasmd 0.60.11／wasmvm 2.3.7。
- product: wasmd 0.54 搭配 wasmvm 2.2.9
  status: 历史 CWA 修复；当前版本指南将 0.54.x 列为停止维护，应迁移到维护中的分支。
- product: 不使用 wasmd 的 wasmvm 3.0
  status: 历史 CWA 门槛；当前受支持的 wasmd 分支使用 wasmvm 3.0.10。
- product: 不使用 wasmd 的 wasmvm 2.3
  status: 历史 CWA 门槛；当前受支持的 wasmd 0.60 使用 wasmvm 2.3.7。
- product: 不使用 wasmd 的 wasmvm 2.2
  status: 历史 CWA 修复；对应的 wasmd 0.54 分支已列为停止维护。
timeline:
- date: 2026年9月28日
  title: CWA-2026-006 修复及沙箱逃逸漏洞公开披露
  body: 公告描述节点进程内的原生代码执行及未授权代币增发风险，称未收到生产环境利用报告。这些是既有修复版本门槛，不是 12 月新发布版本。
- date: 2026年11月30日
  title: 上传配置弃用及赏金范围变更生效
  body: 后续 12 月 7 日通知将弃用生效日定为 11 月 30 日。只能通过无许可上传利用的问题不再支付赏金，早先报告仍按原范围处理，影响许可制链的问题继续属于范围内。
- date: 2026年12月5日
  title: 版本指南列出当前维护版本配对
  body: 指南列出 wasmd 0.70.6／wasmvm 3.0.10、wasmd 0.61.17／wasmvm 3.0.10，以及 wasmd 0.60.11／wasmvm 2.3.7。0.54.x 虽有历史补丁，仍列为停止维护。今天应优先部署当前配对，而非旧修复门槛。
- date: 2026年12月7日
  title: Cosmos Labs 发布运营指引及 Hub 治理草案
  body: 新通知建议限制上传并继续修补编译器。独立的 Hub 草案拟设置上传白名单，保留已存储开放代码的实例化能力；它仍是提案，并非已完成的参数修改。
- date: 2026年12月14日至21日（计划）
  title: Hub 提案拟提交及投票窗口
  body: 论坛草案计划 12 月 14 日链上提交，12 月 21 日投票结束，须通过后才执行。其他链仍须遵循各自治理或权限主体流程。
checklist:
- title: 通过本链获授权的流程限制新上传
  hint: 检查链上 code_upload_access 参数。新指引建议用 ACCESS_TYPE_NOBODY，仅允许治理或指定 wasm authority 上传；也可用 ACCESS_TYPE_ANY_OF_ADDRESSES 限定少量可信账户。ACCESS_TYPE_EVERYBODY 允许任意账户上传。多数链以 x/gov 为权限主体，须经验证者通过提案；修改本地文件不证明链上参数已改变。应核实实际生效的链上值，Hub 草案不会自动修改你的链。
- title: 与验证者协调应用既有匹配编译器补丁
  hint: 表格保留 CWA-2026-006 历史最低修复版本；部署应使用状态说明中的当前维护配对，而非旧门槛。用 go list -m github.com/CosmWasm/wasmd 检查，修改 go.mod 到选定的受支持版本，执行 go mod tidy 后提交，并与验证者协调破坏共识兼容性的链升级。libwasmvm_muslc.aarch64.a 或 libwasmvm_muslc.x86_64.a 静态库须与 wasmvm 版本一致。部署后运行 <appd> query wasm libwasmvm-version，确认已加载版本与选定发布及 go.sum 一致（当前受支持 wasmd 分支配对为 3.0.10 或 2.3.7）。停止维护的分支不提供补丁，应迁移到维护中的分支，不能仅因二进制版本看起来较新就认为足够。
- title: 审计已存储代码及仍保留上传权的地址
  hint: 上传门槛仅检查新上传。审查已存储合约，并通过治理撤销不再需要的白名单权限。限制 code_upload_access 或 instantiate_default_permission 能提高投递门槛，但不能移除编译器漏洞或消除既有恶意合约风险。公告还描述了禁用 MsgStoreCode、MsgInstantiateContract 及 MsgInstantiateContract2 来阻断新投递；协调修改前须评估应用依赖。仅重启节点不能撤销恶意增发余额。怀疑失陷时应保存证据并协调链专属处置；来源未给出公开攻击指标。
- title: 区分 Hub 提案规划与实际生效的保护
  hint: 草案保留 instantiate_default_permission 为 Everybody，因为既有应用依赖开放实例化；上传与实例化是两种权限。未来部署者标准要求上传权由多签或同等机制保管、合约管理密钥另由 DAO／多签持有，并提供具名安全联系人及披露渠道。依赖白名单前须跟踪治理实际执行。影响许可制链的问题仍可通过官方赏金计划报告；11 月 30 日范围变更不代表所有编译器风险已修复。生产运营方应通过新通知列出的联系方式，提供链上参数、wasmd 及 wasmvm 版本。
sources:
- name: Cosmos Labs 12 月 7 日运营指引
  says: 新指引说明 11 月 30 日弃用及赏金范围变更、两种受限上传设置、严重 Singlepass 报告、既有修复门槛、已存储代码审计及持续公告；没有宣布在野利用或新修复版本。
- name: CosmWasm 原始 CWA-2026-006 公告
  says: 9 月 28 日公开披露，列出受影响及修复的 wasmd／wasmvm 分支、攻击者上传及实例化前提、增发资金风险、未收到生产环境利用报告、配置限制、精确修复配对及运行库验证步骤。
- name: Cosmos Labs Hub 上传权限治理草案
  says: 12 月 7 日草案拟设置上传白名单，保留应用所需的开放实例化能力，列出未来部署者标准及暂定 12 月 14 日提交／12 月 21 日投票结束日期。既有代码及编译器补丁仍须关注，未声称投票已完成。
- name: CosmWasm 当前维护者版本指南
  says: 12 月 7 日更新，列出 12 月 5 日当前维护配对 0.70.6／3.0.10、0.61.17／3.0.10、0.60.11／2.3.7，以及历史版本和停止维护的 0.54.x，用于区分旧 CWA 门槛与当前发布／支持政策。
---

Cosmos Labs 的 **12 月 7 日运营警告**改变了 CosmWasm 链的推荐部署配置。公司称，因收到大量针对 Wasmer Singlepass 编译器的严重问题报告，已自 11 月 30 日起弃用无许可上传。这是面向主流区块链运行时的预防性警告，评为 L3，**不是新发现的在野攻击，也不是 12 月新编译器补丁**。

引用的 **CWA-2026-006** 于 9 月 28 日公开披露。特制合约可突破 WebAssembly 边界进入节点进程，造成未授权原生代币增发。攻击者须存储并实例化其控制的代码。开放权限使普通有资金账户也可达到此前提，受限权限能提高门槛，但已存储代码仍可能构成路径。公告称未收到生产环境利用报告。

运营方既须限制投递，也须修补编译器。治理门槛不能修复 Singlepass，既有合约仍经它执行。上表最低门槛属于 9 月公告的既有修复版本，当前维护目标另列，须协调链升级。新通知还改变了只能通过无许可配置利用的问题的赏金资格，但没有排除影响许可制链的问题。

Cosmos Hub 独立的 12 月 7 日草案仍是治理提案，涉及未来日期及应用兼容限制，不能据此认为 Hub 或其他链已限制上传。这些来源未公布被盗总额、受害者人数或公开攻击指标。
