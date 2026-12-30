---
title: Trellix 确认 HX 设备漏洞遭利用，发布应急热修复指引
tags:
- Trellix
- 终端安全
- 管理控制台
summary: CISA 现已将三个 HX Console CVE 全部列为已遭利用。应按 Primary 或 DMZ 的准确构建核对安全内容包；较早的 5.3 构建需要更高内容版本。隔离 HX-DMZ 并应用 HF1，保全证据，按 Trellix 指引排查和恢复。
splash: 代理网页服务可达的 HX 设备，尤其是面向互联网的控制器。所有配置均应修补。
wipe: 隔离 HX-DMZ 并安装 HF1。对于 HX，按构建核验安全内容包，与 Trellix 协作排查失陷并按厂商指引恢复。
inTheWildNote: CISA 现确认三个 HX Console CVE 均已遭利用。
cves:
- name: 服务端请求伪造导致未认证执行
  description: 能访问控制台的远程客户端可能无需登录即可执行命令。
- name: 认证绕过与受保护资料暴露
  description: 未认证远程客户端可能读取受保护的 HX Console 资料。
- name: 授权绕过及不受限的文件上传
  description: 未认证远程客户端可能绕过授权检查并上传文件。
timeline:
- date: 2026年12月5日
  title: Trellix 确认客户环境发生利用
  body: 公司称收到少量客户报告，未公布确切受影响数量。
- date: 2026年12月7日
  title: Trellix 发布手动热修复
  body: 厂商在后续自动推送前发布 Hotfix 22，并称已修补自有 HX 基础设施。
- date: 2026年12月12日
  title: Trellix 推送 Hotfix 25
  body: 公司向在线设备自动部署更新并通知 HX 客户。厂商称该更新会移除 HX Host Remediation Module。
- date: 2026年12月14日
  title: Trellix 公布设备事件和 HX Console 记录
  body: Trellix 发放安全内容包 999.108 和 999.208。公开事件页面与控制台 CVE 记录所列编号不同。
- date: 2026年12月15日
  title: Trellix 更新公告，爱尔兰 NCSC 建议修补
  body: 厂商提供核验和恢复步骤。NCSC 列出三个公开的 HX Console CVE，并指向 Trellix 支持公告。
- date: 2026年12月16日
  title: Trellix 新增 HX-DMZ 应急指引并更正 CVE 列表
  body: 当前公告要求立即切断 HX-DMZ 设备的网络连接并应用 HX-DMZ HF1。三项 CVE 现与公开 HX Console 记录一致。
- date: 2026年12月30日
  title: CISA 将三个 HX Console CVE 全部列为已遭利用
  body: KEV 加入 CVE-2026-13403、CVE-2026-107101 和 CVE-2026-107105，FCEB 处置期限均为 1 月 2 日；13403 另被明确标记为须取证排查。
checklist:
- title: 隔离并修补 HX-DMZ 设备
  hint: Trellix 要求 HX-DMZ 客户立即切断设备的网络连接并应用 HX-DMZ HF1。请与 Trellix 支持协作隔离和恢复。
- title: 按准确构建及渠道核对厂商包矩阵
  hint: 记录 Primary 或 DMZ 角色及版本，用 show images hotfix 核验已安装热修复，再对照下表和厂商矩阵。Primary 10.0.1／10.0.2／10.0.4／10.0.5 及 5.3.3 需要 999.108／999.208 或更高内容包；Primary 5.3.0–5.3.2 需要 999.109／999.209 或更高。Primary 10.0.5 的文档手动替代方式要求安装 HF22、HF24 和 HF25。DMZ 10.0.4／10.0.5 需要 999.110／999.210 或更高内容包，HX-DMZ HF1 是手动替代方式。达到对应矩阵门槛的安全内容包包含此前热修复；控制器已通过该内容包完成更新时，无需额外手动安装补丁，但仍须隔离及排查失陷。Hotfix 25 会禁用并卸载 HX Host Remediation Module。其他构建及包应向 Trellix 核实；安装补丁无需重启，但失陷检查流程需要重启。
