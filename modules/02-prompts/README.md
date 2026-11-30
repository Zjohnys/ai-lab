# Module 2 - Measured prompt engineering

## Problem

Prompt changes are usually judged by trying a few examples by hand. This module builds an evaluation bench instead: fixed cases with gold labels, versioned prompts, automatic scoring, and a holdout set that the prompts were never tuned on. Then it uses the bench to compare three prompts and two local models. The [lesson](lesson.md) explains the method; this file records what was measured.

## What was built

- **Dataset** (`backend/app/features/evals/data/support_triage.json`): 15 fictitious IT support tickets, 3 per category (`acesso`, `hardware`, `rede`, `software`, `seguranca`), one deliberately ambiguous case per category with a note explaining its label.
- **Holdout set** (`support_triage_holdout.json`): 10 tickets written after the prompts. The prompts were not changed after seeing its results.
- **Three prompt versions** (`support_triage_prompts.toml`): `v1_basic`, `v2_definitions` (role, definitions, tie-break rules, strict format) and `v3_few_shot` (v2 plus five examples taken from neither set).
- **Scoring** (`scoring.py`): strict JSON, JSON found anywhere, valid label, correct label.
- **Runner and CLI** (`runner.py`, `cli.py`): temperature 0, fixed seed, one case at a time; results saved as JSON in [`results/`](results/).
- **API**: `GET /api/evals/datasets`, `POST /api/evals/run`.
- **Prompt lab page** in the app: pick dataset, prompts and models, run them in a queue, compare side by side, inspect the wrong cases.

## Portfolio project

The bench was extracted into a standalone repository, [local-llm-triage-bench](https://github.com/Zjohnys/local-llm-triage-bench): its own Ollama client, a `triage-bench` CLI, Wilson intervals in every summary, 30 tests and CI. A fresh run there on 2026-11-30 scored `qwen3:8b` + `v2_definitions` at 9/10 on the holdout, against 8/10 here on 2026-11-23, with the same prompt, model and options. One case changed answer between runs.

## Architecture

```
Prompt lab page  --POST /api/evals/run-->  evals router  -->  run_eval
                                                               |  for each case:
                                                               |    render prompt -> LLMProvider.chat_stream
                                                               |    parse_output  -> CaseResult
                                                               v
                                                         EvalRun (summary + every case)
CLI (python -m app.features.evals.cli)  -->  run_eval  -->  results/*.json
```

Dataset names from requests are looked up in a dictionary of files on disk, never joined into a path.

## How to run

From `backend/`, with Ollama running:

```powershell
uv run python -m app.features.evals.cli --model qwen3:8b --dataset support_triage --dataset support_triage_holdout
uv run python -m app.features.evals.cli --model qwen3:4b --dataset support_triage --dataset support_triage_holdout --think --max-tokens 2048
```

Or in the app: start backend and frontend (`Ctrl+Shift+B` in VS Code), open http://localhost:5173 and choose "Laboratório de prompts".

Tests (no model):

```powershell
cd backend; uv run pytest   # 102 tests
cd frontend; npm test       # 36 tests
```

## Measured results

RTX 3050 8 GB, Ollama 0.40.16, temperature 0, seed 42, one run per configuration, measured on 2026-11-23. The 95% intervals use the Wilson method.

| Model | Thinking | Prompt | Dev (15) | Holdout (10) | Holdout 95% interval | Strict JSON | Latency per ticket (holdout) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| qwen3:8b | off | v1_basic | 12 | 8 | 49% to 94% | 100% | 0.35 s |
| qwen3:8b | off | v2_definitions | 15 | 8 | 49% to 94% | 100% | 0.35 s |
| qwen3:8b | off | v3_few_shot | 15 | 9 | 60% to 98% | 100% | 0.37 s |
| qwen3:8b | on | v2_definitions | 15 | 10 | 72% to 100% | 100% | 7.8 s |
| qwen3:4b | on | v1_basic | 14 | 9 | 60% to 98% | 100% | 15.9 s |
| qwen3:4b | on | v2_definitions | 15 | 8 | 49% to 94% | 90% | 10.6 s |
| qwen3:4b | on | v3_few_shot | 15 | 9 | 60% to 98% | 100% | 10.8 s |

Memory while loaded: `qwen3:8b` 5.8 GB, `qwen3:4b` 3.6 GB, both 100% on the GPU. Generation speed: about 31 tokens/s for the 8b and 61 tokens/s for the 4b.

The prompt lab page reproduced the 8b holdout results for v1 and v2 (8/10 each, same two wrong cases) on 2026-11-25.

## What the numbers show

- **The dev set overstated the prompts.** `v2_definitions` went from 15/15 on the cases its rules were written for to 8/10 on new cases, the same as `v1_basic`.
- **The two recurring 8b errors on the holdout**: a two-factor code going to an old phone (answered `seguranca`, expected `acesso`) and a printer missing from the network (answered `hardware`, expected `rede`).
- **Thinking fixed both, at 22 times the latency** (0.35 s to 7.8 s per ticket).
- **The 4b model is faster per token and slower per answer**: twice the tokens per second, but it only works with thinking, so each answer takes 5 to 16 s.
- **With 10 cases, the intervals overlap almost completely.** None of the holdout differences between prompts is large enough to call one prompt better.

## What failed

- **qwen3:4b scored 0 of 25 on its first run.** The installed `qwen3:4b` tag is a thinking-only variant (`ollama show` lists thinking level `true` only). With `think: false`, Ollama put the reasoning into the answer text and the 64-token limit cut it before any JSON. Those runs are kept in `results/` (files without `__think`) as a record of a configuration mistake, not of the model.
- **Running out of tokens while thinking.** Two qwen3:4b answers spent all 2,048 tokens reasoning and returned nothing.
- **A `.gitignore` rule hid the dataset.** An unanchored `data/` pattern, meant for the database folder, also matched the dataset folder; the first commit of the bench was missing its data. Caught before the pull request.

## Limitations

- 15 and 10 cases are far too few to rank prompts; the results show the size of effects, not a winner.
- The same person wrote the prompts, both datasets and all gold labels. Real tickets, labelled by someone else, would be a stronger test.
- One run per configuration; reruns were not compared.
- The prompt lab's Cancel button stops the browser request, not the evaluation already running in the backend.
- Thinking must be turned on by hand per model; the API does not report which models need it.
- qwen3:8b ran at about 31 tokens/s here against 36 to 39 in Module 1; not investigated.
