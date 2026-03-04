# Multilevel Modeling of Student Statistics Anxiety

This repository contains the materials for a final project completed for a graduate-level multilevel modeling (MLM) course (Fall 2024). The project investigates how student-level anxiety composites and university-level ranking predict final statistics grades, using a cross-national dataset of undergraduate statistics students.

## Research Questions

1. Does statistics/mathematics anxiety (STMT), fear and social anxiety (FS), or unfavorable cognitive/psychological states (CP) predict final statistics grades at the student level?
2. Does university world ranking (EduRank) predict the intercept or moderate the relationship between STMT and grades at the university level?

## Dataset

The data are drawn from the **SMARVUS** dataset (Statistics and Mathematics Anxiety and Related Variables in University Students), a large-scale, openly available dataset collected across multiple countries and universities.

- Source: [https://osf.io/mhg94/overview](https://osf.io/mhg94/overview)
- DOI: [10.17605/OSF.IO/MHG94](https://doi.org/10.17605/OSF.IO/MHG94)

The filtered dataset (`smarvus_filtered_1.csv`) used in this project retains students from five countries: **England, Turkey, Indonesia, Canada, and Spain**, across 12 universities.

## Methods

### Preprocessing

The raw dataset required considerable cleaning prior to modeling:

- Country-specific grade scales were standardized to a 0-100 numeric scale (e.g., letter grades for Canada, Indonesia, and MEF University in Turkey were converted using midpoint mappings of published grade ranges).
- Three composite anxiety/psychological scores were constructed by averaging item-level responses across validated psychometric scales:
  - **STMT**: Statistics and Mathematics Trait and Test Anxiety (includes STARS, R-MARS, STICSA-Trait, R-TAS)
  - **FS**: Fear and Social Anxiety (includes BFNE, LSAS-SR)
  - **CP**: Cognitive and Psychological States (includes CAS, IUS-SF, NGSE, ATMS)
- Scales originally on a 4-point range were rescaled to 5-point for consistency.
- Items within the CP composite that were negatively correlated with the total were reverse-scored (6 minus item value on a 5-point scale).
- Internal consistency was verified using Cronbach's alpha.
- University world rankings were appended from EduRank.
- Gender was binary-coded (0 = Male/Man, 1 = Female/Woman); students identifying as another gender were excluded.

### Multilevel Models

All models were fit using `nlme::lme` in R, with university as the level-2 grouping variable. Level-1 predictors were group-mean centered; the level-2 predictor (EduRank ranking) was grand-mean centered.

| Model | Description |
|---|---|
| Model 1 | Unconditional random intercept model (null model); ICC computed to justify MLM |
| Model 2 | Means-as-outcomes: university ranking as level-2 predictor of intercept |
| Model 3 | Random intercept and slopes: STMT, FS, CP, and gender as level-1 predictors |
| Model 4 | Intermediate model with STMT only (for variance decomposition) |
| Model 5 | Intercepts- and slopes-as-outcomes: STMT x ranking cross-level interaction |

A three-level ICC was also computed using `misty::multilevel.icc` to partition variance across countries (level 3) and universities within countries (level 2).

### Key Findings

- The unconditional model ICC was **40.82%**, indicating substantial between-university variance.
- University ranking explained **15.7%** of between-university variance in the intercept but was not a statistically significant predictor (*p* = 0.1092).
- In the random slopes model (Model 3), **STMT** (gamma = -2.65, *p* < 0.05) and **CP** (gamma = -3.09, *p* < 0.05) were significant negative predictors of grade; **FS** was not significant. Female students scored approximately 3.18 points higher than male students on average.
- The cross-level interaction between STMT and ranking was not significant (*p* = 0.2073), indicating ranking does not moderate the anxiety-grade relationship.
- The three-level ICC decomposition attributed **28.75%** of grade variance to country-level differences and **10.2%** to university-level differences within the same country.

## Repository Contents

| File | Description |
|---|---|
| `Final_Project_Code.Rmd` | R Markdown file with all preprocessing and MLM code |
| `MLM Report_merged.pdf` | Full written project report |
| `smarvus_filtered_1.csv` | Filtered dataset used as the analysis starting point |

## Dependencies

The analysis was run in R. Key packages:

- `nlme` — mixed-effects model fitting
- `multilevel` — group-mean centering (`group.center`)
- `psych` — Cronbach's alpha calculation
- `dplyr`, `ggplot2` — data manipulation and visualization
- `misty` — multilevel ICC computation
- `robumeta`, `jcolors` — additional utilities

## Authors

Anusha Challa, Reshma Seby John
