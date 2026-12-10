# Model card: logistic regression for a positive depression screen

EXSU 500 Group 23, McGill University, Fall 2026. Details are in the manuscript and the final notebook in this repository.

## Model details

- **What it predicts:** the probability that an adult screens positive for depression (PHQ-9 score of 10 or higher) at the time of the survey. A person is flagged if the probability is 0.096 or higher.
- **Model:** logistic regression with scikit-learn's default L2 penalty (C = 1, `max_iter = 1000`, no class weighting).
- **Preprocessing (fitted on the training set only):**
  - moderate activity, vigorous activity and drinking days: median imputation, log transformation, then standardization;
  - race and ethnicity, marital status, smoking status and diabetes: mode imputation, then one-hot encoding;
  - all other predictors: median imputation, then standardization.
- **Inputs:** 32 predictors covering demographics, socioeconomic status (education and income-to-poverty ratio), sleep, body measures, smoking, alcohol, physical activity and 14 self-reported chronic conditions. No PHQ-9 items are used as inputs.
- **Version:** frozen in commit `ca5a649` (November 10, 2026), before the test set was evaluated.
- **Public demo:** https://huggingface.co/spaces/Nathalieo/exsu500-depression-screen runs this model in the browser. It shows the estimate, a 95% interval from 200 bootstrap refits of the training data, and the answers that moved the estimate, with a notice that it is a course prototype and not for clinical use.
- **Why this model:** gradient boosting did not improve on it (paired AUPRC difference −0.001, 95% CI −0.061 to 0.051). Logistic regression also had the lower Brier score (0.106 vs 0.108) and is easier to explain, audit and recalibrate.

## Intended use

- **For education and research only:** to study whether routinely collected health and lifestyle data carry information about current depressive symptoms.
- **Not for clinical use.** It is not a diagnostic tool, it has not been validated outside this survey, and it must not be used to decide who is screened, diagnosed or treated.

## Training data

- NHANES August 2021–August 2023 public-use files: 5,455 adults aged 18 or older who answered all nine PHQ-9 items; 723 (13.3%) screened positive.
- Stratified 70/15/15 split with seed 42. The training set has 3,818 participants.
- Survey weights were not applied, so the data describe this sample rather than the U.S. population.

## Evaluation data

- **Validation set (n = 818):** used to compare models and to choose the cut-off.
- **Test set (n = 819; 109 positive screens):** used once, after the model and cut-off were frozen.

## Metrics (test set)

| Metric | Value (95% CI) |
| --- | --- |
| AUROC | 0.721 (0.667–0.766) |
| AUPRC | 0.299 (0.241–0.379); prevalence is 0.133 |
| Sensitivity at the 0.096 cut-off | 0.752 (0.670–0.826) |
| Specificity | 0.568 (0.532–0.604) |
| Positive predictive value | 0.211 (0.188–0.234) |
| Brier score | 0.106 (always predicting the prevalence gives 0.115) |

Confidence intervals are from a stratified bootstrap with 2,000 resamples.

In practice, the model flagged 389 of 819 participants (47.5%) and found 82 of the 109 positive screens. About one in four positive screens was missed, and about four in five flagged participants screened negative.

### Performance by subgroup (test set)

| Group | n (positive screens) | AUROC | Sensitivity | Specificity |
| --- | --- | --- | --- | --- |
| Female | 450 (71) | 0.724 | 0.775 | 0.536 |
| Male | 369 (38) | 0.698 | 0.711 | 0.604 |
| Aged 18–39 | 255 (49) | 0.684 | 0.918 | 0.243 |
| Aged 40–59 | 232 (33) | 0.686 | 0.636 | 0.593 |
| Aged 60+ | 332 (27) | 0.717 | 0.593 | 0.770 |

These are point estimates at the same 0.096 cut-off. Confidence intervals were not computed, and each group has only 27 to 71 positive screens, so the estimates are imprecise.

## Known limitations

- The outcome is a self-reported screening score, not a clinical diagnosis.
- The data are cross-sectional, so the model identifies current symptoms, not future depression.
- The PHQ-9 asks about sleep, energy and appetite, so the sleep predictors partly overlap with the outcome by design.
- Most predictors are self-reported. A few participants reported implausibly long activity times; these values were kept and log-transformed.
- Survey weights were not applied, and response rates in this cycle were low (34.6% for the interview and 25.7% for the examination).
- The test set had only 109 positive screens, so confidence intervals are wide.
- Test-set sensitivity (0.752) fell short of the 80% target used to choose the cut-off on the validation set.
- The model was developed and tested on one U.S. survey cycle, with no external or temporal validation and no recalibration for any other setting.
- Performance was checked by sex and age only, not by race and ethnicity or income.

## Where it should not be used

- **People under 18.** They were not in the training data.
- **Populations unlike the NHANES sample,** which represents the U.S. civilian, non-institutionalized population. This includes people outside the U.S. and settings such as hospitals or long-term care.
- **Deciding not to screen someone,** especially adults aged 60 or older, among whom the model missed about four in ten positive screens.
- **Any individual clinical decision,** including diagnosis, triage or treatment.
- **Other time periods or health systems** without recalibration and fresh validation.

## Ethical considerations

- The model uses de-identified public data under the NCHS Data User Agreement: statistical analysis only, with no attempt to identify participants.
- Performance is uneven by age. A single cut-off flags most young adults and misses more positive screens among older adults and men. Any future use would need age-specific evaluation and cut-offs chosen together with clinicians and patients.
