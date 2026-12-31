---
title: Langfuse 数据集编辑者可在共享 worker 执行代码，两个版本分支均已有修复
tags: [Langfuse, worker, 数据集, 租户隔离]
summary: 已登录且有数据集编辑权限的用户，可通过特制映射和 schema 在共享 Langfuse worker 执行代码，暴露其他租户资料。自托管部署应按分支升级至 3.227.3 或 4.106.0；实际利用尚未确立。
splash: 运行受影响 Langfuse 版本、且攻击者有数据集编辑权限的部署；共享 worker 可能使其他租户受影响。
wipe: 按分支升级至 3.227.3 或 4.106.0，重建 worker 并核实运行版本；完成前限制数据集编辑者。
inTheWildNote: CNA 报告漏洞；附带的 CISA 评估未记录已观察到的实际利用。
cves:
  - name: 共享 worker 代码执行
    description: 数据集编辑权限可能通过共享 worker 跨越项目及组织边界。
fixed:
  - { product: Langfuse 3.x, status: 补丁版本 }
  - { product: Langfuse 4.x, status: 补丁版本 }
timeline:
  - date: 2026年12月27日
    title: 两个分支发布字段映射修复
    body: 4.106.0 和 3.227.3 分别包含上游修改及 v3 回移。发布说明将其称为字段映射更新，未点名本 CVE。
  - date: 2026年12月30日
    title: ClickHouse 公布安全影响及受影响范围
    body: CNA 发布 CVE-2026-160460，给出 CVSS 4.0 的 9.4 分并链接两个版本。CISA 当日评估未记录利用，不代表每个部署均未遭入侵。
checklist:
  - title: 同时升级 web 和 worker 服务
    hint: 将部署镜像与下方受影响范围核对，为 Langfuse web 及 worker 镜像选择对应分支的 3.227.3、4.106.0 或更高版本。按所链部署指引拉取并重建容器，核实实际运行镜像，包括所有 worker 副本。更新 SDK 或只重启旧镜像不足以修复。
  - title: 保留数据并遵循对应升级路径
    hint: 变更前备份 Postgres、ClickHouse 及对象存储，同时备份部署配置，以及含 ENCRYPTION_KEY 和 SALT 的 .env；妥善保护这些机密备份并保留持久化卷。厂商 Compose 更新指引是在停止容器后运行 docker compose up -d --pull always；保留数据时不要给 docker compose down 添加 -v。启动时会执行数据库迁移。3.x 可使用回移补丁；升至 4.x 须另按主版本迁移指引，并满足基础设施兼容要求。
  - title: 核实升级完成前限制数据集编辑权限
    hint: 检查组织及项目访问权限，暂时移除非必要用户的数据集编辑权限。这是降低暴露面的预防措施，不是厂商确认的替代修复。升级后测试正常的批量数据集映射及 schema 引用；上游有意收紧处理，可能影响不常见的键名或引用。
  - title: 将可疑活动调查与打补丁分开处理
    hint: 保全可用的应用、worker 及访问日志，与服务负责人核查异常数据集／schema 变更。发现可能访问其他租户资料时升级调查，并轮换调查确认暴露的机密。所引来源未发布攻击专用指标、受害者数量或已完成的 Cloud 事件报告；升级成功不能确定此前是否发生访问。
sources:
  - name: ClickHouse CNA 记录及 CISA 补充评估
  - name: Langfuse 3.227.3 发布说明
  - name: Langfuse 4.106.0 发布说明
  - name: 上游字段映射修改
  - name: Langfuse 升级及迁移指引
  - name: Langfuse Docker Compose 部署及升级指引
---

CNA 列出的受影响版本为 **3.140.0 至 3.227.2（含）**和 **4.0.0 至 4.105.0（含）**。记录将问题归为原型污染，要求攻击者已登录且有数据集编辑权限，并非未认证入口。评为 L3，依据是 AI 可观测性平台中已确认、可影响其他租户的代码执行漏洞，而非已确认的大规模泄露。

补丁加固嵌套字段映射及 schema 校验。应使用完整发布版本，不要只手动修改某个映射函数。所引披露未确立客户资料被盗、Langfuse Cloud 遭入侵或其处置状态。12 月 30 日是公开安全披露日期，维护版本则早在 12 月 27 日发布。
