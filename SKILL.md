---
name: acadeck
description: "生成并编辑可核验的学术演示稿（.pptx）：论文 PDF/研究材料 + 真实 PowerPoint 模板（可选择稿 starting deck）→ 可编辑 .pptx、逐页讲稿、页级证据映射、原生数据绑定图表、不可变版本历史与回退、逐页 diff、版本化交付版、真实 PDF/PNG 预览和 result.json。触发条件：任务给出论文 PDF、模板 .pptx/.potx、task.md/case.json，或给出需要修改的 starting deck，要求产出可编辑 PPT、讲稿/备注、来源定位、图表插入、编辑迭代、版本/回退、导出检查或 result.json；也适用于“论文转学术 PPT / 学术汇报 / 修改 PPT / 编辑幻灯片 / 模板保留 / 图表数据绑定 / 版本对比 / 回退上一版 / 导出 PDF 检查”等说法。不适用于论文精读综述、科研绘图美化、纯 HTML 幻灯片或 PowerPoint 软件本身开发。"
---

# acadeck：学术 PPT 生成 + 模板保留的逐页编辑

把论文和真实模板变成**能打开、能逐页编辑、每页可回查论文、改一页不碰坏其他页和母版**的学术汇报稿：
`.pptx` + 逐页讲稿 + 页级证据映射 + 原生图表 + 版本/回退/逐页 diff + 真实 PDF/PNG 预览 + `result.json`。全程离线，不调用外部 API。

## 先看这 5 个输入（`prepare` 会落盘到 `work/`）

| 位置 | 是什么 | 你要确认 |
|---|---|---|
| `/input/case.json` | 案例编号、约束、`output_contract` | `case_id`、页数、听众、时长、语言、必须输出的字段 |
| `/input/task.md` | 组织方任务说明 | 固定页数、听众/时长、是否要求“修改现有稿件”、版本/交付版要求 |
| 论文 PDF（或 paper.md/txt） | 唯一事实来源 | 研究问题、方法、结果、限制、图/表编号、页码、原数与单位 |
| `.pptx` / `.potx` | 真实模板（母版/版式/占位符/主题） | 版式名与占位符（`work/template.json`） |
| `starting_deck.pptx`（若有） | 需要修改的初稿 | `work/start_deck.json` 的逐页标题/正文/来源/备注 |

`work/` 里的关键文件：

- `paper.md`：按物理 PDF 页标记的提取文本（页码从 1 开始）
- `extract.json`：章节、图注、图裁剪路径、表格（headers/rows）、抽取限制
- `template.json`：母版/版式/占位符/主题字体与配色、推荐版式
- `inputs.json` / `prepared.json`：输入文件、约束、`output_contract`、`mode`（`generate` 或 `edit`）
- `start_deck.json`（仅修改模式）：初稿逐页结构；`template_baseline.json`：要保留的母版/版式/主题哈希

## 默认路径：先判断 `mode`

`work/prepared.json` 的 `mode == "edit"`（或任务明确要求修改已有 `starting_deck.pptx`）走 B；否则走 A。

### A. 生成模式：论文 + 模板 → 建稿 → 一轮编辑 → 交付

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /input --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py plan --work /app/work
# 读 work/paper.md、work/extract.json、work/template.json、work/deck.plan.json
# 按下面“改 plan 的检查单”改写 work/deck.plan.json
python /skills/weekly-skill/scripts/acadeck.py build --plan /app/work/deck.plan.json --work /app/work --out /app/output
# 写 /app/work/edits.r1.json（至少一轮真实修改；模板见下）
python /skills/weekly-skill/scripts/acadeck.py edit --ops /app/work/edits.r1.json --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work --out /app/output
```

`build` 生成 v1，`edit` 生成 v2，`finalize` 把当前版（默认最新版）设为交付版并写 `result.json`。`build` 后若时间充裕，可以先 `finalize` 看 QA，再按错误/警告做编辑轮，最后再 `finalize`（第二次会重新渲染和审计）。

### B. 修改模式：初稿就是 v0 → 编辑 → 交付

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /input --work /app/work --out /app/output
# 读 work/start_deck.json、work/paper.md、work/extract.json、work/template.json
# 写 /app/work/edits.r1.json（按下面 ops 契约；一轮可含多条 op）
python /skills/weekly-skill/scripts/acadeck.py edit --ops /app/work/edits.r1.json --work /app/work --out /app/output
# 需要第二轮时再写 edits.r2.json 并再跑 edit
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work --out /app/output
```

