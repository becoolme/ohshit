---
title: Adoptium CI 凭据与市场清单签名密钥泄露，Temurin 下载清单改动已回退
tags:
- Adoptium
- Temurin
- CI
- 供应链
summary: Adoptium 机器人工作流泄露 CI 凭据及市场元数据签名密钥。Temurin 17 Linux 下载链接遭改写并有效重签，随后回退。项目称 API 已恢复、受影响凭据已轮换；尚无已确认被篡改的 JDK 二进制。
splash: Adoptium 发布基础设施，以及使用其市场清单、软件仓库和旧镜像的用户；各分发渠道的影响不同。
wipe: 保存下载来源证据，验证压缩包 GPG 签名，隔离可疑缓存，并跟进 Adoptium 完整性及密钥公告。
inTheWildNote: 研究人员观察到公开泄密及重新签名；提交中声称的渗透测试尚未获确认。
cves: []
fixed:
- product: Adoptium 基础设施
  status: API 已恢复、受影响凭据已轮换；完整性调查仍在进行
timeline:
- date: 2026年12月24日 12:51–16:02 UTC
  title: 机器人工作流泄露发布凭据
  body: SafeDep 观察到 eclipse-temurin-bot 和 adoptium-bot 的活动，包括泄密及针对 Jenkins 和 Azure 的尝试。
- date: 2026年12月24日 15:26–15:31 UTC
  title: 已签名的市场下载链接遭改写后回退
  body: Linux x64 Temurin 17.0.21.1+2 清单指向外部主机，压缩包名称及校验和未变；是否有用户获取该清单尚未确认。
- date: 2026年12月25日 10:19 UTC
  title: 项目合并事件响应横幅
  body: 发布的横幅称 API 已恢复、受影响凭据已轮换，调查及系统完整性验证仍在继续，不能视为全部分发渠道均已确认安全。
checklist:
- title: 清点分发渠道并保留证据
  hint: 检查 12 月 24 日以来的 Temurin 下载、软件包安装及 adoptopenjdk/* 拉取，并向 12:49 UTC 之前扩展，因为这只是最早观察时间。保存原始压缩包、哈希、安装及构建日志、镜像摘要；隔离可疑 Artifactory／Nexus／apt／JDK 缓存和重建镜像层，不要丢弃证据。
- title: 独立于市场元数据验证产物
  hint: 对保留的压缩包，从官方发布获取对应 GPG 分离签名与校验和，使用可信项目指纹验证。研究人员列出的发布 GPG 指纹为 3B04D753C9050D9A5D343F39843C48A565F8F04B，与泄露的市场 RSA 密钥不同。仅有清单签名不足以验证。Jenkins 中针对 GPG 密钥的窃取尝试是否成功仍未知，应跟进项目后续公告。校验失败也可能源于缺少密钥、文件或网络问题，不能直接断言遭篡改。
- title: 按渠道应用防护
  hint: '研究人员建议在发布完整性确认前暂停 packages.adoptium.net 的新 apt 安装，包括 adoptium-ca-certificates。保留 RPM gpgcheck=1 和 SUSE pkg_gpgcheck=1，单独核实 Alpine 来源。actions/setup-java v6 设置 verify-signature: true，并固定 action SHA。旧 adoptopenjdk/* 镜像固定到事件前已知摘要，计划迁移到官方 eclipse-temurin 镜像。研究未发现官方镜像遭改写，测试标签指向原有镜像。若签名密钥更换，应按厂商步骤更新，不能假定新市场公钥已经发布。'
- title: 使用完整研究指标表排查
  hint: 报告列出超过十项指标，含 13 个工作流文件名及分支、日志、产物标记，完整列表见所链接 StepSecurity 和 Corgea 表格。检索 93ymtz.dnslog[.]cn、/probe957-cc47de5a0092/ 及被改链接中的 OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz 路径，关联 *.dnslog.cn 出站记录。另六个公开 IP 是被探测的 Adoptium 基础设施，不是攻击者 C2：78.47.239.97、172.187.93.97、172.187.163.163、9.46.100.175、20.90.182.165、172.178.14.210，不应盲目阻断。eclipse-temurin-bot、adoptium-bot、adoptopenjdkuser 和 probe654-test 需结合上下文判断，命中本身不证明失陷。所列 sha256:a624241ad6cf224532a185b6f5c653fd7fde04d388b4a50b59cc571bdf050535 是未改变镜像，不是恶意文件哈希。
- title: 遏制暴露并限制发布身份
  hint: 若运行过不可信产物，应隔离主机或运行器，调查可访问凭据及输出，替换 Java 不能证明已清理。基础设施负责人应吊销暴露凭据、审计云端、Jenkins 及发布访问，要求受保护环境及独立审批，收紧机器人权限并检查分支和运行记录删除。不能仅依赖日志遮蔽。项目已报告轮换，但确切范围及最初进入方式尚未公开。
sources:
- name: SafeDep 原始事件调查
  says: 记录泄密、元数据重签、未改变产物的检查及 Jenkins／测试声明的不确定性。
- name: StepSecurity 原始跨渠道调查
  says: 各渠道验证及恢复步骤、完整指标、基础设施 IP 的上下文；其早期轮换未知已被项目横幅更新。
- name: Corgea 调查及 12 月 25 日更新
  says: 补充项目恢复及轮换、保留不确定性、完整指标表及检测指导。
- name: Adoptium 维护者事件横幅 PR
  says: 项目确认 API 恢复、受影响凭据轮换及持续完整性调查；12 月 25 日 10:19:37 UTC 合并。
---

观察到的暴露涉及发布基础设施及已签名市场元数据，不是 Java 运行时漏洞。元数据密钥不签署 JDK 压缩包。研究人员的检查未发现发布二进制、软件包索引或官方 eclipse-temurin 镜像被改写。是否有用户收到被改清单，以及 Jenkins 探测是否获取独立 GPG 密钥，仍未知。部分提交自称授权测试，项目尚未确认。生产凭据公开暴露且清单密钥确已使用，支持定为 L4，但不意味着 JDK 用户已遭感染。
