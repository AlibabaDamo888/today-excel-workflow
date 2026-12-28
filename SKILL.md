---
name: excel-workflow
description: "Excel 数据分析编排：多 Sheet 读取、大文件检测、清洗、筛选、分组统计、透视、可视化与导出，按步骤调用 capability 子技能。用户说「分析一下这个表格 / 洗一下数据 / 出个统计 / 透视表」时用。不用于纯公式问答。"
metadata:
  version: "today.1"
  today:
    category: data
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Bash"
---

# excel-workflow（Excel 分析编排 · Today 改造版）

各步子技能在 `capability/`：`excel-reading/`、`excel-data-cleaning/`、`excel-data-filtering/`、`excel-data-statistics/`、`excel-data-analysis/`、`excel-data-visualization/`、`excel-cell-coloring/`、`excel-conditional-formatting/`、`excel-table-styling/`、`excel-result-export/`。

## 何时用 / 何时不用

- **用**：要分析一份表格：读取、清洗、筛选、统计、透视、对比、趋势、出图、导出。
- **不用**：只问一个公式或函数；纯画图原则（用 data-viz-discipline）。

## 七步编排（每步先说做了什么）

1. **读**：报文件、Sheet 名、行 × 列、表头是否规范；≥1 万行先提示大文件。
2. **看**：每列类型、缺失数、去重数、前 5 行样例。
3. **清洗**：缺失、重复、文本统一、异常值；改动前给数量。
4. **筛**：按条件/分类/区间取子集，报保留行数。
5. **统**：分组统计、占比、透视、对比、趋势。
6. **图**：先定结论要说什么再选图（原则读 data-viz-discipline）。
7. **导出**：写到工作目录，文件名说明内容；回报路径。

## 规则

- 原文件不改，结果另存。
- 每个数字能说怎么来的；口径不明先问。
- 同一指标跨表口径要一致。
