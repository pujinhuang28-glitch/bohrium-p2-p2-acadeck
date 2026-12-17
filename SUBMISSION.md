# P2 学术 PPT 生成与编辑 · acadeck

## 好任务

学术汇报不是“把论文摘要贴进幻灯片”。科研人员把同一份材料反复改写成不同听众、时长、模板的汇报稿时，真正费时的是取舍、页序、证据定位和返工：数字抄错、图注与图上标注对不上、图表放占位图或凭空画曲线、套模板时覆盖字体配色页脚、改一页改坏母版和后续页、多轮修改后回不到上一版、导出 PDF 后字体被替换或文字溢出。

本题把这套真实流程拆成可核验的交付：固定论文/研究材料 + 真实 PowerPoint 模板 + 任务约束（听众、时长、页数、语言）→ 可编辑 `.pptx`、逐页讲稿、页级证据映射、图表数据绑定、版本与逐页 diff、真实 PDF/PNG 预览、`result.json`。它值得做，因为“页面生成”容易，难的是**改得安全、数字可回查、模板不被破坏、每轮修改可对比可回退**；这些恰好是 Agent 在学术汇报场景里最容易失手的地方，也是评审能独立复核的地方。

本作品的边界：不负责论文精读与文献综述，不负责科研绘图算法本身，不负责学术写作润色，也不开发 PowerPoint 软件；聚焦“从论文与模板生成、按指令逐页编辑、保持模板与证据、导出复核”。

## 好作品

`acadeck` 是一个离线可跑的命令行 Skill（Python 标准库 + 运行时探测的可选库），入口 `SKILL.md` 给两条默认路径：生成模式与初稿修改模式。

**生成模式（论文 + 模板）**

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /input --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py plan --work /app/work
# 读 paper.md / extract.json / template.json，改写 work/deck.plan.json
python /skills/weekly-skill/scripts/acadeck.py build --plan /app/work/deck.plan.json --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py edit --ops /app/work/edits.r1.json --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work --out /app/output
```

**初稿修改模式（输入带 `starting_deck.pptx`）**

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /input --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py edit --ops /app/work/edits.r1.json --work /app/work --out /app/output
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work --out /app/output
```

**关键流程**

1. **发现与抽取**：`prepare` 读 `case.json`/`task.md`/论文/模板/初稿/数据文件，抽取按页文本、章节、图注与图裁剪、表格 headers/rows，盘点模板母版/版式/占位符/主题；识别 `mode=generate|edit`，把初稿登记为 `v0`，保存模板基线哈希与初稿逐页清单。
2. **页级规划**：生成模式用 `plan` 产出抽取式草稿，再由 Agent 按检查单改写：每页一个主张、页序、来源定位（页码+图/表/章节）、原数原单位、图表数据来源、讲稿、版式名、页数/听众/时长/语言。
3. **套模板生成**：`build` 只读模板母版/版式/主题，用真实占位符写标题/正文/图注；图片来自论文裁剪（不重绘、不占位）；表格为原生可编辑表格；图表为原生 OOXML 图表，数值来自 `data_file`（CSV/TSV/JSON/XLSX）或论文表格原值；每页有来源行与备注；构建清单记录每个文本框的矩形、占位符清单、字体适配（只调字号）。
4. **逐页编辑**：`edit` 接受 JSON ops（`set_title`/`set_bullets`/`set_text`/`set_notes`/`set_source`/`set_caption`/`replace_text`/`move_slide`/`delete_slide`/`add_slide`/`duplicate_slide`/`add_picture`/`add_table`/`add_chart`/`set_chart_data`），每条带 `reason`。先做语义 diff，再做 **ZIP 级保留合并**：只有本轮内容/备注/图表/媒体变化涉及的 slide part 取编辑后的包；同位置未变页的 slide XML/rels/notes 逐字节取自基线；母版/版式/主题/既有 notesMaster 一律取基线。随后独立校验模板部件、未改动页、未改动讲稿和改动页页脚；任一失败整轮不提交（当前 deck 不变）。文字变长时只下调字号（不改字族/颜色），并记录适配。
5. **版本与回退**：每次 `build`/`edit`/`rollback` 写不可变快照 `versions/<v>/deck.pptx`、`meta.json`、`slide_state.json`、逐页 `diff.json/.md`；`versions/index.json` 记录 parent/action/message/sha256/交付标记。`rollback --to vX` 新建一个版本复制旧快照，不改写历史；`finalize --deliverable vY` 指定交付版并让 `output/deck.pptx` = 交付版。
6. **导出与独立审计**：`finalize` 用 LibreOffice 导出 `preview.pdf`，再用 PyMuPDF（缺则 `pdftoppm`）生成逐页 PNG；回读 PDF 检查全文是否出现、逐 span 是否越界/溢出、图片是否裁切/变形、字体是否替换；结构审计检查模板部件哈希、占位符、来源锚点、讲稿、数字是否在论文/表格中、图表数据与数据文件/论文是否一致、图注/单位/数据标签、页数约束。所有问题写入 `qa_report.json`；`result.json` 汇总状态、限制、证据、版本与合同字段。
7. **页级金标准与复核材料**：`page_specs.json/.md` 记录每页主张、来源、证据（含图表数据值）、数字核对与可视化绑定；`evidence_map.csv/.md/.json`、`speaker_notes.md`、`source_manifest.json`（输入/输出哈希）、`chart_manifest.json`、`run_log.jsonl` 共同支撑他人复跑与复核。

