---
name: bioinfo-code-audit
description: Human-in-the-loop verification workflow for logical/statistical R and bioinformatics edits (4-6 row synthetic toy-data test in ACC_CD45, minimal invariants, and independent read-only reviewer subagent).
---

# Bioinfo Code Audit & Toy-Data Verification

Activate this skill automatically whenever you make a **logical or statistical** code change (filtering, `merge`/`join`, normalization/scaling, cell-type/ratio/fraction calculations, `LIANA`/`NicheNet`/`DE`/correlation/survival modeling). Skip for purely cosmetic edits (plot dimensions, titles, colors, comments, documentation).

## Workflow

### 1. Minimal Biological Invariants
Keep code simple and linear (per `AGENTS.md` Section 5), adding only 1–2 obvious `stopifnot()` checks where silent data corruption could occur (e.g., `nrow` unchanged after `left_join`, zero overlapping barcodes before `merge`, ratios bounded in `[0, 1]`).

### 2. Synthetic Toy-Data Check (`ACC_CD45`)
Run a short, ephemeral `Rscript` command inside `ACC_CD45` on a 4–6 row synthetic table that tests the exact transformation logic (including edge cases such as `0`, `NA`, near-zero denominators, or unmatched keys), printing a compact snapshot after **each logical sub-step** (`Input` -> `Step 1` -> `Step 2` -> `Output`) so the user can trace how rows and values change:
```bash
/sci/labs/yotamd/lab_share/avishai.wizel/python_envs/miniconda/envs/ACC_CD45/bin/Rscript -e '...'
```
Do not write temporary test files into the repository, and never load real patient IDs or `.RDS` files.

### 3. Independent Adversarial Reviewer Subagent
Invoke a fresh `research` subagent (read-only, clean context without the main agent's reasoning). Pass **only**:
- The modified file path(s) and line range(s)
- A 1-sentence statement of the intended biological/statistical behavior

Instruct the subagent to audit for:
1. **Silent row/cell corruption:** `merge`/`join`/`AddMetaData` duplication, positional `cbind` instead of barcode/key alignment, `as_tibble()` dropping `rownames` (genes/barcodes), missing `drop = FALSE` on matrix slices, or unguarded `NA` propagation / silent `na.rm = TRUE`.
2. **Exact matching & type safety:** Partial matching (`$` or unanchored `grep()` instead of `%in%`/`match()`), or `as.numeric(factor)` without `as.character()`.
3. **Math, slots & edge cases:** Division-by-zero, near-zero denominators, `NaN`/`Inf`, or missing/wrong `DefaultAssay()` and `Seurat` layer/slot (`counts` vs `data` vs `scale.data`).
4. **Methodological biases:** Data leakage, normalization order, compositional `Sum-to-1` artifacts, `Low-N` / `min_cells` dropout, or silent parameter overrides.
5. **Pipeline consistency:** `pipe.R` / `meta.data` / `run_params` alignment.

Require a concise Hebrew verdict: `PASS`, `WARNING`, or `FAIL` with exact `file:line` references.

### 4. Report to User via Markdown Artifact (Before `make`)
By default (**Option A**), write the 3-part report to a user-facing Markdown artifact (e.g. `<appDataDir>/brain/<conversation-id>/audit_report.md` with `UserFacing = true, RequestFeedback = false`) so tables render cleanly outside chat:
1. **Plain-language summary:** What the code does in simple terms.
2. **Step-by-Step Toy Data Trace (`Input` $\rightarrow$ `Step 1` $\rightarrow$ ... $\rightarrow$ `Output`):** Never summarize `Input` or intermediate sub-steps as prose. For **every** sub-step (`Input`, `Step 1`, ..., `Output`), show the exact 1–3 line code snippet performing that step followed by its full synthetic Markdown table.
3. **Reviewer Verdict:** `PASS` / `WARNING` / `FAIL` and any flagged issues.

**Optional Rendered Mini-HTML (Option B — user's choice):**
- Always let the user decide whether they want Option A (default) or Option B. You may suggest Option B when the edit involves a plot or a complex multi-step pipeline, and only run it if the user asks for or approves it.
- When Option B is chosen, write a short linear `.Rmd` in `<appDataDir>/brain/<conversation-id>/scratch/toy_walkthrough.Rmd` (`echo = TRUE`, **one short chunk + `knitr::kable()` per logical sub-step, never wrapped in a helper function**), render it to HTML via `/sci/labs/yotamd/lab_share/avishai.wizel/python_envs/miniconda/envs/ACC_CD45/bin/Rscript -e "rmarkdown::render(...)"`, and link the `.html` path for the user. Do **not** read the rendered HTML file back into chat context.

In chat, link to the artifact (and `.html` if Option B was used) and summarize the verdict in 1–2 sentences.
