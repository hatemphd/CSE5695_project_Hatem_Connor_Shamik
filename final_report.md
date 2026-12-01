# Final Project Report — TrustGate  
**CSE5695 / Machine Learning Engineering**

**Team:** Hatem El-Sebaaly, Connor Westcott, Shamik Bera  

**Version:** 1.3  

TrustGate is a three-way trust gate for AI-generated Python code: **APPROVED**, **REJECTED**, or **NEEDS HUMAN REVIEW**. Labels come from executing hidden tests plus Bandit, never from an AI judge. This report follows the required course outline and is reconciled against `TrustGate.ipynb` and `artifacts_pilot_openai/metrics.json` (v1.3).

---

## 1. Introduction to the problem

Software agents now write code faster than review teams can read it. The default check—“did it pass the example test I showed the model?”—is not enough. On our full OpenAI MBPP run, **10.6%** of solutions that pass the visible example still fail the hidden tests (*silent failures*). A person reading the code is also incomplete: in a blind review, agreement was high on passing code but the reviewer still approved about **31%** of wrong-output solutions.

We need a **sensor** that estimates trustworthiness *before* deployment, using only signals available without the hidden tests, and that can abstain when unsure. TrustGate maps each candidate to a calibrated probability and then to one of three actions, with a target of **≥95% precision** on automatic approve and reject decisions. Uncertain cases go to a human.

We started from repository-level SWE-Bench tasks, then pivoted to **MBPP** (Mostly Basic Python Problems) so we could generate and grade tens of thousands of attempts in a semester. Two generators were run, and the tables stay separate. **Hatem El-Sebaaly** ran **gpt-4o-mini** on all 968 problems. That run is the gate. **Connor Westcott** ran **Phi-4 Mini IT** and **Gemma 4 12B IT** locally. His table uses the same label and is reported on the 198 problems the two tables share. **Shamik Bera** owns the review tooling and the shared write-up.

The rest of this report is organized as follows: Section 2 reviews related work; Section 3 presents the proposed methodology and process diagram; Section 4 describes the experimental plan and hypotheses; Section 5 reports results and discussion; Section 6 states the scope of each study; Section 7 states the outcome. A workload breakdown with equal contribution (≈33% each) appears at the end.

---

## 2. Literature review

TrustGate sits at the intersection of code generation evaluation, execution-based verification, and quality gates.

**Code generation benchmarks.** MBPP and HumanEval score models with unit tests. SWE-Bench evaluates agents on real GitHub issues with repository context. We kept SWE-Bench’s idea of *varying the LLM configuration* (model, temperature, prompt) while using MBPP for scale.

**Execution-based selection.** AlphaCode filters on example tests and clusters solutions by behavior on generated inputs. MBR-exec and CodeT treat agreement among attempts as evidence of correctness. LEVER trains a verifier on the problem, the code, and execution results—closest in spirit to our classifier. TrustGate differs by (1) never feeding hidden-test outcomes into features at score time, (2) adding an explicit human-review band, and (3) targeting precision of automatic decisions rather than pass@k alone.

**LLM-as-judge.** Coder-Reviewer, CriticGPT, and many multi-agent systems use another model as the reviewer. We deliberately do not: labels and validation are execution- and human-based.

**Industry gates.** SonarQube quality gates and CI branch protection already use approve / block / review shapes. TrustGate learns a score for AI-written code instead of relying only on deterministic rules.

**Uncertainty and calibration.** Isotonic calibration and split conformal prediction are standard tools for turning scores into decisions with coverage or precision goals. We use grouped cross-validation across problems when choosing approve/reject cutoffs so a single easy problem pool cannot hide failure.

---

## 3. Proposed methodology

### 3.1 Overview

