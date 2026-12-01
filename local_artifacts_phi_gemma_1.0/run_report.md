# Run report `20261114-150857-98d613`

## Run

| Item | Value |
|---|---|
| Run id | 20261114-150857-98d613 |
| Mode | real |
| Human feedback | real |
| Started | 2026-11-14T15:08:57-05:00 |
| Finished | 2026-11-14T17:00:56-05:00 |
| Wall-clock duration | 1h 51m |
| Problems requested | all |
| Model configs | phi4_mini_it, gemma4_12b_it |
| Prompt styles | standard |
| Samples per config | 5 |
| Seed | 42 |
| Output dir | `/run/media/khan/5TB_HDD/FIT_PhD/CSE_5695_MLE/TermProject/MLE_MBPP/artifacts` |
| Commands | trust-pipeline |
| Python / platform | 3.12.15 / Linux-6.12.0-211.74.1.el10_2.x86_64-x86_64-with-glibc2.39 |
| GPU | NVIDIA RTX PRO 5000 72GB Blackwell |
| Package versions | scikit-learn 1.9.1, numpy 2.5.3, pandas 3.0.6, torch 2.14.1, transformers 5.19.0, datasets 5.1.0, openai 3.24.0, anthropic 1.11.0 |

## Stage timings

| Stage | Time | Seconds |
|---|---|---|
| prepare | 4s | 3.5 |
| generate | 1h 50m | 6619.9 |
| execute | 47s | 46.6 |
| static | 3s | 3.3 |
| features | 4s | 3.6 |
| human | 0s | 0.0 |
| train | 8s | 8.1 |
| decide | 33s | 33.2 |
| **total** | 1h 51m | 6718.2 |

## Generation (per model config and prompt style)

New / reused / failed refer to the latest generate session; tokens and latency cover every sample in the dataset that recorded them. Local models generate the samples for a problem in one batch, so seconds per sample is the batch time divided by the batch size.

| Config | Model | Temp | Prompt style | Provenance | Problems | Samples | New | Reused | Failed | Out tokens (total) | Out tokens (mean) | In tokens (total) | s / sample | tokens / s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| phi4_mini_it | ../models/phi_4_mini_it | 1.0 | standard | natural | 971 | 4,855 | 4,855 | 0 | 0 | 286804 | 59.1 | 110838 | 0.21 | 283.0 |
| gemma4_12b_it | ../models/gemma_4_12B_it | 1.0 | standard | natural | 971 | 4,855 | 4,855 | 0 | 0 | 613499 | 126.4 | 131496 | 1.15 | 109.4 |

## Execution outcomes and labels

Outcome on the hidden tests. Trustworthy = passes every hidden test and has no medium/high-severity bandit finding. Config = model config, plus `/style` for non-standard prompt styles.

Provenance: natural 9,710. `natural` = LLM output from a normal prompt; `injected` = LLM asked for a subtle bug (training only); `mutant` / `reference` = mutated / original reference solutions.

| Config | Temp | Prompt style | Provenance | Rows | pass | wrong_output | runtime_error | timeout | syntax_error | generation_error | Trustworthy |
|---|---|---|---|---|---|---|---|---|---|---|---|
| phi4_mini_it | 1.0 | standard | natural | 4,855 | 2,732 | 1,602 | 486 | 18 | 17 | 0 | 56.3% |
| gemma4_12b_it | 1.0 | standard | natural | 4,855 | 3,606 | 887 | 88 | 0 | 274 | 0 | 74.3% |
| **all** | – | – | – | 9,710 | 6,338 | 2,489 | 574 | 18 | 291 | 0 | 65.3% |

### Failure-mode coverage (rows showing each failure mode)

Target: every failure mode is present. The last column is the dangerous silent failure.

| Prompt style | Provenance | Rows | Syntax error | Runtime error | Timeout | Wrong output | Security finding | Visible pass, hidden fail | Trustworthy |
|---|---|---|---|---|---|---|---|---|---|
| standard | natural | 9,710 | 291 | 574 | 18 | 2,489 | 1 | 893 | 6,338 |
| all | all | 9,710 | 291 | 574 | 18 | 2,489 | 1 | 893 | 6,338 |

### pass@k on hidden tests (unbiased estimator)

| Config | pass@1 | pass@3 | pass@5 |
|---|---|---|---|
| phi4_mini_it | 56.3% | 65.4% | 68.9% |
| gemma4_12b_it | 74.3% | 78.4% | 79.9% |

### Visible test vs hidden tests

**12.6% of candidates that pass the visible test still fail at least one hidden test.**

|  | Hidden pass | Hidden fail |
|---|---|---|
| Visible pass | 6,185 | 893 |
| Visible fail | 153 | 2,479 |

| Config | Visible pass | Hidden pass | Hidden fail given visible pass |
|---|---|---|---|
| phi4_mini_it | 62.5% | 56.3% | 12.9% |
| gemma4_12b_it | 83.3% | 74.3% | 12.4% |
| **all** | 72.9% | 65.3% | 12.6% |

### Static analysis

| Config | With ruff issues | With undefined names | With bandit medium/high | Mean ruff issues |
|---|---|---|---|---|
| phi4_mini_it | 23.7% | 0.4% | 0.0% | 0.44 |
| gemma4_12b_it | 45.3% | 0.0% | 0.0% | 1.93 |
| **all** | 34.5% | 0.2% | 0.0% | 1.18 |

