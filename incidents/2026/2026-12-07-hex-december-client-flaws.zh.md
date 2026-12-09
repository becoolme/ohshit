---
title: Hex 生态客户端修复 Windows 命令注入及跨仓库令牌泄露
tags:
- Hex
- Windows
- Erlang
- 命令注入
summary: Hex 12 月批次修复两项 Windows 浏览器打开命令注入，以及 hex_core／rebar3 向自定义仓库 API 泄露 Hex.pm 凭据的问题；后者不限操作系统，Hex Mix 客户端不受该项影响。按组件升级 Hex 至 2.8.0、hex_core 至 0.22.0、rebar3 至 3.28.1。未报告在野利用。
splash: 打开 API URL 的 Windows 客户端；使用无专用 API 密钥的自定义 API 的 hex_core／rebar3 用户或 CI。
wipe: 按组件升级 Hex 至 2.8.0、hex_core 至 0.22.0、rebar3 至 3.28.1；检查自定义 API 凭据并暂停未修补的 URL 打开流程。
inTheWildNote: 已公布示例；这些来源未报告在野利用。
oneLiner: 不可信 API URL 可经 Windows 命令解释器执行命令；另一条认证回退路径会把 Hex.pm 登录凭据交给自定义仓库的 API。
cves:
- name: 设备授权浏览器打开路径
  description: GHSA-f4x4-qhcf-rrwh：Windows 设备认证启用 open_browser，或向打开函数传入不可信 URL 时受影响。范围为 Hex >=2.5.0 且 <2.8.0、hex_core >=0.19.0 且 <0.22.0，以及 rebar3 自 3.27.1 起；rebar3 修复见版本及源码证据。采用 CVSS 4.0。
- name: 组织认证及待审批版本浏览器打开路径
  description: GHSA-32v6-xv6r-7w2f：Hex >=2.6.0 且 <2.8.0 在获取依赖时打开组织认证 URL；自 2.7.0 起也打开待审批版本的审批 URL。影响 Windows 及缺少 xdg-open 的 WSL。采用 CVSS 4.0。
- name: 向自定义仓库 API 回退发送全局凭据
  description: GHSA-jpr7-62cv-j99c：hex_core >=0.19.0 且 <0.22.0 及 rebar3 自 3.27.1 起，将 Hex.pm OAuth 凭据回退发送至缺少自身 API 密钥的独立仓库 API，自 0.20.0 加入的路径还可泄露 CI Workload Identity 令牌。不限操作系统；Hex Mix 不受该项影响。CVSS 4.0 7.1 分。
fixed:
- product: Hex Mix 集成
  status: 修复两条客户端浏览器打开路径
- product: hex_core
  status: 修复设备授权打开路径和跨仓库凭据泄露
- product: rebar3
  status: 更新 hex_core；标签内置源码修复浏览器打开及自定义 API 凭据回退
timeline:
- date: 2026年12月7日
  title: 三项客户端安全公告公开
  body: EEF CNA 及维护者公告披露两项 Windows 命令注入及一项不限操作系统的自定义仓库 API 凭据泄露；未报告攻击行动。
- date: 2026年12月7日
  title: 客户端版本修复打开路径及凭据路由
  body: Hex 2.8.0 修复两项浏览器命令注入；hex_core 0.22.0 还限制全局 OAuth 及 Workload Identity 凭据仅供 Hex.pm 使用。rebar3 3.28.1 更新该库，标签源码验证两类修复；公告修复字段不完整。
checklist:
- title: 升级所有受影响的本地及 CI 客户端
  hint: 执行 mix local.hex --force 安装 Hex 2.8.0。直接使用 hex_core 的项目应升至 0.22.0 或更高版本，核对实际解析构建。rebar3 使用 3.28.1；通过 rebar3 local install 安装的可运行 rebar3 local upgrade，否则使用官方发行文件或包管理器更新。分别检查 Windows 运行器和开发机；修补托管仓库不会更新本地可执行文件。