**新增能力（相对“基础 Agent 直接写 PPT”）**

- **模板与局部编辑的字节级保护**：ZIP 级合并 + 隔离报告，保证改一页不影响母版/后续页，并能验证；失败自动回滚（不提交版本）。
- **证据绑定数字审计**：页面标题/要点/图注/表注/表格/图表 caption 的数字逐个回查论文；图表数值再与数据文件核对；不通过就显式报错，不静默放过。
- **原生图表数据绑定**：从 CSV/TSV/JSON/XLSX 或论文表格原值生成原生可编辑图表，记录数据值、单位、图注、数据标签；数据非法/缺失时跳过并说明，不画假曲线。
- **可回退的版本模型 + 逐页 diff**：v0 初稿、v1 生成、v2… 编辑；逐页 `unchanged/changed/moved/added/removed` 对比；`rollback` 作为新版本保留历史；`deliverable_version` 明确交付版。
- **页级金标准**：每页的 claim、证据定位、数字/图表绑定、检查状态都有 JSON/Markdown；配合运行日志和输入/输出哈希，可独立复跑。
- **降级而不是崩**：无模板用明确标记的兜底版式并 `partial`；无图/坏数据跳过并报告；无 LibreOffice 不伪造 PDF；无 `python-pptx` 明确报错退出。

**适用条件**：论文有可抽取文本层（PDF/文本），模板是真实 `.pptx/.potx`，任务给出 `case.json`/`task.md` 与页数/听众/时长/语言约束。扫描件、图片型公式、复杂跨页表需要人工补 plan；原生图表只支持柱/条/折线/饼/环/面积/散点。

**输入输出**：输入 `/input/case.json`、`task.md`、论文、模板（可选初稿、数据文件）；输出 `/app/output` 下 `deck.pptx`、`preview.pdf`、`preview/slide-*.png`、`result.json`、`qa_report.json`、`render_report.json`、`speaker_notes.md`、`evidence_map.*`、`page_specs.*`、`change_log.md`、`version_history.json`、`deliverable.json`、`chart_manifest.json`、`source_manifest.json`、`versions/`、`run_log.jsonl`。`result.json` 保留 `case_id` 并自动补齐 `output_contract` 每个字段，别名映射记在 `contract_fill`，无法识别的字段记在 `contract_unresolved`。

## 好效果

以下都是本地实际跑过的检查，不含官方隐藏案例分数，也没有编造基础 Agent/白板对照。

**1. 脚本自检（全部退出码 0）**

| 脚本 | 自检结果 |
|---|---|
| `skill_common.py --self-test` | 5 passed, 0 failed |
| `paper_ingest.py --self-test` | 5 passed, 0 failed |
| `deck_build.py --self-test` | 3 passed, 0 failed |
| `chart_util.py --self-test` | 5 passed, 0 failed |
| `deck_edit.py --self-test` | 5 passed, 0 failed（含 notes-only、重排、原生图表改数据、回退、失败不提交） |
| `render_check.py --self-test` | 5 passed, 0 failed |
| `acadeck.py --self-test` | 4 passed, 0 failed |
| `make_demo.py --self-test` | 4 passed, 0 failed |

