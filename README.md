# TrustGate — CSE5695

A three-way trust gate for AI-generated Python code: **APPROVED**, **REJECTED**, or
**NEEDS HUMAN REVIEW**. Labels come from hidden MBPP tests plus Bandit — not from an LLM judge.

## Project links

| Deliverable | Link |
| --- | --- |
| **Analysis notebook** | [TrustGate.ipynb](TrustGate.ipynb) · [Open in Colab](https://colab.research.google.com/github/hatemphd/CSE5695_project_Hatem_Connor_Shamik/blob/main/TrustGate.ipynb) |
| **Final report** | [final_report.md](final_report.md) |
| **Final presentation** | [TrustGate_Final_Presentation_V3.pptx](TrustGate_Final_Presentation_V3.pptx) |
| **Secondary presentation** (how the 4 prompts were built; Task 2 examples) | [extra_material/TrustGate_Prompt_Design.pptx](extra_material/TrustGate_Prompt_Design.pptx) |

More detail: [goal_and_approach.md](goal_and_approach.md) · [faq.md](faq.md) · [clone_and_run.md](clone_and_run.md)

---

## Notebook (recommended first step)

`TrustGate.ipynb` recomputes the tables and figures from the saved OpenAI run in
`artifacts_pilot_openai/`. It does **not** call OpenAI and needs **no API key**.

### Google Colab (public repo)

1. Open: [TrustGate in Colab](https://colab.research.google.com/github/hatemphd/CSE5695_project_Hatem_Connor_Shamik/blob/main/TrustGate.ipynb)
2. **Runtime → Run all**
3. The setup cell clones this repository into `/content` if `trust_pipeline/` and
   `artifacts_pilot_openai/` are not already there, then prints the library and results paths

CPU runtime is enough. Optional §15 (Phi / Gemma) needs Connor’s local table uploaded separately;
without it that section skips.

### Local

```bash
git clone https://github.com/hatemphd/CSE5695_project_Hatem_Connor_Shamik.git
cd CSE5695_project_Hatem_Connor_Shamik
uv sync --extra notebook
uv run jupyter lab
```

Open `TrustGate.ipynb`, select the project `.venv` kernel, and run all cells. Full pipeline /
regeneration steps: [clone_and_run.md](clone_and_run.md).

---

## What the project does

- **Labels:** sandboxed hidden tests + Bandit (medium/high ⇒ untrustworthy)
- **Features:** only pre-deployment signals (visible test, sibling agreement, lint/structure, token confidence) — 42 features
- **Decision:** calibrated probability → approve / reject / review with a **95%** precision target on automatic actions
- **Main run:** `gpt-4o-mini`, 968 MBPP problems, 4 prompt styles × 2 temperatures × 5 samples → 38,720 solutions

The four prompt *templates* are fixed strings in Python (`build_prompt`); the LLM only writes code
under those prompts. See the [secondary presentation](extra_material/TrustGate_Prompt_Design.pptx).

---

## Layout

| Path | What it is |
| --- | --- |
| `TrustGate.ipynb` | Analysis notebook (Colab-ready) |
| `final_report.md` | Course final report |
| `TrustGate_Final_Presentation_V3.pptx` | Final slide deck |
| `extra_material/TrustGate_Prompt_Design.pptx` | Prompt-design slide deck |
| `trust_pipeline/` | Pipeline package (`trust-*` commands) |
| `artifacts_pilot_openai/` | Saved OpenAI run (no regen needed for the notebook) |
| `clone_and_run.md` | Clone, local run, Colab details |
| `pyproject.toml`, `uv.lock`, `requirements.txt` | Install / lockfile |

---

## Quick pipeline check (optional)

```bash
uv sync
uv run trust-pipeline --smoke-test --num-problems 60 --output-dir artifacts_smoke
```

Rebuild the trust model from the saved table (~4 min, no API calls):

```bash
uv run trust-train --output-dir artifacts_pilot_openai
```

New OpenAI generation needs `uv sync --extra api` and a key in `.env` — see [run_openai.md](run_openai.md).
