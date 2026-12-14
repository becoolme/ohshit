---
title: 恶意 Firefox 诊断扩展针对 Banco do Brasil 凭据及浏览器会话
tags:
- Firefox
- Banco do Brasil
- 恶意扩展
- 会话窃取
summary: Socket 报告 19 款冒充银行诊断工具的恶意 Firefox 扩展；后期变种采集访问站点的凭据和会话。应移除所列扩展，在干净设备撤销会话并更换暴露秘密。条目使用量不是受害者数，已确认损失及全部下架仍未确立。
splash: 安装所列诊断扩展的 Firefox 用户；后期变种会暴露企业银行以外访问过的站点。
wipe: 保全证据并移除扩展，在干净设备撤销会话、更换暴露秘密；独立联系银行。
inTheWildNote: 已分析公开发布的恶意构建；已确认受害者总量及盗损未确立。
cves: []
fixed: []
timeline:
- date: 2026年2月11日
  title: 报告所述首个条目出现
  body: Socket 将所分析发行追溯至当日至 12 月 7 日；活动早于本次公开报告。
- date: 2026年8月17日
  title: 所分析构建出现全站采集
  body: Socket 识别出 Manifest V2 更新加入广泛的表单、Cookie 与浏览器存储采集；各构建能力不同。
- date: 2026年8月28日
  title: Mozilla 封禁另一个同族 ID
  body: 报告所述软封禁针对 diagnostico-usuario@websessiondiagnostic.com，并非后来列出的全部 19 款扩展。
- date: 2026年12月14日
  title: Socket 披露活动与恢复建议
  body: 报告称发布时 19 个条目仍在线；这是当时快照，不保证当前仍可访问，也不能证明已确认资金损失。
checklist:
- title: 隔离浏览器并保全扩展清单
  hint: 如怀疑正在失陷，应断开受影响设备的网络。停止在受影响配置中办理银行业务或登录其他服务。向响应团队保全可用的 Firefox 配置 extensions.json、about:support 中的 ID、安装版本、相关代理／DNS 日志及交易记录，不执行样本。比对以下全部 20 个公开 ID，包括另行封禁的同族扩展；安装显示名可能不同。取证后在 about:addons 移除已识别扩展，不要重新启用封禁副本或放开银行站点限制。以下 ID 已去活化；比对清单或应用确切 ID 策略时，将 [.] 替换为字面点号，不要访问对应域名。ID：`verificacao-chavej@chavejverificacao[.]com`, `chavej-verificacao-completa@chavejverificacao[.]com`, `diagnostico-usuario@chavejverificacao[.]com`, `diagnostico-usuarios@websessiondiagnostic[.]com`, `cliente-usuario@chavejverificacao[.]com`, `empresas@diagnosticoweb[.]com`, `cliente@chronvera[.]com`, `chronverasedan@unosedan[.]com`, `corsasedan@corsasedan[.]com`, `cliente@bb[.]com[.]br`, `auditoria@bb[.]com[.]br`, `portal@bb[.]com[.]br`, `gestor@bb[.]com[.]br`, `parte@bb[.]com[.]br`, `juridica@bb[.]com[.]br`, `aporte@bb[.]com[.]br`, `grupo@bb[.]com[.]br`, `seg@bb[.]com[.]br`, `portalcliente@bb[.]com[.]br`, `diagnostico-usuario@websessiondiagnostic[.]com`。
- title: 在干净设备撤销会话并更换暴露秘密
  hint: 通过已知银行渠道更改 Banco do Brasil 的 chave J 登录密码及账户密码。要求银行终止会话、检查转账；如在意外覆盖弹窗中输入授权码，重新登记授权设备。对于全站采集变种，其他访问过的服务也应视为暴露：撤销会话／令牌，并更换该扩展处于已安装状态期间输入的密码或秘密。移除扩展或仅改密码不能使已复制会话失效。联系已知客户经理，不使用冒充者的联系方式。
- title: 在受管银行业务设备封禁扩展 ID
  hint: 在 Firefox ExtensionSettings 中对每个确切 ID 设置 installation_mode 为 blocked，或使用已批准扩展白名单。Mozilla 文档说明，按 ID 封禁也会移除已安装副本。核实企业策略已生效及剩余扩展清单。扩展 ID 的 bb.com.br 后缀属于冒充线索，不代表银行认可；不要封禁银行的合法网站。尚无这些恶意扩展的修正版本。
