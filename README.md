# Beyond Family Origins

**Education and the Predictability of Occupational Prestige Across Hukou Groups in China**  
CSS5230: Introduction to Machine Learning for Social Science · Milk Dragon Group  
The Chinese University of Hong Kong, Shenzhen · Instructor: Sahba Zojaji

## Overview

This project predicts 2022 occupational prestige (SIOPS) using China Family Panel Studies (CFPS) records from 2010. It compares baseline demographic and family information (Model A) with the same information plus respondents’ completed education (Model B), using linear regression, a regression tree and a random forest. Education gains are compared across agricultural and nonagricultural hukou groups defined at age 12 and in 2010. These are predictive comparisons, not causal estimates.

## Project files

```text
.
├── README.md
├── requirements.txt
├── CSS5230ProjectReport-MilkDragonGroup-20261206.pdf
└── data/
    ├── CFPS_models.ipynb       # Analysis code; saved outputs removed
    └── results/                # Aggregate results and run settings
```

## Data and sample

The original analysis uses CFPS Stata files as its data source. The 2010 adult file provides baseline characteristics; the 2010 family relationship file provides parental education and occupation; the 2022 individual file supplies employment, age and `qg303code_siops` (the continuous target). Records are linked by `pid`, with one-to-one merge validation. The adult file’s 2010 `fid` defines families for splitting and resampling.

Raw CFPS data and the source archive are excluded from this repository. Obtain authorized access to the required CFPS releases and follow their data-use terms. This repository does not grant rights to redistribute CFPS data. The original course package does not document a download URL or access date.

The unchanged notebook expects a locally supplied `data/cfps.zip` containing these exact members:

- `cfps/CFPS2010Stata/cfps2010adult_202008.dta`
- `cfps/CFPS2010Stata/cfps2010famconf_202008.dta`
- `cfps/CFPS2022Stata/cfps2022person_202410.dta`

Its first cell requires that archive even if extracted files already exist. Notebook outputs have been cleared because some cells display individual records. Running the notebook recreates local outputs and individual-level exports; review these before sharing.

Sample construction: 33,598 baseline adult records; 8,013 eligible 2022 employment records (`employ == 1`, `jobclass == 4`); 3,936 linked respondents; 3,686 after requiring age 25–60 in 2022, SIOPS 1–100 and positive baseline `fid`; **3,678** after requiring age-12 hukou codes 1 or 3. The first two counts refer to separate source populations. Parental information is left-joined, retaining missing predictors.

## Environment and execution

A read-only, in-memory rerun was verified with **Python 3.12.7**, NumPy **1.26.4**, pandas **2.2.2**, pyreadstat **1.2.8** and scikit-learn **1.5.1**. To use this tested environment, run the following from the project root in PowerShell:

```powershell
cd data
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install numpy==1.26.4 pandas==2.2.2 pyreadstat==1.2.8 scikit-learn==1.5.1 jupyterlab ipykernel
.\.venv\Scripts\python.exe -m jupyterlab CFPS_models.ipynb
```

Select the environment’s Python kernel, restart it, and **run all 18 cells from top to bottom**. The kernel working directory must be `data/`: the first cell uses `Path.cwd()` and expects `cfps.zip` there. No project path is hard-coded. Notebook cells 2 and 13 also run unpinned `%pip install` commands; preinstall the versions above and do not add `--upgrade` when reproducing the tested environment. Initial package installation requires internet access; analysis uses local data.

Execution order (cell numbers are one-based):

1. **1–5:** locate the archive, install reading dependencies, prepare extracted files and inspect metadata/codes.
2. **6–10:** read selected columns, link records, apply eligibility screens and clean variables.
3. **11–12:** restore occupation code `80000` as a separate “no occupation” category, split families and encode predictors. Cell 11 is essential: cell 10 initially treats that code as missing.
4. **13–15:** install scikit-learn and fit the median benchmark plus the six A/B models.
5. **16–17:** evaluate hukou groups and compute paired family bootstrap intervals.
6. **18:** export all 14 result files and run settings.

A normal run overwrites files in `data/results/`; use a separate copy of the project to preserve the supplied outputs. Saving the notebook also changes its stored outputs. Trained estimators remain in memory and are not serialized.

The notebook metadata records Python 3.13.15; `14_run_settings.json` records NumPy 2.5.5, pandas 3.1.1, pyreadstat 1.3.8 and scikit-learn 1.9.1. These are historical metadata, distinct from the environment independently tested above. Jupyter and transitive dependency versions are not recorded in the original package.

## Analysis design