**2. 三组合成数据全流程（`make_demo.py` 生成，均非官方案例）**

| 数据 | 流程 | 结果 |
|---|---|---|
| 常规：英文 PDF + 16:9 模板 + Table 1 CSV，8 页 | `prepare → plan → 改写 plan → build → edit → rollback → edit → finalize` | `complete`；0 error / 0 warning；8 页；模板 13/13 部件未改；Cambria/Calibri 在 PDF 中为 present；第 6 页原生柱状图绑定 `data/table1.csv`，数值核对一致；`preview.pdf` 8 页、PNG 8；版本 v1(build) → v2(edit) → v3(rollback to v1) → v4(edit)；`deliverable_version=v4` |
| 边界：中文 PDF + 4:3 模板 + 5 页初稿 | `prepare → v0 → edit r1 → edit r2 → finalize` | `complete`；0 error / 0 warning；5 页；母版/版式/主题 14/14 部件未改；Cambria/Calibri/Microsoft YaHei 均 present；v0→v1→v2；`deliverable_version=v2`；`preview.pdf` 5 页、PNG 5 |
| 异常：无模板 + 坏 CSV 图表 + 缺失图片 | `prepare → plan（含坏图表/缺图）→ build → edit → finalize` | `partial`（符合预期）；6 页；`template_used=false`；坏 CSV 图表被跳过并警告 `chart_data_invalid`；缺失图片显式报错；无伪造图表/图片；仍产出 `preview.pdf` 6 页、PNG 6；`result.json` 合同字段齐全；错误/警告/限制全部可见 |

**3. 编辑安全与回退实测**

- 自检与本地运行都验证：只改第 2 页标题/讲稿时，第 3–8 页 slide XML 与基线逐字节一致，母版/版式/主题哈希一致（`isolation.status=verified`）。
- 不支持的 op（例如故意写 `set_header`）会让整轮失败，当前版本不变，`work/edit_attempts.jsonl` 留记录；修正后同一轮可重新提交。
- 重排 3 页的实测：`diff` 报 `moved=3`，新顺序内容与源页一致，模板部件未改；`rollback` 恢复旧内容并生成新版本；回退后 `finalize` 能重新指定交付版。
- 在常规案例上实际跑过 `v1 build → v2 edit → v3 rollback(v1) → v4 edit → finalize`，最终 `complete`、0 error / 0 warning，`deliverable_version=v4`；`history` 与 `change_log.md` 能看出回退后又重新编辑的完整轨迹。

**4. 自检脚本**

`kit/selfcheck.py work/P2/submission`：**0 ERROR**；唯一 WARN 是 `GITHUB_URL.txt 未提供`（按主会话要求本任务不创建该文件，+5 分由主会话提交时处理）。包内 14 个文本文件，最大单文件约 104 KB，总体积约 0.58 MB，无 `.pptx/.pdf/.png`、无软链接、无 `__pycache__`/`.git`。

**5. 没有做的事（边界声明）**

- 未在平台 3 个官方固定隐藏案例上运行；未做基础 Agent 与加载 Skill 的受控对照/白板比较——这些由平台运行和生成。
- 已手工验证两项降级：无 `python-pptx` 时 `build` 明确失败并写 `status=failed` 的 `result.json`；无 LibreOffice 时 `finalize` 不生成 PDF、`status=partial`，不伪造预览。
- 未在 Linux 评测容器实测（本机 Windows 11、Python 3.11.16、python-pptx 1.0.2、PyMuPDF 1.28.2、LibreOffice 26.8.1.1）；未在 Microsoft PowerPoint 桌面版做逐像素/放映验证。
- 未做扫描版 PDF 的 OCR；未测试 `.potx` 全量特性、复杂 SmartArt/动画、无 `python-pptx` 的完整端到端流程；这些在 `README.md` 与 `SKILL.md` 中按“降级/限制”说明，不声称已验证。已用 openpyxl 生成的小 `.xlsx` 验证过图表数据文件绑定与原生图表回读。
- 未写入任何分数；本地结果只是合成数据的实际运行记录，不代表官方评分。
