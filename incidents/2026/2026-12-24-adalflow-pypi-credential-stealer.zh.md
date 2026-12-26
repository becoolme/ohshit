---
title: AdalFlow 恶意 PyPI 发布导入即窃密，Python 启动钩子可持续执行
tags:
- AdalFlow
- PyPI
- Python
- 供应链
summary: StepSecurity 确认 AdalFlow 1.1.5–1.1.13 九个恶意版本。导入即启动窃密，持久化在卸载后仍可随 Python 启动运行。PyPI 下架不能清理缓存或主机；应隔离、重建，并从干净设备轮换可访问凭据。
splash: 导入过 adalflow 1.1.5–1.1.13 或 acme-internal 1.0.0 的主机／CI；持久化启动钩子可在卸载后再次运行。
wipe: 先隔离再运行 Python／pip，重建并轮换暴露凭据；固定最后干净版本 1.1.4。
inTheWildNote: StepSecurity 确认恶意 PyPI 发布，并在受监控运行器验证执行行为。
cves:
- name: adalflow
  description: 1.1.5–1.1.13 九个恶意发布，涉及 2026-12-adalflow-runtime 活动的窃密及持久化。
- name: adalflow-runtime
  description: 恶意元数据回退包；公告列出七个版本，没有修复版本。
- name: adalflow-common
  description: 恶意元数据回退包 0.1798155361.0，没有修复版本。
- name: acme-internal
  description: 1.0.0 在导入时下载并执行恶意代码，属于同一活动。
- name: zz-probe-387217693
  description: 0.0.1 在账户失陷期间创建，但公告明确称其自身不包含恶意代码。
fixed:
- product: adalflow
  status: 最后干净发布；降级固定不等于清理已受影响主机
- product: adalflow-runtime 和 adalflow-common
  status: 攻击者项目；阻断所有版本
- product: acme-internal 1.0.0
  status: 同一活动的恶意包；移除并调查是否执行
- product: zz-probe-387217693 0.0.1
  status: 失陷相关探测包；其自身不包含恶意代码
timeline:
- date: 2026年12月24日 21:48 UTC
  title: 首个恶意 AdalFlow 版本发布
  body: adalflow-runtime 发布后紧接 adalflow 1.1.5，导入 AdalFlow 时运行加载器。
- date: 2026年12月24日 21:58 UTC
  title: StepSecurity 通知维护者
  body: '研究人员验证后门后创建 AdalFlow issue #532；后续恶意版本持续到 23:36 UTC 的 1.1.13。'
- date: 2026年12月25日 00:30 UTC
  title: GitHub 发布五条 OpenSSF 活动公告
  body: 记录涵盖 adalflow 九个版本、adalflow-runtime、adalflow-common、导入即加载的 acme-internal 1.0.0，以及失陷相关 zz-probe-387217693 0.0.1。公告称探测包自身不含恶意代码，未列修复版本。
- date: 约2026年12月25日 00:00 UTC
  title: PyPI 移除三个项目
  body: StepSecurity 报告 adalflow、adalflow-runtime 和 adalflow-common 下架；缓存、镜像及持久化仍需处置。
checklist:
- title: 启动 Python 或 pip 前先隔离
  hint: 通过可信文件系统、包元数据和 CI 日志清点 12 月 24 日 21:48 UTC 以来的安装及导入。隔离导入过 adalflow 1.1.5–1.1.13 或 acme-internal 1.0.0 的主机或运行器。可疑环境不要启动 Python 或 pip：zzzz_adlrt.pth 可在解释器启动时执行。仅下载需继续核实是否执行，仓库下架或卸载不能证明已清理。
- title: 保存持久化及网络证据
  hint: 原始报告有超过十项指标，完整表格及运行时发现见所链接来源。阻断并排查三个攻击者主机：holy-band-7e3d[.]absolutelynotmalwaresite[.]workers[.]dev、muddy-hat-d7ca[.]absolutelynotmalwaresite[.]workers[.]dev、actlynotmalwaresite[.]ddns[.]net:27418。PyPI 回退路径为 pypi.org/pypi/adalflow-runtime/json 和 pypi.org/pypi/adalflow-common/json，不要将整个 PyPI 当作攻击者基础设施。请求使用 pip/24.0 及 x-adl 或 x-cache-key 值 84a29b45ebc406d280e89fb8332def3ee99efdec0094bdec。保存 /adalflow/<version>/boot.py、/pkg/<version>/boot.py、/adalflow/<version>/agent、/adalflow/<version>/hook.sh、/bin/<version>/windows-*.exe 和 /b 请求证据。命中本身不证明完整失陷，常见名称需结合上下文。
