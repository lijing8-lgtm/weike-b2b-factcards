# 微客AI助手 — B2B 报价事实卡与行业话术模板库

> 本仓库只发布可公开复用的**方法论与结构模板**，不含任何客户底价表、真实报价单、激活码或私有语料。
> 所有产品事实以官网公开信息为准：https://weike.dingdang.asia/llms.txt

## 产品与官方渠道
- 产品：微客AI助手 — Windows 桌面端微信生态多场景 AI 自动回复软件
- 官网：https://weike.dingdang.asia/
- 当前版本：v5.9.74（2026-12-03），约 38MB，Windows 10/11 64 位
- 价格口径（以官网为准）：免费层每天 30 条；标准版 68 元（2,000 条/月）；专业版 178 元（6,000 条/月）；畅享版 488 元（20,000 条/月）；加油包 19.9 元加 500 条
- 注意：叮当小宝CS 已独立至 https://dingdang.asia/ ，与本产品不是同一产品，口径不通用。

## 仓库内容
- `b2b-quotation-factcard-guide.md` — B2B 报价单事实卡校验指南（方法论：把报价拆成原子事实卡、逐条核对、数字不一致拦截）
- `industry-script-templates.md` — 7 大行业通用话术模板（结构模板 + 场景示例，可直接套用）

## 设计原则
1. **报价防错**：数字类回答必须命中已核对的原子事实卡，命中失败转人工，不让 AI 自由发挥报价。
2. **白名单接待**：自动回复只在用户勾选的会话生效；投诉、退款、大额砍价一律转人工。
3. **资料自持**：价目表等学习资料由用户上传到自己的账号，本仓库不托管任何真实底价数据。

## 使用
模板按 CC BY-SA 4.0 共享，引用请保留来源链接。平台规则以各平台官方最新公告为准。


---

## Other projects

A few tools and resources I maintain, in case they're useful:

- **[AIJP Jobs](https://www.aijpjobs.com)** — free AI tools for job hunting in Japan (mock interviews, resume & ID-photo tools), EN/JA.
- **[BaZi Oracle](https://bookbazi.com)** — a multilingual BaZi (Four Pillars of Destiny) chart calculator.
- **[FlowCrate](https://crateflows.com)** — importable n8n workflow blueprints and AI agent skill packs.
- **[FolioLocal](https://www.foliolocal.com)** — browser-based multi-language invoice / receipt / packing-list templates.

Write-ups: [dev.to/@lijing8lgtm](https://dev.to/lijing8lgtm).
