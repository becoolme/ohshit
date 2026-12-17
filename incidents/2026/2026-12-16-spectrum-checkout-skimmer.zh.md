---
title: Source Defense 在 Spectrum 住宅服务结账页观测到支付盗刷脚本
summary: Source Defense 在 12 月 15 日于 Spectrum 住宅服务结账页观测到支付盗刷脚本，涉及被篡改的第三方脚本。报告未确定事件开始或结束时间，也未公布受影响顾客人数。
splash: 涉及曾在受影响的 Spectrum 住宅服务结账页面输入支付资料的顾客。
wipe: 通过发卡机构核实异常扣款。网站运营方应控制被篡改脚本并保全结账证据。
inTheWildNote: Source Defense 于 12 月 15 日在实际运行的住宅服务结账页面观测到盗刷脚本。
timeline:
- date: '2026-12-15'
  title: 研究人员观测到盗刷脚本活动
  body: Source Defense 在 Spectrum 住宅服务结账页捕获相关活动。
- date: '2026-12-16'
  title: Source Defense 发布研究结果
  body: 报告指出被篡改的供应商资源，并公布供调查使用的指标。
checklist:
- title: 检查陌生扣款
  hint: 如曾在可能暴露的时段于住宅服务结账页输入支付资料，请检查卡片账单，并通过可信号码向发卡机构报告可疑扣款和咨询后续步骤。
- title: 保全证据并控制被篡改资源
  hint: 保全浏览器和 CDN 证据，并核查第三方脚本的源站及缓存版本。如确认失陷，停用被篡改的依赖并与供应商协调恢复经验证的干净资源。
- title: 核查公开指标
  hint: 在浏览器遥测中排查 www.puhomu[.]com、spectrum.bigbullmarketing[.]com 和 204.194.50[.]215。将合法供应商 schema.milestoneinternet[.]com 上的 msschemaloader_min.js 与被篡改副本的 SHA-256 d2a6704caf63f44d400014625c12b6ba381f7864091df180c44b13e80dac2c5e 比对。原报告的指标表还列出其余哈希、URL 和浏览器痕迹。单项命中不能证明顾客的支付资料遭窃。
sources:
- name: Source Defense 原始调查
  says: 记录住宅服务结账页面的实际观测、受影响脚本及防御指标。
---

Source Defense 于 12 月 15 日在 Spectrum 住宅服务结账页观测到支付盗刷脚本，于 12 月 16 日发布结果。研究人员追查到营销供应商提供的 JavaScript 文件遭篡改。研究人员在住宅服务购买流程中观测到盗刷脚本，在浏览商业服务时未复现。该结果不能确定商业服务结账的完整影响范围，也不能确定住宅服务结账暴露了多久。

恶意脚本针对支付卡资料、联系方式、账单地址及出生日期。报告未给出受影响人数、已确认财务损失或经验证的恢复时间。该事件与此前行业报告中的部分基础设施相同，包括 [Lowe’s 结账页事件](/zh/incidents/lowes-checkout-skimmer/)，但涉及不同商户及被篡改的脚本。
