# Open Methodological Issues (לדיון עם המנחה / בדיקה)

## 1. חישוב `ScaleData` ו-`luminal_over_myo` על `pri + LN` לפני סינון `pri`
* **מיקום:** `Notebooks/02_cell_type_assignment.Rmd:165-188`
* **הבעיה:** `ScaleData(cancer, features = c(myo_genes, lum_genes))` וציון `luminal_over_myo` מחושבים על `pri + LN` יחד לפני הסינון ל-`tissue == "pri"`. אם לא מתבצעת אנליזה על `LN`, תאי ה-`LN` משפיעים על ה-z-score של תאי `pri`.
* **לשאול את המנחה:** האם לסנן ל-`pri` מוקדם יותר (כבר ב-`01_pre-process.Rmd` / `02_cell_type_assignment.Rmd`), או להריץ בדיקת רגישות של `luminal_over_myo` על `pri` בלבד?

## 2. חישוב `CAF_subtypes.Rmd` על `pri + LN` לפני סינון `pri`
* **מיקום:** `Notebooks/CAF_subtypes.Rmd`
* **הבעיה:** זהה לסעיף 1 — ציוני תתי-הסוגים (`pan.iCAF`, `pan.myCAF`, וכו') מחושבים מתוך `scale.data` (`calculate_from = "scale.data"`) על `pri + LN` יחד לפני הסינון ל-`pri` ב-`Combine_datasets.Rmd`.
* **לשאול את המנחה:** זהה לסעיף 1 — האם להעביר את סינון ה-`pri` לפני שלב חישוב תתי-הסוגים?

## 3. תכולת `pri + LN` בגרפי ה-UMAP הנפרדים ב-`05_UMAP_clustering.Rmd`
* **מיקום:** `Notebooks/05_UMAP_clustering.Rmd:210-350`
* **הערה:** ה-UMAP הראשי של `acc_immune_filtered` מבוסס על `combined_tme_pri` (`pri` בלבד), **אבל** גרפי ה-UMAP הנפרדים של `immune_with_cell_types`, `t_cells_labled` (`04_Tcells_types.Rmd`), ו-`caf_with_subtypes` עדיין כוללים תאי `pri + LN`.
* **לבדוק:** האם להשאיר אותם כך או לסנן גם אותם ל-`pri` בלבד לצורך אחידות בפיגרים?
