---
name: acc-plot-style
description: Publication-ready visualization standards for the ACC TME project (colorblind-safe cell-type palettes, ggplot2 typography, ComplexHeatmap colors, and svglite sizing/rasterization).
---

# ACC Plot Style Guide

Apply these defaults automatically whenever creating or updating figures in `.Rmd` / `.qmd` notebooks, unless the user explicitly overrides them.

## 1. Fixed Colorblind-Safe Cell-Type Palette
Use consistent colors across all UMAPs, barplots, boxplots, and annotations:
```r
acc_cell_colors <- c(
  # Epithelial
  "Luminal"       = "#D55E00",
  "Myo"           = "#0072B2",
  "mid"           = "#999999",
  # CAFs (both scRNA-seq pan.* and CIBERSORTx names)
  "pan.iCAF"      = "#E69F00",
  "iCAF"          = "#E69F00",
  "pan.iCAF.2"    = "#F0E442",
  "iCAF_2"        = "#F0E442",
  "pan.myCAF"     = "#009E73",
  "myCAF"         = "#009E73",
  "dCAF/pCAF"     = "#56B4E9",
  "dCAF_pCAF"     = "#56B4E9",
  # T cells
  "CD4_activated" = "#CC79A7",
  "CD8_activated" = "#332288",
  "T_Naive"       = "#88CCEE",
  "Treg"          = "#AA4499",
  "gdT"           = "#DDCC77",
  # Other
  "endothelial"   = "#BBBBBB"
)
```

## 2. `ggplot2` Typography & Layout
- Base theme: `theme_classic(base_size = 14)` (or `theme_minimal(base_size = 14)`).
- Titles centered across the entire figure (including legend):
  ```r
  theme(
    plot.title.position = "plot",
    plot.title = element_text(size = 18, face = "bold", hjust = 0.5),
    plot.subtitle = element_text(size = 14, hjust = 0.5),
    axis.text.x = element_text(angle = 45, vjust = 1, hjust = 1)
  )
  ```
- Wrap long titles/subtitles with `stringr::str_wrap(..., width = 65)` so text never clips on the right.

## 3. `ComplexHeatmap` Standard
- Diverging correlation scale: `circlize::colorRamp2(c(-1, 0, 1), c("royalblue4", "white", "red"))`.
- Font sizes: `row_names_gp = grid::gpar(fontsize = 14)`, `column_names_gp = grid::gpar(fontsize = 14)`.
- Always display effective sample size (`N`) in `column_title`.

## 4. `svglite` Sizing & UMAP Rasterization
- **Dotplots (`liana_dotplot`):**
  ```r
  n_cols <- dplyr::n_distinct(paste(p$data$source, p$data$target))
  n_rows <- dplyr::n_distinct(p$data$interaction)
  svglite::svglite(out_path, width = max(5.5 + 0.65 * n_cols, 8.5), height = max(3.2 + 0.35 * n_rows, 7))
  ```
- **UMAP (`DimPlot`):** Always use `raster = TRUE, raster.dpi = c(2048, 2048)` so saved `.svg` files stay lightweight for Git.
