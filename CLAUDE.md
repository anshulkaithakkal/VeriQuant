# VeriQuant — CLAUDE.md

## What this is
VeriQuant answers numerical questions over financial reports (FinQA) without letting the LLM do arithmetic.
The LLM writes a small **program** (FinQA DSL, e.g. `subtract(5829, 5735), divide(#0, 5735)`); our code
**executes it deterministically**, **verifies** it, and **abstains** when verification fails.
We compare against a **raw-LLM baseline** that answers the number directly.

The point of the project: show that verification + abstention cuts *confidently wrong* answers.

## v0.1 scope (this week) — do NOT add anything outside this
1. `data.py` — load FinQA `test.json` (from github.com/czyssrs/FinQA), deterministic seeded sample of N questions.
2. `dsl.py` — parser + executor for the FinQA DSL (add, subtract, multiply, divide, exp, greater,
   table_sum/average/max/min, `#k` references to earlier steps, `const_*` constants).
3. `generate.py` — prompt the LLM for a program; **cache every LLM response to disk** keyed by (model, prompt hash).
4. `verify.py` — checks before trusting an answer: program parses; every numeric argument appears in the
   table/text (or is a `#k`/const); execution doesn't error; result is finite. Any failure → abstain.
5. `baseline.py` — same model, asked for the final number directly.
6. `eval.py` — runs both systems, writes `results/results.json` + a markdown table.
7. README with: what it is, how to run (`make eval`), results table, error analysis, limitations.

Out of scope for v0.1: Postgres, FAISS, FastAPI, Docker, a UI, fine-tuning, retrieval.

## Metrics (define once, use everywhere)
- **accuracy** — correct / all questions (abstain counts as not correct)
- **coverage** — answered / all
- **selective accuracy** — correct / answered
- **wrong-answer rate** — wrong / all  ← the headline number; lower is better
- Correctness: numeric match with relative tolerance 1e-2 after normalizing percents (FinQA mixes 0.05 vs 5%).
  Document this rule in the README.

## Engineering rules
- Python 3.11+, `pyproject.toml`, `pytest`. Small modules, type hints, no notebooks in the main path.
- Write the test first for `dsl.py` and `verify.py`. The executor must reproduce FinQA's gold
  `exe_ans` from the gold `program` — report that percentage; it's our sanity check.
- API key only from the environment (`ANTHROPIC_API_KEY` or `OPENAI_API_KEY`). Never hard-code, never log it.
- Every run is reproducible: fixed seed, cached LLM calls, model name recorded in results.
- Never invent or round up a result. Numbers in the README come from `results/results.json` only.

## How to work with me (Anshul)
- I'm learning. Before writing code for a step, give a short plan and wait for my OK.
- Keep diffs small: one module (plus its tests) per step.
- After each step, explain the non-obvious parts in a few bullets and tell me the command to see it work.
- Point out correctness, cost, and security issues unprompted.
- If a step is taking too long, propose a scope cut instead of pushing on.
