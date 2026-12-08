# Changelog

## Unreleased

- 移除 `apps/qtdata` 子模块挂载（量潮数据应用只在 `quanttide-tech` 与 `quanttide-platform` 保留）

- 注册子模块：`examples/quanttide-business-lab`（quanttide-business-lab，商务拓展实验室）：商务云示例原型三页（p07-quotation-pricing、p10-quotation-tutorial、p14-customer-tier）自 `apps/qtcloud-business/examples/` 平移，源侧不留副本，qtcloud-business 指针更新；实验室元仓双登记

- 注册子模块：`docs/bylaw`（商务拓展章程，quanttide-bylaw-of-business-development）：商务章程三篇（quotation、negotiation、payment-engineering）自 quanttide-bylaw-of-business-entity 的 `business/` 平移至 `intro/`，主体章程导航、关键词与目录树同步，主体指针更新

- 注册子模块：`docs/handbook`（商务拓展手册，quanttide-handbook-of-business-development）：商务工作手册五篇（index、clarify、quotation、contract、negotiation）自 quanttide-handbook-of-business-entity 的 `qtdata/business/` 平移至 `intro/`，移除章程对照信息，报价档案链接改指本域 gallery；主体手册导航与引用同步，主体指针更新

- 注册子模块：`docs/essay`（商务拓展札记，quanttide-essay-of-business-development），首篇为工作论文提案《建立对客户的同理心》（`negotitaion/customer-empathy.md`）；`data/context/methodology/customer-perspective.md`《客户视角的关联性重构》重组迁出，源侧不留副本，context 指针同步

- 日志合并：`data/journal/qtcloud/2026-08-17.md` 与 `data/journal/qtrecurit/2026-08-17.md` 并入 `data/journal/default/2026-08-17.md`（`---` 分节 + `qtcloud`/`qtrecurit` 小节标题），源侧不留副本，`qtcloud/` 移空删除（`qtrecurit/` 尚有 08-18 保留）；gallery 两处参考路径改指现行位置，journal 指针同步
- 注册子模块：`docs/gallery`（商务拓展案例集，quanttide-gallery-of-business-development）
- 业务线档案 `data/profile/quanttide-tech/`（qtclass、qtcloud、qtdata 五篇）迁至 `docs/gallery`，源侧不留副本，profile 指针同步

## 0.1.0 (2026-07-11)

- 初始化仓库
