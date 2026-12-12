# Decisions

## 2026-12-12: Use progressive disclosure for static-text hygiene

- **Decision:** Keep the `static-text-hygiene` workflow concise in `SKILL.md`. Put classification and artifact rules in `references/audit-rules.md`, and put evidence with explicit boundaries in `references/research-basis.md`. Load each reference only when its decision criteria apply.
- **Context:** Static-text hygiene spans comments, docstrings, agent context files, Markdown, and Architecture Decision Records. Always loading all rules and research would duplicate guidance, crowd task context, and mix operational procedure with evidence.
- **Alternatives considered:** Keep one monolithic skill file; load both references for every task; reduce the workflow to a single repository instruction.
- **Why rejected:** A monolithic file repeats detail during simple fixes. Loading both references defeats selective retrieval. One repository instruction cannot express the audit and fix judgments, evidence boundaries, and artifact-specific traps.
- **Status:** ACTIVE
