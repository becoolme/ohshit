---
title: CNCERT 披露银狐灰鹦 G04 仿冒安装包活动，监测到 42,540 台受控设备
tags:
- 银狐
- Gh0st
- 仿冒安装包
- Windows
summary: CNCERT 报告，11 月 17—29 日监测到银狐灰鹦 G04 控制境内 42,540 台设备。仿冒 VPN 和办公软件安装包释放内存 Gh0st 远控；正常可用的诱饵软件及代码签名不能证明安全。
splash: 从投毒搜索结果运行 G04 仿冒 VPN、翻译或办公软件安装包的 Windows 用户；未证明正版品牌被攻破。
wipe: 隔离可疑终端、保全证据，按全部指标扫描并清除持久化；通过可信渠道获取软件。
inTheWildNote: CNCERT 报告实测 G04 受控设备，并分析已投放的 Gh0st 样本。
timeline:
- date: 2026年11月18日
  title: 单日上线受控 IP 数达到峰值
  body: CNCERT 后续报告称，11 月 17—29 日监测期间峰值当日为 8,062；该数字不是人数。
- date: 2026年11月29日
  title: 报告所述监测期间结束
  body: CNCERT 报告 11 月 17—29 日境内累计受控设备 42,540 台、关联域名 69 个、活跃 C2 36 个。这些是特定期间的监测结果，不是全球最终受害总数，也不代表所有终端至今仍被控制。
- date: 2026年12月4日
  title: CNCERT 发布 G04 分析与处置建议
  body: 报告依据共同加载、持久化及基础设施证据关联多条仿冒安装链，并发布检测指标。更早活动可追溯至 5 月；12 月 4 日是本公开报告日期，不是入侵开始时间。
checklist:
- title: 停止运行可疑安装包并隔离受影响主机
  hint: 通过可信应用商店或独立核实的厂商渠道下载，不依赖搜索广告或仿冒下载站。正常可用的 VPN／办公客户端可能只是诱饵。若可疑包已运行，或出现异常快捷方式和目录，应断网、为响应团队保全证据并查杀；不要为验证而执行样本。
- title: 按完整公开网络指标排查和阻断
  hint: 原报告第八节的三个指标表共有 79 行：18 行传播地址、29 行 C2、32 行 SHA-256。所有哈希及说明见原报告；此处网络列表还包含正文表格明确写出的域名和 IP。2026yiwaiwai.oss-cn-hongkong.aliyuncs.com;
    888.xasf03.com; 9.vmnet.bond; aahjx210.oss-ap-southeast-1.aliyuncs.com; aidownfo.oss-cn-hongkong.aliyuncs.com; clashmetawep.com.cn;
    dgwhxgnf.com; downforhello.oss-cn-hongkong.aliyuncs.com; fynniu.timezoneapi.net; fypo.icchina.net; fypo.timezoneapi.net;
    ghxc5sjg.com; gwditjdcgrbz.com; hamihuimi.com; haonan8.com; laicaishuli.com; lioqx.mscld.me; mtjudxk.com; pobaby3.com;
    quickq.beer; quickqim.com; quickqvpngw.oss-accelerate.aliyuncs.com; rfndfwerhfgnsdg40.com; rytnfcbrtenc45.com; sangbiao11.com;
    traneasygw.com.cn; vmnet.date; www.ghxc5sjg.com; www.jtf21tmx.com; www.mtjudxk.com; www.qulckq.net; www.xiakjhhg.com;
    www.xqggwah3.com; xasf35.com; xasf37.com; xasf38.com; xbxhjdnnx.com; xiazailianjie.com; xqggwah3.com. IP 地址： 103.116.133.154;
    104.143.33.9; 104.143.42.100; 143.92.36.169; 143.92.36.193; 154.86.20.253; 154.86.20.75; 154.86.20.79; 154.92.5.69; 180.178.33.246;
    206.119.101.129; 206.119.101.229; 206.119.101.231; 206.119.101.232; 206.119.102.16; 206.119.102.17; 217.20.50.153. 传播条目（含前文下载链表）：quickqim[.]com/download.html;
    quickqim[.]com; quickqim[.]com/download.php?page_id=62&version=windows-win10-11; quickqvpngw.oss-accelerate.aliyuncs[.]com/Win-quickq.zip;
    xiazailianjie[.]com/Win-quickq.zip; quickqim.com/xiazai.html; www.qulckq.net/xiazai.html; quickq[.]beer; traneasygw.com[.]cn;
    traneasygw.com[.]cn/download.php?page_id=80&version=windows-win10-11; clashmetawep.com[.]cn; lioqx.mscld[.]me/3kCAjK.zip?OSSAccessKeyId=LTAI5tNqDJQa1TbJB9axfYxa&Expires=1789528019&Signature=R5vTz2uXRzUE8jRH%2BKvDqrT6g4s%3D&response-content-disposition=attachment%3B%20filename%3D%223kCAjK.zip%22;
    xiazailianjie[.]com/Win-ClashX64.zip; xiazailianjie[.]com/SurfharkVPN.zip; xiazailianjie[.]com/WPS_Setup_X64.zip; aahjx210.oss-ap-southeast-1.aliyuncs[.]com/x64_YiEwaiwai_win10-11_2.7.81.zip;
    aidownfo.oss-cn-hongkong.aliyuncs[.]com/aisafe_Eyychat_ver554_fd_win64.zip; downforhello.oss-cn-hongkong.aliyuncs[.]com/tom_YIwaiwai_ainstaller_x64_win10_11.zip;
    2026yiwaiwai.oss-cn-hongkong.aliyuncs[.]com/todesk4.3.62.zip. 报告另提到 xasf04/05/11/12/13/15/17/22/23/27/28 变体，未逐一写出完整主机名，不应自行补全后缀。域名和硬编码
    IP 互为备用：www.ghxc5sjg.com:80 约每 30 秒心跳，206.119.101.229:22 可绕过仅针对 DNS 的阻断。单一匹配不能证明失陷，应关联进程、文件及连接证据；阻断具体恶意主机／对象，不要封禁整个共享云存储服务。
