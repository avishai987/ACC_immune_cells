---
name: pipeline-coherence-audit
description: On-demand cross-notebook coherence audit using an independent read-only research subagent to compare inputs, tissue/mid filters, and statistical parameters across pipe.R and all active notebooks.
---

# Pipeline Coherence Audit

Invoke this skill on demand (e.g., before supervisor meetings, manuscript Methods drafting, or after major pipeline refactors).

## Workflow

### 1. Launch Independent Read-Only Subagent
Invoke a fresh `research` subagent (read-only, `Model = "pro"` — largest tier / Neon) instructed to inspect `pipe.R` and all active `.Rmd` / `.qmd` notebooks in `Notebooks/` (never loading raw sequencing files, patient IDs, or heavy binary `.RDS` files).

### 2. Required Audit Dimensions
For every active pipeline step in `pipe.R`, extract:
1. **Input dataset & provenance:** Which `.RDS` / `.csv` / `.tsv` is consumed.
2. **Sample / cell filtering:** `tissue` (`pri` vs `pri+LN`), `-LN` plate exclusion, `mid` removal, `lum_myo_cutoff`, `nFeature_RNA`, `percent.mt`, `min_cells`.
3. **Statistical & algorithmic parameters:** `FindMarkers` (`test.use`, `slot`/`layer`, `min.pct`, `logfc.threshold`), `FindVariableFeatures` (`nfeatures`), `PCA`/`UMAP` (`dims`), `p.adjust` method, `threshold`, `split_naive`, random seeds.

### 3. Output Dated Markdown Report
Write the findings to `docs/audits/pipeline_coherence_YYYY-MM-DD.md` inside the workspace (using today's date, so historical audits are preserved and trackable in Git) in Hebrew (keeping code/terms in English) with two sections:
1. **Master Coherence Matrix:** Compact Markdown table comparing all active pipeline steps across the dimensions above.
2. **Coherence Flags (`RED` / `YELLOW`):** Concrete inconsistencies across notebooks that lack an explicit biological justification (with exact `file:line` references), plus a short recommendation for each.

In chat, link to the artifact and summarize only the top `RED` flags in 2–3 sentences.
