# 田间好菜 · Fresh Farm

> Farm-to-table marketplace prototype | v0.2.0 | 本地概念验证

## 1. 我们在做什么 / What we are building

田间好菜是连接种植户和消费者的产地直销平台。消费者可以购买当季果蔬、预订未来成熟的农产品、查看批次关联的采摘视频和价格构成；种植户可以提前聚合订单，尝试减少滞销和不必要的中间成本，并获得更合理的结算价格。平台的目标是建立以证据、可追溯性和公平交易为基础的农产品供应链。

Fresh Farm is a farm-to-table marketplace prototype designed to connect growers directly with consumers. It combines seasonal produce pre-orders, transparent grower settlements, and harvest-video evidence to explore a more accountable agricultural supply chain.

## 2. 已经做到哪一步 / Current progress

已完成单页可交互 HTML 原型，包含现货商品、分类、购物篮、模拟下单、农户合作及收入模拟；新增农户发布预售、消费者预订并模拟支付30%首付款、农户确认成熟、消费者模拟补齐70%尾款、模拟发货。商品可关联本地采摘视频、采摘日期、批次和基地自报信息。

The current MVP implements a local interactive storefront, simulated 30% upfront and 70% balance-payment workflow, grower-managed harvest confirmation, and locally stored harvest-video uploads with batch metadata. No production backend, live payments, or third-party verification is connected.

## 3. 准备用 Grok 解决什么 / Planned Grok integration

计划使用 Grok 辅助：（1）分析公开天气、农业资讯及季节性供需，提出种植和预售计划建议；（2）从农户提供的种植、采收记录及适当的媒体输入中整理结构化批次摘要，标记待核验信息和异常；（3）回答消费者关于产地、采收时间和检测资料的问题，并引用可核验来源。具体媒体输入能力、价格及接口需在接入前验证。Grok 不替代农残实验室检测、农户资质审核或产品来源核验；所有关键结论应保留人工审核。当前尚未接入 Grok API。

We plan to use Grok for seasonal demand and weather-informed planning, structuring harvest records and flagging inconsistencies, and evidence-grounded consumer Q&A. API capabilities must be validated before integration. AI outputs will not replace independent food-safety testing or human review. No Grok integration is currently implemented.

## Run locally / 本地运行

1. Extract the release archive and open `index.html` in a current Chrome or Edge browser.
2. If local-file storage is restricted, serve the folder locally: `python -m http.server 8000`, then open `http://localhost:8000`.
3. Click 今日好菜 or 应季预售. Use only dummy information and videos you have permission to use.
4. A static hosting service can serve `index.html` over HTTPS; the page alone does not enable multi-user data sharing or real payment.

## Demo walkthrough / 演示步骤

- Select a presale product or click 农户发布预售 to create a new listing.
- Set quantity and simulate the 30% upfront payment. Verify the reserved stock and remaining 70%.
- Click 农户管理 / 模拟确认成熟. In 预售订单, simulate the remaining payment, then simulate shipment.
- From a product card, click 上传视频, choose a permitted video (max 100 MB), and enter date, batch and farm location. Use 查看采摘视频 to view the local record. Uploaded content is grower-reported and unverified.
- Review the project introduction at the bottom of the page.

## Architecture / 技术结构

- HTML/CSS/JavaScript, no external libraries, responsive layout.
- LocalStorage for simulated listings, cart and orders; IndexedDB for local video blobs (session fallback if unavailable).
- Payment calculations use integer cents for presale orders. Status transitions: `growing -> balance -> paid -> shipped`.
- No authentication, shared database, real notification, cloud video delivery, logistics, refund processing or payment provider. Browser storage behavior varies by environment.

## Release v0.2.0

- Added seasonal fruit and vegetable pre-orders and grower listing management.
- Added 30/70 simulated staged payments and a shipping-state gate.
- Added harvest-video upload/view with self-reported batch/date/place metadata.
- Added three-part project description and planned Grok use cases.
- Validation: JavaScript syntax checked. Browser navigation was blocked by the execution environment; full interactive browser testing remains pending.

## Next steps / 路线图

1. Test with real grower and consumer interviews; define quality grades, traceability and refunds for failed harvests or delays.
2. Build authenticated grower/consumer roles, server-side stock/order state, and secure cloud video storage with moderation and audit records.
3. Add compliant payments and settlement, food-safety evidence review, delivery integration, and data protection.
4. Evaluate Grok API on verified sample datasets with explicit accuracy and human-review criteria.

## Important / 重要说明

All products, farm names, prices and orders in the prototype are illustrative; no real sales, payment, certification or health claims. Grower-provided videos alone do not establish the origin or safety of a specific shipment. A 30% upfront payment is not represented as statutory earnest money under Chinese law; formal terms and jurisdiction-specific legal review are required before commercial operation.

This package is release-ready as a **local prototype artifact only**. It has not been published to a public repository, hosted online, or independently audited. No public demo URL is claimed.
