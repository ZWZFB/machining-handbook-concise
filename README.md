# 机械制造工艺设计简明手册（第2版）Skill

基于李益民 主编《机械制造工艺设计简明手册（第2版）》（机械工业出版社，2014 年 1 月第 2 版第 1 次印刷，ISBN 978-7-111-44216-5）整理的工艺设计速查 Agent Skill：工艺规程制订基础（定位基准/经济精度/IT 标准公差）、毛坯尺寸公差与加工余量、金属切削刀具与磨具、11 类金属切削机床型号与技术参数、量具选型、机动时间公式与辅助时间定额表，以及齿轮工艺规程实例与 10 页工序卡片。

入口是 [`SKILL.md`](SKILL.md)。与 [`machining-process-fixture-design`](https://github.com/ZWZFB/machining-process-fixture-design) 配套使用。

## 安装 / 使用

把整个 `machining-handbook-concise/` 目录放进客户端的 skills 目录即可（`SKILL.md` 必须在目录根部）：

| 客户端 | 位置 |
|---|---|
| DeepSeek Harness (DSH) | `~/.dsh/skills/machining-handbook-concise/` |
| Antigravity | `~/.gemini/config/skills/machining-handbook-concise/` |
| 其它支持 Agent Skills 的客户端 | 其 skills 目录，或项目级 `.agents/skills/machining-handbook-concise/` |

## 目录结构

```
SKILL.md
modules/          M1–M7 + App 模块文档
indexes/          tables_all.json/.csv · formulas_all.json/.csv · figures_all.json/.csv
tables_csv/       422 张单表 CSV（UTF-8-SIG）
extracted/        H01–H55 原始批次：md + tables/formulas/figures JSON
00_目录与页码映射.md
module_index.md
batch_plan.json / book_meta.json
VALIDATION_REPORT.md / ASSEMBLY_REPORT.md
```

模块：M1 机械加工工艺规程的制订 · M2 毛坯尺寸公差与机械加工余量 · M3 金属切削刀具与磨具 · M4 金属切削机床型号与技术参数 · M5 常用量具与量仪选型与规格 · M6 机械加工时间定额公式与数据表 · M7 齿轮工艺规程制订实例 · App 齿轮机械加工工序卡片 10 页。

## 数据规模

- 55 批，288 页正文与附录（`PDF = 书 + 8`）
- tables **422** · formulas **232**（重号 0） · figures **278** · 单表 CSV 422
- 需人工核对：MD 中「无法识别，需人工核对」0 处；表格 `unclear_cells` 33 条（见 `VALIDATION_REPORT.md`）

## 引用约定

- 出处格式：`（批次 / PDF p.N / 书 p.N）`。
- 公式：`indexes/formulas_all.json` 的条目含 formula_id、LaTeX/plain、符号定义、单位、适用条件、页码。
- 表格：`indexes/tables_all.json` 保留原值、上下偏差、表注、续表；数值不改写。
- 插图：每条含 定位元件 / 夹紧方式 / 导向对刀件 / 夹具体与连接件 / 适用工序 / 关键标注。
- 看不清处保留「无法识别，需人工核对」，不要用于定值。

## 声明

- 原书文字、图表、公式的著作权归原作者与出版社所有。本库是结构化学习笔记，含大量原文摘录；公开分发前请自行判断版权与合理使用范围。
- 内容来自扫描件的逐页视觉转录，数值可能有识别误差：重要数据请按标注页码回查原书。
