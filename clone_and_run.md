# Clone and Run

How to run the project after `git clone`: from the command line, in a local notebook, and in Google
Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hatemphd/CSE5695_project_Hatem_Connor_Shamik/blob/main/TrustGate.ipynb)

`TrustGate.ipynb` is the analysis write-up. In Colab, with a **public** repo, open the notebook from GitHub and run all cells: the setup cell clones this repository into `/content` and loads the library and saved results. It does not call OpenAI.

(Read [section 4](#4-run-the-notebook-in-google-colab).)

## Contents

1. [What the clone contains](#1-what-the-clone-contains)
2. [Run the Python pipeline locally](#2-run-the-python-pipeline-locally)
3. [Run the notebook locally](#3-run-the-notebook-locally)
4. [Run the notebook in Google Colab](#4-run-the-notebook-in-google-colab)
5. [Troubleshooting](#5-troubleshooting)

---

## 1. What the clone contains

The repository includes the results of the full OpenAI run in `artifacts_pilot_openai/`, so
**nothing has to be generated again, no OpenAI key is needed, and nothing costs money.**

| File | What it is | In git? |
| --- | --- | --- |
| `generations.jsonl` | Every attempt `gpt-4o-mini` wrote: 38,720 attempts on 968 problems, with tokens and timing (the expensive part) | Yes |
| `problems.json` | The MBPP problems with visible and hidden tests | Yes |
| `config.json` | The settings of the run | Yes |
| `dataset.csv` | One row per attempt: features and the label | Yes |
| `human_review_sample.csv`, `human_agreement.json` | The 164 real human reviews and Cohen's kappa | Yes |
| `metrics.json`, `model_comparison.csv`, `cv_results.csv`, `test_predictions.csv`, `feature_importance.csv` | Results | Yes |
| `run_report.md`, `run_report.json`, `eda_report.md`, `figures/` | Reports and charts | Yes |
| `trust_model.joblib` | The trained model (160 MB, over GitHub's 100 MB limit) | **No**, rebuild in a few minutes |
| `candidates.csv`, `labeled.csv` | Intermediate tables | **No**, rebuild in about 20 minutes (optional) |

The notebook and the reports work straight after cloning. Only scoring new code (notebook section 8
and `trust-recommend`) needs `trust_model.joblib`, which `trust-train` recreates from `dataset.csv`.

---

## 2. Run the Python pipeline locally

### 2.1 Install uv and clone

[uv](https://docs.astral.sh/uv/) manages Python and the packages. It downloads Python 3.12 itself
(pinned in `.python-version`), so no separate Python install is needed.

```bash
# macOS / Linux (or: brew install uv)
curl -LsSf https://astral.sh/uv/install.sh | sh

git clone git@github.com:hatemphd/CSE5695_project_Hatem_Connor_Shamik.git        # or https://github.com/hatemphd/CSE5695_project_Hatem_Connor_Shamik.git
cd CSE5695_project_Hatem_Connor_Shamik
```

### 2.2 Install the packages

```bash
uv sync                                   # core pipeline: enough for everything below
uv sync --extra notebook                  # add Jupyter, for section 3
```

Add `--extra api` only if you want to generate *new* attempts with OpenAI (needs a key in `.env`, see
[run_openai.md](run_openai.md)). It is not needed to use the saved run.

Without uv: `python3 -m venv .venv && source .venv/bin/activate && pip install -e .`, then drop the
`uv run` prefix from the commands below.

### 2.3 Rebuild the model (about 4 minutes, no API calls)

```bash
uv run trust-train --output-dir artifacts_pilot_openai
```

This recreates `trust_model.joblib` and rewrites the metrics, reports and figures from `dataset.csv`.
The data and the random seed are the same, so the numbers match the committed ones.

### 2.4 Other commands on the saved data

Always pass `--output-dir artifacts_pilot_openai`; each command reads `config.json` from that folder,
so `--openai` and `--prompt-styles` don't need repeating.

| You want to... | Command | Time |
| --- | --- | --- |
| Rebuild the EDA figures and `eda_report.md` | `uv run trust-eda --output-dir artifacts_pilot_openai` | Seconds |
| Recompute human agreement (kappa) | `uv run trust-review --output-dir artifacts_pilot_openai` | Seconds |
| Retrain and re-evaluate | `uv run trust-train --output-dir artifacts_pilot_openai` | ~4 min |
| Score a new piece of code (needs the model) | `uv run trust-recommend --output-dir artifacts_pilot_openai --task-id 17 --code-file solution.py` | Seconds |
| Edit the human review in a browser | `uv run --with streamlit streamlit run human_edit/app.py` | — |

### 2.5 Rebuild everything from the cached generations (optional, about 25 minutes)

To recreate `candidates.csv` and `labeled.csv` too, run the stages in order:

```bash
uv run trust-generate --output-dir artifacts_pilot_openai   # reads the cache: "... cached, 0 to generate"
uv run trust-label    --output-dir artifacts_pilot_openai   # runs every attempt against the tests (~20 min)
uv run trust-features --output-dir artifacts_pilot_openai
uv run trust-train    --output-dir artifacts_pilot_openai
```

`trust-generate` prints `N/N problems cached, 0 to generate` for every model setting and makes no API
calls. If it ever says something other than `0 to generate`, stop it (Ctrl+C): it means the cache
or the settings changed. `trust-pipeline` (all stages at once) also works, but always re-executes
everything.

To check that the code works end to end without any saved data or LLM:

```bash
uv run trust-pipeline --smoke-test --num-problems 60 --output-dir artifacts_smoke
```

---

## 3. Run the notebook locally

`TrustGate.ipynb` walks through the saved OpenAI results: framing, labels, features, models,
decisions, human review, and EDA. It does not call OpenAI.

### 3.1 Jupyter Lab in the browser

```bash
uv sync --extra notebook
uv run jupyter lab
```

Open `TrustGate.ipynb` and choose **Run > Run All Cells**.

### 3.2 VS Code (or similar)

1. `uv sync --extra notebook`
2. Open `TrustGate.ipynb`.
3. Click **Select Kernel** (top right) > **Python Environments** and choose `.venv/bin/python` inside
   the cloned folder. If it isn't listed, register it once and pick **mle-trust**:

   ```bash
   uv run python -m ipykernel install --user --name mle-trust
   ```

4. **Run All**.

---

## 4. Run the notebook in Google Colab

Colab runs the notebook on a Google machine. The Colab link opens only the `.ipynb` file; the setup
cell then **clones this public repository** into `/content` so `trust_pipeline/` and
`artifacts_pilot_openai/` are available. No zip uploads and no API token.

### 4.1 Open the notebook

- **Public repo:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hatemphd/CSE5695_project_Hatem_Connor_Shamik/blob/main/TrustGate.ipynb)
  then **Runtime → Run all**.
- **Private repo:** in Colab choose **File > Open notebook > GitHub**, tick **Include private
  repos**, authorize Colab, and open `TrustGate.ipynb`. Cloning will need a token (see below).

Colab opens a copy. Use **File > Save a copy in Drive** if you want to keep your changes.
The default CPU runtime is enough (**Runtime > Change runtime type > CPU**).

### 4.2 What the setup cell does

On first run in Colab, if the library or results are missing, it clones:

```text
https://github.com/hatemphd/CSE5695_project_Hatem_Connor_Shamik.git
→ /content/CSE5695_project_Hatem_Connor_Shamik
```

Then it imports `trust_pipeline` and reads `artifacts_pilot_openai/`. That only works after those
folders are committed on GitHub `main`.

**Private repository:** store a fine-grained GitHub token in Colab Secrets as `GITHUB_TOKEN`, then
clone once manually before Run all:

```python
from google.colab import userdata
token = userdata.get("GITHUB_TOKEN")
!git clone https://{token}@github.com/hatemphd/CSE5695_project_Hatem_Connor_Shamik.git /content/CSE5695_project_Hatem_Connor_Shamik
```

### 4.3 Run the notebook

Choose **Runtime > Run all**. The setup cell prints the library and results paths when the clone
(or an existing copy) is found.

## 5. Troubleshooting

| Problem | Fix |
| --- | --- |
| `RuntimeError: Can't find the project folder` | The project isn't in `/content/CSE5695_project_Hatem_Connor_Shamik` (Colab) or the kernel isn't in the cloned folder (local). In Colab, run the cell from 4.2 and check `!ls /content`. Locally, pick the `.venv` kernel. Or set `os.environ["MLE_PROJECT_ROOT"] = "/path/to/folder"` before the setup cell. |
| `ModuleNotFoundError: No module named 'trust_pipeline'` | Same cause: rerun the 4.2 cell (Colab) or select the `.venv` kernel (local). |
| `fatal: could not read Username` when cloning in Colab | The repository is private: use option B. |
| `Missing in artifacts_pilot_openai: [...]` | The folder is incomplete: clone again rather than copying single files. |
| Section 8 prints "Skipped" | `trust_model.joblib` isn't built yet: run `trust-train` (section 2.3 or 4.3). |
| `trust-generate` doesn't say `0 to generate` | Stop it: the `--output-dir` or settings differ from the saved run, and it would call the API. |
| `uv: command not found` in Colab | Expected: in Colab use `pip` and `!trust-...` commands without `uv run`. |