- title: 检索全部公开网络指标
  hint: 报告公开 170 条 IOC，包括 89 个版本专属 SHA-256、20 个扩展 ID、7 个邮箱和 54 个攻击者域名。数量较多，哈希与确切版本对应关系请使用原文完整 IOC 表，不下载载荷。全部 53 个 C2 域名通过 HTTPS 使用 api. 主机及 /api/ 路径：`chavejdiagnosticoib[.]com`, `chavejdiagnosticos[.]com`, `chavejdiagnosticopj[.]com`, `chavejverificacao[.]com`, `autodiagnosticopj[.]com`, `diagnosticoacesso[.]com`, `diagnosticonet[.]com`, `diagnosticoportal[.]com`, `clienteeusuario[.]com`, `usuariodeacesso[.]com`, `portalsessiondiagnostic[.]com`, `sessionstateanalyzer[.]com`, `websessiondiagnostic[.]com`, `conexaoliberada[.]com`, `conexaousuario[.]com`, `cloud-layer-labs[.]com`, `core-dataflow[.]com`, `global-route-hub[.]com`, `aureonwatchwes[.]com`, `chronvera[.]com`, `maisondutempsa[.]com`, `corsasedan[.]com`, `temprasedan[.]com`, `unosedan[.]com`, `dubaipordosul[.]com`, `floripapordosul[.]com`, `mikonospordosul[.]com`, `balneariopapordosul[.]com`, `globalfactwire[.]com`, `primepriefing[.]com`, `metricnewsdaily[.]com`, `axisreports[.]com`, `vertexlnsights[.]com`, `lumvinox[.]com`, `nexocra[.]com`, `vareltrix[.]com`, `zensatia[.]com`, `kyantos[.]com`, `kryzloa[.]com`, `olyxias[.]com`, `viacntora[.]com`, `thrysveo[.]com`, `zelsora[.]com`, `rubytavern[.]com`, `turboember[.]com`, `biosincronia[.]com`, `terrafluxo[.]com`, `veridiaecso[.]com`, `ecoluamen[.]com`, `sustentiahub[.]com`, `biodinamixnet[.]com`, `orizonverde[.]com`, `partbela[.]com`。额外攻击者域名 `conexaoprotocolo[.]com` 出现在代码中，但所分析构建未将其用作 C2。攻击者联系邮箱：`suporte@chavejverificacao[.]com`, `contato@chavejverificacao[.]com`, `suporte@websessiondiagnostic[.]com`, `suporte@chronvera[.]com`, `suporte@unosedan[.]com`, `suporte@corsasedan[.]com`, `contato@portalsessiondiagnostic[.]com`。仅匹配不能证明失陷，未匹配也不能排除；共享托管或域名服务器本身不构成恶意端点。
- title: 将请求特征与域名、扩展证据关联
  hint: '/api/ 下公开的路由名包括 `cookies.php`, `dispatch.php`, `e01.php`, `e06.php`, `e08.php`, `fast-poll-trigger.php`, `get-client-config.php`, `headers.php`, `html-responses.php`, `inputs.php`, `jar.php`, `login.php`, `nx01.php`, `nx02.php`, `nx03.php`, `nx04.php`, `nx05.php`, `nx06.php`, `nx07.php`, `nx08.php`, `nx09.php`, `nx10.php`, `nx11.php`, `nx12.php`, `nx13.php`, `nx14.php`, `nx15.php`, `nx16.php`, `nx17.php`, `nx18.php`, `nx19.php`, `nx20.php`, `nx21.php`, `nx22.php`, `nx23.php`, `nx24.php`, `nx25.php`, `remote-commands.php`, `request.php`, `validate-activation-code.php`；报告还描述完整 e01.php–e08.php 系列。nx01.php–nx08.php 属于扩展路由；nx09.php–nx25.php 是从随包代码推断的面板路由，并非已观察的受害者流量。在现有 TLS 检查允许时，关联 HTTP 头 X-Transport-Enc: v1／X-Cache-Tag: v1、X-Poll-Type: fast／standard，字段 unit_ref、stroke_val、jar_pack、body_pack、pulse_on，以及含 v=1、iv、ct 的 JSON 封套。另外在保全的扩展代码中查找 `div-senha-conta`、`AUTOATENDIMENTO_MODAL_SUBMIT`、`/cfe-acesso/api/v2/token/`、`DRAW_SURFACE`、`UNINSTALL_EXTENSION`、`decodeAnchor`、`jarsByPeer`、`extinput_token`、`MaisonDuTemps-Transport-v1-7kN2pQx9mL4wR8`、`spmeTuDnosiaM`；这些代码字符串并非全是网络请求头。公网 IP 查询服务 api.ipify.org、icanhazip.com 及合法银行登录路径仅是上下文，不是攻击者 C2。共享 Cloudflare 域名服务器为 elisabeth.ns.cloudflare.com 和 simon.ns.cloudflare.com，只作关联上下文，不是专属恶意主机。共享落地页 SHA-256 为 `3fb63f17bf5581f478b90588c2d01823a6b1e104dda4c5fa3c82340a587e68f3`；源文件名及全部 89 个样本哈希见原文。不要访问可疑基础设施进行测试。'
