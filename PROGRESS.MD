# PROGRESS.md — ACC Tumor Microenvironment (TME) & Intercellular Signaling

## 1. Core Objective & Biological Question
* **Research Question:** Deciphering the mechanisms driving the `Immune-Cold` phenotype in **Adenoid Cystic Carcinoma (ACC)**—specifically mapping the division of labor between `iCAFs` (recruiting and sequestering `T` cells in the peritumoral stroma via the `CXCL12`/`CXCL14`–`CXCR4` axis) and epithelial compartments (`Luminal` vs. `Myoepithelial`) in anchoring `T_Naive`/`Tregs` (`VCAN`–`SELL`) and arresting priming into effector states.
* **Data & Modalities:** Single-cell transcriptomics (`scRNA-seq`, plate-based `Smart-seq2`, $n=7$ `Primary` ACC patients after filtering out `-LN` plates), validated across 3 independent `Bulk RNA-seq` cohorts (`Ferrarotto` $n=54$, `Brayer`, `Dou`) using deconvolution (`CIBERSORTx`) and clinical survival metadata (`TNM`, `Status2`, `TTDeath`).
* **Algorithmic Goal:** Establishing a statistically rigorous cell-cell communication pipeline (`Pooled LIANA` $\rightarrow$ `DE` / `NicheNet` $\rightarrow$ `Bulk` interaction models) resilient to compositional skew and `Low-N` cluster size bias for manuscript preparation.

---

## 2. Experiment Log (Completed Runs)

| Run / ID | Hypothesis / Change | Key Metrics | Takeaway / Artifact Check |
| :--- | :--- | :--- | :--- |
| **Per-Patient LIANA (`n >= 2` patients)** | Compare T-cell crosstalk across `pan.iCAF`/`myCAF` and `Luminal`/`Myoepithelial` compartments | `CXCL12/14 -> CXCR4` significant (`p < 0.01`) in `pan.iCAF`; exclusive `Luminal` adhesion hits with `T_Naive` and `Treg` (including `VCAN -> SELL`) | **Artifact Alert:** 3/7 patients (`ACC19`, `ACC21`, `ACC2`) have `0` `T` cells; in `T`-cell-bearing patients, `Myo` counts are only `3–7` cells/patient, creating severe statistical power asymmetry against `Luminal` |
| **scRNA-seq Metadata & Plate QC** | Audit cause of zero `T` cells and identify non-primary lymph node (`-LN`) plates | Absent `origin == "immune"` plates in `ACC19`/`ACC21`; `-LN` plates identified in `ACC22` and `ACC7` | Confirmed `0` `T` cells in `ACC19`/`ACC21` is a `FACS` sorting artifact; `-LN` plates removed, retaining strictly `Primary` tumor cells |
| **starCAT T-cell Program Usage (`cutoff > 0.025`)** | Quantify functional T-cell states to test classical `Exhaustion` vs. alternative arrest states | `Exhaustion` = `1.2%`, `TIMD4.TIM3` = `0%`, `CellCycle` < `1%`; dominant programs: `CD172a.MERTK` (`98%`), `CD40LG.TXNIP` (`66.6%`), `Cytotoxic` (`48.9%`), `Multi_Cytokine` (`14.5%`) | Rules out linear `Pseudotime/Trajectory` inference; focuses `NicheNet` target signatures on `Cytotoxic`, `Multi_Cytokine`, and `CD40LG.TXNIP` |
| **Bulk Deconvolution Correlations (3 Cohorts)** | Test association between `Luminal_fraction` (`Lum / (Lum + Myo)`) and immune subset fractions | Significant positive correlation with `naive_t_cells_fraction` (`Ferrarotto` `***`, `Brayer` `**`, `Dou` `*`) and `T_Innate_like` (`**`); negative correlation with `CD8_memory` / `CD4_helper` | Supports the epithelial division of labor (`Luminal` $\leftrightarrow$ `Naive`, `Myo` $\leftrightarrow$ `Activated`), requiring `Absolute mode` and marker-level checks to rule out `Sum-to-1` compositional artifacts |
| **Bulk Cox Survival (`Ferrarotto`, `n=54`)** | Evaluate independent prognostic value of `lum_ratio` and `Treg` with/without `Stage` adjustment | Unadjusted: `lum_ratio` (`HR=0.35, p=0.0396`), `Treg` (`HR=0.64, p=0.036`); Stage-adjusted: `STAGEunk` (`HR=5.09, p=6.9e-5`) absorbs model variance | `STAGEunk` induces overfitting and distorts baseline stage hazard ratios; use `Status2` (`WD`/`DOD` vs. `NED`/`LF`) and run sensitivity models excluding/merging `STAGEunk` |