1. **Generate** under a fixed configuration. Hatem generates with gpt-4o-mini. Connor generates with Phi and Gemma, into his own folder.  
2. **Label** both folders the same way: sandboxed hidden tests plus Bandit (medium or high ⇒ untrustworthy).  
3. **Featurize** only pre-hidden-test signals (42 features): visible test, sibling agreement on probes, Ruff/Bandit counts, AST/complexity, token log-probabilities.  
4. **Train** on Hatem’s table, with splits **grouped by problem**, and calibrate the probabilities.  
5. **Decide** with precision-targeted thresholds (approve / reject / review).  
6. **Validate** Hatem’s labels with a blind human review (Cohen’s κ).

### 3.2 Process diagram

```mermaid
flowchart LR
  P["MBPP problems<br/>visible test in prompt"] --> H["Hatem<br/>gpt-4o-mini"]
  P --> C["Connor<br/>Phi and Gemma"]
  H --> F["Features available<br/>before deployment"]
  F --> M["Calibrated random forest"]
  M --> D{"Score p"}
  D -->|"p ≥ 0.872"| A["APPROVED"]
  D -->|"p ≤ 0.090"| R["REJECTED"]
  D -->|"else"| REV["NEEDS HUMAN REVIEW"]
  H -.-> L["Hidden tests + Bandit"]
  C -.-> L
  L -.-> M
```

Solid arrows are Hatem’s gate. Both folders receive the same sandbox label. Connor’s table is compared on the shared problems. Hidden tests stay out of the features (`LEAKY_COLUMNS`).

### 3.3 Decision policy

Target: ≥95% precision on automatic approvals and rejections. Cutoffs are chosen on a **calibration** split of problems by grouped cross-validation (every held-out problem fold must clear 95%), then frozen and scored on a held-out **test** split. Split conformal prediction is reported as an alternative, not the deployed OpenAI rule.

---

## 4. Experiments performed

### 4.1 Experimental plan

| Experiment | Branch / owner focus | Design |
| --- | --- | --- |
| E0 Smoke | Shared | Pipeline end-to-end on reference solutions plus planted mutants, no LLM. Wiring check only. |
| E1 gpt-4o-mini | `main` — Hatem | Temperatures {0.3, 1.0} × 4 prompt styles × 5 samples × **968** problems → 38,720 solutions (8 configs × 5 samples = 40 solutions per problem). The four prompt *templates* are fixed strings in `trust_pipeline/generation.py` (`build_prompt`); gpt-4o-mini only *answers* them with code. Random forest, isotonic calibration, real human review, grouped-CV gate. **This is the gate.** |
| E2 Phi and Gemma | `local_llm` — Connor | Phi-4 Mini IT + Gemma 4 12B IT, temperature 0.8, standard prompt, 5 samples × 200 problems. Same label. Reported on the **198 problems shared with E1**. The reported result uses those labels. The model trained in that folder, its cutoffs, and the simulated review stay out, matching `TrustGate.ipynb` section 15. |
| E3 Local temperatures 0.3 / 1.0 | `local_llm` — Connor | Set aside. In that folder the two temperatures have the same outcomes. |
| E4 Review and write-up | Shamik (+ team) | Review tooling, agreement metrics, analysis, this report. |

**Shared early work:** SWE-Bench feasibility review, then the pivot to MBPP so a semester could generate and grade tens of thousands of attempts.

### 4.2 Hypotheses

| ID | Hypothesis | What would support it |
| --- | --- | --- |
| H1 | Passing the visible test is insufficient; a non-trivial silent-failure rate remains. | Silent-failure rate well above 0 among visible passes |
| H2 | A model on pre-deployment features ranks trustworthiness better than “trust the visible test.” | Test AUROC above the visible-test-only AUROC |
| H3 | Prompt style affects trustworthiness more than temperature for gpt-4o-mini. | Larger gap across prompts than across 0.3 vs 1.0 |
| H4 | Other generators fail in ways gpt-4o-mini rarely does. | Higher runtime or syntax error rates for Phi or Gemma on the same problems |
| H5 | Grouped-CV thresholds achieve ≥95% approval precision on unseen problems at this scale. | Held-out approval precision ≥ 0.95 |
| H6 | Real human agreement with execution labels is at least substantial (κ ≥ 0.60). | Cohen’s κ on a blind review |

---

## 5. Results and discussion

