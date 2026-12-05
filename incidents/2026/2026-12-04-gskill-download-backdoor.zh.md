---
title: G.SKILL 官网下载链接被篡改，Windows 安装包植入 JavaScript 后门
tags:
- G.SKILL
- 供应链
- Windows
- 后门
summary: 原始恶意软件分析确认，G.SKILL 官网下载链接分发了被植入后门的灯控软件安装包。当前检查的 RGB 下载页只列出使用手册，不能据此认定修复已完成。
splash: 通过被篡改的 G.SKILL 软件下载链接获取并运行恶意安装包的 Windows 用户。
wipe: 暂停下载；隔离受影响电脑、保留证据并用可信介质重装。从干净设备修改密码。
inTheWildNote: 原始分析确认恶意软件被分发；感染人数未知。
cves: []
fixed: []
timeline:
- date: 2026年12月4日
  title: 独立验证下载链接篡改并分析后门
  body: BleepingComputer 发布自行验证及样本分析；入侵起点和下载人数仍未知。
- date: 2026年12月5日
  title: 检查的 RGB 下载页只列出使用手册
  body: 厂商实时页面没有软件条目；这项观察并非厂商宣布恢复。
checklist:
- title: 停止使用受影响下载渠道
  hint: 不要运行此前下载的可疑安装包。等待经过核实的干净厂商分发渠道；熟悉的文件名或内部程序的有效签名均不足以证明安全。
- title: 排查终端及网络历史
  hint: 排查 gskill[.]cfd、91.219.238[.]66 和 privatel11ayer[.]com；TechMaxliteTechSoft、Twake.exe、resources/app.asar、gui/main.js 及 gskill03。SHA-256：app.asar 为 bf878c05d10404c1f778c4e72771f7dd3d5488e008ad1c1ad80fd6e21f556d29；gui/main.js 为 9ee40187db95128483518fb102b432e15ee9383c404342733c666a8d11d3d281。关联下载、执行及登录自启动记录；单独命中不能证明失陷，没有命中也不能认定安全。
- title: 恢复运行过恶意安装包的电脑
  hint: 断开网络，保留证据，扫描额外载荷，并优先考虑干净安装 Windows。从干净设备修改密码；仅删除灯控软件无法撤销未知的远程命令。
sources:
- name: BleepingComputer 原始验证及恶意软件分析
  says: 作者自行验证链接篡改并分析后门；发表时厂商尚未回应。
- name: G.SKILL 实时 RGB 灯控软件下载页
  says: 12 月 5 日读取时，下载表仅保留 2019 年使用手册；页面不能证明已有事件声明或干净安装包。
---

BleepingComputer 分析了伪装成 Trident Z Lighting Control 的安装包：未签名 MSI 使用合法且未修改的 Twake.exe 加载恶意 resources/app.asar 及 gui/main.js。后门在登录时自启动，上报主机及用户标识，约每三分钟轮询；命令可执行 JavaScript 或获取更多载荷。宿主程序的有效签名不能验证旁边的归档文件。已验证的恶意分发支持评为 L4；拥有内存产品或仅访问网站不能证明感染。

这些来源尚未提供受影响总人数、入侵起点、最终载荷清单或经核实的干净软件版本。域名注册日期并非入侵日期，实时下载页的变化也不能证明此前受影响的电脑已恢复安全。