---

## 3. Key Methodological Decisions & Constraints
* **Transition to Pooled LIANA (`Primary` cells only):** Due to uneven plate sorting (`Smart-seq2`) and low per-patient `Myo` counts in immune-sorted samples, run `liana_wrap()` on a pooled object of all `Primary` cells (`Myo=333`, `Luminal=208`, `pan.iCAF=172`, `pan.myCAF=162`, `CD4_activated=183`, `CD8_activated=175`, `Treg=49`, `T_Naive=28`).
* **Anti-Single-Patient Dominance Filter:** Post-pooling, annotate and rank `L-R` pairs by per-patient expression recurrence (`pct >= 0.1` in sender and receiver across $\ge 2$ independent patients, without requiring co-detection within the same patient).
* **Cluster Size & Low-N Bias Control:**
  * Enforce `min_cells = 10` (excluding `Naive B`, $n=5$, and focusing core claims on the 4 well-powered `T`-cell subsets).
  * Avoid relying solely on permutation `p-values` when comparing unequal cluster sizes (`T_Naive=28` vs. `Activated ~180`): validate comparative claims via direct ligand/receptor `DE` (`FindMarkers` / `Pseudobulk`), `Magnitude`/`Specificity` metrics (`NATMI`), and `Bootstrapped Subsampling` ($k=28$, 20–50 iterations).
* **No Pseudotime / No Unverified Literature Signatures:** Do not run `Trajectory` inference on `T` cells, and do not feed unexpressed literature `Exhaustion` gene sets into `NicheNet` (`geneset_oi` must derive from observed `DEGs` or active `starCAT` programs).
* **Computational & Governance Constraints:** Execute permutation-heavy workloads (`LIANA bootstraps`, `NicheNet CV`) as batch jobs on `SLURM`; never load or print patient identifiers or large binary files (`*.rds`, `*.h5ad`) into chat context.

---

## 4. Next Steps (Actionable Queue for Positron)
1. **Run Pooled LIANA & Cross-Patient Expression Audit (`scRNA-seq`):** Update the `LIANA` pipeline to run `liana_wrap` + `liana_aggregate` (`min_cells = 10`) on the `-LN`-filtered `Primary` object, appending per-patient expression recurrence columns (`n_patients_ligand_pct10`, `n_patients_receptor_pct10`) across `Luminal`, `Myo`, `iCAF/myCAF`, and `T`-cell subsets.
2. **Direct Ligand/Receptor DE & Subsampled Bootstrap Validation (`scRNA-seq`):** Run direct `DE` testing (`Luminal` vs. `Myo` for anchoring ligands such as `VCAN`, `CXADR`, `MMP7`, `LAMB2`; and `T_Naive` vs. `CD4/CD8_activated` for receptors such as `SELL`, `CXCR4`), alongside `Bootstrapped Pooled LIANA` ($k=28$ cells per `T`-cell subset, 20 iterations) to verify rank stability independent of $N$.
3. **Bulk Absolute Mode, Single-Marker & Interaction Synergy Check (`Bulk RNA-seq`):** Validate across the 3 `Bulk` cohorts (using `Absolute` deconvolution scores and normalized expression of `CD3D`, `SELL`, `CCR7`, `CD8A`, `GZMB`) whether high `Luminal_fraction` reflects absolute `Naive` accumulation or `Effector` depletion, and fit interaction models `lm(Program_Score ~ Ligand * Cell_Fraction)` with `FDR` correction for top candidate ligands.