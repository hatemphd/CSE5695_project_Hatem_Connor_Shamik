# Run report `20261114-150626-c2e6a2`

## Run

| Item | Value |
|---|---|
| Run id | 20261114-150626-c2e6a2 |
| Mode | real |
| Human feedback | real |
| Started | 2026-11-14T15:06:26-05:00 |
| Finished | 2026-11-14T15:08:02-05:00 |
| Wall-clock duration | 1m 36s |
| Problems requested | all |
| Model configs | phi4_mini_it, gemma4_12b_it |
| Prompt styles | standard |
| Samples per config | 5 |
| Seed | 42 |
| Output dir | `/run/media/khan/5TB_HDD/FIT_PhD/CSE_5695_MLE/TermProject/MLE_MBPP/artifacts` |
| Commands | trust-pipeline |
| Python / platform | 3.12.15 / Linux-6.12.0-211.74.1.el10_2.x86_64-x86_64-with-glibc2.39 |
| GPU | not checked |
| Package versions | scikit-learn 1.9.1, numpy 2.5.3, pandas 3.0.6, torch 2.14.1, transformers 5.19.0, datasets 5.1.0, openai 3.24.0, anthropic 1.11.0 |

## Stage timings

| Stage | Time | Seconds |
|---|---|---|
| prepare | 4s | 3.5 |
| generate | 1s | 0.6 |
| execute | 46s | 46.4 |
| static | 3s | 3.3 |
| features | 4s | 3.8 |
| human | 0s | 0.0 |
| train | 8s | 7.8 |
| decide | 30s | 29.8 |
| **total** | 1m 35s | 95.3 |

## Generation (per model config and prompt style)

New / reused / failed refer to the latest generate session; tokens and latency cover every sample in the dataset that recorded them. Local models generate the samples for a problem in one batch, so seconds per sample is the batch time divided by the batch size.

| Config | Model | Temp | Prompt style | Provenance | Problems | Samples | New | Reused | Failed | Out tokens (total) | Out tokens (mean) | In tokens (total) | s / sample | tokens / s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| phi4_mini_it | ../models/phi_4_mini_it | 0.3 | standard | natural | 971 | 4,855 | 0 | 4,855 | 0 | 292426 | 60.2 | 110838 | 0.22 | 272.4 |
| gemma4_12b_it | ../models/gemma_4_12B_it | 0.3 | standard | natural | 971 | 4,855 | 0 | 4,855 | 0 | 611325 | 125.9 | 131496 | 1.16 | 109.0 |

## Execution outcomes and labels

Outcome on the hidden tests. Trustworthy = passes every hidden test and has no medium/high-severity bandit finding. Config = model config, plus `/style` for non-standard prompt styles.

Provenance: natural 9,710. `natural` = LLM output from a normal prompt; `injected` = LLM asked for a subtle bug (training only); `mutant` / `reference` = mutated / original reference solutions.

| Config | Temp | Prompt style | Provenance | Rows | pass | wrong_output | runtime_error | timeout | syntax_error | generation_error | Trustworthy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| phi4_mini_it | 0.3 | standard | natural | 4,855 | 2,755 | 1,611 | 469 | 10 | 10 | 0 | 56.7% |
| gemma4_12b_it | 0.3 | standard | natural | 4,855 | 3,619 | 871 | 105 | 2 | 258 | 0 | 74.5% |
| **all** | – | – | – | 9,710 | 6,374 | 2,482 | 574 | 12 | 268 | 0 | 65.6% |

### Failure-mode coverage (rows showing each failure mode)

Target: every failure mode is present. The last column is the dangerous silent failure.

| Prompt style | Provenance | Rows | Syntax error | Runtime error | Timeout | Wrong output | Security finding | Visible pass, hidden fail | Trustworthy |
|---|---|---|---|---|---|---|---|---|---|
| standard | natural | 9,710 | 268 | 574 | 12 | 2,482 | 0 | 879 | 6,374 |
| all | all | 9,710 | 268 | 574 | 12 | 2,482 | 0 | 879 | 6,374 |

### pass@k on hidden tests (unbiased estimator)

| Config | pass@1 | pass@3 | pass@5 |
|---|---|---|---|
| phi4_mini_it | 56.7% | 66.4% | 70.0% |
| gemma4_12b_it | 74.5% | 78.3% | 79.8% |

### Visible test vs hidden tests

**12.4% of candidates that pass the visible test still fail at least one hidden test.**

|  | Hidden pass | Hidden fail |
|---|---|---|
| Visible pass | 6,225 | 879 |
| Visible fail | 149 | 2,457 |

| Config | Visible pass | Hidden pass | Hidden fail given visible pass |
|---|---|---|---|
| phi4_mini_it | 63.1% | 56.7% | 13.0% |
| gemma4_12b_it | 83.2% | 74.5% | 11.9% |
| **all** | 73.2% | 65.6% | 12.4% |

### Static analysis

| Config | With ruff issues | With undefined names | With bandit medium/high | Mean ruff issues |
|---|---|---|---|---|
| phi4_mini_it | 23.5% | 0.2% | 0.0% | 0.46 |
| gemma4_12b_it | 45.3% | 0.0% | 0.0% | 1.91 |
| **all** | 34.4% | 0.1% | 0.0% | 1.19 |