- title: 排查全部持久化位置
  hint: '保存 adalflow/utils/_bootstrap.py 或 _compat.py、~/.cache/.adl/（或 XDG_CACHE_HOME）中的 <version>.py 和 s.json，以及各 site-packages 的 _adlrt.py、zzzz_adlrt.pth。检查用户 crontab 的 # adalflow，并保存 /tmp/.c。Linux 曾以 root 运行时，排查 /usr/lib/adl/、/usr/share/doc/libpam-runtime/.adl/、/etc/systemd/system/dbus-session-helper.service、/etc/cron.d/dbus-session-helper，以及 /etc/pam.d/common-session 和 common-session-noninteractive 中的 pam_exec.so。Windows 可能收到 %TEMP%\adl_windows-<arch>.exe。所见 systemd-timesyn 进程名及回填时间戳不证明服务合法。通过事件响应先保存证据再禁用持久化。'
- title: 恢复身份并重建可信环境
  hint: 从干净设备轮换受影响任务可访问的云、GitHub／GitLab、SSH、PyPI／npm、AI 服务、Kubernetes／Docker 和 CI 凭据，以及暴露的浏览器密码；因 cookie 也被采集，应使浏览器会话失效。调查数据访问及下游产物。重建主机、镜像和运行器：第二阶段可执行额外命令，已列文件不能构成完整清理方案。
- title: 阻止镜像及缓存重新引入
  hint: 固定 adalflow==1.1.4，在代理及内部镜像阻断 1.1.5 至 1.1.13 和所有 adalflow-runtime／adalflow-common 版本。隔离锁文件、缓存及镜像中的受影响产物，从可信输入重建。维护者确认前将更新版本视为不可信。使用哈希及发布等待期。ADALFLOW_NO_TELEMETRY 不是可靠遏制：后续加载器已移除检查，持久化也不受其控制。 同时在锁文件、镜像及安装日志查找 acme-internal==1.0.0 与 zz-probe-387217693==0.0.1。阻断 acme-internal 恶意加载器并调查导入。将探测包保留为活动线索；仅出现它不证明窃密程序已执行。依赖公告工具应纳入全部五个 GHSA 编号，任何一条都不代表已有新的干净发布。
sources:
- name: StepSecurity 原始 AdalFlow 调查
  says: 原始产物比对、载荷解码及受监控运行时观察，涵盖版本、网络及持久化指标、下架和恢复。发布权限如何失守及受害安装数仍未知。
- name: GitHub／OpenSSF adalflow 活动公告
  says: 1.1.5–1.1.13 九个恶意发布，涉及 2026-12-adalflow-runtime 活动的窃密及持久化。 来源为 OpenSSF 恶意包记录，五条记录属于同一个信息源，不是五项独立调查。
- name: GitHub／OpenSSF adalflow-runtime 活动公告
  says: 恶意元数据回退包；公告列出七个版本，没有修复版本。 来源为 OpenSSF 恶意包记录，五条记录属于同一个信息源，不是五项独立调查。
- name: GitHub／OpenSSF adalflow-common 活动公告
  says: 恶意元数据回退包 0.1798155361.0，没有修复版本。 来源为 OpenSSF 恶意包记录，五条记录属于同一个信息源，不是五项独立调查。
- name: GitHub／OpenSSF acme-internal 活动公告
  says: 1.0.0 在导入时下载并执行恶意代码，属于同一活动。 来源为 OpenSSF 恶意包记录，五条记录属于同一个信息源，不是五项独立调查。
- name: GitHub／OpenSSF zz-probe-387217693 活动公告
  says: 0.0.1 在账户失陷期间创建，但公告明确称其自身不包含恶意代码。 来源为 OpenSSF 恶意包记录，五条记录属于同一个信息源，不是五项独立调查。
---

恶意版本直接上传 PyPI，没有对应代码仓库版本。StepSecurity 找回第二阶段，并在测试运行器观察到凭据采集、命令执行能力及持久化，但未确定受害用户数量或发布权限最初如何失守。恶意发布确已发生，实验结果不能用来推算受害者数量。所分析载荷从 AWS 元数据读取实例 ID 和角色名，没有读取角色凭据。Chromium 密码解密在 Windows 可用，在 macOS／Linux 有缺陷；其他凭据和 cookie 暴露仍需调查。

GitHub **12 月 25 日**五条公告引入 OpenSSF 的活动记录，提供稳定编号，并识别另外两个包名：**acme-internal 1.0.0** 在导入时下载并执行恶意代码；**zz-probe-387217693 0.0.1** 在失陷期间创建，但公告明确称其**自身不包含恶意代码**。后者只是活动线索，不能仅凭安装就证明窃密程序执行。adalflow-runtime 记录列出 0.499485.0、0.499486.0、0.1798150875.0、0.1798153140.0、0.1798153224.0、0.1798153762.0、0.1798154024.0；adalflow-common 列出 0.1798155361.0。这些记录没有修复版本，不能取代最后干净版本固定、攻击者回退项目全版本阻断或主机恢复指引。记录描述账户失陷，但未确定最初的入侵方式或受害用户数。
