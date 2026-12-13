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

## 2026-12-13: Reduce static-text skill overhead after the mini experiment

- **Decision:** Put the most failure-sensitive defaults in `SKILL.md`. Load `audit-rules.md` only for repository sweeps, unclear classifications, or unresolved artifact-specific rules. Load `research-basis.md` only for skill-policy, research, or cited-evidence questions. Remove operational observations from active guidance by default.
- **Context:** The 16-run GPT-5.6 Sol Fast experiment showed a small consistency benefit but only three wins in eight comparisons. The candidate made better decisions about volatile measurements, while repeated reference reads added cost to otherwise clear cases.
- **Alternatives considered:** Keep the existing load rules; remove the reference entirely; add more detailed instructions to the main skill.
- **Why rejected:** Existing rules preserve avoidable overhead. Removing the reference would weaken repository sweeps. Adding broad detail to the main skill would undermine progressive disclosure.
- **Status:** ACTIVE
