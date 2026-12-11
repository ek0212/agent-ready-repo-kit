# Motivation: faulty memory from continuous consolidation

## Source

Dylan Zhang et al., *Useful Memories Become Faulty When Continuously Updated by LLMs*, arXiv:2605.12978v2, 2026. The supplied paper is licensed CC BY 4.0.

Source: <https://arxiv.org/abs/2605.12978>

## What the paper establishes

The paper studies textual memory maintained by LLM agents. Its experiments show that repeatedly rewriting useful experiences into consolidated lessons can reduce utility, even when the underlying experiences are correct.

The reported failure mechanisms are:

- **Misgrouping:** unrelated experiences are combined before abstraction.
- **Lost applicability:** abstraction drops the conditions under which a lesson is valid.
- **Narrow-stream overfit:** repeated similar examples produce overspecific or misleading rules.
- **Rewrite interference:** later updates distort or overwrite useful earlier evidence.

Retained raw episodes provide a strong diagnostic baseline. Gated or disabled consolidation can outperform forced abstraction after every interaction.

## How this skill applies the findings

The paper concerns agent memory, not comments, docstrings, or Markdown directly. This skill uses its findings as design motivation rather than claiming the documentation setting has the same measured effects.

Map the concepts as follows:

| Paper concept | Static-text hygiene analogue |
| --- | --- |
| Raw episode | Original text plus surrounding code and contract evidence |
| Abstract memory | Classification, rewritten guidance, or a proposed reusable rule |
| Consolidation | Combining findings or rewriting several text items into shared guidance |
| Applicability condition | Provider, mode, version, input shape, failure state, or trust boundary |

Operational rules:

1. Preserve original evidence through version control, a diff, or an audit record.
2. Classify items independently before grouping them.
3. Combine findings only when their contracts and applicability conditions match.
4. Prefer targeted edits over repeated whole-document rewriting.
5. Do not update repository policy or this skill from one cleanup episode.
6. Require representative examples, negative and boundary cases, and human review before adopting a reusable rule.

## Limit

Do not repeat the paper's benchmark percentages in routine skill output. Cite the paper when the research motivation matters, and keep operational decisions grounded in the repository's own evidence.
