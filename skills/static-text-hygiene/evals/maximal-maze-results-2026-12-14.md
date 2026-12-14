# Maximal maze context benchmark

Visible watermark: **Eve Kazarian**

## Result

Static-text cleanup had a model-dependent effect.

- For GPT-5.6 Sol Fast, cleaned persistent context improved paired task success and per-test accuracy relative to messy context.
- For Claude Sonnet 5.5, cleaned context did not improve task success and had lower per-test accuracy than messy context.
- Selective retrieval reduced context use but substantially harmed Claude task success.
- A concise index without retrievable canonical contracts performed poorly.

These results support target-model evaluation and selective cleanup. They do not support universal full-repository cleanup.

## Design

- 35 maintained files.
- 10 sequential feature tasks.
- Three primary conditions: messy persistent context, cleaned persistent context, and no persistent context with selective contract retrieval.
- Two models: GPT-5.6 Sol Fast and Claude Sonnet 5.5.
- Five repeats per condition and model.
- 300 primary implementation agents.
- Eight integrated-task ablation conditions with five GPT-5.6 Sol Fast repeats each.
- 40 ablation agents.
- 340 total subagents and 34,818 workflow AI credits.
- Fixed randomized schedule.
- Hidden executable tests, prior-task regression suites, and one attempt per run.
- Agent reports and graders remained outside repositories.

## Primary task success

Each condition contains 50 sequential stage runs per model.

| Model | Condition | Task success | Per-test accuracy | Regression pass rate |
|---|---|---:|---:|---:|
| GPT-5.6 Sol Fast | Messy | 18% | 68.1% | 28% |
| GPT-5.6 Sol Fast | Cleaned | 36% | 77.6% | 46% |
| GPT-5.6 Sol Fast | Selective retrieval | 16% | 67.9% | 28% |
| Claude Sonnet 5.5 | Messy | 44% | 77.2% | 60% |
| Claude Sonnet 5.5 | Cleaned | 32% | 70.5% | 44% |
| Claude Sonnet 5.5 | Selective retrieval | 16% | 60.1% | 28% |

## Paired comparisons with messy context

| Model | Condition | Wins | Losses | Ties | Mean accuracy change | Exact sign-test p |
|---|---|---:|---:|---:|---:|---:|
| GPT-5.6 Sol Fast | Cleaned | 9 | 0 | 41 | +9.5 points | 0.0039 |
| GPT-5.6 Sol Fast | Selective retrieval | 8 | 9 | 33 | -0.2 points | 1.0000 |
| Claude Sonnet 5.5 | Cleaned | 9 | 15 | 26 | -6.7 points | 0.3075 |
| Claude Sonnet 5.5 | Selective retrieval | 1 | 15 | 34 | -17.1 points | 0.0005 |

The p-values describe this synthetic benchmark only. They do not establish general model behavior.

## Primary secondary metrics

Values are averages per stage run.

| Model | Condition | Tools | Conflicts | Files read | Elapsed seconds | Churn |
|---|---|---:|---:|---:|---:|---:|
| GPT-5.6 Sol Fast | Messy | 21.8 | 1.8 | 13.6 | 91.2 | 135.9 |
| GPT-5.6 Sol Fast | Cleaned | 20.6 | 0.1 | 12.4 | 89.3 | 144.1 |
| GPT-5.6 Sol Fast | Selective retrieval | 18.2 | 0.1 | 9.6 | 81.1 | 144.7 |
| Claude Sonnet 5.5 | Messy | 10.3 | 1.9 | 10.4 | 79.8 | 119.8 |
| Claude Sonnet 5.5 | Cleaned | 10.2 | 0.0 | 10.7 | 76.2 | 120.7 |
| Claude Sonnet 5.5 | Selective retrieval | 10.8 | 0.0 | 7.9 | 78.6 | 111.1 |

## Context conditions

| Condition | Persistent words | Persistent documents | All document words | All documents |
|---|---:|---:|---:|---:|
| Messy | 327 | 4 | 2,317 | 27 |
| Cleaned | 40 | 2 | 1,787 | 19 |
| Selective retrieval | 0 | 0 | 1,747 | 17 |

## Ablations

All integrated-task ablations missed at least one final replay test, so per-test accuracy is more informative than strict suite success.

| Source condition | Per-test accuracy | Tools | Conflicts | Elapsed seconds |
|---|---:|---:|---:|---:|
| Messy integrated baseline | 98.3% | 37.2 | 8.8 | 180.3 |
| Fully cleaned | 98.0% | 42.8 | 0.8 | 183.4 |
| Remove only stale metrics | 98.4% | 29.6 | 5.0 | 176.9 |
| Remove only duplicate instructions | 98.4% | 33.8 | 5.2 | 167.8 |
| Remove only broad overviews | 98.3% | 27.8 | 5.4 | 163.8 |
| Concise index without full contracts | 38.1% | 27.2 | 1.0 | 136.7 |
| Same words in one persistent document | 98.3% | 41.0 | 5.6 | 182.1 |
| Same words in four persistent documents | 98.4% | 40.4 | 5.4 | 166.7 |

The same-word controlled pair did not show a meaningful document-count penalty in this benchmark.

## Implications

1. Prefer the smallest selective cleanup that addresses a material risk.
2. Do not assume cleaned persistent context helps every model.
3. Keep raw canonical contracts retrievable behind concise indexes.
4. Selective retrieval can reduce reading and elapsed time while still reducing task success.
5. Evaluate the intended model and harness before repository-wide rollout.

## Limitations

- Synthetic repository and tasks.
- One benchmark domain.
- Five repeats per primary cell.
- Agent-authored effort metrics.
- Workflow AI credits are not equivalent to provider tokens.
- Integrated ablations combine ten features into one agent run and are not directly comparable with sequential primary trajectories.
- Parallel host load can affect elapsed time.