`prepare` 会把初稿复制为 v0；`edit` 生成 v1/v2...；`finalize` 指定交付版。**不要用 `build` 重建初稿**：那会丢初稿的母版/版式细节和“改一页不影响后续页”的证据。

## 改 plan 的检查单（生成模式的质量来源）

1. **主线**：封面 → 研究问题/缺口 → 方法（压到 2-3 点）→ 关键结果（1 页 1 个主张）→ 限制 → 结论。不要按段落顺序贴页。
2. **页数**：`work/inputs.json.constraints` 的 `slide_count` 必须等于 `slides` 长度；固定页数下不要用附录凑页。`meta.slide_count` 与实际一致。
3. **页级主张**：每页 `title`/`claim` 写清“这一页要听众记住什么”，`claim` 是完整判断。
4. **来源**：每页 `source` 必填，写物理页码 + 图/表/章节定位，例如 `p. 2, Figure 1`、`第 1 页，结果`。标题页也要有。
5. **数字与单位**：只写论文里的原数、原单位、原精度；不要四舍五入后改单位。图表数据也必须来自论文表格或输入数据文件。
6. **图**：优先 `work/extract.json` 的 `figures[].path`；`type: "schematic"` 会在图注前加“示意图（非数据）”；绝不把示意图当数据图。
7. **表**：用 `table.headers/rows` 写原生可编辑表格；复杂表宁可手抄关键行列，不拿碎片冒充整表。
8. **图表（原生可编辑）**：`data_file` 指向 `work/` 或 `/input` 下的 CSV/TSV/JSON/XLSX，或用 `categories`+`series` 抄论文表格原值；写 `label`、`caption`、`source`、`unit`。复杂曲线/照片/示意图用原图，不要重绘；数据缺失/非数值时跳过图表并在 `meta.uncertainty` 说明。
9. **讲稿**：每页 `notes` 写给讲者：先说什么、指向哪张图/哪个数、被问到怎么答、如何转场；不要复述页面文字。
10. **模板**：`layout` 用 `work/template.json` 的真实版式名；不要把母版/版式/主题当普通页面改。
11. **语言/受众/时长**：`meta.audience`、`meta.duration_min`、`meta.language` 与任务一致；中文任务的来源用 `第 1 页，结果`，英文用 `p. 2, Results`。

### plan JSON 最小结构

```json
{
  "schema": "acadeck-plan/1.0",
  "meta": {
    "title": "Paper title",
    "audience": "First-year PhD students",
    "duration_min": 10,
    "language": "en",
    "slide_count": 8,
    "case_id": "from case.json",
    "uncertainty": [],
    "limitations": []
  },
  "slides": [
    {
      "id": "s1", "kind": "title", "layout": "Title Slide",
      "title": "Paper title", "subtitle": "Authors | venue",
      "claim": "One-sentence take-home claim",
      "source": "p. 1, title page", "notes": "Opening and evidence pointer."
    },
    {
      "id": "s2", "kind": "result", "layout": "Title and Content",
      "title": "Claim-style page title",
      "claim": "Page claim with exact numbers and units",
      "bullets": [
        {"text": "Short bullet", "level": 0, "evidence": "p. 2, Results"},
        "A plain string is also accepted"
      ],
      "figure": {"path": "figures/fig-01-Figure-1-p2.png", "label": "Figure 1",
                 "caption": "Figure 1 | Exact caption from the paper.",
                 "source": "p. 2, Figure 1", "type": "data", "provenance": "this_paper"},
      "chart": {"type": "column", "label": "Table 1",
                "caption": "Cohort characteristics and reporter signal. Values are mean ± s.d.",
                "source": "p. 2, Table 1", "unit": "Relative to vehicle",
                "data_file": "data/table1.csv", "x": "Group", "y": ["Mean signal"],
                "show_values": true},
      "source": "p. 2, Results; p. 2, Figure 1",
      "notes": "Point to the axis, the exact number, and the comparison. If asked, ... Transition: ..."
    }
  ]
}
```

