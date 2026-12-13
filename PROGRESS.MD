# PROGRESS.MD — ACC Tumor Microenvironment (TME) & Intercellular Signaling

## 1. Core Objective & Biological Question
* **Research Question:** Deciphering the mechanisms driving the `Immune-Cold` phenotype in **Adenoid Cystic Carcinoma (ACC)**—specifically mapping:
  1. **Tumor ↔ T cells:** `Luminal` cells as the primary source of `NECTIN–TIGIT` (`NECTIN2`) checkpoint inhibition toward mature `T` cells, alongside `MHC-I` / `APM` downregulation.
  2. **CAF ↔ T cells:** Functional split between `iCAFs` (recruiting `T` cells via chemokines) and `myCAFs` (delivering inhibitory signals including `HLA-G`), with `CD4 T` cells signaling back to tumor and stroma via `CD40LG`.
* **Data & Modalities:** `scRNA-seq` (`Smart-seq2`, `n=7` `Primary` ACC patients total, with `n=4` `CD45+`-matched patients driving cell-cell communication) and 3 independent `Bulk RNA-seq` cohorts (`Ferrarotto` `n=54`, `Brayer`, `Dou`) via `CIBERSORTx` deconvolution and survival analysis.

---

## 2. Experiment Log (Key Milestones)

| Milestone | Scope / Change | Key Findings & Status |
| :--- | :--- | :--- |
| **scRNA-seq QC & Cohort Alignment** | Removed `-LN` plates; audited `0` `T`-cell patients (`ACC19`, `ACC21`, `ACC2`); set `lum_myo_cutoff = 0`; added 4-patient Supplementary cell-count QC figure (`05_UMAP_clustering.Rmd`) | Confirmed `0` `T` cells in `ACC19`/`ACC21` is a `FACS` sorting artifact; `cutoff = 0` resolved `Myo` dropout (`< 5` cells), leaving `n=4` well-represented `CD45+`-matched primary patients (`ACC5`, `ACC7`, `ACC15`, `ACC22`); generated `supplementary_cell_counts_4patients.svg` across 11 core `LIANA` populations highlighting `min_cells = 5` (`gdT`: `5, 6, 1, 3`) |
| **starCAT T-cell Programs** | Quantified functional `T`-cell states (`cutoff > 0.025`) | Classical `Exhaustion` is minimal (`1.2%`), ruling out linear exhaustion/trajectory models |
| **LIANA Cell-Cell Communication (`n=4` matched)** | Fixed per-patient `LIANA` cell-count bias (`4` `Luminal` vs `2` `Myo` imbalance) | `Luminal`: `NECTIN2–TIGIT` to mature `T` cells; `iCAF`: homing chemokines; `myCAF`: inhibitory `HLA-G` (enriched in rare `gamma-delta T` cells); `CD4 T`: `CD40LG` to tumor & stroma |
| **Bulk Deconvolution & Survival (`3` Cohorts)** | `CIBERSORTx` correlations and survival across `Ferrarotto`, `Brayer`, `Dou` | `Luminal` correlates with `naive T` / `CD4`; survival trends in expected direction (not yet significant); splitting `CAF`s into subtypes breaks the `Luminal`–`Naive` correlation; `Comm_analysis_bulk.qmd` yielded `0` hits |

---

## 3. Key Methodological Decisions & Constraints
* **Manuscript Structure (`2026-12-01` Meeting):** Split results into two clear sections—**Tumor ↔ T cells** and **CAF ↔ T cells**—ending with `CD4 T` `CD40LG` → stroma/tumor (connecting to the *Nature Communications* `CD40`/cisplatin ACC paper).
* **Cohort Framing (`n=4` vs `n=7`) & Rare Cells:** Be transparent in abstracts/text that `CD45+`-matched analyses rely on `n=4` patients; add a `Supplementary` per-patient cell-count figure, and temper claims on low-count `gamma-delta T` cells (`HLA-G`).
* **Automated `LIANA` Localization Filtering:** `LIANA` already runs on `Consensus`; replace manual removal of biologically implausible pairs (intracellular ligands with extracellular receptors) with an automated `OmniPathR` `intercell` localization filter, and test a `>= 2` patient recurrence view for `CAF` ↔ `T` cells.
* **Replacing Negative `LIANA` Plots with `MHC-I` / `APM`:** Drop `LIANA` absence dot-plots (avoiding non-tumor `CD80`/`CD86` co-stimulation assumptions) in favor of direct gene-expression heatmaps (`MHC-I`/`MHC-II` across `Luminal`, `Myo`, `CAF`) and `Bulk` `APM` checks.
* **Scope & Prioritization Before `Spatial`:**
  * Analyze `innate immune` interactions separately from `T` cells (and label `T`-cell-only plots accurately as `T cells`, not `immune cells`).
  * Defer `Spatial Transcriptomics` (and grant/funding expansion) until the core story and targeted `Bulk` validation (`NECTIN2–TIGIT`, `CD40LG–CD40`, `HLA-G`, `APM`, and `CAF`-subtype `CIBERSORTx` troubleshooting) are completed ahead of the `2027-01-05` meeting.
* **Governance:** Run heavy workloads on `SLURM`; never print patient identifiers or raw matrices in chat.

---

## 4. Next Steps
* Active, prioritized action items are tracked in [docs/TODO.md](docs/TODO.md).
