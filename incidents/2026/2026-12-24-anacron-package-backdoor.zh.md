---
title: Anacron 后门进入 Debian 衍生软件包，需特定载荷才能以 root 执行
tags:
- Anacron
- Debian
- Ubuntu
- 供应链
summary: Google Security 在 Anacron 2.3-46 至 2.3-53 发现 root 执行后门，利用需要本地创建文件及特定未知载荷。Debian 应升级至 2.3-53.1，Ubuntu 26.10 使用 2.3-50ubuntu1.1；实际攻击尚未确认。
splash: 以 root 运行的受影响 Anacron 软件包；攻击者须能在本地 /tmp 创建文件，并持有精确匹配哈希的 4 KB 载荷。
wipe: 安装发行版修复：Debian 2.3-53.1 或 Ubuntu 26.10 的 2.3-50ubuntu1.1，保存并调查可疑文件。
inTheWildNote: Google 用修改后的测试二进制验证功能，原始后门的实际利用尚未确认。
cves:
- name: 内置本地 root 执行后门
  description: CNA 给出的 CVSS 3.1 为 7.0：需本地访问、低权限且复杂度高。仅接受特定 SHA-256 匹配载荷，原始载荷未知。
fixed:
- product: Debian 受影响 Anacron 软件包
  status: 后门已回退；跟踪器列出 forky 和 sid 已修复
- product: Ubuntu 26.10 Anacron
  status: 已在 USN-9926-1 发布
timeline:
- date: 2026年12月23日
  title: Google 私下通知 Debian 安全团队
  body: 原始披露记载了私下报告日期。
- date: 2026年12月24日 07:59 UTC
  title: Google Security 公开后门
  body: 邮件时间为 12 月 23 日 23:59 -0800。报告指出 2.3-46 至 2.3-53 受影响，原始固定哈希载荷未知。
- date: 2026年12月24日 09:09 UTC
  title: Debian 接收安全团队的回退修复
  body: 软件包跟踪器记录 2.3-53.1 进入 unstable，撤销脚本检查改动。
- date: 2026年12月25日
  title: Ubuntu 发布 26.10 安全修复
  body: USN-9926-1 列出 2.3-50ubuntu1.1；CVE 跟踪器列出的更早 Ubuntu LTS 版本不受影响。
checklist:
- title: 清点实际发行版软件包
  hint: 在 Debian 衍生系统运行 dpkg-query -W anacron 和 apt-cache policy anacron，确认安装修订号及仓库候选版本。影响范围为 2.3-46 至 2.3-53，包括 Ubuntu 26.10 的 2.3-50ubuntu1。Debian bookworm／trixie、Ubuntu 26.04 LTS 及所列更早 LTS 不含后门改动。不要将所有 Linux 发行版视为受影响，应核对下游公告与实际安装包。
- title: 应用发行版安全更新
  hint: 刷新可信发行版仓库并安装其修正后的 anacron 包，核对安装修订号为 Debian 2.3-53.1 或对应下游修复。Ubuntu 26.10 使用 2.3-50ubuntu1.1，不能套用 Debian 版本字符串。下游尚无可核实更新时，限制低信任访问，并与系统负责人协调暂时停用 Anacron，同时保留必要的计划维护。
- title: 保存并调查公开指标
  hint: 可行时先保存 /tmp/anacron-XXXXXXX 候选文件（七字符后缀、恰好 4096 字节）、部署的 /usr/sbin/anacron 二进制、包元数据及执行证据，再清理。原始接受载荷的 SHA-256 为 d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d。Google 的 /tmp/backdoor 是实验输出，不是攻击者指标。路径或哈希命中需调查，不能单独证明完整失陷范围。后门会从正常日志消息隐藏其任务，缺少日志不能证明安全。
- title: 疑似 root 执行应启动事件响应
  hint: 发现执行迹象时隔离主机、保存证据、调查持久化及 root 可访问的凭据，再通过事件响应重建或恢复。更新软件包可移除此机制，但不能消除此前访问的影响。常规检测不要执行公开触发脚本，也不要尝试恢复未知载荷。
sources:
- name: Google Security 原始 oss-security 披露
  says: 受影响修订号、固定哈希 4 KB 载荷的 root 执行、日志隐藏、原始载荷未知及修改二进制的实验验证。
- name: Debian 安全跟踪器
  says: CVE 身份、修复版 2.3-53.1、bookworm／trixie 不受影响，链接引入及回退改动。
- name: Debian 安全团队软件包接收记录
  says: 12 月 24 日 09:09:50 +0000 接收回退修复进入 unstable。
- name: Ubuntu USN-9926-1
  says: 12 月 25 日公告及 Ubuntu 26.10 修复版 2.3-50ubuntu1.1，建议标准系统更新。
- name: Ubuntu CVE 跟踪器
  says: Ubuntu 26.10 的影响及修复状态，更早 LTS 不受影响。
- name: MITRE CNA 记录
  says: CVE-2026-159651、影响范围、本地高复杂度前提及 CVSS 3.1 7.0。
---

Google Security 发现，恶意代码于 2025 年 12 月以脚本完整性检查为名加入。后门接受的原始载荷尚未找回。研究人员在演示中修改内置哈希以接受测试载荷，不能据此认定任意本地用户都能让原始后门执行任意文件。本地文件创建能力、精确匹配的内容，以及脆弱 Anacron 以 root 运行时的触发时机，都是重要前提。

公开来源未证实真实利用、受害者总数或攻击者身份。广泛分发的系统工具实际包含恶意代码，且功能已获验证，因此定为 L3；在野利用仍未知。不同发行版的修订号不同，应使用各自厂商修复，不能套用上游语义版本检查器。
