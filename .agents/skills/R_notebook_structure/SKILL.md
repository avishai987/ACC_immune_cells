---
name: rmd-notebook-standard
description: Standard R Markdown (.Rmd) template and reproducibility rules (Positron interactive params, pipe.R IO, git hashes, session_info).
---

# Rmd Notebook Standard

When proposing or specifying `.Rmd or .qmd` tasks in `PROGRESS.md` (for Positron to implement), follow this exact structure and rules:

## Rules
- **Headless + Interactive:** Designed for `rmarkdown::render()` (via GNU Make/Snakemake/SLURM) while supporting interactive debugging in Positron (`Sys.getenv("POSITRON") == "1"`).
- **No Hardcoded Paths:** Bind `input`, `output`, and `params` strictly via `./pipe.R` (`pipeline$<step>`) and YAML `params:`.
- **Provenance:** Print active `params`, embed Git commit hashes in saved figures, and end with `devtools::session_info()`.
- **Antigravity Boundary:** Do not edit `.Rmd` or `pipe.R` directly; reference exact `pipeline$<step>` and YAML `params:` updates in `PROGRESS.md` for Positron.

## Template

---
title: '<Step Title>'
author: "Avishai Wizel"
date: '`r Sys.time()`'
output:
  html_document:
    code_folding: hide
    toc: yes
    toc_collapse: yes
    toc_float:
      collapsed: TRUE
    number_sections: true
    toc_depth: 2
    df_print: paged
params:
  data_out_dir: "./temp_data/"
---

# <Concise latest note update>

```{r}
#libs
library(tidyverse)
```

```{r}
if (Sys.getenv("POSITRON") == "1") {
    setwd(here::here())
    params <- rmarkdown::yaml_front_matter(rstudioapi::getSourceEditorContext()$path)$params
}
```

```{r}
source("./pipe.R")
input <- pipeline$<step>$input
output <- pipeline$<step>$output
run_params <- if (!is.null(pipeline$<step>$params)) modifyList(params, pipeline$<step>$params) else params
print(run_params)
```