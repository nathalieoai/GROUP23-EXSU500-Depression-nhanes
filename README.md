# Predicting Depression from Everyday Health and Lifestyle Data

EXSU 500 (Fundamentals of Artificial Intelligence in Medicine), McGill University, Fall 2026 · Group 23
Shalini Gupta · Nathalie Obi · Emiliana Ho · Marco Marcogliese

## Problem

Can routinely collected demographic, socioeconomic, lifestyle, body measurement and chronic condition data identify adults who are likely to screen positive for depression?

- **Outcome:** a positive screen on the nine-item Patient Health Questionnaire (PHQ-9 score of 10 or higher). PHQ-9 items are used only to define the outcome, never as predictors.
- **Task:** binary classification on imbalanced data (13.3% positive).
- **Models compared:** a majority-class baseline, logistic regression and gradient boosting, all using the same 32 predictors.

## Dataset

- **Source:** National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023 cycle, from the U.S. Centers for Disease Control and Prevention (CDC), National Center for Health Statistics (NCHS): https://wwwn.cdc.gov/nchs/nhanes/
- **Files used (10):** `DPQ_L` (PHQ-9 depression screener), `DEMO_L` (demographics), `SLQ_L` (sleep), `BMX_L` (body measures), `SMQ_L` (smoking), `ALQ_L` (alcohol), `PAQ_L` (physical activity), `MCQ_L` (medical conditions), `DIQ_L` (diabetes) and `BPQ_L` (blood pressure and cholesterol).
- **Analytic sample:** 5,455 adults aged 18 or older who answered all nine PHQ-9 items; 723 (13.3%) screened positive.
- **Terms of use:** NHANES public-use files are de-identified and free to download. Under the NCHS Data User Agreement, they may be used only for statistical reporting and analysis, and no attempt may be made to identify any participant: https://www.cdc.gov/nchs/data_access/restrictions.htm
- **The data are not stored in this repository.**

## How to get the data

There is nothing to download by hand. Each time the notebook runs, it downloads the 10 files directly from the CDC website (function `load_nhanes()` in section 0) and keeps them only in memory. You need an internet connection.

## How to reproduce the results

1. Open `EXSU500Final_test_results_figures_and_subgroups.ipynb` in Google Colab: File → Open notebook → GitHub tab, then paste this repository's URL (tick "Include private repos" if the repository is private). The free Colab tier is enough; no GPU is needed.
2. Choose Runtime → Run all. The notebook runs from top to bottom: setup (0), loading and cleaning (1), sample description (2), split (3), baseline models (4), gradient boosting and tuning (5), final models and cut-offs (6), the final test (7), figures and results (8), and the export of the model for the web interface (9), which saves `model_params.json`.

Notes:

- **Fixed seeds:** the train/validation/test split uses `SEED = 42`; the bootstrap uses seed 2026 with 2,000 resamples. Rerunning gives the same numbers.
- **Test-set lock:** the test-set cells (section 7) stop with an error unless `RUN_FINAL_TEST = True` in the setup cell. The models and cut-offs were frozen in commit `ca5a649` (November 10, 2026), before the test set was evaluated. The flag is already switched on in the final notebook, so Run all reproduces everything.
- **Packages:** see `requirements.txt` for the versions used in Colab.

## Files

| File | What it is |
| --- | --- |
| `EXSU500Final_test_results_figures_and_subgroups.ipynb` | **The final notebook.** All sections 0–9, including the test-set results, confidence intervals, figures, subgroup table and the model export for the interface. Run this one to reproduce the paper. |
| `EXSU500.ipynb` | Sections 0–6: data, split, models, tuning and cut-offs, as committed on November 10, 2026 (`ca5a649`), before the test set was evaluated. Kept as the record of the frozen models. |
| `Clinical_Relevance_and_Interpretation.ipynb` | Shalini Gupta's notes on the clinical relevance of the project: possible uses, such as prioritizing screening in resource-limited primary care, and how to interpret the results and their limitations. |
| `index.html` | The public interface: a web page that runs the logistic regression model in the visitor's browser. |
| `model_params.json` | The logistic regression exported from section 9 of the final notebook: preprocessing values, coefficients, the cut-off and 200 bootstrap refits used for the 95% interval. No individual-level data. |
| `MODEL_CARD.md` | Model card for logistic regression, our recommended model. |
| `requirements.txt` | Package versions used in Colab. |
| `LICENSE` | MIT licence for the code. |

