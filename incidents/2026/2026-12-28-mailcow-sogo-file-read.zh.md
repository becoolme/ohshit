---
title: mailcow 修复已遭利用的 SOGo 文件读取漏洞，可危及全部邮箱
tags: [mailcow, SOGo, 电子邮件, 凭据泄露]
summary: mailcow 报告 SOGo 未认证文件读取漏洞已遭利用，可能由此访问所有邮箱。SOGo 默认启用。2026-12b 回移上游源码修复并限制内部 Dovecot 主登录；本月此前版本仍需更新。手动配置过 DOVECOT_MASTER_PASS 的管理员应在升级后轮换该密码。
splash: 启用 SOGo 且攻击者能够访问的 mailcow 安装；SOGo 默认开启，无需初始登录。
wipe: 升级至 mailcow 2026-12b，核实两项修复镜像，轮换配置过的主密码，并调查历史暴露。
inTheWildNote: mailcow 表示，已收到该 SOGo 漏洞正遭利用的报告。
cves: []
fixed:
- product: mailcow 套件
  status: 安全版本；本月此前版本不含此修复
- product: mailcow SOGo 容器
  status: 已修复镜像；仅看 SOGo 应用版本不足以判断安全
- product: mailcow Dovecot 容器
  status: 限制内部主登录；应与 SOGo 一并更新
mitigation:
  note: 厂商提供的另一种请求过滤临时措施。创建文件后执行 docker compose restart；不能替代升级或事件评估。
timeline:
- date: 2026年12月28日
  title: mailcow 合并 SOGo 与 Dovecot 处置修复
  body: PR 7866 回移两项 SOPE 修复，将内部主登录限制在 localhost 和 SOGo 来源。另行配置的主用户仍保持原有行为。
- date: 12月28日 15:11 UTC
  title: 2026-12b 发布紧急更新与利用警告
  body: 项目表示，所有启用 SOGo 的安装均受影响，并给出两种临时措施。披露时，上游 SOGo 尚无包含这些源码修复的正式版本。
checklist:
- title: 备份并更新整套 mailcow 安装
  hint: 在 mailcow-dockerized 目录中按官方升级指南执行 ./update.sh，安装 2026-12b。先备份并检查自定义配置。若此前选择过其他更新分支，应按指南执行 ./update.sh --stable；legacy 分支已停止支持。用 docker compose images 核实 ghcr.io/mailcow/sogo:5.12.14-2 和 ghcr.io/mailcow/dovecot:2.3.21.1-7；仅显示 SOGo 5.12.14 不能证明已修复。
- title: 升级后轮换手动配置的主密码
  hint: 若 mailcow.conf 设置了 DOVECOT_MASTER_PASS，按发布说明在更新后替换，再执行 docker compose up -d 应用环境变更并核实合法使用方。新增网络限制针对自动生成的内部登录；PR 7866 明确说另行配置的主用户仍按原方式工作。不能假设补丁会使已复制的自定义主密码失效。
- title: 无法立即升级时禁用 SOGo 或采用厂商过滤规则
  hint: 在 mailcow.conf 设置 SKIP_SOGO=y，执行 docker compose up -d，再执行 docker compose restart；这会关闭 Webmail、CalDAV/CardDAV 和 ActiveSync。另一选择是创建上方自定义 nginx 文件，完整加入厂商三条规则，再执行 docker compose restart。这些只是临时控制，不能证明此前没有发生访问。
- title: 保留日志并调查历史邮箱访问
  hint: 作为事件响应预防措施，保留反向代理、SOGo 和 Dovecot 认证／活动日志，关联异常 Web 请求、登录与邮箱访问。将可疑活动交由响应人员调查，检查暴露凭据和邮件内容。所引原文未给出攻击专用 IoC 或已确认受害人数；没有指标匹配不能排除入侵。
- title: 变更域名或自动化前检查升级副作用
  hint: 发布说明提醒，删除域名现在会一并移除 DKIM 密钥、BCC 映射和域别名；重新创建将生成新密钥，需更新 DNS。检查 backup_and_restore.sh 的退出状态：失败现返回 1，保留旧备份。JSON API 请求须带 Content-Type application/json。
- title: 确认数据库升级与服务健康
  hint: 升级指南说明，首次启动时 php-fpm 会更新数据库。Dovecot、SOGo 和 watchdog 会等待，但五分钟后 Dovecot 和 watchdog 即使升级未完成也会启动。若 Dovecot 报告数据库结构版本不匹配，应检查 docker compose logs php-fpm-mailcow；自行维护 compose 文件时须保留发布版的 DB_VERSION。不能只凭容器运行就认定恢复成功。
sources:
- name: mailcow 原始 2026-12b 发布说明
  says: 确认利用报告、默认启用 SOGo 的暴露范围、源码回移修复、自定义主密码轮换、两种临时措施和运行注意事项。
- name: mailcow PR 7866 及完整防御补丁
  says: 给出两项 SOPE 源码修复、SOGo／Dovecot 精确镜像、内部主登录网络限制，以及自定义主用户行为不变的说明。
- name: mailcow 2026-12b 标签下的 compose 清单
  says: 实际发布配置固定使用 sogo:5.12.14-2 和 dovecot:2.3.21.1-7。
- name: mailcow 十二月版本原始文章
  says: 区分 12 月 16 日、17 日和 28 日版本，重申利用警告、备份建议和临时措施。
- name: mailcow 官方升级指南
  says: 说明如何通过 update.sh 更新既有安装及处理自定义配置。
---

mailcow 团队报告，攻击者正在利用 SOGo 漏洞，在未认证情况下读取容器内文件。其中信息可能使攻击者访问该安装的全部邮箱。SOGo 默认开启。厂商确认收到实际利用报告，支持评为 L4；这不能确定有多少服务器遭攻击，也不能说明每个暴露邮箱的邮件都已被读取。

12 月 28 日安全版本为 **2026-12b**，与本月此前的功能／PHP 更新不同。mailcow 表示，上游源码已有修复但 SOGo 尚未发布包含修复的正式版本，因此自行回移。其 Dockerfile 仍标示 SOGo 5.12.14，但额外加入 SOPE 补丁；应核对套件版本和容器镜像标签，不能仅凭应用版本判断安全。所引发布说明未给出本漏洞的 CVE 或 CVSS 评分。

PR 7866 还将供 SOGo 和同步任务使用、自动生成的内部主登录限制于 localhost 与 SOGo 来源，并明确保留另行配置的主用户行为。应遵循发布说明，在升级后更换手动配置的主密码；阻断文件读取路径不能替代轮换已被复制的凭据。

上述日志审查和历史访问调查属于防御建议。原始材料未发布攻击专用指标、最终影响报告或赔付结果。独立部署 SOGo 的管理员应遵循适合自身部署的上游修复指引；mailcow 的补丁镜像标签不是通用的 SOGo 修复版本。