- title: 独立核实支持人员，跟踪下架与损失处理
  hint: 提醒财务人员警惕主动联系的客服、诊断扩展及激活码。结束可疑联系，通过既有号码或客户经理联系银行，不透露授权码。通过 Mozilla／Socket 跟踪下架，通过银行处理个人交易；报告未确立已确认受害者总数、金额、赔付计划或全部下架。葡萄牙语痕迹不能证明攻击者国籍或已知团伙归属。
sources:
- name: Socket 原始 Firefox 银行扩展调查
  says: 12 月 14 日分析 19 个在线条目／89 个构建、此前另行封禁的同族扩展、170 条 IOC、全站会话窃取、条件化恢复及使用量／归属证据的局限。
- name: Banco do Brasil 企业防诈骗指引
  says: 说明冒充者诱导安装扩展／远控，建议通过官方渠道核实、保护授权码并联系客户经理封禁／更换密码；属一般建议，不确认本次活动损失。
- name: Mozilla ExtensionSettings 企业策略
  says: 说明按确切 ID 设置 installation_mode blocked 并移除已安装扩展，以及批准扩展策略和 ID 核实。
- name: Mozilla AMO 的 Gestor Juridica 元数据
  says: 公开元数据直接确认 gestor@bb.com.br 1.0.5、发布文件哈希、广泛权限及不采集数据声明；元数据本身不构成恶意代码分析。
- name: Mozilla AMO 的 GF Diagnostico Usuarios 元数据
  says: 公开元数据直接确认 diagnostico-usuarios@websessiondiagnostic.com 6.3.6 及发布哈希／权限；实时使用量会变化，不能作为受害者数。
---

Socket 于 12 月 14 日披露围绕假冒 Banco do Brasil 客服诊断工具的恶意 Firefox 扩展活动。前提是安装对应扩展；这不代表银行或 Mozilla 本身被攻破。主流浏览器商店中已确认发布恶意构建，且会话窃取可波及其他服务，即使初始银行目标较窄，仍支持 L3。

研究者追溯 **19 个条目及 89 个版本**，另有一个同族扩展此前被单独封禁。早期构建复制银行认证请求，后期构建采集访问站点的表单值、包括 HttpOnly 在内的 Cookie 和浏览器存储，还可用远程覆盖弹窗索取授权码。这些能力来自代码分析；Socket 未观察银行实时会话或操作者的诈骗流程。未经测试的公共后缀 Cookie 查询，不能描述为已证实窃取所有巴西域名的 Cookie。

Socket 发布时所述 **53 名日均用户**是未经独立核实的研究快照，并非 53 名已确认受害者：更新检查可能包括测试安装，也可能漏掉短期副本。尚无已确认损失金额、赔付或全部下架结果。归属仅基于痕迹推断，未确定具体攻击者。银行一般防骗建议独立描述相同诱骗方式，但未佐证本次受害者数。恢复需同时移除恶意扩展并使已复制秘密／会话失效；单纯更新浏览器不能撤销它们。
