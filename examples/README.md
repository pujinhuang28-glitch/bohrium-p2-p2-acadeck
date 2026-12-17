# Examples (synthetic, clearly marked)

These examples are **synthetic** and are not official cases, hidden tests, or prepared answers. They show the input interface and the complete workflow. The binaries (`.pptx`, `.pdf`, `.png`) are generated at runtime and are **not** part of the submission package.

## 0. Generate the three synthetic inputs

Requires `python-pptx`, `reportlab`, and `matplotlib` or `Pillow`:

```bash
python /skills/weekly-skill/scripts/make_demo.py --out /app/work/demo_cases --variant all
```

It creates:

| Variant | What it exercises | Input files |
|---|---|---|
| `regular` | English paper + 16:9 template + data CSV; generate 8 slides with figures and a data-bound chart, then one edit round | `case.json`, `task.md`, `paper.pdf`, `template.pptx`, `data/table1.csv` |
| `boundary` | Chinese paper + 4:3 template + 5-slide starting deck; edit mode with two rounds (fix 99.9% → 12.5%, add sources/notes, compress bullets) | `case.json`, `task.md`, `paper.pdf`, `template.pptx`, `starting_deck.pptx` |
| `missing` | No template, a malformed data CSV, and a plan that references a missing figure; graceful degradation | `case.json`, `task.md`, `paper.pdf`, `data/broken.csv` |

The generator prints clearly marked example paths. All data (12.5%, 5.1-fold, Table 1 values) are synthetic and are used only to test extraction, numeric checks, chart binding and editing.

## 1. Regular (generate + edit)

`examples/sample_plan.json` is a ready-to-review 8-page plan for the `regular` demo. It is marked `"example": true`.

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /app/work/demo_cases/regular --work /app/work/reg_work --out /app/output/reg
python /skills/weekly-skill/scripts/acadeck.py plan --work /app/work/reg_work
# Replace the extractive draft with the example plan (or edit it yourself):
cp /skills/weekly-skill/examples/sample_plan.json /app/work/reg_work/deck.plan.json
python /skills/weekly-skill/scripts/acadeck.py build --plan /app/work/reg_work/deck.plan.json --work /app/work/reg_work --out /app/output/reg
python /skills/weekly-skill/scripts/acadeck.py edit --ops /skills/weekly-skill/examples/sample_edits.json --work /app/work/reg_work --out /app/output/reg
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work/reg_work --out /app/output/reg
```

Example run result (synthetic data, our local run):

- versions `v1` (build) → `v2` (edit); `deliverable_version = v2`
- 8 slides, template master/layout/theme parts 13/13 unchanged
- native chart on slide 6 bound to `data/table1.csv`; chart values match the file; unit/label/caption visible
- `preview.pdf` has 8 pages, `preview/slide-01.png` … `slide-08.png` exist
- `status = complete`, 0 errors, 0 warnings
- `qa_report.json` checks: sources/pages, notes, numeric values, table, chart, images, rendered text, spatial fit, fonts (Cambria/Calibri present)

## 2. Boundary (edit the supplied starting deck, Chinese, 4:3)

No plan is needed. `prepare` registers the starting deck as `v0`.

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /app/work/demo_cases/boundary --work /app/work/bnd_work --out /app/output/bnd
# Write an ops JSON (see SKILL.md for the schema). Example:
cat > /app/work/bnd_work/edits.r1.json <<'EOF'
{
  "schema": "acadeck-edits/1.0",
  "message": "第 1 轮：修正 99.9% 为 12.5%，补来源和讲稿",
  "ops": [
    {"op": "replace_text", "slide": 4, "find": "99.9%", "replace": "12.5%", "reason": "论文报告 12.5%"},
    {"op": "set_source", "slide": 4, "text": "第 1 页，结果", "reason": "结果页缺少来源"},
    {"op": "set_notes", "slide": 4, "text": "先指向 10 µM 相比对照的 12.5%，再指向 20 µM 的 5.1 倍，并说明 5 µM 没有观察到升高。", "reason": "让结果页可讲"}
  ]
}
EOF
python /skills/weekly-skill/scripts/acadeck.py edit --ops /app/work/bnd_work/edits.r1.json --work /app/work/bnd_work --out /app/output/bnd
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work/bnd_work --out /app/output/bnd
```

Example run result (synthetic data, our local run):

- versions `v0` (starting deck) → `v1` → `v2` (two edit rounds); `deliverable_version = v2`
- 5 slides, 4:3 preserved; template parts 14/14 unchanged; untouched slides unchanged
- fonts Cambria, Calibri, Microsoft YaHei present in the exported PDF
- `status = complete`, 0 errors, 0 warnings; `preview.pdf` 5 pages, 5 PNGs

## 3. Missing / abnormal (degraded path)

`sample_plan` is not used here; the `missing` demo includes a deliberately malformed data CSV and a missing figure path in the plan. Run the generate path with `plan` and let the builder skip what cannot be verified:

```bash
python /skills/weekly-skill/scripts/acadeck.py prepare --input /app/work/demo_cases/missing --work /app/work/mis_work --out /app/output/mis
python /skills/weekly-skill/scripts/acadeck.py plan --work /app/work/mis_work
# Optionally add a chart that references data/broken.csv and a figure pointing to a missing file.
python /skills/weekly-skill/scripts/acadeck.py build --plan /app/work/mis_work/deck.plan.json --work /app/work/mis_work --out /app/output/mis
python /skills/weekly-skill/scripts/acadeck.py finalize --work /app/work/mis_work --out /app/output/mis
```

Example run result (synthetic data, our local run):

- 6 slides; no template → built-in fallback layout; `template_used = false`
- malformed chart data → **chart skipped** with a warning (`chart_data_invalid`), no fabricated curve
- missing figure path → figure skipped; explicit error/limitation
- `status = partial`; errors and warnings are visible in `result.json.qa` and `limitations`
- `preview.pdf` 6 pages and 6 PNGs are still produced; `result.json` contract fields are complete

## Files in this folder

- `sample_plan.json`: 8-page example plan for the `regular` demo; `"example": true`.
- `sample_edits.json`: one example edit round for the `regular` demo; `"example": true`.
- `README.md`: this file.

No `.pptx`, `.pdf`, `.png` or other binary is shipped in the submission. The `examples/` files are text only.
