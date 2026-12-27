# PG19 Living Memory — `LongMemEval_S` (`N=500`) Proof Bundle

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25684421.svg)](https://doi.org/10.5281/zenodo.25684421)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--6464--0617-A6CE39)](https://orcid.org/0009-0009-6464-0617)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Full `N=500` `LongMemEval_S` (`longmemeval_s_cleaned.json`) benchmark proof bundle and technical report evaluating a single-container **PostgreSQL 19.0** long-term memory engine (`pgvector 0.8.7`, `pg_textsearch 1.6.1`, `Apache AGE 1.8.0`, `FORCE RLS`) capped at **`2 vCPU / 4 GiB RAM / 0 GPU at query time`**.

- **Research article:** [rduffy.uk/research/benchmarking/pg19-living-memory/](https://rduffy.uk/research/benchmarking/pg19-living-memory/)
- **Interactive benchmark report:** [rduffy.uk/benchmarks/pg19-living-memory/](https://rduffy.uk/benchmarks/pg19-living-memory/)
- **Archived PDF & bundle (Zenodo):** [zenodo.org/records/25684421](https://zenodo.org/records/25684421) (`DOI: 10.5281/zenodo.25684421`)
- **PDF in this repo:** [report/pg19-living-memory-longmemeval-s-report.pdf](report/pg19-living-memory-longmemeval-s-report.pdf)

> **Tier 2 public release:** Contains complete methodology, exact prompts/environment metadata, sanitized 500-row hypothesis/judge/audit JSONLs, verbatim upstream metrics receipts, and diagrams. Proprietary `rootweaver-platform` source code remains private.

![Single-Engine PG19.0 Architecture Flow](proof-bundle/architecture-flow.svg)

## Headline Results (`N=500`, Official `gpt-4o-2024-08-06` Judge)

Scored with unmodified upstream `xiaowu0162/LongMemEval` `print_qa_metrics.py` (`proof-bundle/upstream_print_qa_metrics.py`):

| Reader | Prompt | 6-Cat Macro | Micro (`N=500`) | Abstention (`30`) | Replay + Judge |
|---|---|---:|---:|---:|---:|
| **`openai/gpt-6-luna`** | **Zero-example generic (cleanest proof)** | **92.66%** | **91.20%** (`456/500`) | **93.33%** (`28/30`) | $0.75 uncached / $0.31 cached* |
| `openai/gpt-6-luna` | 3-example error-analysis-informed | 92.61% | 91.00% (`455/500`) | 90.00% (`27/30`) | $0.82 ($0.55 + $0.27) |
| `openai/gpt-5-mini` | 3-example (Mastra comparator) | 92.51% | **92.40%** (`462/500`) | 90.00% (`27/30`) | $2.54 (rounded)** |

*\*95% Wilson CIs: `[88.39%, 93.38%]` (generic), `[88.17%, 93.21%]` (3-example), `[89.74%, 94.41%]` (`gpt-5-mini`). Generic vs. 3-example `gpt-6-luna`: 14 wins vs. 13 losses, McNemar exact `p = 1.000`. OpenRouter prompt caching served `3,852,219 / 3,853,719` tokens on Pass 2.*
*\*\*$2.051176 reader + $0.463510 judge + $0.021823 superseded retry delta = $2.536509 ($2.536528 observed spend; 498/500 clean first pass, 2 recovered at `max_tokens=12288`).*

![2026 LongMemEval_S Non-Ordinal Comparison](proof-bundle/leaderboard-comparison.svg)

## Compute & Cost Split

| Stage / Resource | Measured Configuration |
|---|---|
| **One-time Ingest LLM (question-blind)** | `openai/gpt-6-luna` observer `$3.85` (`23,867` sessions) + reflector `$0.89` (`500` ledgers) = **`$4.73` total** (`~$0.0095/user`) |
| **One-time Embeddings** | `Qwen/Qwen3-Embedding-8B` (`halfvec(4096)` FP16 storage + Matryoshka `halfvec(2560)` HNSW diagnostic); computed once |
| **Serving Engine** | `1× PostgreSQL 19.0` (`pgvector 0.8.7`, `pg_textsearch 1.6.1`, `age 1.8.0`, `pg_trgm 1.6`, `FORCE RLS`) |
| **Serving CPU / RAM / GPU** | **`2 vCPU / 4 GiB RAM` cap · `0 GPU` at query time** |
| **Corpus Scale** | `500` tenants, `23,867` sessions, `68,619` observations, `377,455` spans, `1,491,021` AGE vertices, `1,884,524` AGE edges |
| **Retrieval Latency (`N=500`, warm)** | **`p50 = 269.0 ms` · `p95 = 378.3 ms` · `p99 = 488.0 ms`** (mean `274.8 ms`, `0` BM25 errors) |
| **Average Prompt Context** | **`7,858.5` tokens** (`31,517` chars) — **3×–14× smaller** than `24k–115k` stuffed logs |

## Honest Caveats

- **Headline score gap:** Vendor-reported cloud/stuffed-log systems (`Mastra` `94.87%`, `Zep Cloud KG` `94.70%`, `Mem0 Cloud` `94.40%`) sit roughly `2 pp` higher (within/near `N=500` `±2.3–2.5 pp` 95% Wilson CI width).
- **Weakest slice:** `multi-session` (`86.47%` on `gpt-5-mini`; `82.71%–83.46%` on `gpt-6-luna`).
- **Ablation & future work:** Hybrid-only vs. Living Memory (`+2.00 pp`, `89.0% → 91.0%` micro on `gpt-6-luna`) is directionally positive but not significant at `α = 0.05` (`p = 0.154`, `N=500`). Full leave-one-out ablations, on-disk DB size, and `LongMemEval_M` / `BEAM` remain future work.
- **Scope:** Evaluates long-term conversational recall, temporal updates, and abstention — not autonomous coding loops.

## Verify the Proof Bundle

```bash
cd proof-bundle
sha256sum -c SHA256SUMS
```

Re-score any of the three 500-row judge verdict logs with the unmodified upstream script:

```bash
python3 upstream_print_qa_metrics.py lme500_live_pg19_gpt6luna_generic_eval_results_gpt4o.jsonl
python3 upstream_print_qa_metrics.py lme500_live_pg19_gpt6luna_eval_results_gpt4o.jsonl
python3 upstream_print_qa_metrics.py lme500_live_pg19_gpt5mini_eval_results_gpt4o.jsonl
```

Compare directly against `official_metrics_gpt6luna_generic.txt`, `official_metrics_gpt6luna.txt`, and `official_metrics_gpt5mini.txt`.

## Citation

```bibtex
@techreport{duffy2026pg19livingmemory,
  author      = {Duffy, Ryan G.},
  title       = {Running a 92.6\% LongMemEval\_S Memory Engine Inside a Single PostgreSQL 19 Container},
  institution = {Rootweaver},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.25684421},
  url         = {https://doi.org/10.5281/zenodo.25684421}
}
```
