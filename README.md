# Motor Vehicle Insurance Portfolio — Coding Assignment

Non-life insurance pricing analysis for a Spanish motor portfolio (Nov 2015 – Dec 2018), developed as the coding assignment for **Non-Life Insurance** (Spring 2026, Prof. Dr. Katrien Antonio, University of Ljubljana). Written report: `Report/main.tex` (local; not in this repository).

## Dataset

Source: Segura-Gisbert et al. (2025) — 105,555 policy-year observations, 30 variables (policyholder, vehicle, premium, claims).

| File | Description |
|------|-------------|
| `data/Motor vehicle insurance data.csv` | Main portfolio (semicolon-separated) |
| `data/sample type claim.csv` | ~15% sample of claims by claim type |
| `data/Descriptive of the variables.xlsx` | Variable dictionary |

Each row is one policy in one reference year. Exposure (years on risk) is derived from renewal and lapse dates and used as a **Poisson offset** in frequency models.

## Analysis (`analysis/motor_insurance_project.Rmd`)

Reproducible R Markdown workflow:

1. **EDA** — portfolio composition, claim frequency/severity distributions, bivariate patterns  
2. **GLMs** — Poisson frequency (with `offset(log(Exposure))`) and Gamma severity (cost per claim, no exposure offset); null → full → drop-in-deviance model building  
3. **Tree models** — `rpart` frequency tree (Poisson deviance); XGBoost for frequency and severity (`tidymodels`)  
4. **Comparison** — Poisson/Gamma deviance, technical loss ratio, Gini index (70/30 train–test split, stratified on claim occurrence)  
5. **Risk profiles** — low / medium / high / author profile; three pricing pipelines at `Exposure = 1`  
6. **Calibration** — paired *t*-tests (via `broom::tidy()`) comparing predicted vs observed means  

Pure premium:

\[
\pi_i = E(N_i \mid d_i) \times E(S_i \mid N_i > 0)
\]

| Pipeline | Frequency | Severity |
|----------|-----------|----------|
| GLM | Poisson GLM | Gamma GLM |
| Hybrid | `rpart` frequency tree | Gamma GLM |
| Boosted | XGBoost (Poisson) | XGBoost (Gamma) |

## Repository contents

This repo contains the **data**, the **R Markdown source**, and the **rendered HTML report**:

```
data/
analysis/motor_insurance_project.Rmd
analysis/motor_insurance_project.html
```

LaTeX report, figures, course slides, and other local materials are not tracked here.

## Reproduce the analysis

**Requirements:** R ≥ 4.x and packages used in the Rmd (`ggplot2`, `dplyr`, `broom`, `here`, `xgboost`, `tidymodels`, `rpart`, `rpart.plot`, `vip`, …).

```r
install.packages(c(
  "ggplot2", "dplyr", "broom", "here", "xgboost",
  "tidymodels", "rpart", "rpart.plot", "vip"
))
```

From the project root (or set working directory to `analysis/`):

```r
rmarkdown::render("analysis/motor_insurance_project.Rmd")
```

The Rmd calls `here::i_am("analysis/motor_insurance_project.Rmd")` so paths to `data/` and `Report/` resolve correctly. Knitting also writes figures and numeric LaTeX macros to `Report/` when that folder exists locally.

## Author

**Pascal Schramm** — Erasmus+ exchange (TUM → University of Ljubljana, School of Economics and Business), 2025/2026.