Earlier working copies of the notebook remain in the commit history.

## Results

Test set: 819 participants, 109 positive screens (13.3%), evaluated once.

| Metric | Majority class | Logistic regression | Gradient boosting |
| --- | --- | --- | --- |
| AUROC | 0.500 | 0.721 (0.667–0.766) | 0.730 (0.676–0.779) |
| AUPRC | 0.133 | 0.299 (0.241–0.379) | 0.298 (0.246–0.372) |
| Sensitivity | 0.000 | 0.752 (0.670–0.826) | 0.734 (0.642–0.807) |
| Specificity | 1.000 | 0.568 (0.532–0.604) | 0.625 (0.590–0.659) |
| PPV | — | 0.211 (0.188–0.234) | 0.231 (0.205–0.256) |
| Brier score | — | 0.106 | 0.108 |

- Values in parentheses are 95% confidence intervals from a stratified bootstrap (2,000 resamples within each class).
- Sensitivity, specificity and positive predictive value (PPV) are at cut-offs chosen on the validation set for at least 80% sensitivity: 0.096 for logistic regression and 0.092 for gradient boosting.
- Always predicting the prevalence gives a Brier score of 0.115.
- The paired AUPRC difference (boosting minus logistic regression) was −0.001 (95% CI −0.061 to 0.051): **gradient boosting did not improve on logistic regression.**
- Performance varied by age. At the same cut-off, sensitivity was 0.918 (logistic) and 0.878 (boosting) in adults aged 18–39, but 0.593 and 0.556 in adults aged 60 or older.

Neither model is accurate enough to replace direct screening with the PHQ-9. See `MODEL_CARD.md` for limitations and where the model should not be used.

## Interface

A public demonstration of the logistic regression model: https://huggingface.co/spaces/Nathalieo/exsu500-depression-screen

Visitors enter any of the 32 answers (blanks are filled with typical values from the training data) and get the estimated chance of a positive PHQ-9 screen, a 95% interval from 200 bootstrap refits of the training data, whether the study's cut-off would flag them, and the answers that moved the estimate most. A notice that it is a course prototype for research and educational purposes, not a medical device and not for clinical use, stays on screen at all times. The page runs entirely in the browser, so nothing entered is sent anywhere or stored.

## Contributions (CRediT)

Nathalie Obi: Data curation, Formal analysis, Methodology, Software, Visualization, Writing – original draft, Writing – review & editing. Marco Marcogliese: Investigation, Validation, Writing – original draft, Writing – review & editing. Shalini Gupta: Investigation, Methodology, Validation, Writing – original draft, Writing – review & editing. Emiliana Ho: Data curation, Formal analysis, Methodology, Software, Validation, Writing – original draft, Writing – review & editing. All authors reviewed and approved the final version.

## Use of generative AI

The authors used ChatGPT (OpenAI) and Claude (Anthropic) to assist with the code, the documentation and the manuscript. AI assistance included writing and debugging the analysis and interface code, drafting this README and the model card, organizing the manuscript, and drafting and revising sections. Fig. 1 of the manuscript was generated with BioRender's AI figure tool from the authors' data and edited by the authors. The authors reviewed all code and text and take responsibility for the accuracy of the content, the code, the references, and the final submitted work.

## Licence

The code in this repository is released under the MIT licence (see `LICENSE`). The NHANES data are not included; their use is governed by the NCHS terms above.
