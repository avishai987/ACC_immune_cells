# Future Skills & Agents Backlog

רעיונות לסוכנים / Skills משלימים להמשך הפרויקט (למימוש לפני כתיבת המאמר / הגשה):

## 1. `methods-and-legends-drafter` (Skill לניסוח Methods ו-Figure Legends)
* **מטרה:** ניסוח פסקאות Methods ו-Figure Legends מדויקות ושחזוריות ישירות מתוך הקוד האמיתי (`pipe.R`, `.Rmd`/`.qmd`, ו-`Reports/*/session_info.txt`), ללא ניחושים או המצאת פרמטרים.
* **יכולות:**
  * שליפת גרסאות מדויקות של R וחבילות מ-`session_info.txt` (`Seurat`, `liana`, `ComplexHeatmap`, `survival` וכו').
  * תיעוד פרמטרים בפועל (`lum_myo_cutoff`, `nfeatures`, `dims`, `vars.to.regress`, `p.adjust` method, `total_CAF > 0.01`, `pairwise.complete.obs`).
  * ציטוט מאמרי השיטות מתוך `ref_papers/`.

## 2. `claims-sync-checker` (Subagent לפני פרזנטציה / הגשה)
* **מטרה:** הצלבה אוטומטית בין המספרים והמסקנות שכתובים ב-`PROGRESS.MD` (או בטיוטת מאמר/מצגת) לבין הפלטים העדכניים ב-`Reports/` (`.html`, `.csv`, `session_info.txt`), כדי לתפוס מספרים שהתיישנו אחרי שינוי פרמטרים ו-`make`.
* **הרצה:** `research` subagent (read-only, `Model = "pro"`) לפי דרישה, שמחזיר רשימת אי-התאמות מדויקת (`Claim` vs `Observed in Reports/`).
