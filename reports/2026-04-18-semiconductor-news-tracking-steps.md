# 半导体行业新闻追踪 Report 完成步骤

**日期**: 2026-04-18
**范围**: 过去 24 小时 MU / AVGO / INTC / TSM / LITE / COHR / MRVL / IONQ 八家公司新闻
**目标**: 基于新闻对未来两周股价可能的影响，给出交易建议

---

## 一、任务拆解

1. 确认 8 只标的：MU, AVGO, INTC, TSM, LITE, COHR, MRVL, IONQ
2. 对每只标的检索过去 24 小时内的关键新闻 / 催化剂
3. 综合新闻面，对未来两周股价方向给出建议
4. 输出结构化表格与可执行的交易建议（方向、目标、止损）

## 二、工具准备

通过 `ToolSearch` 载入延迟工具：
- `WebSearch` — 用于抓取近 24 小时公开新闻
- `WebFetch` — 用于拉取具体页面（本次未触发）

## 三、信息采集 (并行 WebSearch)

一次 message 中并行发出 8 个检索，显著缩短 wall-clock 时间：

| # | Query |
|---|---|
| 1 | "Micron MU stock news April 2026" |
| 2 | "Broadcom AVGO stock news April 17 2026" |
| 3 | "Intel INTC stock news April 17 2026" |
| 4 | "Taiwan Semiconductor TSM stock news April 17 2026 earnings" |
| 5 | "Lumentum LITE stock news April 2026" |
| 6 | "Coherent COHR stock news April 2026" |
| 7 | "Marvell MRVL stock news April 2026" |
| 8 | "IonQ IONQ stock news April 2026 quantum" |

## 四、逐票关键发现

- **MU**: Arete 目标 $562→$852，UBS→$535；HBM4 量产；全年营收上修至 $1090 亿
- **AVGO**: 4/17 +2.03% 至 $406.54；与 Meta 签 MTIA 多年定制 AI 加速器合约
- **INTC**: 4/17 +3.7% 至 $68.20；加入 Musk Terafab (18A)；YTD +85%，4/23 财报
- **TSM**: Q1 营收 $359 亿，毛利率 66.2%；Q2 指引环比 +10%，YoY +32%；2026 Capex 上限 $560 亿
- **LITE**: 4/16 +7.34% 至 $894；订单可见至 2028；JPM $565→$950，BNP→$1040
- **COHR**: 4/16 +6.4% 至 $328；SiC 10kV AI 数据中心；Q2 EPS/营收超预期
- **MRVL**: NVIDIA $20 亿 Series A 可转优先股战略入股；YTD +55%；Barclays 增持 $150
- **IONQ**: DARPA HARQ 合同；首次商业量子机光子互连；两日累涨 30%，收 $43.25

## 五、影响评估框架

对每只标的，从以下维度评分：
1. **近 24h 新闻强度** (正/中/负)
2. **催化持续性** (一次性 vs 结构性)
3. **估值透支度** (对比目标价与共识)
4. **即将到来事件** (财报 / 产品发布 / 宏观)
5. **技术位置** (52 周新高 / 回调区)

## 六、输出建议

| 评级 | 标的 | 核心逻辑 |
|------|------|---------|
| 强烈买入 | MRVL, TSM | 业绩 + 合作双验证 |
| 买入 | MU, COHR, AVGO | AI 基础设施主线 |
| 逢低买入 | LITE | 强但需等回调 |
| 减仓/观望 | INTC | 估值透支，财报前落袋 |
| 获利了结 | IONQ | 短线过热，易回撤 15-25% |

## 七、风险提示

- INTC 4/23 财报事件风险
- 地缘政治（台海 / 中美出口管制）
- 美联储 FOMC 表态
- 以上为基于公开新闻面的短期观点，非投资建议

## 八、交付

- 在主对话窗口输出结构化 Markdown 报告
- 附上 Sources 清单（15 个外部链接）
- 当前文档记录完整复现步骤