- title: 清理前核查持久化和 Defender 排除项
  hint: 检查 C:\msys64、C:\Drivers、C:\DGLogs 下的随机名目录、从非系统目录运行的 cmstp／SnippingTool 等组件副本、名称含 U+200E 的快捷方式，以及 HKLM\SOFTWARE\Classes
    下随机扩展名关联中指向加载器的 Shell\Open\Command。关联 PendingFileRenameOperations 及全用户 Startup 文件放置记录。报告将映射目录写为 C:\ProgramData\Microsoft\Windows\StartMenu\Programs、目标写为
    {随机盘符}\Startup\；核对报告痕迹时保留此写法，不将它认定为每台主机的标准 Startup 路径。对 PowerShell Add-MpPreference -ExclusionPath 告警，尤其注意把 C:\Users、C:\Users\Public、C:\ProgramData、C:\Windows\System32
    或 C:\msys64 加入排除项的操作。由响应团队保全配置及内存证据，再移除恶意持久化／排除项并清理或重建主机。
- title: 关联样本和签名证据，不只看有无签名
  hint: 核对原报告完整 32 行 SHA-256 表，包括 Win-quickq.exe 的 SHA-256 176fb83e690dd3c9e4d59717da9e18ee007cb402982e0c18c0df380e3c142059
    ；样本信息表另列 MD5 ecc9beb3b58b9e97c1574319f237e397。示例路径／文件：C:\msys64\JRz94U\I3y2H\XiN5; Bgtc8G.exe; 8PJ9EOdA4.FX; lpFMnyt.vc6;
    QuiskQ.exe; eeVO.ico; Plugin64.dll; sihost.exe。上线报文起始指纹为 488d6424 与 08050000，包长 300—560 字节。签名主体：HIGH MORALE DEVELOPMENTS
    LIMITED; Beijing Beingfungames Technology Co., Ltd.; Perfect World (Beijing) Software Technology Development Co Ltd。报告描述
    HIGH MORALE 的过期签名，以及被报告为通过签名验证、但未分别说明核验日期的其他样本；无论过期或有效签名，单独均不能证明感染或安全。
- title: 评估凭据影响并确认清除结果
  hint: 所分析远控可记录按键、截屏、读写剪贴板、执行命令并在内存中加载插件。与安全团队核查受影响终端使用过的账户及异常会话；视证据从干净设备轮换暴露凭据、撤销会话。仅卸载诱饵软件不够，加载器可能保留并在登录时自启。重新联网前验证终端、持久化及网络清理结果；报告未给出产品修复版本、个人损失总数或整个活动已清除的结论。
sources:
- name: CNCERT 12 月 4 日原始银狐灰鹦 G04 报告，含全部技术章节与 IOC 表
  says: CNCERT 监测及安恒分析：11 月 17—29 日受控设备／IP 统计、仿冒安装包、Gh0st 加载与持久化、双通道 C2、复用签名主体、18 行传播地址／29 行 C2／32 行 SHA-256 及防范建议。活动可追溯至
    5 月，未证明正版品牌发布物遭攻破，也未给出通用修复版本。
---

CNCERT 于 12 月 4 日发布银狐“灰鹦（G04）”特定团伙及关联仿冒安装链分析，报告 11 月 17—29 日境内累计受控设备 42,540 台，11 月 18 日单日上线受控 IP 峰值 8,062。设备数、上线 IP 数与人数口径不同；报告没有量化去重人数、资金损失或全球最终总量。本披露针对特定分析团伙及监测期间，不能扩大为全部银狐活动。

攻击者为 VPN、翻译、客服及办公工具污染搜索结果。前提是用户运行攻击者提供的 Windows 安装包，并非仅使用正版品牌。安装包以正常可用客户端作诱饵，利用修改的系统组件加载器解密 PNG 中载荷，将 Gh0st 注入内存。随机文件关联及 Startup 文件放置提供持久化，Defender 排除项妨碍查杀；只阻断域名会漏掉硬编码 IP 备用通道。

报告关联十二条投放链和三个签名主体，并根据签名验证样本判断团伙能够调用签名私钥，但未证明密钥取得方式，或这些主体的基础设施及正版发布物遭攻破。示例 HIGH MORALE 证书于 2023 年过期；报告还列出 Beingfungames 证书于 2026 年 11 月 8 日到期，同时描述签名验证通过却未给出核验日期。应保留这些说法，不将其解释为当前证书有效性或吊销状态评估。

更早活动可追溯至 2026 年 5 月。报告没有 CVE、支持版本矩阵或通用软件补丁；处置包括终端隔离、证据保全、按指标排查、清理持久化与排除项，以及评估凭据影响。正常可用的诱饵、看似正常的签名，或未命中单个指标，均不能证明主机干净。
