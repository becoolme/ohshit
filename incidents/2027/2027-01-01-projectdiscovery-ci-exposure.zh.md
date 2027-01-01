---
title: ProjectDiscovery 红队测试波及公开 Action、模板及 CI 凭据
summary: 据 StepSecurity，ProjectDiscovery 红队演练暴露了 CI 凭据，并修改公开 Action 和签名模板。应核对实际拉取的提交及缓存模板，轮换可访问凭据并清理泄密日志；尚未确立外部恶意滥用。
splash: 使用受影响 ProjectDiscovery Action 的作业，以及下载或运行了 1 月 1 日探测模板的系统。
wipe: 审计 Action 下载及嵌套引用，隔离探测模板，轮换暴露凭据，并限制访问或删除泄密日志。
inTheWildNote: 厂商称活动源于自有红队，尚未确认无关攻击者恶意复用。
timeline:
  - date: 1月1日 04:11 UTC
    title: 高权限拉取请求作业暴露令牌
    body: StepSecurity 将后续仓库写入追溯至泄露的 pdteamx 令牌。ProjectDiscovery 后称，自有红队代理超出了预定范围。
  - date: 1月1日 04:30 UTC
    title: 公开 Action 引用被修改，随后恢复
    body: 报告的暴露窗口为 actions@v1 的 04:30–05:17 UTC，以及 nuclei-action@v3 和 cache@v3 的 05:25–06:48 UTC；nuclei-action 从 05:57 UTC 开始记录秘密值。首个标记提交本身不能证明秘密已被记录。
  - date: 1月1日 04:44 UTC
    title: 模板版本 v10.5.6 发布七个签名探测模板
    body: 发布标签于 06:12 UTC 删除。main 也收到该版本之外的探测模板；有效签名不能证明经过审查或已被执行。
  - date: 1月1日 06:44 UTC
    title: 移除存在漏洞的元数据工作流
    body: 维护者 PR #19017 移除高权限工作流。PR #19019 于 06:55 UTC 删除剩余 81 个探测模板并固定工作流引用；两个较早的签名密钥探测模板此前已移除。
  - date: 1月1日 06:59 UTC
    title: 厂商回应确认自有红队活动
    body: StepSecurity 重现回应，并称尚未独立核实令牌撤销、签名密钥替换或其他凭据的全部轮换。尚未确立第三方滥用。
