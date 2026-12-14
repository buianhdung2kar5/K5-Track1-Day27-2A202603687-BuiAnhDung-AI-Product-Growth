# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

One student's individual, graded submission for Lab Day 27 (VinUni AI20k): a one-page "Operating Dashboard" for an AI product. The deliverables are Markdown and CSV files written in Vietnamese; the Python scripts are provided tooling that checks them. Keep new content in Vietnamese.

Grading ([RUBRIC.md](RUBRIC.md)) scores the **reasoning** behind each choice, not the numbers. The course expects the student to write first and the AI to critique ("Chat Phản biện", prompts in `docs/03`–`07`). Any AI help must be recorded in `ngay-27/AI_SUPPORT_LOG.md` (what was done, by whom, how it was checked, which suggestions were rejected and why), and every calculation must be re-verified.

The repo is public: no real customer data or other people's personal information.

## Commands

Python 3.9+, standard library only. No build, lint or test suite. In PowerShell, set UTF-8 first or Vietnamese output breaks.

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py                 # environment and required files
py scripts/kiem_nop_bai.py        # format check of the submission; exit 1 if any ✗
py scripts/tom_tat.py             # read-only summary of metrics, thresholds, rules, colors
```

Both scripts under `scripts/` accept an optional repo path. The checker has no per-section flag: run it all and read the section you care about (`Trạm 1`–`5`, `Thứ tự commit`, `AI log`). `✗` must be fixed, `!` is a likely point loss to judge case by case, and `✓` only means the section is filled in, not that it is right.

## Workflow constraint: commit order

`docs/08-khoi-2-so-thang-dau.md` holds the first-month numbers used to color the dashboard. **Do not open, quote or use it until `ngay-27/3-thresholds.md` (with `2-metrics.csv`) is committed and pushed.** The coach reads the git history: colors in `5-dashboard.md` must appear in a later commit than the thresholds. This also rules out tuning thresholds after seeing those numbers, so don't rewrite history or edit committed thresholds to turn a light green.

The checker treats the first commit with at least 6 metrics having all of green/yellow/red as "the thresholds commit". Commit per station: thresholds, then dashboard + rules + README, then the rest.

## How the files fit together

Five stations, each feeding the next. Instructions are `docs/03`–`07`; the answers go in `ngay-27/`:

| File | Content |
|---|---|
| `1-model.md` | Business model (B2C / B2B / B2B2C) and which of its metrics are measurable |
| `2-metrics.csv` | 6–8 metric cards; `threshold` is filled at station 3, `red_action` at station 4 |
| `3-thresholds.md` | Green/yellow/red per metric, with source and reason |
| `4-rules.md` | 5 decision rules (at least 2 stop rules, marked `⏹`) and a guardrail |
| `5-dashboard.md` | One-page dashboard, 30/60/90-day gates, kill criteria, unmeasured items |

`README.md` section 1 (student info, chosen case) and section 2 (3-line answer) are graded too. The four cases and their unit economics (Block 1) are in `docs/02-bon-de.md`; case A = B2C, B = B2B, C = B2B2C, D = the student's own product.

The same metric `id` (e.g. `L1`) links all five files, and colors, lead indicator and first-firing rule must agree between `5-dashboard.md` and `README.md`.

## Format contract with the parser

`scripts/_chung.py` parses the files by exact text, so when editing:

- Keep headings, table column headers and the label before each `:`. Put the value on the same line as its label.
- Text inside `<!-- … -->` is ignored.
- `2-metrics.csv` is UTF-8 with exactly: `id,tier,name,definition,not_counted,formula,cadence,owner,predicts,threshold,red_action`. `tier` is `leading` / `operating` / `lagging`.
- Colors are uppercase `XANH`, `VÀNG`, `ĐỎ`, `XÁM` (XÁM = not computable, and must also be listed under "Chưa đo được").
- Threshold sources are tagged `NGÀNH` (with a dd/mm/yyyy check date), `TỰ TÍNH` (needs a calculation under `### <id>` in "Phép tính TỰ TÍNH") or `TỰ ĐO` (with measurement dates). At least 2 must be `TỰ TÍNH`.
- In `4-rules.md`, each clause is its own bullet (`- NẾU:`, `- TRONG:`, `- THÌ:`, `- KHÔNG THÌ:`); in `5-dashboard.md`, each rule is one numbered line with the clauses in that order.
- The AI-cost metric is detected from its name, definition or formula (e.g. "chi phí AI").

Industry benchmarks come from the Day 27 slide deck on the course LMS, which is not in this repo. Do not invent them; use `TỰ TÍNH` or `TỰ ĐO` instead.