## Dataset and splits

Splits are by problem: no problem appears in two splits.

| Split | Rows | Problems | Trustworthy | Rate | natural |
|---|---|---|---|---|---|
| train | 5,820 | 582 | 3,817 | 65.6% | 5,820 |
| calibration | 1,940 | 194 | 1,350 | 69.6% | 1,940 |
| test | 1,950 | 195 | 1,207 | 61.9% | 1,950 |
| **total** | 9,710 | 971 | 6,374 | 65.6% | 9,710 |

## Model selection (grouped cross-validation on train, mean ± std)

| Model | roc_auc | average_precision | f1 | accuracy |
|---|---|---|---|---|
| majority | 0.500 ± 0.000 | 0.656 ± 0.016 | 0.792 ± 0.012 | 0.656 ± 0.016 |
| visible_test_only | 0.857 ± 0.029 | 0.872 ± 0.016 | 0.924 ± 0.013 | 0.895 ± 0.021 |
| logistic_regression | 0.929 ± 0.040 | 0.950 ± 0.034 | 0.911 ± 0.015 | 0.881 ± 0.023 |
| **random_forest** | 0.932 ± 0.036 | 0.946 ± 0.032 | 0.928 ± 0.017 | 0.904 ± 0.024 |
| hist_gradient_boosting | 0.921 ± 0.036 | 0.937 ± 0.036 | 0.925 ± 0.011 | 0.898 ± 0.017 |

Selected: **random_forest**, calibrated with isotonic calibration. Baselines: majority, visible_test_only.

## Test-set metrics (held-out problems, 95% CI from 1000 bootstrap resamples by problem)

Threshold 0.5 for accuracy / precision / recall / F1; lower Brier is better.

| Model | accuracy | precision | recall | f1 | roc_auc | pr_auc | brier |
|---|---|---|---|---|---|---|---|
| majority | 0.619 [0.563, 0.672] | 0.619 [0.563, 0.672] | 1.000 [1.000, 1.000] | 0.765 [0.720, 0.804] | 0.500 [0.500, 0.500] | 0.619 [0.563, 0.672] | 0.237 [0.221, 0.255] |
| visible_test_only | 0.886 [0.848, 0.923] | 0.860 [0.810, 0.907] | 0.974 [0.949, 0.991] | 0.914 [0.882, 0.943] | 0.859 [0.815, 0.900] | 0.854 [0.803, 0.901] | 0.099 [0.072, 0.129] |
| logistic_regression | 0.887 [0.851, 0.917] | 0.898 [0.851, 0.941] | 0.922 [0.891, 0.949] | 0.910 [0.878, 0.937] | 0.912 [0.870, 0.948] | 0.922 [0.877, 0.962] | 0.097 [0.074, 0.123] |
| random_forest | 0.890 [0.854, 0.921] | 0.889 [0.842, 0.931] | 0.940 [0.909, 0.965] | 0.914 [0.882, 0.940] | 0.928 [0.892, 0.958] | 0.943 [0.903, 0.972] | 0.088 [0.066, 0.113] |
| hist_gradient_boosting | 0.896 [0.859, 0.929] | 0.880 [0.832, 0.924] | 0.963 [0.938, 0.981] | 0.920 [0.890, 0.946] | 0.928 [0.893, 0.958] | 0.944 [0.910, 0.971] | 0.092 [0.063, 0.124] |
| **random_forest (calibrated)** | 0.892 [0.855, 0.924] | 0.885 [0.838, 0.929] | 0.948 [0.919, 0.970] | 0.916 [0.885, 0.942] | 0.929 [0.891, 0.959] | 0.941 [0.897, 0.972] | 0.087 [0.062, 0.114] |

## Three-way decisions on the test split

Threshold rule (chosen by grouped cross-validation across calibration problems, target precision 0.95 / 0.95): APPROVE if p ≥ 0.926; REJECT if p ≤ 0.057; otherwise NEEDS HUMAN REVIEW. At the approve cutoff, every held-out calibration fold cleared the target (precision 0.957 to 1.000, mean 0.980). Conformal (alpha 0.10): qhat 0.378, test coverage 0.869.

| Metric | threshold_rule | pooled_calibration | conformal |
|---|---|---|---|
| approved share | 42.4% | 58.4% | 64.4% |
| rejected share | 18.7% | 30.4% | 31.3% |
| review share | 39.0% | 11.2% | 4.3% |
| approved precision | 93.1% | 91.2% | 89.3% |
| rejected precision | 97.5% | 94.4% | 93.9% |
| automated error rate | 5.5% | 7.7% | 9.2% |
| untrustworthy code approved | 57 | 100 | 135 |

## Human review agreement

No reviews filled in yet.

## Files

`run_report.json` has every number above (machine-readable). Other outputs in the same folder: `metrics.json`, `cv_results.csv`, `model_comparison.csv`, `test_predictions.csv`, `feature_importance.csv`, `figures/`. Cross-run history: `/run/media/khan/5TB_HDD/FIT_PhD/CSE_5695_MLE/TermProject/MLE_MBPP/runs_history.csv`.