- title: 修补前暂停受影响的浏览器打开流程
  hint: 调用 hex_api_oauth:device_auth_flow/5 的应用可不传 open_browser 选项，改为向用户显示验证 URL。这只是 CVE-2026-141137 的公告缓解方法。CVE-2026-141260 未公布替代措施：升级前避免受影响的 Windows／WSL 组织认证依赖获取，以及待审批版本 URL 打开；不能假设停用一个认证打开函数即可覆盖所有调用。
- title: 移除不安全的自定义 API 凭据回退，并处理可能已发送的凭据
  hint: CVE-2026-141265 的公告缓解方法是：每个有独立 api_url 的仓库均设置该服务签发的仓库专用 api_key，不要复用 Hex.pm 凭据。升级仍应优先；检查所有本地及 CI 仓库，包括 rebar3 pkgs <name> 会遍历的配置。仅配置 Hex.pm 及其组织的用户不受该项影响，Hex Mix 客户端也不受此项影响。若在上述受影响配置下可能已向任何非 Hex.pm API 发送 Hex.pm 凭据，即使该服务本身可信，也不要继续向其提交 Hex.pm 的 2FA 码；通过 Hex.pm 官方账户设置撤销受影响会话／令牌并重新认证，核查发布及 CI Workload Identity 活动；对可能泄露的 CI 身份，暂停相关任务并通过 CI／目标平台的可信身份设置限制其授权，不能假设退出 Hex.pm 就会撤销 CI OIDC 令牌。此项跟进针对实际请求路径，不代表所有账户已经失陷。
- title: 检查 API 配置并调查真实命令执行
  hint: 攻击者须控制配置的 API 响应或篡改响应；普通依赖获取本身不能证明失陷。检查意外 API 地址及认证／审批 URL。作为防御性跟进，如出现可疑浏览器打开行为，保存客户端、CI 及 Windows 进程记录。若实际执行了未授权命令，隔离主机，通过签发方撤销或轮换该进程可访问的凭据。公开示例不是某次攻击专用的排查指标，尚无确认受害者总数。
sources:
- name: EEF CNA：设备授权打开路径
  says: 12 月 7 日披露；Windows、API 响应控制、浏览器选项、版本范围、公开示例、环境变量暴露及 CVSS 4.0 7.7 分。此记录中的 rebar3 范围没有上界。
- name: EEF CNA：Hex URL 打开路径
  says: 12 月 7 日披露；Hex 2.6.0 至 2.8.0 之前、独立的获取依赖／发布调用、Windows 及缺少 xdg-open 的 WSL、无替代措施，以及 CVSS 4.0 7.7 分。
- name: 维护者设备授权公告
  says: hex_core 0.22.0 修复；列出 Hex 至 2.7.0、rebar3 至 3.28.0，但其修复版本字段留空。与 CNA 属于同一披露来源。
- name: 维护者 Hex URL 公告
  says: 公告仍称没有修复版本及替代措施，但 2.8.0 版本说明明确列出此 CVE 修复；保留证据差异，不推断同日发布的精确先后。
- name: Hex 2.8.0 版本
  says: 12 月 7 日版本明确修复两项 CVE，使用 rundll32 URL 处理替代 cmd /c start。另包含独立的注册表签名变更。
- name: rebar3 3.28.1 安全版本
  says: 12 月 7 日安全版本将 hex_core 更新至 0.22.0。
- name: rebar3 3.28.1 标签内置 OAuth 打开函数
  says: Windows 打开函数经 spawn_executable 将 URL 作为参数交给 rundll32 的 url.dll,FileProtocolHandler，不经过 cmd 解释器。
- name: Hex 事件后续报告：客户端更新步骤
  says: 给出 mix local.hex --force 和按安装方式选择的 rebar3 更新方法；其中的服务端入侵调查属于另一个事件。
