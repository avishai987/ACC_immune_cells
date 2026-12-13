# Pipeline Coherence Audit Report — `ACC_immune_cells` (2026-12-10)

ביקורת קוהרנטיות מלאה (read-only) על [pipe.R](file:///sci/labs/yotamd/lab_share/avishai.wizel/Projects/ACC_immune_cells/pipe.R) וכל 25 המחברות הפעילות בפרויקט.

---

## 1. Master Coherence Matrix

| Step (`pipe.R`) | Script | Inputs | Tissue / Sample / Cell Filtering | Key Statistical / Algorithmic Params |
| :--- | :--- | :--- | :--- | :--- |
| `pre_process` | `01_pre-process.Rmd` | 4 immune raw counts + `GSE210171` ACC counts | `min.cells=3`, `min.features=1000`, `nFeature_RNA > 1000`, `percent.mt < 40`; `pri + LN` | TPM in `counts`, `log2(TPM+1)` in `data`; `vst(15000)`; `ScaleData(percent.mt, nCount_RNA)`; PCA/UMAP `1:10`, `res=1`; no `set.seed` |
| `cell_types` | `02_cell_type_assignment.Rmd` | `acc_immune.RDS`, `kaye_acc_genes` | Splits `immune`, `cancer`, `caf` (`pri+LN`) & `acc_cancer_pri` (`pri`); `luminal_over_myo > 1 / < -1` | `vst(15000)`; `ScaleData(percent.mt, nCount_RNA)`; PCA/UMAP `1:10`, `res=1`; no `set.seed` |
| `immune_identity` | `03_immune_cell_types.Rmd` | `immune.RDS` | `pri+LN`; exports 3 T-cell groups to `starCAT` (`RNA@data`) | `FindClusters(res=1)`; `ScType` (`ScTypeDB_full.xlsx` via GitHub); no `set.seed` |
| `starCAT` | shell (`pipe.R:55-68`) | `starCAT_input/` | T cells (`pri+LN`) | `starcat --reference "TCAT.V1"` |
| `Tcells_types` | `04_Tcells_types.Rmd` | `immune_with_cell_types.RDS`, `starCAT` | T cells (`pri+LN`), no `Poor_Quality`/`Doublet` filter | `vst(15000)`; `ScaleData(percent.mt, nCount_RNA)`; PCA/UMAP `1:10`, `res=1`; no `set.seed` |
| `caf_subtypes` | `CAF_subtypes.Rmd` | `caf.RDS`, `NIHMS1678398-supplement-2.xlsx` | `pri+LN`; merges `pan.dCAF\|pan.pCAF` $\rightarrow$ `dCAF/pCAF` | `vst(15000)`; PCA/UMAP `1:10`, **`res=0.4`**, **`annoy.metric="cosine"`**; `assign_threshold=1.0`; no `set.seed` |
| `combine_datasets` | `Combine_datasets.Rmd` | `acc_immune_labeled`, `cancer`, `acc_cancer_pri`, `immune_with_cell_types`, `t_cells_labled`, `caf_with_subtypes` | Reassigns `Luminal`/`Myo`/`mid` with **`lum_myo_cutoff = 0`**; removes `mid` in TME; splits `pri` & `LN` | `split_naive = TRUE`; **`debug = TRUE` in YAML skips `vst(15000)`/PCA/UMAP(`1:10`)** |
| `umap_clustering` | `05_UMAP_clustering.Rmd` | `combined_all`, `combined_tme_pri`, `immune_with_cell_types`, `t_cells_labled`, `caf_with_subtypes` | `combined_all` & sub-objects are `pri+LN`; `combined_tme_pri` is `pri` | Plots precomputed UMAPs (expects UMAP in `combined_tme_pri`) |
| `cancer_pathway_analysis` | `06_immune_markers_ACC.Rmd` | `combined_cancer_pri`, `immmune_genes` (+ `c2.cp` hardcoded) | `pri` (`lum_myo_cutoff = 0`) | `FindMarkers(slot="data", logfc=0, min.pct=0, mean.fxn=log2(rowMeans+0.1))`; **`p.adjust` defaults to `holm`**; `hypeR_fgsea(fdr=0.2)` |
| `run_liana` | `run_LIANA.Rmd` | `combined_tme_pri` | `pri`, no `mid`, `lum_myo_cutoff=0` | `split_naive=TRUE`, `liana_wrap()` defaults + `liana_aggregate()`; no `set.seed` |
| `liana` | `Liana.Rmd` | `liana_result.RDS`, `combined_tme_pri` | `pri`, no `mid` | `threshold=0.01`, `min_pct=0.1`, `split_naive=TRUE` |
| `run_liana_per_patient` | `run_LIANA_per_patient.Rmd` | `combined_tme_pri` | `pri`, per patient ($\ge 2$ cell types), `min_cells = 5` | `split_naive=TRUE`, `liana_wrap()` + `liana_aggregate()`; no `set.seed` |
| `Liana_per_patient` | `LIANA_per_patient.Rmd` | 3 `liana_result_CD45-*.RDS` | `pri`, filtered by `n_patients` (`1+`, `2+`, `3+`) | `threshold=0.01` (hardcoded at `:234`), `split_naive=TRUE`, `hclust(complete)` |
| `pathways_for_Nichenet` | `pathways_for_Nichenet.Rmd` | `t_cells_labled`, `starCAT_metadata` | **`pri+LN` (no `pri` filter!)**; collapses T to **`CD4_T`/`CD8_T`** | `threshold=0.025`, `active_pathway_threshold=0.1` |
| `nichenet_analysis` | `Nichenet.Rmd` | `t_cells_labled`, `cancer`, `caf_with_subtypes`, `immune_with_cell_types`, `liana_result_CD45_*`, `T_pathways_for_Nichenet` | Re-merges `cancer` (**`lum_myo_cutoff=±1`**), `pri`, **`CD4_T`/`CD8_T`** | `threshold=0.01`, `patients=c(2,3,4)`, `bg>=0.1`, `n_top_genes=20`, RF CV `k=3, n=10` |
| `Nichenet_targets_GSEA` | `Nichenet_targets_GSEA.Rmd` | `combined_tme_pri`, `t_cells_labled`, `liana_result_CD45_lum_myo`, `T_pathways_for_Nichenet` | `pri`, `lum_myo_cutoff=0`, `split_naive=TRUE` (except GO at `:851`: `CD4_T`/`CD8_T`) | `threshold=0.01`, `top_starCAT_genes=25`, `bg=0.1`, `z=0.5`, `hypeR_fgsea(fdr<0.05)` |
| `TPM_for_signature_matrix` | `Creat_TPM_matrix_for_csx_signature.Rmd` | `combined_acc_immune_caf`, `caf_signatures` | `only_primary=TRUE`, no `mid`, `min_cells=10` | `use_var_genes=FALSE`, markers only, `RNA@counts` (linear TPM) |
| `create_dou_matrix` | `create_dou_matrix.Rmd` | Dou exprs + clinical | `Primary` only, drops `P-50` | Ensembl$\rightarrow$HGNC (`biomaRt`); TPM |
| `create_ferrarotto_matrix` | `Create_Ferrarotto_TPM.Rmd` | Ferrarotto RPKM | No `Primary` filter | Computes `ferrarotto_tpm` **but writes `ferra_acc` (RPKM!)** |
| `create_brayer_matrix` | `create_Brayer_TPM.Rmd` | TX + DK raw counts | No `Primary` filter; `intersect` genes | `calc_tpm` (`end - start` as length) |
| `Dou_CIBERSORT_analysis` | `Dou_CIBERSORT_analsyis.Rmd` | `Job37_Results.csv`, Dou clinical | Drops `P-50`; `total_CAF <= 0.01 -> NA` | `ratio_threshold=0.5`; Pearson + `fdr` |
| `ferrarotto_CIBERSORT_analysis` | `Ferrarotto_CIBERSORT_analsyis.Rmd` | `Job38_Results.csv`, Ferrarotto clinical | `total_CAF <= 0.01 -> NA` | `ratio_threshold=0.7`; Pearson + `fdr` |
| `Brayer_CIBERSORT_analysis` | `Brayer_CIBERSORT_analysis.Rmd` | `Job39_Results.csv`, DK + TX clinical | `FORM != "dataMissing"`; `total_CAF <= 0.01 -> NA` | `luminal_fraction_threshold=0.6`; Pearson + `fdr`; **Cox `os_status` inverted (`Alive = 1`)** |
| `Comm_analysis_bulk` | `Comm_analysis_bulk.qmd` | Job37/38/39 + 3 exprs + `liana_result_CD45_lum_myo` | Runs **only on Brayer** (hardcoded `:43-44`) | `threshold=0.01`, `patients=c(3,4)`, Pearson + `fdr < 0.05` |
| `Survival_analysis` | `Survival.Qmd` | 3 exprs + 3 clinical + Job37/38/39 | Dou drops `P-50`; complete cases | Cox PH: `log2(expr+1)`, `LR_Product * naive_t_cells_fraction`, `p.adjust("BH")` |
| `sipsic_run` | `09_sipsic_run.Rmd` | `combined_cancer_pri` | `pri` (`lum_myo_cutoff=0`) | SiPSiC on `RNA@counts` (TPM), GO immune `distance <= 1` |
| `sipsic_analysis` | `10_sipsic_analysis.qmd` | **`acc_cancer_pri`** (from `02`), `sipsic_matrix.RDS` | `pri` with **`lum_myo_cutoff=±1`** (includes `mid`!) | `FindMarkers(slot="counts", pseudocount=0.001/1, min.pct=0.1/0)`; `fdr`; `seed=123` |

---

## 2. Coherence Flags

### 🔴 RED Flags (Critical Bugs / Direct Result Mismatches)

1. **`Combine_datasets.Rmd:17,187-198` & `pipe.R:115-117` — `debug: TRUE` skips PCA/UMAP on `combined_tme_pri`:**
   `Combine_datasets.Rmd` defaults to `debug: TRUE` in YAML and `pipe.R` does not override it, so `FindVariableFeatures`/`ScaleData`/`RunPCA`/`RunUMAP` are skipped even though `05_UMAP_clustering.Rmd` expects them.
   * **Fix:** Set `debug = FALSE` in `pipe.R` under `pipeline$combine_datasets$params` (and YAML default).

2. **`Create_Ferrarotto_TPM.Rmd:48,53,61` — Writes RPKM (`ferra_acc`) instead of TPM (`ferrarotto_tpm`):**
   `ferrarotto_tpm` is computed on line 48, but lines 53–61 write the original `ferra_acc` (RPKM) to `ferrarotto_TPM.tsv`.
   * **Fix:** Write `ferrarotto_tpm` instead of `ferra_acc` and re-run Ferrarotto deconvolution (`CIBERSORTx`).

3. **`Brayer_CIBERSORT_analysis.Rmd:231` — Inverted `os_status` in Brayer Cox PH (`Alive = 1`):**
   `os_status = if_else(STATUS == "Alive", 1, 0)` encodes survival instead of death (opposite of `survival::Surv` and `Survival.Qmd`).
   * **Fix:** Change to `os_status = as.numeric(SURV_CENS)` (or `if_else(STATUS == "Dead", 1, 0)`).

4. **`10_sipsic_analysis.qmd:42,52,55` & `pipe.R:416,428` — `sipsic_run` vs `sipsic_analysis` cutoff mismatch:**
   `sipsic_run` uses `combined_cancer_pri` (`lum_myo_cutoff = 0`), whereas `sipsic_analysis` still loads `acc_cancer_pri` (`lum_myo_cutoff = ±1` with `mid`), calls `rstudioapi` unconditionally (`:42`), and hardcodes `immune_genes.rds` (`:55`).
   * **Fix:** Point `sipsic_analysis` to `combined_cancer_pri` in `pipe.R` and register `immune_genes.rds` in `pipe.R`.

5. **`pathways_for_Nichenet.Rmd:43,64-70`, `Nichenet.Rmd:47-112`, `Nichenet_targets_GSEA.Rmd:570,851` — `split_naive`, `tissue`, and `lum_myo_cutoff` mismatch with LIANA:**
   `pathways_for_Nichenet` uses `pri+LN` + `CD4_T`/`CD8_T`, and `Nichenet.Rmd` uses `lum_myo_cutoff = ±1` + `CD4_T`/`CD8_T`, causing name mismatches (`NULL` lookups in `Nichenet_targets_GSEA.Rmd:570`) against `run_LIANA_per_patient` (`split_naive = TRUE`).
   * **Fix:** Wire `pathways_for_Nichenet` and `Nichenet.Rmd` to `combined_tme_pri` with shared `split_naive` from `pipe.R`.

6. **`06_immune_markers_ACC.Rmd:21-22,69-74,231-236` — Wrong `pipeline` key, `holm` instead of `fdr`, and double-log in `FindMarkers`:**
   Reads `pipeline$immune_markers_ACC` (key in `pipe.R` is `cancer_pathway_analysis`), runs `p.adjust(deg$p_val)` without `method = "fdr"` (defaults to `holm`), and applies `log2(rowMeans(log2(TPM+1)) + 0.1)`.
   * **Fix:** Fix pipeline key, pass `method = "fdr"`, and compute log2FC on linear TPM (`slot = "counts"`).

---

### 🟡 YELLOW Flags (Methodological Inconsistencies to Document or Harmonize)

1. **`pri+LN` scaling before `pri` filtering (`02`–`04`, `CAF_subtypes.Rmd`, `05_UMAP_clustering.Rmd`):** `ScaleData` and `luminal_over_myo` are computed on `pri+LN` before subsetting to `pri` in `Combine_datasets.Rmd`. Document explicitly or run a `pri`-only sensitivity check.
2. **`FindMarkers` parameter drift (`06_immune_markers_ACC.Rmd` vs `10_sipsic_analysis.qmd`):** `slot = "data"` vs `"counts"`, `min.pct = 0` vs `0.1`, `pseudocount.use = 0.001` vs `1`. Harmonize across cancer DEG steps.
3. **Minor param drift (`Nichenet.Rmd:482` vs `Nichenet_targets_GSEA.Rmd:17`; `LIANA_per_patient.Rmd:234`):** `n_top_genes = 20` vs `25`; hardcoded `0.01` instead of `threshold` at `LIANA_per_patient.Rmd:234`.
4. **Bulk cohort differences (`Dou`/`Ferrarotto`/`Brayer`, `Comm_analysis_bulk.qmd:43-44,151`):** `ratio_threshold` varies (`0.5` / `0.7` / `0.6`); `Comm_analysis_bulk.qmd` runs only on Brayer and omits `CD8_TEMRA`.
5. **Missing `set.seed()` in stochastic steps (`01`–`04`, `CAF_subtypes`, `Combine_datasets`, `LIANA`, `NicheNet`, `fgsea`):** Add `set.seed(42)` for exact reproducibility.
6. **External/untracked inputs (`ScType` GitHub, `reactome.org/download/current/`, hardcoded `.gmt`/`.xlsx`):** Pin local copies in `input_data/` and register in `pipe.R`.
7. **`CAF_subtypes.Rmd:84-85,230`:** Uses `res = 0.4` + `cosine` (vs `res = 1` + `euclidean`) and saves via partial match `output$caf` instead of `output$caf_with_subtypes`.