### 5.1 Generator outcomes (OpenAI)

| Generator | Setting | Rows | Trustworthy | Silent failure (of visible passes) |
| --- | --- | --- | --- | --- |
| gpt-4o-mini | Full grid (4 prompts × 2 temperatures) | 38,720 | **68.9%** | **10.6%** (3,102) |
| gpt-4o-mini | Standard prompt only | 9,680 | 73.8% | 11.4% |

**Discussion.** H1 holds on the full run: 10.6% of solutions that pass the visible example are still untrustworthy. Temperature 0.3 vs 1.0 moves the trustworthy rate by less than one point inside a prompt style. `signature_only` drops it from about **74.0%** to **55.1%** (notebook §5 table at temperature 0.3). That supports H3. Pass@1 is 68.9% and pass@5 is 73.7%. Of 968 problems, 388 are always solved and 137 are never solved, which is why every split is grouped by problem.

On the **full 38,720-row grid**, outcomes are: pass 69.0%, wrong output 27.4%, runtime error **3.4%**, timeout 0.10%, syntax error 0.09% (notebook cell 28). On the **standard-prompt slice only** (9,680 rows), runtime errors are about **1.0%** and syntax errors about **0.1%**, with wrong output 24.8% (notebook §15 / standard-only row). Crashes are rare relative to wrong answers, but the full grid is not “almost never” a runtime error.

### 5.2 Trust model

| Run | Selected model | Test AUROC | Visible-test AUROC | Precision at 0.5 | Recall at 0.5 |
| --- | --- | --- | --- | --- | --- |
| OpenAI full | Random forest, isotonic calibration | **0.941** [0.910, 0.968] | 0.856 | 0.892 | 0.956 |

**Discussion.** H2 holds. The calibrated random forest ranks held-out problems above “trust the visible test.” The interval sits above that baseline. Splits are 580 / 194 / 194 problems (23,200 / 7,760 / 7,760 rows), seed 42. Train trustworthy rate 69.3%, calibration 72.7%, test 64.0%.

The strong signals are visible-test pass (correlation about 0.78) and sibling agreement. Lint and complexity are weak. Token confidence is about 0.03 for this model.

### 5.3 Decision gate

| Rule | Approve / reject | Approved | Rejected | Review | Approval precision | Rejection precision |
| --- | --- | --- | --- | --- | --- | --- |
| Grouped CV, deployed | p ≥ **0.872** / p ≤ **0.090** | 52.5% | 20.7% | **26.8%** | **95.1%** | **95.8%** |
| Pooled calibration, not deployed | p ≥ 0.789 / p ≤ 0.473 | 60.4% | 30.3% | 9.3% | 92.6% | 92.3% |
| Conformal α=0.1, not deployed | (saved set prediction) | 65.7% | 27.9% | 6.4% | 90.7% | 94.0% |

**Discussion.** H5 holds for the deployed rule. Cutoffs were chosen so every held-out group of calibration problems still cleared 95%, then frozen and scored on the test problems. The earlier pooled cutoff reached 92.6% approval precision and was not deployed. Split conformal prediction at α = 0.1 reached about 90.7% approval precision and was not deployed.

On the test set, 702 solutions are silent failures. The deployed rule sends 499 of them to review, approves 201, and rejects 2.

### 5.4 Human validation

One blind reviewer, 164 rows. Raw agreement 88.4%. Cohen’s κ = **0.738**, 95% interval [0.62, 0.84]. Agreement on passing code is 97.1% (104 rows). Agreement on wrong-output code is 69% (42 rows). The reviewer said yes where the tests said no on 16 rows, and no where the tests said yes on 3. H6 holds. The review checks the label. It is not a training target.

### 5.5 Connor’s study: Phi and Gemma

**Design (matches notebook §15 markdown and experiment E2).** Connor’s `gemma_phi_0.8_deltas` folder is a separate table: Gemma 4 12B Instruct and Phi-4 Mini Instruct, temperature **0.8**, standard prompt, five samples, **200** problems (1,000 rows each). The label is the same rule as E1. The model trained in that folder, its cutoffs, and the simulated review stay out of this result. The local 0.3 / 1.0 folder is set aside.