- title: 与 Trellix 支持协同排查和恢复
  hint: 向厂商索取指标及检查方法。保全证据，使用厂商支持的检查方法或离线磁盘映像，因为失陷设备上的检查可能不可靠。Trellix 要求重启后才可确认排查结果无异常。应先保全证据，并按厂商指引核验。怀疑失陷时，应先安装适用的安全内容，然后轮换 PKI 密钥并重新部署代理。如需重建，请使用干净映像并遵循厂商恢复指引。
- title: 限制未授权网络访问
  hint: 与 Trellix 联系人核查面向互联网设备及 VIP 上代理服务的暴露情况。将 WebUI、SSH、管理端口 3000 限制在可信网络内，并对代理需要访问的服务采用厂商的分段与代理指引。厂商建议让 DMZ 设备及代理 VIP 离开公网，或使用检查请求的代理阻断 /femex/ 及其他非代理路径。
sources:
- name: Trellix HX 设备事件公告
  says: 确认在野利用，列出 Hotfix 25 及安全内容更新，并提供防护与恢复措施。12 月 16 日修订版所列 CVE 与公开控制台记录一致，并新增 HX-DMZ 隔离和修补指引。
- name: Trellix 发布的 CVE-2026-13403 记录
  says: 列出命令执行风险及受影响控制台版本。
- name: Trellix 发布的 CVE-2026-107101 记录
  says: 列出认证绕过风险及受影响控制台版本。
- name: Trellix 发布的 CVE-2026-107105 记录
  says: 列出授权绕过、文件上传风险及受影响控制台版本。
- name: 爱尔兰 NCSC HX Console 公告
  says: 列出三个控制台 CVE 并链接需登录的 Trellix 支持公告。
- name: CVE-2026-13404 公开 CNA 记录
  says: Trellix 事件公告早先列出的此编号在公开记录中对应另一产品。
- name: CISA 已知遭利用漏洞目录
  says: 12 月 30 日确认三个控制台 CVE 均遭利用；FCEB 期限为 1 月 2 日；13403 的取证标记为 Yes，两个绕过漏洞为 No。
fixed:
- product: HX Primary 10.0.1／10.0.2／10.0.4／10.0.5 及 5.3.3
  status: 安全内容包；Primary 10.0.5 手动替代方式要求 HF22、HF24 和 HF25
- product: HX Primary 5.3.0–5.3.2
  status: 这些构建需要更高安全内容包门槛
- product: HX-DMZ 10.0.4／10.0.5
  status: 立即断网；安全内容包 999.110／999.210 或更高，必须应用 HF1

---

Trellix 称在收到少量客户报告后，于 12 月 5 日确认 HX 设备零日漏洞已遭利用。厂商 12 月 14 日的公开公告称，利用需要未认证访问面向代理的网页服务，并建议修补所有配置。厂商未公布确切受害数量。Trellix 已确认在野利用，支持评为 L4。

厂商早期公告列出的 CVE-2026-13404 在公开记录中对应另一款产品。12 月 16 日修订版所列 CVE-2026-13403、CVE-2026-107101 及 CVE-2026-107105 与 Trellix 的 HX Console 漏洞记录和爱尔兰 NCSC 公告一致。三份漏洞记录均将 HX Console 10.0.5 及更早版本列为受影响，CVSS 4.0 分别为 10.0、9.2 和 9.2。早期报告尚未明确遭利用漏洞具体对应哪个编号。12 月 30 日 CISA 将三者全部纳入 KEV，确认各自均遭利用，但不能据此断言每次攻击均同时使用三者。

此前表格按宽泛的 5.3.x／10.0.x 热修复标签归类；厂商当前矩阵要求按上表准确匹配 Primary／DMZ 构建及安全内容门槛，Primary 10.0.5 手动路径要求 HF22、HF24 和 HF25。12 月 16 日公告要求 HX-DMZ 客户立即切断设备的网络连接并应用 HX-DMZ HF1。HX Console 各漏洞的适用修复及具体设备操作指引，应通过需登录的 [Trellix 支持公告 000015975](https://support.trellix.com/s/article/000015975) 核实。

CISA 为 FCEB 机构设定 **2027 年 1 月 2 日**处置期限。CVE-2026-13403 被标记为须取证排查，另两条没有该标记。Trellix 原有失陷检查及恢复指引继续适用于相关 HX 部署。这些 KEV 条目未确认勒索活动、攻击者身份或新的受害数量。