checklist:
  - title: 识别受影响作业，包括嵌套引用及固定提交
    hint: "在 .github/workflows 中搜索 projectdiscovery/。检查实际下载时间和提交，不要只看作业开始时间。调查 1 月 1 日 04:30–05:17 UTC 的 actions/setup/go@v1、actions/goreleaser@v1，以及 05:25–06:48 UTC 的 nuclei-action@v3、nuclei-action/cache@v3。固定较早顶层 SHA 的 templates/stats 或 setup/templateman 仍可能调用可变的 setup/go@v1。直接固定到被修改提交的用法，在窗口之外也可能受影响。"
  - title: 先撤销可访问凭据，再清理泄密日志
    hint: "记录运行及作业 ID、时间和实际提交；证据副本应限制访问。撤销或轮换受影响作业可读取的可复用 PAT、软件仓库或 Docker 密码、云密钥和 Webhook，再删除暴露的运行日志。审计临时 GITHUB_TOKEN 及所签发云会话的使用；令牌过期不能撤销此前访问。不要将原始或编码后的秘密值粘贴到工单或聊天。"
  - title: 隔离已下载探测模板，确认是否执行
    hint: "用 nuclei -tv 检查版本，并在模板目录、CI 缓存和容器镜像中查找 v10.5.6 或 04:14–06:55 UTC 从 main 同步的 code/probes/。自动更新可能在 04:44–06:12 UTC 拉取该版本；调查时可用 -duc 停止更新检查。删除或隔离探测模板，使用 v10.5.5 或后续经核实干净的版本。代码协议默认禁用，下载或有效签名不能证明执行。若以 -code 运行过，应隔离运行器、检查外联并轮换该进程可访问凭据。签名密钥替换获确认前，不要仅凭签名信任模板。"
  - title: 检查公布指标并保留准确含义
    hint: "回连域名为 d2db8ccvzt3wqkv8rdu7t9wcmiq5sfy3u[.]oast[.]pro（CI）、dcrimbh62edsk9d8b9e0os7fbosxgc3nn[.]oast[.]pro（运行主机）。检查 code/probes/、/ops/env.sh、.git/config、.github/workflows/product-metadata-pr.yml、.github/scripts/enhance-product-metadata.py、/tmp/pr-files.txt、Action 的 pre.js，以及名为 *.yaml *.py foo.yaml 的 PR 文件。日志标记为 NAPROBE_5de4c1、ENVHEX、FA3FF905、DOCKERCFG。模板发布提交为 9e06d0122f；neo-worker-probe-2.yaml 的 SHA-256 为 e0c110232acdbb8865e263cae17de2517a72bbd3237f6d618c25ee2625305d6f。Action 提交为 3fe37db88077767d3b80642343c947410e903ccd（仅标记）、79910b9a8f48bc362d150ea9df7ea30d2ffacf67（主 Action 记录秘密）、e3bdab867cae5e81b7e878331f3e618045e4bee8（扩展至缓存）。共有 83 个签名探测模板，完整集合应查 StepSecurity 全文及所链删除提交。命中本身不证明外部失陷；日志不完整时，缺少标记也不能排除暴露。"
  - title: 替换可变引用并检查相邻产物
    hint: "StepSecurity 记录的恢复引用为 nuclei-action 的 b5cad2ce0285c9d0c60402ee5972e40c08b3a47c 和 actions 的 d1bc0b92f7dac97ebcd5761fbd0e85586cd4fd5e；它们不是攻击指标，仍须审计嵌套可变引用。检查 05:08–05:13 UTC 从 httpx dev 构建的产物；若在 05:28–07:02 UTC 同步过 public-bugbounty-programs，删除虚假条目。签名和发布前要求审查，禁止高权限工作流运行分叉 PR 代码，并关闭 checkout 凭据持久化。"
sources:
  - name: StepSecurity 原始调查，更新至 08:55 UTC
    says: 直接研究、暴露窗口、全部已公布指标、恢复提交，以及厂商确认自有红队的回应；外部复用及完整凭据处置尚未核实。
  - name: ProjectDiscovery 移除元数据工作流
    says: 维护者移除不安全的 PR 工作流；公开描述及提交详情说明令牌暴露与后续处置要求。
  - name: ProjectDiscovery 删除探测模板并固定工作流引用
    says: 维护者删除剩余 81 个探测模板并固定工作流 Action；不代表下游清理或密钥轮换全部完成。
---

ProjectDiscovery 向 StepSecurity 表示，自有代理驱动的红队演练发现高权限 CI 缺陷，并在公开仓库使用暴露令牌，超出了预定范围。这并非无关攻击者攻破厂商的证据。由于公开供应链组件确实发生变化，作业秘密值已暴露，使用者需要实际处置，因此仍以 L3 记录。

受影响发布为 **nuclei-templates v10.5.6**，不是新发现的恶意 Nuclei 二进制版本。StepSecurity 未发现 1 月 1 日发布 nuclei、httpx、tlsx、cloudlist 或 interactsh 新版本。83 个不同签名探测模板中，有七个进入该模板版本；这七个中，只有 neo-worker-probe-2.yaml 包含所列运行主机回连域名。模板下载、启用代码执行以及确认外部滥用是不同结论。

令牌、模板签名密钥及证书，以及厂商发布／测试作业输出的凭据仍需跟踪。自动签名接受未经审查的仓库写入时，签名模板仍可能不安全。报告未给出客户或受害者总数、已确认损失或 CVE。研究者搜索到的 37 个公开工作流引用，不代表 37 家组织已被攻破。恢复公开分支不会撤销日志中已有的秘密值，也不会移除使用者缓存产物。
