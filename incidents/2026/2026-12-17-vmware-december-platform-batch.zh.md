---
title: VMware 修复 ESX、vCenter 及桌面虚拟化的 13 个漏洞，包括三个虚拟机逃逸漏洞
summary: CISA 确认 vCenter 命令注入 CVE-2026-149566 已遭利用，攻击需管理员权限及网络访问。应单独安装 vCenter 修复并调查历史暴露。该批次共 13 个漏洞，另有三个依赖虚拟设备配置的虚拟机逃逸漏洞；本次来源未确认其遭利用。
splash: "拥有网络访问的 vCenter 管理员；按各产品要求具备 3D、共享文件夹或 VMXNET3 暴露条件的虚拟机内管理员。"
wipe: "按 VMSA-2026-0012.1 分别核对 ESX 和 vCenter，并更新 Workstation、Fusion 和 Remote Console。"
inTheWildNote: CISA 确认 CVE-2026-149566 遭利用，不代表其余 12 项均遭利用。
cves:
  - name: "SVGA 虚拟机逃逸"
    description: "在 ESX、Workstation 或 Fusion 上，启用 3D 加速的虚拟机内管理员可能在宿主机执行代码。"
  - name: "9PFS 共享文件夹虚拟机逃逸"
    description: "Workstation 或 Fusion 启用共享文件夹时，虚拟机内管理员可能在宿主机执行代码。该功能默认关闭。"
  - name: "VMXNET3 虚拟机逃逸"
    description: "Workstation 或 Fusion 的虚拟机使用 VMXNET3 虚拟适配器时，虚拟机内管理员可能在宿主机执行代码。"
  - name: "Windows Workstation 共享文件夹越界访问"
    description: "启用可写共享文件夹时，虚拟机内本地用户可能访问或修改宿主机上该目录之外的文件。"
  - name: "Windows Workstation 本地提权"
    description: "Windows 宿主机上的非管理员用户可能通过 VMware Authorization Service 获得 SYSTEM 权限。"
  - name: "Windows Workstation 服务提权"
    description: "VMware Authorization Service 的另一漏洞可能让 Windows 宿主机上的非管理员用户获得 SYSTEM 权限。"
  - name: "Workstation 虚拟机配置路径遍历"
    description: "打开并启动不可信虚拟机时，可能以宿主机用户权限写入虚拟机目录之外的文件。"
  - name: "9PFS 拒绝服务"
    description: "受影响虚拟机内的管理员可能使虚拟机进程崩溃。公告正文列出 Workstation，修复矩阵也列出 Fusion。"
  - name: "Workstation 驱动拒绝服务"
    description: "持有 hcmon 驱动句柄的用户可能导致宿主机拒绝服务。"
  - name: "vCenter 备份流程命令注入"
    description: "拥有 vCenter 文件备份存储库写入权限的人员可能在 vCenter 上执行代码。"
  - name: "vCenter 已认证命令注入"
    description: "拥有网络访问权限的管理员可能在 vCenter 上执行命令。"
  - name: "vCenter 服务端请求伪造"
    description: "能从网络访问 vCenter 的人员无需登录即可访问部分内部服务。"
  - name: "VMware 桌面及控制台链接处理漏洞"
    description: "打开不可信链接可能导致在运行 Workstation、Fusion 或 Remote Console 的系统上执行代码。"
fixed:
  - product: "VCF 或 VVF 中的 ESX 9.1.x"
  - product: "VCF 或 VVF 中的 ESX 9.0.x"
  - product: "ESX 8.0"
  - product: "Workstation 26H1 / 26H1u1"
  - product: "Fusion 26H1 / 26H1u1"
  - product: "Remote Console 13.x"
  - product: "VCF 5.x 中的 ESX"
  - product: "Telco Cloud Platform 5.0.x / 5.1.x 中的 ESX"
  - product: "VCF 或 VVF 中的 vCenter 9.1.x"
  - product: "VCF 或 VVF 中的 vCenter 9.0.x"
  - product: "vCenter 8.0"
  - product: "VCF 5.x 中的 vCenter"
  - product: "Telco Cloud Platform 3.0 / 4.x / 5.0.x / 5.1.x / 5.2 中的 vCenter"
  - product: "Telco Cloud Infrastructure 3.0 中的 vCenter"