- `kind` 可取 `title`、`question`、`method`、`result`、`table`、`chart`、`limitation`、`conclusion`、`background`、`discussion` 等。
- `figure.path` 相对 `work`（或绝对路径）；`table` 用 `headers` + `rows`；`chart.type` 可取 `bar`/`column`/`line`/`pie`/`area`/`scatter`/`bar_horizontal`。
- `chart` 与 `table` 一页只放一个主视觉最稳；`chart.data_file` 相对 `work` 或输入目录；`chart.series[].raw_values` 可保留原始小数位，供图上数据标注使用。
- `meta.template`/`meta.paper` 通常由 `prepare` 自动填，不用手改。

## 编辑 ops 契约（每轮一份 JSON）

```json
{
  "schema": "acadeck-edits/1.0",
  "message": "Round 1: fix the result number, compress methods, add sources and notes",
  "ops": [
    {"op": "set_title", "slide": 4, "text": "Reporter signal rises 12.5% at 10 µM", "reason": "Use the paper number in the title."},
    {"op": "replace_text", "slide": 4, "find": "99.9%", "replace": "12.5%", "reason": "The paper reports 12.5%, not 99.9%."},
    {"op": "set_bullets", "slide": 3, "items": [
      "Controlled reporter assay in three cell backgrounds.",
      "Six samples per dose at 0, 5, 10 and 20 µM; two-sided test versus vehicle."
    ], "reason": "Compress methods for an 8-minute talk."},
    {"op": "set_notes", "slide": 4, "text": "Point to 12.5% at 10 µM versus vehicle, then 5.1-fold at 20 µM. Say the 5 µM result was null.", "reason": "Make the page speakable."},
    {"op": "set_source", "slide": 4, "text": "p. 2, Results; p. 1, Figure 1", "reason": "Every page needs a visible source locator."}
  ]
}
```

- `slide` 是**本轮应用时的 1-based 顺序**；也可写稳定的 `slide_id`（如 `slide3.xml` 或 `ppt/slides/slide3.xml`）。有增删/移动后，后续 op 的 `slide` 以当前顺序为准。
- 每条 op 尽量写 `reason`（会进入 `change_log.md` 与版本 meta）；`replace_text` 找不到时整轮失败，除非加 `"optional": true`。
- **整轮原子提交**：任何一条 op 失败或隔离校验失败，整轮不生效、不新增版本，当前 `deck.pptx` 不变；失败原因写入 `work/edit_attempts.jsonl`。
- 不允许“空编辑”：整轮必须产生可见变化。

| op | 必填 | 作用 |
|---|---|---|
| `set_title` | `text` | 改标题（占位符或标题形状），只做字号适配 |
| `set_bullets` | `items`（或 `text`） | 改正文要点；`shape` 可指定形状名/`body`/`title`/`caption`/`source` |
| `set_text` | `shape`, `text`/`paragraphs` | 改任意一个文本框，保留原段落/run 样式 |
| `set_notes` | `text` | 写/改讲稿备注（没有 notes slide 会创建） |
| `set_source` | `text` | 替换已有来源行；没有则在底部加 `SourceLocator` |
| `set_caption` | `text` | 替换/添加图注（`Figure N | ...` / `Table N | ...`） |
| `replace_text` | `find`, `replace` | 只改匹配文本，保留 run 格式；`slide: "all"` 可全稿替换 |
| `move_slide` | `from`, `to` | 移动页序（1-based） |
| `delete_slide` | `slide` | 删除一页（不能删空整稿） |
| `add_slide` | `layout`, `title`… | 新增一页；`after`/`to` 定位置，可带 `bullets`/`source`/`notes` |
| `duplicate_slide` | `slide` | 复制一页；`after`/`to` 定位置 |
| `add_picture` | `path` | 插入图片；`rect`: `[x,y,w,h]`（英寸），可用 `replace` 替换旧图 |
| `add_table` | `headers`, `rows` | 插入原生可编辑表格，可带 `caption`/`rect` |
| `add_chart` | `type`, `categories`, `series`（或 `data_file`） | 插入原生图表；可带 `label`/`caption`/`source`/`unit`/`rect` |
| `set_chart_data` | `categories`, `series`（或 `data_file`） | 原地替换已有图表数据（`chart`: 0-based 索引），保留图表样式与位置 |

