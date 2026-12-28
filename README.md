# today-excel-workflow

```yaml
skill: excel-workflow
repo: https://github.com/AlibabaDamo888/today-excel-workflow
for: Today (todayai.cn) local skill
category: data
what: "把 Excel/CSV 分析拆成串行步骤：读 → 看数据 → 清洗 → 筛选 → 统计 → 图 → 导出，每步有明确输出与检查点。"
use_when:
  - "要分析 xlsx/csv：统计、分组、趋势、对比、异常"
  - "要做数据清洗（缺失、重复、格式不一）"
  - "要出 Excel 报表或图表"
not_for:
  - "只问一个 Excel 公式（直接答）"
  - "纯数据可视化原则（用 data-viz-discipline）"
triggers:
  - "分析这个表格"
  - "Excel 数据清洗"
  - "分组统计"
  - "透视表"
  - "做个 Excel 报表"
  - "表格里找异常"
skill_path: ~/.today/skills/user/excel-workflow/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-excel-workflow.git ~/.today/skills/user/excel-workflow
commands:
  - "按 capability/ 下子技能逐步执行"
  - "用 openpyxl / pandas 本地处理"
input: "Excel/CSV 文件 + 想解决的问题"
output: "处理后的表格/图表文件 + 结论摘要（带数字）"
runtime: "Python 3（openpyxl、pandas 本沙箱可用）"
upstream: https://github.com/OpenSenseNova/SenseNova-Skills
upstream_stars: "6,164"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [OpenSenseNova/SenseNova-Skills](https://github.com/OpenSenseNova/SenseNova-Skills)（2026-12-28：6,164 ★ · MIT）。

上游是一套多步编排：`capability/` 下 7 类子技能（读取、清洗、筛选、统计、分析、可视化、样式/条件格式）。本仓库保留全部 capability 说明，数据不出本机，不需要联网。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-excel-workflow.git ~/.today/skills/user/excel-workflow
```

装好后传一个 xlsx 说「各区域季度销量对比并出图」，会先看数据、报行数列数，再按要求处理后导出。

## 实测（2026-12-28，Today Linux 沙箱）

纯说明类技能（上游无 .py 脚本），靠本地 openpyxl / pandas 执行；本沙箱已验证 openpyxl、pandas、matplotlib 可 import。capability 全部随仓。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
capability/
references/
  upstream-skill.md
```

## 致谢

- 上游：[OpenSenseNova/SenseNova-Skills](https://github.com/OpenSenseNova/SenseNova-Skills)

## 许可证

MIT，见 `LICENSE`。
