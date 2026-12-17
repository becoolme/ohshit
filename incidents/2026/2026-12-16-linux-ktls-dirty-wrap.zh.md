---
title: Linux kTLS 漏洞 Dirty Wrap 可使本地低权限用户提权
summary: CVE-2026-145930 可让本地低权限用户在可使用 kTLS 的受影响 Linux 内核上修改只读文件的缓存内容。Debian 已列出修复包，Ubuntu 和 SUSE 按发行版及内核包跟踪状态。
splash: 运行受影响内核，且不受信任的本地用户或工作负载可以使用 kTLS 的 Linux 主机。
wipe: 安装发行版修复内核，重启并核对运行版本。修复上线前限制不受信任的本地工作负载。
inTheWildNote: 漏洞已公开披露，已核读的厂商公告未报告实际利用。
timeline:
- date: 2026年12月16日
  title: Linux kTLS 漏洞公开披露
  body: 发行版公告说明本地提权风险，并开始跟踪受影响的内核包。
- date: 2026年12月17日
  title: Ubuntu 更新公告和缓解指引
  body: Ubuntu 公告列出阻止模块加载的缓解措施，并分别跟踪各内核包。Debian 跟踪器列出 bookworm 安全仓库、trixie 安全仓库和 sid 的修复版本。
checklist:
- title: 确认运行中的内核和发行版包
  hint: 使用 uname -r 和发行版已安装软件包清单。按发行版版本、内核变体和包修订号核对厂商跟踪器。优先处理运行不受信任工作负载的多用户、CI 或容器主机。容器场景下检查并更新宿主机内核。
- title: 安装厂商修复并在重启后验证
  hint: 使用发行版支持的更新渠道。Debian 跟踪器列出的 linux 源包版本为 bookworm 安全仓库 6.1.195-1、trixie 安全仓库 6.12.122-1 和 sid 7.3.9-1。更新实际安装的相应内核镜像，重启后对照公告核查运行镜像及包版本。
- title: 按需临时限制主机的 kTLS
  hint: 在能够卸载且不依赖 tls 模块的 Ubuntu 系统上，先检查依赖，再使用厂商的 modprobe 缓解方案阻止后续加载。确认模块已卸载且重启后限制仍生效。若 kTLS 内建、业务依赖它或无法禁用，请限制不受信任的工作负载，直至能够启动修复内核。
sources:
- name: Red Hat CVE-2026-145930 公告
  says: 确认利用需要本地访问，影响页缓存完整性，CVSS 3.1 分数为 7.8。
- name: Debian CVE-2026-145930 安全跟踪器
  says: 列明各发行版 linux 源包已修复和仍受影响的版本。
- name: Ubuntu CVE-2026-145930 公告
  says: 记录首次发布日期，并列出模块限制措施及内核包状态。
- name: SUSE CVE-2026-145930 公告
  says: 将漏洞评为 Important，并跟踪受影响内核，整体状态为待处理。
cves:
- name: Linux kTLS 本地提权
  description: 受影响的 kTLS 实现可用时，低权限本地代码可能修改只读文件的页缓存。
fixed:
- product: Debian bookworm 安全仓库 linux 源包
- product: Debian trixie 安全仓库 linux 源包
- product: Debian sid linux 源包
---

Linux 内核的 TLS 实现存在缺陷，本地用户可能借此修改其无权写入文件的缓存内容。如果受影响内核的 kTLS 对该用户可用，可能破坏文件完整性并导致本地提权。Red Hat 和 SUSE 的 CVSS 3.1 评分均为 7.8。SUSE 另按 CVSS 4.0 给出 8.5 分。

发行版会向旧版内核回移修复，因此应核对具体软件包状态。Debian 跟踪器列出三个发行分支的修复版本，也列出仍受影响的包，审查时包括 forky。Ubuntu 跟踪器中的多个标准内核包仍在评估中，并提供临时模块限制。SUSE 整体状态为待处理，同时列出受影响的内核包。确认已修复前应核对主机实际运行的内核。漏洞已公开，涉及广泛部署的内核和能够访问 kTLS 的本地工作负载，支持评为 L3。