编辑时的版式规则：`add_picture`/`add_table`/`add_chart` 默认使用布局的第二个内容占位符；只有一个正文占位符时自动把正文缩到左半、视觉放右半。标题/正文改长后会自动做**只调字号**的适配（不换字体、不改颜色）。

## 版本、回退、逐页 diff 与交付版

- 每次 `build`/`edit`/`rollback` 都会在 `output/versions/<version>/` 写不可变快照（`deck.pptx`、`meta.json`、`slide_state.json`、`diff.json`、`diff.md`）。
- `output/versions/index.json` 记录 `current`、`deliverable`、每个版本的 `parent`/`action`/`message`/`sha256`。`v0` 只用于初稿；没有初稿时第一次 `build` 是 `v1`。
- 每次 `edit` 都会逐页校验：未被本轮改动的页（同位置、内容未变）的 slide XML/rels/notes 与母版/版式/主题逐字节不变；改动页的页脚文字不变。结果在 `isolation` 字段和 `change_log.md` 里。
- 常用命令（可选）：

```bash
python /skills/weekly-skill/scripts/acadeck.py history --out /app/output
python /skills/weekly-skill/scripts/acadeck.py diff --from v1 --to v2 --out /app/output --out-file /app/work/diff_v1_v2.md
python /skills/weekly-skill/scripts/acadeck.py rollback --to v1 --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py finalize --deliverable v2 --work /app/work --out /app/output
```

- 回退会**新建**一个版本（复制目标快照），不会改写历史；回退后记得重新 `finalize` 指定交付版。
- `finalize` 默认把最新版设为交付版：`output/deck.pptx` = 交付版；`output/deliverable.json`、`version_history.json`、`change_log.md` 都标明版本号。
- 需要从旧版本分叉时用 `edit --base-version v1`；一般不要用。

## 模板、证据、图表、导出的硬规则

- **模板**：只读母版/版式/主题/页脚；构建和编辑后审计逐字节比对。不要把母版/版式当普通页修改；不要手改 `.pptx` XML 绕开工具。
- **证据**：每页 `source` 可见；数字/单位与论文原值一致；图注编号与图上编号一致；表格逐格来自论文；证据映射写入 `evidence_map.*` 和 `page_specs.json`。
- **图**：图片只能来自论文 PDF 裁剪或输入图片文件；缺图时跳过并在 `qa.issues`/`limitations` 说明，**不放占位图**。
- **图表**：只允许原生可编辑图表，且数值来自 `data_file` 或论文表格原值；`chart_checks` 会核对数据文件/论文、图注、单位、数据标签；不满足就报错，不画假曲线。 修改模式里初稿自带图表需要补来源时，写 `work/chart_bindings.json`：`{"bindings":[{"slide":4,"chart":0,"label":"Table 1","caption":"...","source":"p. 2, Table 1","unit":"%","data_file":"data/table1.csv","x":"Group","y":["Mean signal"]}]}`；`finalize` 会按它核对图表数据。
- **导出**：`finalize` 用 LibreOffice 导出 `preview.pdf`，再用 PyMuPDF 或 pdftoppm 生成 `preview/slide-XX.png`；审计回读 PDF 检查每页文字完整、文本越界/溢出、图片裁切/变形、字体替换。没有 LibreOffice 时不伪造 PDF，`status=partial`。
- **字体**：不覆盖模板指定的字族/颜色；只在文字放不下时下调字号并记录。缺字体导致的替换只能在 `qa.checks.fonts` 与 `limitations` 中如实说明。

## finalize 产出与怎么读

`finalize` 写：

- `deck.pptx`（当前/交付版）、`preview.pdf`、`preview/slide-01.png` …
- `result.json`、`qa_report.json`、`render_report.json`
- `speaker_notes.md`、`evidence_map.csv/.md/.json`、`page_specs.json/.md`（页级金标准）
- `build_manifest.json`、`outline.json`、`chart_manifest.json`、`source_manifest.json`
- `versions/…`、`version_history.json`、`change_log.md`、`deliverable.json`、`run_log.jsonl`

