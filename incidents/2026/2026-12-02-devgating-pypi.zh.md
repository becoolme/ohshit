---
title: DevGating PyPI 投毒包在开发进程中解锁，卸载后仍可持久化
tags:
- PyPI
- 供应链
- 恶意软件
summary: Island 披露四轮共八个恶意 PyPI 包。已加载的特定 requests 子模块会解锁 Python 启动钩子，卸载原包也不会清除。研究人员仅在实验室复现 Linux 执行链，实际受影响用户及在野执行情况未知。
splash: 先加载特定 requests 子模块，再导入 mailreader/confext 或 colook/basic-crypt 的 Python 环境。
wipe: 阻止八个包名，用可信依赖重建受影响 Python 环境，并排查启动钩子及可能暴露的凭据。
inTheWildNote: 已确认发布恶意包并在实验室执行；未确认具体受害者或在野执行。
cves: []
fixed: []
timeline:
- date: 2026年9月25日
  title: 首个辅助包发布，攻击活动开始
  body: Island 将四轮活动追溯至 pafer，包对依次为 webreader/pafer、resion/pafex、colook/basic-crypt 和 mailreader/confext。
- date: 2026年11月16日
  title: 研究人员复现 Linux 执行链
  body: 先加载 requests 后，mailreader 2.7.1 解密载荷、安装启动钩子，并在下一次解释器启动时通过内存文件执行 Python 下载器。
- date: 2026年12月1日
  title: mailreader 2.7.2 发布
  body: Island 称该版本增加正常功能，同时保留恶意载荷。PyPI 元数据将上传日期记为当天。
- date: 2026年12月2日
  title: Island 公开攻击分析
  body: 披露时四个当前包仍可获取。
checklist:
- title: 盘点并阻止全部八个包名
  hint: 在锁文件、依赖清单、运行器镜像和安装记录中检索 mailreader、confext、colook、basic-crypt、webreader、pafer、resion 和 pafex。当前已分析版本包括 mailreader 2.7.1/2.7.2、confext 0.7.2、colook 1.1.3 及 basic-crypt 1.5.2/1.5.3。尚无可信的安全替代版本；仓库额外列出的 basic-crypt 1.5.4 也未被验证为安全。
- title: 遏制执行并重建受影响环境
  hint: 如果导入包或执行过启动钩子，隔离主机或运行器，清理前保留进程、网络及文件系统证据，再停止受影响的 Python 进程。用可信依赖重建环境、运行器或主机镜像；核查所有相关环境及用户级 site-packages 中的钩子，单独重建虚拟环境不会清除其他目录中的持久化。仅运行 pip uninstall 会遗留不归原包管理的文件。不要通过导入可疑包或反序列化 default.config 来测试。
- title: 排查网络与主机指标
  hint: Island 的 Indicators of compromise 完整表有 32 行，包含哈希、发布账户和主机痕迹，应一并核对。网络指标为 hxxps://api.npoint[.]io/df37d3253fff53e2034f/login、hxxps://frjmzbjbhwvtdnsuodmu[.]supabase[.]co/functions/v1/save 及 hxxps://tzqrmubxuluyccmiialf[.]supabase[.]co/functions/v1/register。检查 py_abi2-log.pth、py_log2/{__init__.py,__cached__.py}、/tmp/pylog.txt、%TEMP%\pylog.txt、~/pip3-update.py、/tmp/file.txt、_distutils_hack/__base__.py，以及被改写的 _distutils_hack/__init__.py/distutils-precedence.pth。将 setuptools 文件与可信原件比较，正常文件名本身不代表恶意。命中指标本身不能证明失陷，不要访问 C2。
- title: 核定凭据暴露范围，阻止再次引入
  hint: 核对执行中的解释器能访问哪些开发、服务及 CI 凭据，从干净系统吊销、轮换受影响凭据并审查其使用记录。这是处置建议，不代表已确认凭据被盗。持续复查已安装依赖，限制代理安装软件包及不必要的外联；单独导入测试未见异常不足以证明安全。
sources:
- name: Island DevGating 原始研究及完整指标表
  says: 12 月 2 日分析记录四轮八个包、环境前提、Linux 实验室执行、仅静态分析的原生模块、持久化、指标及未知的在野受害范围。
- name: PyPI mailreader 版本元数据
  says: 记录 2.7.1 和 2.7.2 的上传；2.7.2 在 12 月 1 日的具体时间与 Island 表格不同，因此时间线仅使用日期。
- name: PyPI basic-crypt 版本元数据
  says: 列出 1.5.2/1.5.3 及 11 月 30 日上传的 macOS ARM64 1.5.4 wheel；元数据不能证明额外构建的安全性或行为。
---

Island 于 12 月 2 日披露 DevGating：自 9 月 25 日起，攻击者通过四轮成对发布投放八个恶意包。最新组合是可正常工作的邮件解析包 `mailreader`，以及负责反序列化其 `default.config` 的依赖 `confext`。反序列化会在验证表面上的配置内容前执行代码。报告列明 `mailreader` 2.7.1/2.7.2 和 `confext` 0.7.2。此前的包对为 `webreader`/`pafer`、`resion`/`pafex`、`colook`/`basic-crypt`，均属于同一活动。

纯 Python 执行链仅在 `requests.packages.urllib3.util.connection` 已位于 `sys.modules` 时解密。编译实现的 `colook` 1.1.3 / `basic-crypt` 1.5.2–1.5.3 则使用 `requests.packages.urllib3.util.request` 作为密钥来源。仅安装 requests 不满足前提，这也不是 requests 本身被攻破。只在干净沙箱中单独导入可疑工具包，可能无法触发载荷。

mailreader 链会在 Python 包目录中写入 `py_abi2-log.pth` 和 `py_log2/`，后续解释器启动时即可运行攻击者控制的代码；卸载原包不会删除这些持久化文件。原生模块版本利用 `_distutils_hack` 和 `distutils-precedence.pth` 冒充 setuptools。应保留证据并与可信安装比较，不要删除所有使用这些正常名称的文件。

Island 仅于 11 月 16 日复现 mailreader 的 Linux 分支：后续 Python 进程利用匿名内存文件运行解释器并拉取代码。macOS 和 Windows 行为来自代码阅读。原生包对仅经过离线解密及静态分析，未实际执行，其 Windows 构建和 C2 下发载荷也未分析。仓库元数据另外列出 basic-crypt 1.5.4，但报告没有证实其行为，不能将其视为修复，应按不可信包处理。

此前活动的一个数据端点曾下发远控木马；研究时当前 mailreader 端点返回占位代码。可变载荷与残留启动钩子仍有风险。Island 未确认当前包对的具体受害者、下载量背后的实际执行，或源代码、云凭据被盗。评级 L3 基于公开展示的执行链及开发、CI 环境中的持久立足点；在野执行和大规模失陷尚未证实。没有公布 CVE 或经验证的安全版本。
