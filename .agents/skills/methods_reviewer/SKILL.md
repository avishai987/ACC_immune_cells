---
name: methods-reviewer
description: On-demand rigorous peer-review methodological audit using an independent read-only research subagent backed by ref_papers/ PDFs and official package vignettes.
---

# Methods Reviewer (Peer-Review Audit)

Invoke this skill on demand at major scientific decision points, before finalizing a manuscript figure, or when evaluating a new statistical/bioinformatics method.

## Workflow

### 1. Gather Authoritative References
Before critiquing, check `ref_papers/` for the relevant method paper(s) (e.g., `LIANA_paper.pdf`). If a needed method paper or official vignette (e.g., `NicheNet`, `starCAT`, `CIBERSORTx`, `SiPSiC`, `Seurat`) is not in `ref_papers/`, use `search_web` to verify its exact statistical assumptions and recommended usage.

### 2. Launch Independent Read-Only Subagent
Invoke a fresh `research` subagent (read-only, `Model = "pro"` — largest tier / Neon, acting as a rigorous *Nature Communications* / *Cancer Cell* computational biology reviewer) with:
- The target notebook(s) / analysis step(s)
- Relevant `ref_papers/` files and `PROGRESS.MD` context

Audit specifically for:
1. **Assay & platform assumptions:** `Smart-seq2` (TPM / `log2(TPM+1)`) vs. 10x UMI assumptions (e.g., negative binomial vs. Wilcoxon/MAST, `counts` vs. `data`).
2. **Sample size & power asymmetry:** `Low-N` clusters, unequal cluster sizes in permutation tests, single-patient dominance.
3. **Statistical validity:** Compositional `Sum-to-1` artifacts, circularity / double-dipping, data leakage, multiple-testing correction (`FDR`), and overfitting (e.g., sparse clinical levels like `STAGEunk`).
4. **Missing controls:** Sensitivity analyses, negative controls, or orthogonal validation (`Absolute mode`, single-marker checks, bootstrapped subsampling).

### 3. Output Markdown Artifact
Write a structured Hebrew peer-review report to `<appDataDir>/brain/<conversation-id>/methods_review_report.md` (`UserFacing = true, RequestFeedback = false`) organized into:
1. **Major Comments** (potential manuscript rejection points, with citations to `ref_papers/` or `file:line`).
2. **Minor Comments** (clarity, reporting, or secondary caveats).
3. **Actionable Controls / Sensitivity Checks** (concrete next checks feasible on SLURM).

In chat, link to the artifact and highlight only the top Major Comments concisely.