先看 `result.json`：

1. `status`：`complete`（交付件与审计通过）/ `partial`（已产出但有显式限制）/ `failed`（没有可用产物）。
2. `qa.issues` 和 `qa.checks`：`numeric`、`sources`、`notes`、`charts`、`fonts`、`spatial`、`template`。
3. `limitations` / `uncertainty`：缺模板、缺图、图表跳过、字体替换、渲染不可用等都在这里，不要自己改 `result.json` 把错误藏掉。
4. `deliverable_version` 与 `versioning.versions`：哪一版是交付版、每版做了什么。

### 常见错误 → 处理

| 错误/警告 code | 处理 |
|---|---|
| `missing_source` / `source_not_visible` | 用 `set_source` 补可见来源；页码/图号要真实存在 |
| `source_page_out_of_range` / `source_figure_unverified` | 回 `work/paper.md` 核对页码/图号，改 `source` |
| `numeric_value_not_in_paper` | 用 `replace_text` 改回论文原数/原单位；不要改论文文本 |
| `slide_count_mismatch` / `_over_max` / `_below_min` | 用 `add_slide`/`delete_slide` 调到任务页数 |
| `figure_missing_from_deck` / `missing_figure` | 用 `add_picture` 补图或删掉无图页的 `figure` 声明（改 plan 后重建，或 edit 中 `set_caption` 清理） |
| `chart_data_invalid` / `chart_values_not_in_source` / `chart_unbound_source` | 绑定正确的 `data_file` 或论文表格原值；无可靠数据就删掉该图表并说明 |
| `text_overflow` / `rendered_text_missing` | 缩短标题/要点、拆页，或换更宽的版式；重新 `finalize` |
| `notes_missing` / `notes_too_short` | 用 `set_notes` 写具体讲稿 |
| `template_parts_modified` | 说明工具绕过了模板保护：不要手改 pptx；回退并重跑 `edit` |
| `font_substitution` | 模板字体在渲染机缺失；在 `limitations` 说明或换已安装字体模板 |
| `render_unavailable` | 环境无 LibreOffice：不声称已导出 PDF；保留 `status=partial` |
| `chart_data_labels_missing` | 在 plan 里 `show_values: true` 并重建，或 `set_chart_data` 后说明图上值可从图注/表格读到 |

## 依赖与降级

- 必需：Python 3.10+、`python-pptx`（生成/编辑 `.pptx`）。缺失时 `build`/`edit` 明确报错并退出 1，不写假稿。
- 推荐：`PyMuPDF`（PDF 版式/图裁剪/渲染回读）、`Pillow`（文字测量）、`pypdf`/`pdftotext`（文本兜底）、`LibreOffice`（PDF 导出）、`pdftoppm`（PNG 兜底）、`fc-list`（字体核对）。
- 仅示例生成：`reportlab`、`matplotlib`、`Pillow`；缺失时 `make_demo.py --self-test` 自动跳过，不影响主流程。
- 不联网、不调用外部 API、不依赖作者本机文件；所有路径由命令行传入。版本：acadeck 1.0.0。

## 最小示例与自检

```bash
# 生成三组合成示例输入（常规 16:9、中文边界初稿、缺失模板异常），再按 A/B 路径跑
python /skills/weekly-skill/scripts/make_demo.py --out /app/work/demo_cases --variant all

python /skills/weekly-skill/scripts/acadeck.py --self-test
python /skills/weekly-skill/scripts/skill_common.py --self-test
python /skills/weekly-skill/scripts/paper_ingest.py --self-test
python /skills/weekly-skill/scripts/deck_build.py --self-test
python /skills/weekly-skill/scripts/chart_util.py --self-test
python /skills/weekly-skill/scripts/deck_edit.py --self-test
python /skills/weekly-skill/scripts/render_check.py --self-test
python /skills/weekly-skill/scripts/make_demo.py --self-test
```

`examples/README.md` 给出完整调用与示意输出（明确标注为示例，不是官方案例结果）。`examples/sample_plan.json`、`examples/sample_edits.json` 是接口示例。
