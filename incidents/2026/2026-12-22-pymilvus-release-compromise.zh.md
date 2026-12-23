---
title: 恶意 PyMilvus 构建通过官方发布流程上传
tags: [PyMilvus, PyPI, 供应链, 凭据]
summary: PyMilvus 3.0.6 和 TestPyPI 3.1.0rc122 的恶意代码在发送资料前失败。维护者现建议 Milvus 3.0／Python 3.9+ 环境使用已验证的 3.0.7；此前指引回退到干净的 3.0.5。应移除受影响固定版本、直接 URL 及缓存构建。
splash: 安装 PyMilvus 3.0.6 或 TestPyPI 3.1.0rc122 的开发者、CI、容器或服务，尤其是曾导入该包的环境。
wipe: 移除受影响构建／URL；Milvus 3.0／Python 3.9+ 用户安装并验证 3.0.7 后重建，清理缓存并审查、轮换可接触的凭据。
inTheWildNote: 两个恶意构建已发布，凭据被盗尚未确认。
fixed:
- product: 适用于 Milvus 3.0 的 PyMilvus（Python 3.9+）
  status: 维护者验证的安全替代版本
- product: PyMilvus
  status: 此前指引中经核实可回退的干净版本
timeline:
- date: '2026年12月22日 07:06 UTC'
  title: 被篡改源代码进入默认分支
  body: StepSecurity 将一个 TestPyPI 构建追溯到官方仓库中被篡改的提交。
- date: '2026年12月22日 07:24 UTC'
  title: 官方工作流向 PyPI 发布 3.0.6
  body: Socket 独立检查了受影响的源码包。约 07:25 UTC 源代码改动被回退，但软件包仍可下载。
- date: '2026年12月22日 07:50–08:02 UTC'
  title: 软件包仓库移除恶意版本
  body: StepSecurity 记录 PyPI 于 07:50 至 07:59 UTC 移除版本，维护者于 08:02 UTC 确认两个仓库均已移除。
- date: 2026年12月22日 09:11 UTC
  title: 维护者确认凭据轮换及发布审批
  body: 项目称已轮换 sre-ci-robot 凭据，向 PyPI 发布须由指定维护者批准。这不会清理已安装副本。
- date: 2026年12月23日 04:17 UTC
  title: 维护者发布已验证的安全替代版 3.0.7
  body: 版本适用于 Milvus 3.0 及 Python 3.9 或更高版本。维护者验证 wheel 和源码包、加强发布控制，并提醒保存的 URL／缓存仍可能存在。
checklist:
- title: 识别并替换受影响版本
  hint: 用 pip show pymilvus 或环境元数据确认版本，避免导入软件包。检查锁文件、依赖清单、CI 安装日志、TestPyPI 任务和镜像清单中的 3.0.6 和 3.1.0rc122，也检查间接依赖。移除受影响的版本固定和直接下载 URL，核实并固定文件哈希，重新生成锁文件，清理镜像源及缓存。Milvus 3.0／Python 3.9+ 用户应禁用缓存，从 https://pypi.org/simple 安装 pymilvus==3.0.7，用 pip show pymilvus 核实后重建镜像及环境。此前验证的 3.0.5 回退版本仍有记录，应遵循相应服务器／运行时兼容指引。
- title: 排查已公布的指标
  hint: >-
    检查 12 月 22 日 07:00 UTC 起的 CI 和主机日志。阻断已知目的地址，并调查到
    131[.]162[.]125[.]176 端口 8080、路径 /collect 的任何请求。检查 pymilvus/__init__.py 中的标记
    Supply chain injection: pymilvus package 和 SHA-256 4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef。
    在构建记录查找提交 89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be 及分支 sre-ci-robot/pymilvus:probe-inject。
    StepSecurity 给出的 3.0.6 wheel 哈希为 cb09b05151f251c0daa552122b8e9a61922ff305102dc9ffdd46d9973daaed8d，
    源码包哈希为 c85afda291f2f942f4d6972b7085cfd04837abcb6c377c01f8c2f8b5096d98ab。原始报告另列 TestPyPI 3.1.0rc122 wheel SHA-256 cb2b3a5202adb4697b5ec2b85310af81c3b7a9b9d92d815ec238005eefe99fc3，源码包 SHA-256 cf5bc9b43dd522ab3daa7034a44003d08ca86b3e5ac217dbd1afbe562c30f607。仅指标命中无法证明凭据被盗。
- title: 审查受影响进程可接触的凭据
  hint: 保留软件包、导入及网络出口证据。作为预防措施，吊销或轮换导入过受影响版本的进程可接触的云、源代码管理、CI 和 AI 工具凭据。检查身份及服务日志有无异常活动。扩大影响范围前，向软件负责人核实其他相关版本。
sources:
- name: Socket 原始源码包分析
  says: 确认恶意 3.0.6 源码包、导入触发条件、公开上传时间及 3.0.5 无该代码。
- name: StepSecurity 原始发布调查
  says: 记录 PyPI 和 TestPyPI 受影响版本、仓库时间线、发送失败行为、指标及回退步骤。
- name: PyPI 的 PyMilvus 官方发布记录
  says: 此前列出干净的 3.0.5；所链接的在线记录现列出安全替代版 3.0.7，恶意 3.0.6 仍未列出。
- name: PyMilvus 官方发布工作流运行记录
  says: 显示受影响提交于 07:24 UTC 触发 PyPI 发布工作流，并成功完成。
- name: PyMilvus 原始报告及维护者回复
  says: 维护者确认凭据轮换及发布审批；报告者提供 TestPyPI 哈希并提醒直接文件 URL 仍可能可用。
- name: PyMilvus 3.0.7 官方安全发布说明
  says: 验证替代文件、Milvus／Python 兼容范围、导入任务及仓库审查、更严格的发布控制，以及缓存／直接 URL 清理。
- name: PyPI 官方 3.0.7 发布元数据
  says: 确认 3.0.7 文件发布，升级适用范围以上游安全说明为准。
---

Socket 在 Milvus 官方 Python SDK PyMilvus **3.0.6** 发现凭据收集代码。StepSecurity 将其追溯至项目自己的发布工作流，并确定 TestPyPI **3.1.0rc122** 同样受影响。导入受影响构建会启动恶意代码，目标包括环境变量及云、开发和自动化凭据。StepSecurity 发现已发布的代码在传输数据前会失败。研究人员尚未确认实际凭据盗取、受影响安装数或仓库权限如何失守。

PyPI 已不再列出 3.0.6。初次披露时，两家研究机构均确认 **3.0.5** 干净，StepSecurity 当时建议回退。仓库下架后，私有镜像、缓存和已构建环境中仍可能留有副本。恶意构建曾通过官方软件包渠道发布，因此定为 L4。

维护者确认**已轮换 sre-ci-robot 凭据，向 PyPI 发布现须由指定维护者批准**。原始报告提醒，下架后直接文件 URL 仍可能可用。除版本固定外，也应检查使用 URL 的锁文件，并继续执行上述回退、缓存清理及重建。账户权限如何失守仍未查明。

12 月 23 日，维护者发布 **3.0.7**，从未受影响的 3.0 分支构建并与源代码核对。对 **Milvus 3.0／Python 3.9+** 环境，该版本取代此前回退至 3.0.5 的建议。维护者识别出 16 个导入 SDK 的 CI 任务，并审查 177 个可访问仓库七天内的活动；这是内部审查数量，不是受害者总数。其已申请清理剩余下载 URL 和 Git 对象，未声称缓存全部消失。
