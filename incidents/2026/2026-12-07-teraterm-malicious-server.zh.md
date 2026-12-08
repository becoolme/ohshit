---
title: Tera Term 修复恶意服务器解析漏洞，4.x 不计划提供补丁
tags:
- Tera Term
- TTSSH2
- TTProxy
- 终端
summary: Tera Term 5.7.2 修复终端、SSH／SCP、B-Plus 及代理解析漏洞。连接恶意主机或代理可导致客户端崩溃，部分漏洞在特定环境下可执行代码。应使用 TTSSH2 3.7.2 和 TTProxy 1.0.0.28；4.x 不计划提供补丁。来源未报告活跃攻击。
splash: 连接恶意主机／代理的 Tera Term 5.7.1 及更早客户端；部分路径要求 SCP、B-Plus 接收或使用代理。
wipe: 升级到 Tera Term 5.7.2、TTSSH2 3.7.2 和 TTProxy 1.0.0.28；将 4.x 部署迁移到已修复的 5.x。
inTheWildNote: 开发者与 JVN 公布漏洞及修复，未报告活跃攻击。
cves:
- name: SCP 接收整数下溢
  description: 接收 SCP 时，服务器的零长度数据包可使复制长度下溢并导致栈缓冲区溢出；是否崩溃或执行代码取决于环境。
- name: 终端制表位越界写入
  description: 主机控制序列设置超过 256 个制表位时可越界写入固定数组；是否崩溃或执行代码取决于环境。
- name: SOCKS5 代理一位越界写入
  description: SOCKS5 CONNECT 回复包含长度为 255 的域名时，可在接收缓冲区发生一位越界写入，导致异常行为或崩溃。
- name: SSH2 包长度整数溢出
  description: 包长度与填充长度验证不当，连接恶意服务器时可损坏内部资料或使客户端崩溃。
- name: SSH2 包长度整数下溢
  description: 接收包的数据长度计算可下溢，导致内部资料损坏或客户端崩溃。
- name: SSH mpint 与 EC 点越界读取
  description: 服务器提供的 mpint 或 EC 点长度未验证，可导致越界读取；JVN 列出资料泄露或崩溃影响。
- name: B-Plus 接收符号转换错误
  description: 异常短的 B-Plus 包可产生无效无符号长度，导致进程内存写入接收文件或客户端崩溃。
- name: HTTP 代理未检查返回值
  description: HTTP 代理响应首行不含空格时，可向 atoi() 传入 NULL 并使客户端崩溃。
fixed:
- product: Tera Term 5.x
  status: 已修复版本
- product: TTSSH2
  status: 已修复插件版本
- product: TTProxy
  status: 已修复插件；厂商使用四段版本号
- product: Tera Term 4.x
  status: 不计划修复，应迁移到已修复的 Tera Term 5.x
timeline:
- date: 2026年12月7日
  title: 开发者发布安全公告
  body: 公告描述 Tera Term、TTSSH2、TTProxy 的七组解析／功能问题，列出修复版本，并称不计划提供 4.x 补丁。
- date: 2026年12月7日 16:59 UTC
  title: Tera Term 5.7.2 发布
  body: 官方 GitHub 发行页提供新版安装器及便携包，包含 TTSSH2 3.7.2 和公告各解析路径的修复。
- date: 2026年12月8日
  title: JVN 公布八个 CVE 标识
  body: JVN#95360045 列出 CVE-2026-137692 至 CVE-2026-137699，将 SSH2 包长度问题分为两个 CVE。开发者增加 JVN 链接；最初披露日期仍为 12 月 7 日。
checklist:
- title: 更新每份安装式、便携客户端及插件
  hint: 通过下方官方 TeraTermProject 发行页取得 Tera Term 5.7.2。清点安装器部署、便携副本及单独复制的插件，核实部署文件／版本信息为 Tera Term 5.7.2、TTSSH2 3.7.2、TTProxy 1.0.0.28，再重启客户端。更新一个可执行文件不代表所有旧便携副本或插件均已替换。
- title: 将 4.x 部署迁移到已修复的 5.x
  hint: 开发者明确不计划提供 Tera Term 4.x 补丁，应替换为已修复的 5.x 包，不等待 4.x 补丁，也不能因版本古老而认为不受影响。厂商将终端／B-Plus 路径追溯至 Pro 2.3 或更早，SCP 至 TTSSH2 2.45，SSH 包／mpint 路径至 TTSSH2 1.00 alpha1，代理路径至少至 TTProxy 1.0.0.16；各路径范围不同。
- title: 打补丁前避开不可信端点
  hint: 部署更新期间使用已知主机与可信代理配置。恶意连接主机可发送终端控制序列或特制 SSH 数据；SCP／B-Plus 问题要求接收文件，SOCKS5／HTTP 问题要求使用对应代理路径。只关闭某个文件传输模式不能覆盖终端控制或 SSH 包解析。公告未提供完整配置层缓解方案。
- title: 调查可疑会话，不能将崩溃直接视为失陷
  hint: 若连接或传输到不可信端点后客户端异常，保存端点／服务器／代理身份、会话时间、客户端／插件版本，以及接收文件或崩溃证据，交由响应团队处理。代码执行取决于环境，并非每个 CVE 都被描述为能执行代码。来源未公布活动 IoC 或已确认受害人数；崩溃或版本脆弱本身不能证明失陷。
sources:
- name: TeraTerm Project 12 月 7 日原始公告
  says: 一手公告描述七组问题、受影响组件范围、三个修复版本及不计划提供 4.x 补丁；历史记录将首发定于 12 月 7 日，12 月 8 日增加 JVN 链接。
- name: JVN#95360045 协调披露公告
  says: 12 月 8 日公告列出八个 CVE 及各自影响。其所述捆绑 TTProxy 版本与开发者组件编号不一致，应采用原公告的 TTProxy 范围及修复版本。
- name: 官方 Tera Term 5.7.2 GitHub 发行页
  says: 发行说明及下载项目确认已修复的组合与解析修改；公开 GitHub 发行 API 将发布时间定为 12 月 7 日 16:59 UTC。
---

TeraTerm Project 于 **12 月 7 日**披露一批客户端解析漏洞，在 **Tera Term 5.7.2、TTSSH2 3.7.2 和 TTProxy 1.0.0.28** 中修复。JVN 次日公布八个 CVE 标识。该事件评为 L3，因为广泛使用的终端客户端会处理攻击者控制的服务器数据，SCP 与制表位问题在特定环境下可执行代码。来源未报告活跃利用、公开利用程序或受害人数。

影响要求连接恶意主机或代理；部分路径还要求接收 SCP 或 B-Plus 文件。这些是客户端漏洞，不代表任意 SSH 服务器本身存在漏洞。其他路径可损坏内部资料、泄露进程内存或使客户端崩溃。开发者合并描述 SSH2 包长度问题，JVN 则分别列出溢出与下溢 CVE，因此七组公告问题对应八个标识，不是八个已确认代码执行漏洞。

开发者列出的代理受影响范围截至 **TTProxy 1.0.0.27**，在 **1.0.0.28** 修复。JVN 的捆绑组件说明出现不一致的 TTProxy 编号；此处修复插件版本采用开发者原始公告。开发者**不计划提供 4.x 补丁**，要求使用最新 5.x。组合程序与单独部署插件的版本体系不同，应核实部署的三个组件版本。

更新安装式及便携副本，核实部署的插件版本。更新期间避开不可信端点；仅停用一种传输方式不能覆盖全部解析路径。保存可疑会话及崩溃证据供调查，不能将崩溃本身当作失陷证明。