timeline:
  - date: 2026 年 12 月 17 日
    title: Broadcom 发布 VMSA-2026-0012
    body: 公告列出 ESX、vCenter 及桌面产品修复。vCenter 9.0.x 的修复最初尚未发布。
  - date: 2026 年 12 月 18 日
    title: 0012.1 修订版补充 vCenter 9.0.x 修复
    body: Broadcom 为 9.0.x 分支列出 vCenter 9.0.2.0400。
  - date: 2026年12月30日
    title: CISA 确认 vCenter 管理员命令注入遭利用
    body: CVE-2026-149566 进入 KEV，FCEB 期限为 1 月 2 日并须取证排查；该条目未确认批次内所有漏洞均遭利用。
checklist:
  - title: 优先处置受影响 vCenter，核实无异常前先排查
    hint: 核查 CVE-2026-149566 所需的管理员访问及管理网络暴露。按适用分支部署 vCenter 9.1.2.0100、9.0.2.0400 或 8.0 U3n，VCF／电信产品沿用下文路径。保全管理及认证证据，调查异常管理员活动；安装补丁不能证明清理完成。CISA 要求取证排查，为 FCEB 设定 2027 年 1 月 2 日期限，其他组织也应优先处理已确认利用。
  - title: 盘点构建版本及虚拟设备
    hint: 分别记录 ESX 和 vCenter 构建版本。检查哪些虚拟机使用 3D 加速、共享文件夹或 VMXNET3，以及哪些操作人员或租户拥有虚拟机内管理员权限。
  - title: 依据厂商最新修复矩阵更新
    hint: 维护前对照 12 月公告核对完整构建版本及互操作性。VCF 5.x 异步更新参照 KB344935，公告列出的电信产品参照 KB467817。按 Broadcom 指引随集群主机一并更新 vSAN Witness Appliance，更新后复核构建版本和服务状态。
  - title: 优先保护虚拟机隔离与管理访问
    hint: 如必须推迟补丁，请参照厂商 FAQ，在业务允许时禁用不使用的虚拟功能。将 vCenter 访问限制在管理网络，并限制对文件备份存储库的写入权限。Broadcom 未给出该批次的官方临时解决方案。
  - title: 迁移已停止常规支持的部署
    hint: 将 vSphere 7.0 迁移到受支持分支。有延长支持合同时请联系 Broadcom。同一平台的 ESX 修复不涵盖 vCenter。
sources:
  - name: Broadcom 公告 VMSA-2026-0012.1
    says: 列出 13 个 CVE、利用前提、构建矩阵及 12 月 18 日的 vCenter 修订。
  - name: VMware 12 月公告常见问题
    says: 说明更新顺序、累积补丁、停止支持的版本及降低暴露面的措施。该文对应初版，vCenter 9.0.x 请以当前公告为准。
  - name: CISA 已知遭利用漏洞目录
    says: 12 月 30 日确认 vCenter CVE-2026-149566 遭利用、管理员及网络前提、FCEB 1 月 2 日期限和取证要求。
---

三个评分 9.3 的虚拟机逃逸漏洞条件各异。CVE-2026-149556 是 ESX、Workstation 和 Fusion 的 SVGA 漏洞，需要虚拟机内管理员权限且启用了 3D 图形加速。CVE-2026-149557 需要在 Workstation 或 Fusion 中启用 9PFS 共享文件夹。CVE-2026-149558 需要在 Workstation 或 Fusion 中使用 VMXNET3 虚拟适配器。后两项仅影响桌面产品，也需要虚拟机内管理员权限。

vCenter 漏洞视具体 CVE 涉及备份写入权限、已认证的命令执行或访问 API Gateway 的网络权限。Remote Console 需要单独更新以修复 CVE-2026-149568。Broadcom 称 Workstation 和 Fusion 的 26H1u1 修复了该链接处理漏洞，当前修复矩阵列出的 26H2 涵盖整个桌面批次。

ESX 的修复构建与较早的 [11 月公告](/zh/incidents/vmware-november-platform-batch/) 相同。已安装该批次补丁的用户应核对实际构建版本。12 月的 vCenter 修复独立提供，包括 0012.1 新增的 9.0.2.0400。12 月公告未提供 vSphere 7.0 的公开补丁。Broadcom 建议将停止支持的构建视为可能受影响，符合条件的用户可联系延长支持。FAQ 称，此前通过延长支持提供的 ESX 补丁也可修复 CVE-2026-149556。

**利用情况更新。** Broadcom 十二月公告称漏洞通过私下渠道报告；CISA 的 12 月 30 日 KEV 条目现确认 **CVE-2026-149566** 已遭利用，该 sendmail 流程问题需要网络访问及管理员权限，支持将事件升为 L4。这不代表虚拟机逃逸也已确认遭利用，不消除其设备／虚拟机内管理员前提，也未给出受害数量或攻击活动归因。原有各分支修复继续适用。