- **Cleaning:** baseline age is `2010 − birth_year`, preferring valid `qa1y_best` over `qa1y`; age squared is added. Gender code 5 is recoded to 0. Urban residence retains 0/1; education retains codes 1–8. Parental occupations use major groups 1–7, with `80000` and `90000` retained separately. Invalid codes become missing.
- **Features:** Model A contains sex, baseline age and age squared, residence, childhood hukou, and each parent’s education and occupation. Model B adds `qc1` (completed education in 2010). `cfps2010edu_best` is read but is not a model predictor. Current hukou (`qa2`) is used only for sensitivity grouping. Follow-up employment defines eligibility; follow-up occupational information does not enter predictors.
- **Encoding:** categories and reference levels are learned from training data only; missing categorical values form a category when observed in training. Unseen test categories map to the reference. One-hot encoding drops the reference, yielding 34 features for A and 41 for B. Age is complete and unscaled. No dimensionality reduction is used.
- **Validation:** sorted unique family IDs are permuted with `default_rng(42)`; the first 25% of families, rounded up, are held out. Training: 2,766 people/2,106 families. Test: 912 people/702 families, with no family overlap. There is one split, no cross-validation and no hyperparameter search.
- **Models:** ordinary linear regression; a squared-error tree with `min_samples_split=30`, `min_samples_leaf=10` and `ccp_alpha=0.01 × Var(y_train, ddof=0)` (2.0749506794); a 500-tree bootstrap forest with `min_samples_leaf=10`, `max_features=floor(sqrt(p))` (5/6), `n_jobs=-1`. Both tree methods use seed 42. Full parameters are in the settings JSON.
- **Evaluation:** MAE is measured in SIOPS points. Education gain is `MAE_A − MAE_B`; `D` is nonagricultural gain minus agricultural gain. The main comparison uses all 912 test respondents (738 agricultural, 174 nonagricultural). Sensitivity comparisons use the same 911 respondents with both hukou measures valid, holding predictions fixed.
- **Uncertainty:** 5,000 paired bootstrap samples resample whole test families with replacement, using seed 20261125. Intervals are the 2.5th/97.5th percentiles. Models are not refitted; intervals condition on the fitted models and split. No survey weights are used.

## Expected results

The training-median benchmark has test MAE **11.9134**.

| Algorithm | Model A MAE | Model B MAE | Education gain |
|---|---:|---:|---:|
| Linear regression | 11.0020 | 9.5224 | 1.4796 |
| Regression tree | 11.3086 | 9.4459 | 1.8627 |
| Random forest | 10.9709 | 9.5943 | 1.3766 |

All three overall education-gain intervals exclude zero. Childhood-hukou differences have intervals spanning zero. On the common sample, 2010-hukou differences are positive with intervals excluding zero. Education improves prediction, but individual errors remain substantial and group definitions affect interpretation.

### Output reference

Files 11 and 12 are intentionally excluded because they contain individual and family identifiers. All paths below are relative to `data/results/`. CSV files use UTF-8 with BOM and retain unrounded values.

| Files | Contents |
|---|---|
| `01_sample_flow.csv`, `02_train_test_split.csv` | Sample counts and family split summary |
| `03_predictor_missingness.csv`, `04_encoding_information.csv` | Final missingness and training-based encodings |
| `05_overall_MAE.csv`, `06_model_comparison.csv` | Benchmark/model MAE and education gains |
| `07_hukou_group_results.csv`, `08_D_results.csv`, `09_hukou_definition_comparison.csv` | Group performance and contrasts |
| `10_bootstrap_confidence_intervals.csv` | 15 estimates and percentile intervals |
| `11_test_predictions.csv`, `12_split_assignments.csv` (excluded) | Individual predictions and split assignments; generated locally only |
| `13_bootstrap_draws.npz` | `draws` array (5000 × 5 × 3), statistic and algorithm labels |
| `14_run_settings.json` | Seeds, features, model parameters and recorded package versions |

The original course package README reports that an independent in-memory rerun matched supplied predictions, split assignments, MAE, group contrasts, confidence intervals and all bootstrap draws within numerical tolerance (`rtol=1e-10`, `atol=1e-9`). SHA-256 checks confirmed that existing project files were unchanged. It did not execute installation, extraction or export cells. The notebook computes/exports MAE; the report’s RMSE, R² and figures are not automatically generated by the supplied notebook.

## Course submission and contributors

The CSS5230 report guidelines require one group ZIP containing a **PDF report, full code, dataset and relevant materials**. Presentation slides and the recorded presentation are separate required deliverables and are not included here. This README supports reproducibility; it does not replace the report or its IEEE references.

- **Chengcheng Cao:** research questions, literature review and methods.
- **Guangjing Chen:** data cleaning, processing and modeling.
- **Xinyi Wu:** analysis, results, conclusions and discussion.
- **Xinyi Huang:** report revision, presentation slides and recorded presentation.
