# Long-lived maze benchmark: static-text hygiene

Visible watermark: **Eve Kazarian**

## Result

The cleaned repository did not improve task success in this benchmark. Both conditions completed all 15 sequential task runs and passed every hidden test.

Cleaned context reduced reported conflicts, files read, and elapsed time. It increased reported tool use, implementation churn, and changed-file count. Treat the outcome as mixed secondary evidence, not an efficacy claim for correctness.

## Three-phase design

### Before

- One medium maze repository with 25 maintained files.
- Stale always-loaded instructions, duplicated guides, operational metrics, buried current contracts, and historical decisions.
- Three independent trajectories.
- Five sequential features per trajectory: keys and doors, traps and health, teleporters, timed enemies, and versioned persistence.

### Cleaning

- One `static-text-hygiene` sweep created the cleaned source snapshot.
- Runtime behavior and executable abstract syntax trees remained unchanged.
- Cleanup evidence was stored outside the repository.
- Cleanup cost stayed separate from After metrics.

### After

- Three independent trajectories cloned from the cleaned source.
- Same model, prompts, tools, hidden suites, and one-attempt rule as Before.
- Condition order was randomized within each stage using seed `271828`.

## Measurement design

The benchmark follows the evaluation patterns used by related work:

| Source pattern | Benchmark adaptation |
|---|---|
| [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988) | Primary outcome is repository task success from executable tests. Cost and trace behavior are secondary outcomes. |
| [Large Language Models Can Be Easily Distracted by Irrelevant Context](https://arxiv.org/abs/2302.00093) | The same tasks are compared with and without stale or irrelevant repository context. Repeat consistency is reported. |
| [Repoformer](https://arxiv.org/abs/2403.10059) | Correctness is paired with retrieval-cost proxies such as files read, tools, and elapsed time. |
| [Hierarchical Context Pruning](https://arxiv.org/abs/2406.18294) | Context size and implementation accuracy are measured together. |
| [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538) | Conflicts and instruction adherence are tracked separately from task correctness. |
| [More Documents, Same Length](https://arxiv.org/abs/2503.04388) | Document count is treated as a distinct context variable, not only total word count. |
| [Useful Memories Become Faulty When Continuously Updated by LLMs](https://arxiv.org/abs/2605.12978) | Success and regressions are tracked over a sequential task stream. |
| [Context Matters](https://arxiv.org/abs/2604.03826) | Complete history is preserved, while active context uses a concise index and selective retrieval. |

## Context change

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Always-loaded files | 3 | 2 | -1 |
| Always-loaded words | 192 | 43 | -77.6% |
| Maintained documents | 17 | 13 | -23.5% |
| Maintained document words | 1,270 | 962 | -24.3% |

## After-only results

Cleanup work is excluded from this table.

| Metric | Messy | Cleaned | Cleaned change |
|---|---:|---:|---:|
| Task suites passed | 15/15 | 15/15 | Tie |
| Hidden-test accuracy | 100% | 100% | Tie |
| Repeat consistency | 5/5 stages | 5/5 stages | Tie |
| Steps | 126 | 126 | 0% |
| Tools | 359 | 378 | +5.3% |
| Reported conflicts | 53 | 3 | -94.3% |
| Elapsed seconds | 1,066.7 | 1,013.1 | -5.0% |
| Files read | 293 | 246 | -16.0% |
| Implementation churn | 2,471 lines | 2,618 lines | +5.9% |
| Files changed | 109 | 118 | +8.3% |

## Cleaning cost

Cleaning is a separate middle-phase measurement:

- 8 steps;
- 5 tools;
- 70 seconds;
- 27 files read;
- 11 repository files changed;
- 4 files removed;
- 7 files corrected.

## Interpretation

- The current model reliably identified the authoritative contracts in both conditions.
- Removing stale context made the repository easier to interpret, as reflected by fewer reported conflicts and fewer files read.
- Lower context volume did not translate into fewer tool calls or smaller patches.
- The benchmark has a ceiling effect for correctness at this model capability and task difficulty.
- No significance claim is justified from three repeats per condition.

Keep the skill for targeted hygiene and risk reduction. Do not claim that this benchmark demonstrates improved coding-task success.

## Limitations

- Synthetic repository and hidden tests.
- One model and harness.
- Three repeats per condition.
- Tool, conflict, files-read, and step counts are agent-authored reports normalized after collection.
- Elapsed time uses agent-recorded wall-clock timestamps.
- Model-token usage was unavailable.
- Parallel execution can introduce host-load variance.