**Intended comparison table (198 shared problems).** 198 of the 200 local problems also appear in the OpenAI set; tasks only on the local side are dropped. OpenAI side = standard prompt at both temperatures on those 198 problems (1,980 rows).

| Generator | Rows | Trustworthy | Visible pass | Silent failure | Runtime error | Syntax error |
| --- | --- | --- | --- | --- | --- | --- |
| gpt-4o-mini | 1,980 | **78.4%** | 83.3% | **8.3%** | 2.0% | 0% |
| Gemma 4 12B IT | 990 | **79.3%** | 84.8% | **8.3%** | 1.7% | **4.0%** |
| Phi-4 Mini IT | 990 | **60.9%** | 65.7% | **9.4%** | **12.2%** | 0% |

When the visible test passes, the solution is trustworthy 91.7% of the time for gpt-4o-mini, 91.7% for Gemma, and 90.6% for Phi. When it fails, those rates are 11.8%, 10.0%, and 4.1%. Correlation of visible pass with the label is 0.72, 0.72, and 0.84.

**Reconciliation note (notebook vs this table).** A Colab save of `TrustGate.ipynb` currently shows §15 *outputs* from a different local table: **968** shared problems, 4,840 rows per local model, trustworthy rates ~74.7% (Gemma) / ~56.9% (Phi), and row labels that say temperature 0.3. That does **not** match the §15 markdown (200 problems / temp 0.8 / 198 shared) or this report. The course GitHub clone also does **not** ship `gemma_phi_0.8_deltas/`. Until §15 is re-run from the correct zip, treat the **198-problem table above** as the written E2 result, and treat the cached Colab §15 output as stale / wrong file. Cell 51’s display labels (`1.0` in source vs `0.3` in an old output) should be aligned to **0.8** when re-run.

**Discussion.** H1 still holds off gpt-4o-mini: on the 198-problem shared slice, 8–9% of visible passes are untrustworthy for all three generators. That slice is easier than the full grid (standard-prompt trustworthy rate 73.8% on all 968 problems), so 78.4% here sits above the headline 68.9%. On the same problems and the same prompt, Gemma matches gpt-4o-mini and Phi is about 18 points lower.

H4 holds on that table. Phi’s extra failures are crashes (12.2% runtime errors). Gemma’s extra failures are syntax errors (4.0%). Wrong-output rates are 19.3% (gpt-4o-mini), 14.9% (Gemma), and 26.7% (Phi).

Problem-level trustworthy rates correlate 0.55 between gpt-4o-mini and Gemma, and 0.56 between gpt-4o-mini and Phi. Thirty-four problems are usually solved by gpt-4o-mini (≥80% of samples) and rarely by Phi (≤20%).

Bandit removes 6 OpenAI solutions that otherwise passed the hidden tests on that slice, and none of the local solutions. The full OpenAI run still has only 35 medium/high Bandit findings in 38,720 rows.

Hatem’s cutoffs stay on the gpt-4o-mini run: approve at p ≥ 0.872, reject at p ≤ 0.090.

---

## 6. Scope of the two studies

The close is the two tables in section 5. Each one covers what that run actually varied.

**Hatem · gpt-4o-mini.** Four prompts and two temperatures, 968 problems. The random forest and the cutoffs p ≥ 0.872 and p ≤ 0.090 come from this table. The blind review is 164 rows, κ = 0.738, one reviewer. Token confidence on this model is about 0.03. MBPP is function-level Python from 2021, so pass rates can be inflated, and Bandit medium/high findings are 35 of 38,720 rows. Most problems have about two hidden tests, so some wrong code passes. The review measures that noise.

**Connor · Phi and Gemma.** Standard prompt, temperature 0.8, reported on the 198 shared problems (see §5.5 reconciliation note if a Colab run printed a 968-problem table instead). The same label: hidden tests and Bandit. His review file is simulated, so section 5.5 omits it. The shared slice is easier than Hatem’s full grid, which is why 78.4% trustworthy on these rows sits above the headline 68.9%.