- name: EEF CNA：跨仓库令牌泄露
  says: 仅自定义 API／缺少专用密钥及登录或 CI 身份条件下受影响；Hex Mix 和仅用 Hex.pm 的配置不受此项影响；7.1 CVSS 4.0。
- name: 维护者跨仓库令牌公告
  says: hex_core 0.22.0 修复；每个有独立 api_url 的仓库设置自身 api_key 是缓解办法。
- name: hex_core 0.22.0 版本
  says: 同批修复命令注入及 CVE-2026-141265 的全局 OAuth／Workload Identity 凭据路由。
- name: rebar3 3.28.1 标签认证路由
  says: 自定义 API 不再获取全局 OAuth；Workload Identity 只为 Hex.pm 仓库执行。
---

本批客户端安全漏洞于 12 月 7 日披露，与 [11 月 Hex 仓库服务器入侵](/zh/incidents/hex-registry-intrusion/)不同。同一 12 月 7 日 Hex 2.8.0／hex_core 0.22.0／rebar3 3.28.1 发布批次修复这些相关客户端问题，因此合为一条。主流软件包客户端及公开命令注入示例支持评为 L3；来源未确认攻击利用或受害者数量。

对于命令注入，攻击者须控制客户端使用的 API 响应，或能够篡改响应。这不表示所有官方 Hex 响应都不可信，也不表示下载一个包就会触发漏洞。Windows 命令解释器的环境变量展开可在处理注入分隔符前破坏脱字符转义。命令以客户端用户权限执行；环境变量也可能被放进打开的 URL，暴露进程凭据。

**CVE-2026-141137** 涉及 hex_core 及内置副本的设备授权打开函数。在指定的 Windows／浏览器打开条件下，影响 Hex **2.5.0 至 2.8.0 之前**、hex_core **0.19.0 至 0.22.0 之前**及 rebar3 自 **3.27.1** 起的版本。**CVE-2026-141260** 影响 Hex **2.6.0 至 2.8.0 之前**在获取依赖时启动组织认证的路径；待审批版本打开路径自 **2.7.0** 加入。第二项也影响**未安装 xdg-open 的 WSL**。不能把此 WSL 条件扩展到全部设备认证实现。

原始公告字段尚未完全同步：一项仍称没有 Hex 修复版本，另一项将 Hex／rebar3 修复字段留空，CNA 中的 rebar3 范围则没有上界。**Hex 2.8.0** 版本说明明确列出两项 CVE 修复。**hex_core 0.22.0** 是维护者给出的设备认证修复；**rebar3 3.28.1** 更新该库，其标签内置源码直接调用 rundll32 并传入 URL 参数，不再调用 cmd。这些版本及源码事实支持升级建议，不应把未同步的公告字段当成新发现的未修复漏洞。

**CVE-2026-141265** 是不同的凭据路由问题，**不限操作系统，且 Hex Mix 客户端不受影响**。当用户已登录 Hex.pm，或 CI 使用 Workload Identity，且请求目标是有独立 `api_url`、没有自身 `api_key` 的非 Hex.pm 仓库时，全局 OAuth 凭据会被回退发送给该 API。API 可索取 2FA 码；令牌到期刷新还可能发送刷新令牌，CI 路径可交出 Hex.pm audience 的 OIDC 令牌。Workload Identity 路径自 hex_core 0.20.0 加入；0.21.0 的 audience 检查仍不能阻止自定义 API 以 hexpm 作为 audience 请求令牌。这些凭据可被用于冒充用户并发布包，但来源没有报告实际盗号或投毒。受影响范围为 hex_core **0.19.0 至 0.22.0 之前**及 rebar3 自 **3.27.1** 起；`rebar3_hex` 自 **7.3.0** 的相关任务也调用该库，应核对实际解析的 hex_core。3.28.1 标签源码把全局 OAuth 及 Workload Identity 限制到 Hex.pm 及其组织，支持本次升级建议。