## Dataset and splits

Splits are by problem: no problem appears in two splits.

| Split | Rows | Problems | Trustworthy | Rate | natural |
|---|---|---|---|---|---|
| train | 5,820 | 582 | 3,781 | 65.0% | 5,820 |
| calibration | 1,940 | 194 | 1,341 | 69.1% | 1,940 |
| test | 1,950 | 195 | 1,216 | 62.4% | 1,950 |
| **total** | 9,710 | 971 | 6,338 | 65.3% | 9,710 |

## Model selection (grouped cross-validation on train, mean ± std)

| Model | roc_auc | average_precision | f1 | accuracy |
|---|---|---|---|---|
| majority | 0.500 ± 0.000 | 0.650 ± 0.015 | 0.788 ± 0.011 | 0.650 ± 0.015 |
| visible_test_only | 0.850 ± 0.023 | 0.864 ± 0.013 | 0.919 ± 0.011 | 0.888 ± 0.017 |
| logistic_regression | 0.922 ± 0.032 | 0.944 ± 0.027 | 0.913 ± 0.017 | 0.885 ± 0.024 |
| **random_forest** | 0.927 ± 0.036 | 0.939 ± 0.035 | 0.922 ± 0.016 | 0.897 ± 0.023 |
| hist_gradient_boosting | 0.919 ± 0.038 | 0.930 ± 0.038 | 0.920 ± 0.015 | 0.893 ± 0.021 |

Selected: **random_forest**, calibrated with isotonic calibration. Baselines: visible_test_only, majority.

## Test-set metrics (held-out problems, 95% CI from 1000 bootstrap resamples by problem)

Threshold 0.5 for accuracy / precision / recall / F1; lower Brier is better.

| Model | accuracy | precision | recall | f1 | roc_auc | pr_auc | brier |
|---|---|---|---|---|---|---|---|
| majority | 0.624 [0.566, 0.677] | 0.624 [0.566, 0.677] | 1.000 [1.000, 1.000] | 0.768 [0.723, 0.807] | 0.500 [0.500, 0.500] | 0.624 [0.566, 0.677] | 0.235 [0.219, 0.253] |
| visible_test_only | 0.889 [0.851, 0.925] | 0.861 [0.811, 0.908] | 0.980 [0.958, 0.994] | 0.917 [0.886, 0.945] | 0.859 [0.817, 0.902] | 0.857 [0.807, 0.903] | 0.097 [0.070, 0.126] |
| logistic_regression | 0.885 [0.847, 0.916] | 0.892 [0.844, 0.937] | 0.928 [0.898, 0.954] | 0.910 [0.878, 0.936] | 0.919 [0.879, 0.953] | 0.928 [0.881, 0.966] | 0.092 [0.071, 0.116] |
| random_forest | 0.894 [0.860, 0.924] | 0.894 [0.848, 0.936] | 0.941 [0.915, 0.962] | 0.917 [0.888, 0.943] | 0.927 [0.889, 0.958] | 0.944 [0.908, 0.972] | 0.086 [0.066, 0.110] |
| hist_gradient_boosting | 0.899 [0.864, 0.930] | 0.885 [0.838, 0.928] | 0.964 [0.949, 0.977] | 0.922 [0.894, 0.947] | 0.923 [0.883, 0.956] | 0.937 [0.898, 0.970] | 0.085 [0.058, 0.115] |
| **random_forest (calibrated)** | 0.899 [0.866, 0.930] | 0.887 [0.843, 0.931] | 0.960 [0.943, 0.973] | 0.922 [0.894, 0.947] | 0.925 [0.887, 0.958] | 0.936 [0.894, 0.969] | 0.084 [0.060, 0.111] |

## Three-way decisions on the test split

Threshold rule (chosen by grouped cross-validation across calibration problems, target precision 0.95 / 0.95): APPROVE if p ≥ 0.930; REJECT if p ≤ 0.064; otherwise NEEDS HUMAN REVIEW. At the approve cutoff, every held-out calibration fold cleared the target (precision 0.951 to 1.000, mean 0.984). Conformal (alpha 0.10): qhat 0.390, test coverage 0.874.

| Metric | threshold_rule | pooled_calibration | conformal |
|---|---|---|---|
| approved share | 42.1% | 63.7% | 64.8% |
| rejected share | 16.6% | 27.7% | 30.6% |
| review share | 41.4% | 8.6% | 4.6% |
| approved precision | 92.3% | 90.2% | 90.0% |
| rejected precision | 99.1% | 97.2% | 95.0% |
| automated error rate | 5.8% | 7.7% | 8.4% |
| untrustworthy code approved | 63 | 122 | 127 |

## Human review agreement

No reviews filled in yet.

## Files

`run_report.json` has every number above (machine-readable). Other outputs in the same folder: `metrics.json`, `cv_results.csv`, `model_comparison.csv`, `test_predictions.csv`, `feature_importance.csv`, `figures/`. Cross-run history: `/run/media/khan/5TB_HDD/FIT_PhD/CSE_5695_MLE/TermProject/MLE_MBPP/runs_history.csv`.