A later project can score both tables with one model after the model-identity columns are aligned. This report leaves the tables separate, as the notebook intends.

---

## 7. Conclusion and future work

**Conclusion.** Two studies, one label, two tables.

Hatem’s gpt-4o-mini run is the gate. A calibrated random forest with an explicit review band beats “trust the visible example” (test AUROC 0.941 against 0.856) and meets a 95% precision target on both automatic actions: approval 95.1% at p ≥ 0.872, rejection 95.8% at p ≤ 0.090, with 26.8% of test solutions sent to a person. Silent failures are 10.6% of visible passes. A blind reviewer agrees with the execution label at κ = 0.738 and still misses many wrong-output solutions, which is why the label stays execution and the middle band stays human.

Connor’s Phi and Gemma table, kept separate, shows the same miss on the 198 shared problems and the standard prompt. Silent failures are 8.3% of Gemma’s visible passes and 9.4% of Phi’s, against 8.3% for gpt-4o-mini on the same rows. A visible pass is trustworthy about 91% of the time for all three. Gemma’s trustworthy rate matches gpt-4o-mini on this slice (79.3% and 78.4%). Phi is lower (60.9%) and fails by crashing (12.2% runtime errors). Gemma adds syntax errors (4.0%). Those labels leave Hatem’s cutoffs where they are.

**Later work.**

1. Score both tables with one model, once the model-identity columns are aligned.
2. A second human reviewer, and a real review of local-model samples.
3. A harder hidden suite (MBPP+ / EvalPlus).
4. A smaller model on the three strong signals.
5. Repository-level tasks, which is where SWE-Bench comes back.

---

## Workload breakdown

All three contributors have **equal overall workload (≈33⅓% each)**. Shared ideation and the SWE-Bench → MBPP pivot are split evenly. Hatem owns the OpenAI experiment; Connor owns the local LLM experiments; Shamik owns code review / validation / analysis plus **proof of concepts and coding**, and the final write-up is shared.

| Student name | Task | Percentage |
| --- | --- | --- |
| Hatem El-Sebaaly | Ideation | 5% |
| Connor Westcott | Ideation | 5% |
| Shamik Bera | Ideation | 5% |
| Hatem El-Sebaaly | SWE-Bench evaluation, direction change, settle on MBPP | 6% |
| Connor Westcott | SWE-Bench evaluation, direction change, settle on MBPP | 6% |
| Shamik Bera | SWE-Bench evaluation, direction change, settle on MBPP | 6% |
| Hatem El-Sebaaly | OpenAI experiment (`gpt-4o-mini`): full MBPP generation, labeling, TrustGate train/decide, real human review sample | 16% |
| Connor Westcott | Local LLM experiments (Phi-4 Mini IT + Gemma 4 12B IT on Hugging Face) | 16% |
| Shamik Bera | Code review, validation, and analysis | 8% |
| Shamik Bera | Proof of concepts / coding | 8% |
| Hatem El-Sebaaly | Final analysis, results, and reports | 6.3% |
| Connor Westcott | Final analysis, results, and reports | 6.3% |
| Shamik Bera | Final analysis, results, and reports | 6.4% |
| | **Total** | **100%** |

| Student name | Total workload |
| --- | --- |
| Hatem El-Sebaaly | **≈33.3%** |
| Connor Westcott | **≈33.3%** |
| Shamik Bera | **≈33.3%** |

---

## References (selected)

- Austin et al., MBPP.  
- Chen et al., Evaluating Large Language Models Trained on Code (HumanEval).  
- Jimenez et al., SWE-Bench.  
- Li et al., Competition-Level Code Generation with AlphaCode.  
- Shi et al., MBR-Exec; CodeT (Microsoft); LEVER (2023).  
- Project artifacts: `artifacts_pilot_openai/` (Hatem’s gate), `gemma_phi_0.8_artifacts/dataset.csv` (Connor’s table), `TrustGate.ipynb` section 15, `goal_and_approach.md`.
