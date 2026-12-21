![Samarth eGov AI documentation banner](images/wiki-banner.svg)

[← Wiki home](Home)

# Evaluation Benchmark

> **Purpose** — Measure retrieval quality against a curated set of manual questions.

## Prepare questions

Fill in the 50 question slots in `eval/questions.json`. Each entry has an ID, question, expected source, expected page or section, and an `answerable` flag. Include questions with `"answerable": false` to check whether retrieval returns context for questions the manuals cannot answer.

## Run the benchmark

Run it after the manuals are indexed and Ollama is running:

```powershell
python eval/run_eval.py
```

The runner calls retrieval only; it does not generate answers with the LLM. For unanswerable questions, a “wrong answer” is therefore a proxy: it counts when retrieval returns context. Blank questions are skipped. Hit@k uses answerable questions with both expected source and expected page/section filled in; source-only hit rate uses answerable questions with an expected source.

In hybrid mode, BM25 and identifier hits bypass the cosine relevance threshold; vector-only candidates still need to meet it.

## Compare retrieval settings

Override retrieval settings to compare runs:

```powershell
python eval/run_eval.py --no-hybrid --top-k 4 --fetch-k 12 --mmr-lambda 0.65 --min-relevance-score 0.60
```

The runner also accepts `--questions PATH` to select another benchmark file and `--hybrid` or `--no-hybrid` to choose retrieval mode. `--top-k`, `--fetch-k`, `--mmr-lambda`, and `--min-relevance-score` override the matching settings for one run. For example:

```powershell
python eval/run_eval.py --hybrid --top-k 4 --fetch-k 30 --mmr-lambda 0.65 --min-relevance-score 0.60
```

Results are printed as a summary table and saved under `eval/results/` with a UTC timestamp. You can also pass a different benchmark file with `--questions path\to\questions.json`.

Retrieval settings are listed in [Configuration](Configuration).
