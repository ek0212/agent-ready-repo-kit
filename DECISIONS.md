# Decisions

## 2026-12-12: Use progressive disclosure for static-text hygiene

- **Decision:** Keep the `static-text-hygiene` workflow concise in `SKILL.md`. Put classification and artifact rules in `references/audit-rules.md`, and put evidence with explicit boundaries in `references/research-basis.md`. Load each reference only when its decision criteria apply.
- **Context:** Static-text hygiene spans comments, docstrings, agent context files, Markdown, and Architecture Decision Records. Always loading all rules and research would duplicate guidance, crowd task context, and mix operational procedure with evidence.
- **Alternatives considered:** Keep one monolithic skill file; load both references for every task; reduce the workflow to a single repository instruction.
- **Why rejected:** A monolithic file repeats detail during simple fixes. Loading both references defeats selective retrieval. One repository instruction cannot express the audit and fix judgments, evidence boundaries, and artifact-specific traps.
- **Status:** ACTIVE

## 2026-12-13: Make repository-wide static-text cleanup exhaustive

- **Decision:** Add a repository-sweep path that inventories every maintained static-text item in the target repository and removes every item that fails the relevance gate. Preserve required contracts, safety constraints, canonical instructions, and decision history.
- **Context:** A whole-repository cleanup must cover all maintained comments, docstrings, Markdown, agent context, TODOs, and decision records rather than sampling a few files. Literal blanket deletion would also remove text that defines behavior or protects trust boundaries.
- **Alternatives considered:** Sample representative files; delete every comment and Markdown file without classification; keep the skill limited to known items and changed files.
- **Why rejected:** Sampling cannot establish repository-wide coverage. Blanket deletion can break contracts, security guidance, and historical traceability. The existing limited paths do not satisfy an explicit whole-repository target.
- **Status:** ACTIVE
