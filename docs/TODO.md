# משימות פתוחות — ACC Immune Microenvironment

## בעדיפות גבוהה (`Active / Next`)

### scRNA-seq ו-`LIANA`
- [ ] **סינון אוטומטי ב-`LIANA`:** להטמיע סינון שקוף לפי אנוטציות `OmniPathR` `intercell` (ליגנד `secreted`/`ecm`/`plasma_membrane_transmembrane`, רצפטור `plasma_membrane_transmembrane`), ולהשוות מול המקרים ש-Roni הסיר ידנית ([LIANA_per_patient.Rmd](../../Notebooks/ccc_analysis/LIANA_per_patient.Rmd) | פגישה 01/12)
- [ ] **בקרת ספירות תאים (`Supplementary`):** להפיק פיגורה של ספירות תאים מדויקות ל-4 המטופלים בכל אוכלוסייה, כולל `gamma-delta T cells` הקרובים לסף ([Combine_datasets.Rmd](../../Notebooks/Combine_datasets.Rmd) / [LIANA_per_patient.Rmd](../../Notebooks/ccc_analysis/LIANA_per_patient.Rmd) | פגישה 01/12)
- [ ] **תקשורת עם `innate immune cells`:** לבדוק אינטראקציות `LIANA` של תאי הסרטן וה-`CAF`s מול `innate immune cells` בנפרד מ-`T cells` ([run_LIANA_per_patient.Rmd](../../Notebooks/ccc_analysis/run_LIANA_per_patient.Rmd) | פגישה 01/12)
- [ ] **אינטראקציות ב-2+ מטופלים:** לבחון תצוגה של אינטראקציות `CAF` ↔ `T cells` המופיעות בלפחות 2 מתוך 4 מטופלים ([LIANA_per_patient.Rmd](../../Notebooks/ccc_analysis/LIANA_per_patient.Rmd) | פגישה 01/12)
- [ ] **המרת `Figure 4` ל-Heatmap:** לבנות `Gene Expression Heatmap` של `MHC-I` / `MHC-II` וליגנדים בתאי `luminal`, `myoepithelial` ו-`CAF`s, ולבדוק הבדלים בין `luminal` ל-`myoepithelial` (פגישה 01/12)
- [ ] **עדכוני ויזואליזציה עם Roni:** להפריד את ה-`UMAP` הסופי של ה-`CAF`s מה-scores (`Figure 1D`), להוסיף גרף מלא ל-`Cancer → T cells` לפני ה-zoom-in על `NECTIN–TIGIT`, ולדייק כותרות ל-`T cells` במקום `immune cells` (פגישה 01/12)

### Bulk Validation ו-Survival
- [ ] **פיצול תתי-סוגי `CAF` ב-`CIBERSORTx`:** לברר מדוע הפרדת `CAF`s לתתי-סוגים מעלימה את הקורלציות שנצפו בין `luminal` ל-`naive T cells` ([Creat_TPM_matrix_for_csx_signature.Rmd](../../Notebooks/Bulk_deconv/Creat_TPM_matrix_for_csx_signature.Rmd) | פגישה 01/12)
- [ ] **ולידציה פרטנית ב-Bulk:** לבדוק ישירות ביטוי וקורלציות עבור `NECTIN2–TIGIT`, `CD40LG–CD40`, `HLA-G`, וכן `APM` / `MHC-I` ([Comm_analysis_bulk.qmd](../../Notebooks/Bulk_deconv/Comm_analysis_bulk.qmd) | פגישה 01/12)
- [ ] **דיוק אנליזת הישרדות (`Survival`):** לבדוק אם ניתן לחזק את המובהקות הסטטיסטית ב-bulk ([Survival.Qmd](../../Notebooks/Bulk_deconv/Survival.Qmd) | פגישה 01/12)

---

## ממתין לאחרים (`Waiting on`)
- [ ] **רשימת זוגות מ-Roni:** לקבל מ-Roni את הזוגות הבעייתיים שהוא הסיר ידנית מ-`LIANA` (פגישה 01/12)
- [ ] **נתוני `Spatial Transcriptomics`:** לקבל תשובה מ-`John` / איש הקשר ב-MGH דרך `Anuraag` (פגישה 01/12)
- [ ] **מאמר ה-`CD40` החדש (*Nature Communications*):** לבדוק יחד עם Roni אם יש נתוני scRNA-seq ציבוריים לולידציה (פגישה 01/12)

---

## בהמשך / מעקב (`Backlog`)
- [ ] **מעקב Preprint ב-bioRxiv:** לעקוב אחר פרסום המאמר החדש (spatial) ופתיחת הנתונים לציבור (פגישה 01/12)
- [ ] **אנליזת `Spatial Transcriptomics`:** להתחיל רק לאחר סגירת הסיפור המרכזי ו-bulk validation לקראת פגישת 05/01/2027 (פגישה 01/12)

---

## הושלם (`Done`)
- [x] **תיקון `LIANA` per-patient:** מיקוד ל-4 המטופלים עם מספיק תאים מכל הסוגים (פגישה 01/12)
